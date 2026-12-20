---
topics: [inference, gpu]
description: "같은 노드의 H100 두 장이 NVLink로 연결돼 있는데도 KV 캐시가 TCP를 탄 이유를 Dynamo 실험과 UCX 소스 코드에서 찾는다."
---

# 같은 노드에 NVLink가 있는데 KV 캐시는 왜 TCP를 탔을까?

두 Pod에 `hostPID: true`를 적용하자 UCX 로그에 기다리던 `cuda_ipc`가 나타났다. 그런데 전송 대역폭은 여전히 0.26 GB/s였다. 그 뒤에 이런 메시지가 찍혔다.

```text
cuIpcOpenMemHandle() failed: invalid argument
```

UCX는 GPU 메모리를 직접 읽을 경로를 골랐다. 정작 상대 프로세스가 건네준 메모리 핸들을 여는 데 실패했고, 데이터는 다시 TCP로 흘렀다. 두 Pod에서 상대 GPU에도 접근할 수 있게 하자 첫 전송은 20 GB/s, 이후 반복 전송은 약 226 GB/s에 이르렀다.

NVIDIA Dynamo 이슈 #16646에 올라온 실험이다. 작성자는 먼저 256 MiB짜리 GPU 버퍼를 옮겨 전송 경로를 확인했다. 이어서 같은 노드에 프리필과 디코드 워커를 띄우고, 실제 요청에서 첫 토큰을 받기까지 얼마나 걸리는지 측정했다.[^dynamo]

이 사례에서 눈에 띄는 대목은 **전송 속도가 그대로인 동안에도 실패한 지점은 바뀌었다**는 점이다. 이 차이를 알아야 다음에 어느 설정을 살펴볼지 결정할 수 있다.

## 목차

1. [프리필이 끝나고 디코드가 시작되기까지](#1-프리필이-끝나고-디코드가-시작되기까지)
2. [두 가지 조건을 하나씩 바꿔 본 실험](#2-두-가지-조건을-하나씩-바꿔-본-실험)
3. [UCX 1.23은 언제 CUDA IPC를 제외할까?](#3-ucx-123은-언제-cuda-ipc를-제외할까)
4. [운영 중인 워커에서 전송 경로 확인하기](#4-운영-중인-워커에서-전송-경로-확인하기)
5. [배포 구조를 결정하기 전에](#5-배포-구조를-결정하기-전에)

## 1. 프리필이 끝나고 디코드가 시작되기까지

[지난 글](2026-11-26-llm-kv-cache-thrashing.ko.md)에서는 GPU 메모리가 부족할 때 어떤 요청이 KV 캐시를 잃고 실행 순서에서 밀리는지 살펴봤다. 이번에는 캐시가 GPU 메모리에 잘 남아 있다. 다음 토큰을 계산할 워커가 다른 GPU에 있다는 점이 달라졌다.

프리필(prefill) 워커는 입력 토큰을 한꺼번에 처리하면서 각 층의 key와 value를 GPU 메모리에 저장한다. 디코드(decode) 워커는 이 값을 읽어 가며 답을 이어 쓴다. 두 단계를 서로 다른 워커에 맡기는 분리형 서빙(Prefill–Decode Disaggregation)에서는 디코드 워커가 필요한 캐시를 제때 넘겨받아야 한다.

예를 들어 32개 층에 층마다 KV 헤드가 8개이고 헤드 차원이 128인 모델을 생각해 보자. 모든 층이 전체 문맥을 보존하고 KV 캐시를 BF16으로 저장한다고 가정한다.

```text
토큰당 KV 크기 = 2(K와 V) × 32층 × 8헤드 × 128차원 × 2바이트
               = 128 KiB
2,048토큰      = 256 MiB
```

블록 패딩과 메타데이터를 뺀 값이다. 캐시를 여러 GPU로 나누거나 디코드 쪽에 이미 있는 블록을 재사용하면 링크 하나를 지나는 양은 달라진다. 그래도 실험에 쓰인 256 MiB가 어느 정도 길이의 입력에서 나올 수 있는지 가늠할 수 있다.

vLLM에서 NIXL 커넥터와 UCX 백엔드를 쓰면 vLLM은 옮길 KV 블록을 정하고, NIXL은 전송을 요청한다. UCX는 양쪽 프로세스와 메모리의 특성에 따라 전송 방식을 고른다. 이때 같은 두 GPU 사이에서도 데이터가 지나는 길은 달라질 수 있다.

```text
CUDA IPC로 상대 GPU 메모리를 열 수 있을 때
  프리필 GPU ─────── GPU P2P ───────▶ 디코드 GPU

공개 실험에서 관찰된 TCP 경로
  프리필 GPU ──▶ 호스트 메모리 ──▶ TCP ──▶ 호스트 메모리 ──▶ 디코드 GPU
```

CUDA IPC는 다른 프로세스의 GPU 메모리를 열어 쓰는 수단이다. GPU 간 직접 접근(P2P)에 쓰이는 물리 연결은 장비 구성에 따라 NVLink일 수도, PCIe일 수도 있다.[^serving]

같은 노드에서 TCP를 썼다고 해서 패킷이 외부 스위치까지 다녀왔다는 뜻도 아니다. 이 실험의 TCP 경로에는 양쪽에서 호스트 메모리를 거치는 복사와 TCP 프로토콜 처리가 모두 필요했다. 공개된 측정값만으로는 각각이 전체 지연에서 차지한 비중을 구분하기 어렵다.

## 2. 두 가지 조건을 하나씩 바꿔 본 실험

### 256 MiB 버퍼를 옮길 때

이슈 작성자는 H100 80GB 8장이 장착된 HGX 노드에서 Pod 두 개에 GPU를 한 장씩 할당했다. Kubernetes 1.37, containerd 2.4, NVIDIA GPU Operator 26.7.0의 CDI 환경이었다. 모델 실행 시간을 걷어 내기 위해 UCX의 파이썬 바인딩인 `ucxx`로 두 Pod 사이에 256 MiB짜리 CuPy 버퍼를 보냈다.[^dynamo]

이 노드에서는 NVIDIA IMEX(Internode Memory Exchange)를 쓰지 않았다. IMEX는 같은 NVLink 도메인에 있는 프로세스들이 GPU 메모리를 공유할 수 있도록 돕는 서비스다. 뒤에서 살펴볼 CUDA의 패브릭 핸들(Fabric Handle)을 쓰려면 프로세스가 IMEX 채널에 접근할 수 있어야 한다.[^imex]

| PID 네임스페이스 | 상대 GPU 접근 | 관찰된 동작 | 전송 대역폭 |
| --- | --- | --- | ---: |
| 분리 | 불가 | TCP로 복사 | 0.26~0.33 GB/s |
| 호스트 PID 공유 | 불가 | CUDA IPC 핸들 열기 실패 후 TCP | 0.26 GB/s |
| 분리 | 가능 | TCP로 복사 | 0.21 GB/s |
| 호스트 PID 공유 | 가능 | CUDA IPC로 원격 메모리 읽기 | 첫 회 20 GB/s, 이후 약 226 GB/s |

한 가지 조건만 바꾼 두 번째와 세 번째 행을 비교해 보자.

**두 번째 행에서는 프로세스가 서로의 PID를 해석할 수 있게 됐다.** 하지만 컨테이너 런타임이 각 워커에 할당된 GPU 장치만 노출했다. 상대 GPU의 메모리를 가져오려는 쪽에서 핸들을 열지 못했다. 일반적으로 `invalid argument` 하나만으로 원인을 특정할 수는 없다. 이 실험에서는 PID 공유를 유지한 채 상대 GPU 접근을 허용한 마지막 행과 비교할 수 있다.

**세 번째 행에서는 GPU 장치가 보여도 프로세스 격리가 남았다.** 두 컨테이너에서 각각 PID 1로 보이는 프로세스는 서로 다른 프로세스일 수 있다. UCX가 이 환경에서 사용하는 기존 CUDA IPC 경로에는 PID 네임스페이스 제약이 있다. GPU를 더 노출해도 이 조건은 바뀌지 않는다.

256 MiB를 0.26 GB/s로 나누면 약 1.03초다. 같은 양을 첫 회의 20 GB/s로 나누면 약 13.4 ms, 반복 전송의 226 GB/s로 나누면 약 1.19 ms다. 모두 보고된 대역폭으로 역산한 값이다. 새 워커를 자주 띄우는 서비스라면 마지막 값만 남긴 벤치마크로는 첫 요청의 지연을 설명하기 어렵다.

### 실제 요청에서 첫 토큰을 받을 때

같은 이슈의 두 번째 실험에서는 Dynamo 1.5.1과 vLLM으로 Qwen3-0.6B를 서빙했다. 프리필과 디코드 워커에 각각 GPU 한 장을 할당하고, 두 워커 모두 프리픽스 캐시를 껐다. 작성자는 무작위 프롬프트로 스트리밍 요청을 한 번에 하나씩 보냈다. 워밍업 두 번을 거쳐 입력 길이별로 여덟 번씩 측정한 첫 토큰까지의 시간(TTFT)을 중앙값으로 비교했다.[^dynamo]

| 입력 토큰 수 | 기본 구성 | 호스트 PID 공유 + 상대 GPU 접근 |
| ---: | ---: | ---: |
| 1,000 | 392 ms | 56 ms |
| 4,000 | 1,426 ms | 83 ms |
| 16,000 | 5,431 ms | 237 ms |
| 32,000 | 11,033 ms | 555 ms |

입력이 16,000토큰일 때 TTFT는 **5,431 ms에서 237 ms로** 줄었다. 두 구성의 TTFT 비율은 약 23배다. 버퍼 전송 대역폭에서 본 수백 배의 차이가 그대로 요청 시간에 나타나지는 않았다. 여러 요청이 동시에 들어올 때의 처리량도 이 결과만으로는 알 수 없다.

그래도 버퍼 실험과 연결되는 단서가 있다. 기본 구성에서 입력을 1,000토큰에서 32,000토큰으로 늘리자 첫 토큰을 기다리는 시간이 10.64초 늘었다. 추가된 토큰 하나당 약 0.34 ms다. 앞서 예로 든 32층 모델과 달리 Qwen3-0.6B는 28층이라 BF16 기준 KV 캐시가 토큰당 112 KiB다.[^qwen] 이 크기를 토큰당 추가 시간으로 나누면 약 0.33 GB/s로, 앞서 TCP로 버퍼를 옮겼을 때와 비슷하다. 다만 TTFT에는 프리필 계산 시간도 들어간다. 실제로 TCP를 탔는지는 4절에서 디코드 워커의 로그로 확인한다.

## 3. UCX 1.23은 언제 CUDA IPC를 제외할까?

UCX 1.23.0은 PID 네임스페이스가 다른 두 프로세스가 CUDA IPC로 통신할 수 있는지 전송 경로를 고르는 단계에서 미리 검사한다. 릴리스 노트에 나온 도달 가능성(reachability) 수정이 이 부분이다. 업그레이드해도 컨테이너의 격리 조건은 그대로 남는다.[^ucx-release]

초기화 시점에는 활성 CUDA 컨텍스트가 없을 수 있다. 그래서 UCX 1.23.0은 각 프로세스에 보이는 **CUDA 장치 0번**이 패브릭 핸들을 지원하는지 조회한다. 또 프로세스가 읽고 쓸 수 있는 IMEX 채널 장치가 있는지 확인한다. 두 조건을 모두 만족한 쪽은 상대에게 패브릭 핸들을 지원한다고 알린다.[^ucx-md]

두 워커가 모두 PID 네임스페이스 정보를 담은 새 주소 형식을 쓴다고 하자. 네임스페이스가 서로 다르면 **양쪽 모두** 패브릭 핸들을 지원한다고 알려야 이 검사를 통과한다. 한쪽이라도 지원하지 않으면 UCX는 `cuda_ipc`를 후보에서 제외한다.[^ucx-iface]

IMEX가 없는 2절의 실험 환경에 이 검사를 적용해 보자. 두 Pod의 PID 네임스페이스가 다르면 첫 단계에서 걸린다. 같으면 다음으로 살펴볼 곳은 상대 GPU의 메모리 핸들을 여는 단계다.

![IMEX가 없는 실험 환경에서 CUDA IPC가 탈락하는 두 지점. PID 네임스페이스 검사에서 후보가 제외되거나, 후보 선정 뒤 상대 GPU 메모리 핸들 열기에 실패하면 TCP로 전송한다.](assets/inference-cuda-ipc-fallback.svg)

`cuda_ipc`가 후보에 남더라도 실제 버퍼의 핸들을 열어야 데이터를 읽을 수 있다. `UCX_TLS`에 `cuda_ipc`를 추가해도 PID 네임스페이스 검사를 건너뛰거나 상대 GPU에 대한 접근 권한을 얻을 수는 없다.

메모리를 할당하는 방식도 확인해야 한다. vLLM의 확장형 KV 캐시는 CUDA 드라이버의 가상 메모리 관리 API(VMM)로 메모리를 매핑한다. vLLM의 NIXL 가이드에 따르면 이 메모리를 같은 호스트에서 NVLink로 읽으려면 IMEX 채널이 필요하다. 그래서 NIXL로 GPU 메모리를 전송할 때 채널이 없으면 vLLM은 기본적으로 확장형 KV 캐시를 끈다.[^vllm] 일반 CuPy 버퍼 실험이 성공해도 실제 워커에서 같은 검증을 한 번 더 해야 하는 이유다.

## 4. 운영 중인 워커에서 전송 경로 확인하기

먼저 느린 요청 하나를 골라 프리필과 디코드를 맡은 Pod 이름, 노드 이름, GPU UUID를 기록한다. 여러 복제본이 떠 있으면 같은 서비스 주소로 보낸 두 요청도 서로 다른 GPU 쌍을 거칠 수 있다.

### 두 워커가 보는 환경을 비교한다

다음은 두 워커가 같은 Kubernetes 네임스페이스에 있는 경우의 예시다. 변수에는 조사할 Pod와 컨테이너 이름을 넣는다.

```bash
NS=inference
P=prefill-0
D=decode-0
CONTAINER=worker

kubectl get pods -n "$NS" "$P" "$D" -o wide
for pod in "$P" "$D"; do
  echo "=== $pod ==="
  kubectl exec -n "$NS" "$pod" -c "$CONTAINER" -- sh -c '
    readlink /proc/self/ns/pid
    nvidia-smi --query-gpu=uuid,pci.bus_id --format=csv
    ls -l /dev/nvidia[0-9]* /dev/nvidia-caps-imex-channels/ 2>/dev/null || true
    if command -v ucx_info >/dev/null; then ucx_info -v; fi
  '
done
```

같은 노드에서 `pid:[…]`의 번호가 다르면 PID 네임스페이스가 분리돼 있다. GPU는 각 컨테이너 안의 순번 대신 UUID로 대조한다. 두 컨테이너가 모두 `GPU 0`을 쓴다고 표시해도 물리 장치는 다를 수 있다. 노드에서 `nvidia-smi topo -m`으로 해당 GPU 쌍의 연결도 확인한다.

이 명령은 조사할 범위를 좁혀 준다. 장치 파일 목록만으로 워커가 핸들을 열 수 있는지 확정할 수는 없다. 이미지에 UCX가 여러 벌 들어 있다면 실행 중인 워커의 `/proc/<PID>/maps`에서 `libucp`와 `libuct`의 경로를 확인한다. 셸에서 실행한 `ucx_info`와 NIXL이 서로 다른 라이브러리를 쓸 수 있다.

### KV 데이터를 읽는 로그를 찾는다

테스트 복제본의 프리필과 디코드 워커에 다음 환경 변수를 넣고 프로세스를 시작한다. 이미 실행 중인 워커에는 별도 셸에서 내린 `export`가 반영되지 않는다.

```yaml
env:
  - name: UCX_LOG_LEVEL
    value: info
  - name: UCX_PROTO_INFO
    value: "y"
```

같은 길이의 서로 다른 프롬프트로 전송을 발생시킨다. 같은 입력을 반복하면 프리픽스 캐시가 적중해 두 번째부터 옮길 블록이 줄어들 수 있다. 가능하면 요청마다 실제 전송한 바이트 수도 함께 남긴다.

디코드 워커 로그에서 `ucp_get`이 들어간 원격 메모리 읽기 항목을 찾는다. 출발지와 목적지가 모두 CUDA 메모리인지 확인한 뒤 해당 항목의 프로토콜 표를 읽는다. 공개 실험에서 vLLM의 `NixlConnector`가 KV 캐시를 읽을 때는 두 구성에서 각각 다음과 같은 줄이 나왔다.[^dynamo][^serving]

```text
기본 구성
  intra-node ... 0..inf | software emulation | tcp/eth0

호스트 PID 공유 + 상대 GPU 접근
  intra-node ... 0..inf | zero-copy          | cuda_ipc/cuda
```

여기서 `0..inf`는 해당 연산의 모든 메시지 크기에 같은 프로토콜을 선택했다는 뜻이다. 반면 2절의 `ucxx` 버퍼 실험에서는 8 KiB 이상 구간에 TCP일 때 `copy-in copy-out`, CUDA IPC일 때 `zero-copy read from remote`가 찍혔다. **버퍼를 보내는 연산과 KV 캐시를 읽는 연산의 로그 문구가 다르다.**

| KV 읽기 로그에서 찾은 단서 | 다음에 확인할 내용 |
| --- | --- |
| `software emulation`과 `tcp/eth0`가 보인다 | 두 워커의 PID 네임스페이스와 패브릭 핸들 지원 여부, 상대 GPU 접근 권한을 대조한다. |
| `cuda_ipc`가 보인 뒤 `cuIpcOpenMemHandle`이 실패한다 | 가져오는 쪽의 상대 GPU 접근 권한과 내보내는 쪽의 메모리 할당 방식을 확인한다. |
| `zero-copy`와 `cuda_ipc/cuda`가 보인다 | 뒤이은 오류와 재시도를 확인하고 전송량, 소요 시간, NVLink 트래픽을 대조한다. |
| `rc_mlx5`가 보인다 | RDMA 경로다. 두 Pod에 할당된 RDMA 장치와 실제 통신한 워커 쌍의 배치를 확인한다. |

UCX는 메시지 크기에 따라 다른 프로토콜을 쓸 수 있다. 표에 구간이 여러 개라면 실제 읽기 크기에 해당하는 행을 본다. 연결을 맺는 제어 통신에도 TCP가 쓰이므로 로그 전체에서 `tcp` 문자열을 세면 KV 전송과 무관한 연결까지 잡힌다. 같은 노드에서도 Pod에 RDMA 장치가 할당돼 있으면 CUDA IPC를 쓸 수 없을 때 RDMA가 선택될 수 있다.[^serving]

### 사용자가 기다린 구간과 맞춰 본다

프리필 워커가 첫 토큰을 클라이언트로 바로 보내는 구성이라면 KV 전송이 늦어져도 TTFT는 짧게 나올 수 있다. 이때 사용자는 첫 출력을 받은 뒤 다음 출력을 기다린다. 반대로 프록시가 인계가 끝날 때까지 출력을 보류하면 같은 지연이 TTFT에 포함될 수 있다.

그래서 한 요청에 대해 프리필 완료, KV 읽기 시작과 완료, 디코드 첫 스텝 시작, 클라이언트의 첫 두 토큰 수신 시각을 나란히 놓는다. KV 읽기가 일찍 끝났는데 디코드가 한참 뒤에 시작됐다면 디코드 대기열부터 살펴볼 차례다.

## 5. 배포 구조를 결정하기 전에

공개 실험에서 약 226 GB/s를 낸 구성을 운영 환경에 그대로 적용하기에는 비용이 따른다. 작성자는 두 Pod에 `hostPID: true`를 적용하고 상대 GPU를 노출하기 위해 워커 컨테이너에 `privileged: true`를 설정했다.[^dynamo] 호스트의 프로세스와 장치에 대한 격리를 크게 완화하는 구성이다. `CUDA_VISIBLE_DEVICES`로 연산에 쓸 GPU를 다시 골라도 컨테이너에 부여한 장치 접근 권한은 그대로 남는다. Kubernetes Pod Security Standards의 Baseline 정책은 호스트 PID 공유와 특권 컨테이너를 모두 제한한다.[^pss]

프리필과 디코드를 늘 한 쌍으로 운영한다면 한 Pod에서 두 워커를 실행하는 구성이 비교 기준으로 유용하다. 한 Pod 안에서 컨테이너를 나눴다면 `shareProcessNamespace` 설정과 각 컨테이너의 GPU 장치 할당을 따로 확인한다.[^pod-pid] 이 방식에서는 두 워커의 복제본 수가 함께 늘고 줄어든다.

독립적인 확장이 필요하면 Pod를 분리한 채 해당 장비와 메모리 할당 방식에서 패브릭 핸들과 IMEX를 쓸 수 있는지 검토한다.

IMEX가 없는 환경을 위해 UCX와 vLLM에는 유닉스 도메인 소켓으로 파일 디스크립터를 전달하는 변경안이 올라와 있다. 소켓은 VMM으로 할당한 GPU 메모리를 여는 데 필요한 파일 디스크립터만 전달한다. 이후 디코드 워커가 상대 GPU에서 KV 데이터를 직접 읽는다. 이 방식도 상대 GPU에 대한 접근 권한은 따로 필요하다. 두 변경안은 글을 쓰는 시점에 아직 병합되지 않았다.[^fd]

이슈 작성자는 후속 실험에서 소켓으로 파일 디스크립터를 전달한 경우와 PID 네임스페이스를 공유하고 `pidfd_getfd`로 가져온 경우를 비교했다. 메모리 영역 하나에 처음 접근할 때는 각각 153 µs와 141 µs가 걸렸고, 반복해서 읽을 때는 두 방식 모두 18.9 GB/s였다. 이때 쓴 장비는 PCIe로 연결한 RTX A5000이므로 H100 실험과 대역폭 수치를 직접 비교하기는 어렵다.[^followup]

운영 인수 테스트를 만든다면 먼저 같은 노드의 고정된 GPU 쌍을 쓰는 단일 컨테이너에서 버퍼 크기별로 첫 전송과 반복 전송을 기록하겠다. 그다음 **실제 서빙 이미지와 Pod 명세**로 같은 검사를 반복하고, 마지막으로 요청 하나가 두 워커를 거치는 동안의 전송량과 토큰 간격을 남기겠다.

이렇게 해 두면 GPU 드라이버나 컨테이너 이미지가 바뀐 뒤에도 어느 단계부터 달라졌는지 비교할 수 있다. 이번 사례에서 가장 유용한 회귀 테스트는 두 Pod가 여전히 같은 노드에 뜨는지 확인하는 데서 한 걸음 더 나아간다. **어제와 같은 양의 KV 캐시를 오늘도 같은 경로로 옮겼는가?**

## 참고 자료

[^dynamo]: NVIDIA Dynamo [이슈 #16646](https://github.com/ai-dynamo/dynamo/issues/16646). HGX H100에서 측정한 UCXX 버퍼 대역폭, Dynamo 1.5.1의 입력 길이별 TTFT, 디코드 워커의 UCX 로그와 Pod 설정.
[^serving]: NVIDIA Dynamo, [Disaggregated Serving](https://docs.nvidia.com/dynamo/dev/kubernetes/disaggregated-serving). 같은 노드에서 KV 전송 경로를 확인하는 절차와 RDMA 및 CUDA IPC 사용 조건.
[^imex]: NVIDIA, [Internode Memory Exchange Service](https://docs.nvidia.com/multi-node-nvlink-systems/mnnvl-user-guide/overview.html)와 CUDA Programming Guide의 [Virtual Memory Management](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/virtual-memory-management.html). IMEX 채널과 패브릭 핸들을 통한 메모리 공유.
[^qwen]: Qwen, [Qwen3-0.6B 모델 구성](https://huggingface.co/Qwen/Qwen3-0.6B/blob/main/config.json). 28개 층, KV 헤드 8개, 헤드 차원 128.
[^ucx-release]: [UCX 1.23.0 릴리스 노트](https://github.com/openucx/ucx/releases/tag/v1.23.0)와 [UCX PR #11514](https://github.com/openucx/ucx/pull/11514). 서로 다른 PID 네임스페이스 사이에서 CUDA IPC의 도달 가능성을 판단하는 조건.
[^ucx-md]: UCX 1.23.0, [`cuda_ipc_md.c`의 패브릭 핸들 지원 검사](https://github.com/openucx/ucx/blob/v1.23.0/src/uct/cuda/cuda_ipc/cuda_ipc_md.c#L123-L170). 장치 0번 조회와 IMEX 채널의 읽기·쓰기 권한 검사.
[^ucx-iface]: UCX 1.23.0, [`uct_cuda_ipc_iface_is_reachable_v2`](https://github.com/openucx/ucx/blob/v1.23.0/src/uct/cuda/cuda_ipc/cuda_ipc_iface.c#L207-L226). 상대 주소에 PID 네임스페이스 정보가 있을 때의 분기.
[^vllm]: vLLM, [NixlConnector Usage Guide의 Extensible KV cache](https://docs.vllm.ai/en/latest/features/nixl_connector_usage/#extensible-kv-cache). 같은 호스트에서 확장형 KV 캐시를 쓸 때 필요한 IMEX 채널.
[^pss]: Kubernetes, [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/). Baseline 정책의 호스트 네임스페이스와 특권 컨테이너 제한.
[^pod-pid]: Kubernetes, [Share Process Namespace between Containers in a Pod](https://kubernetes.io/docs/tasks/configure-pod-container/share-process-namespace/). Pod 안에서 프로세스 네임스페이스를 공유하는 방법과 주의점.
[^fd]: [UCX 이슈 #11978](https://github.com/openucx/ucx/issues/11978), [UCX PR #12200](https://github.com/openucx/ucx/pull/12200), [vLLM PR #71921](https://github.com/vllm-project/vllm/pull/71921). PID 네임스페이스를 분리한 채 VMM 메모리의 파일 디스크립터를 전달하는 제안과 구현.
[^followup]: Dynamo 이슈 작성자의 [RTX A5000 후속 실험](https://github.com/ai-dynamo/dynamo/issues/16646#issuecomment-7474753722). 파일 디스크립터 전달 방식에 따른 첫 접근 지연과 반복 읽기 대역폭.
