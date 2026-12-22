# Blog

AI 데이터센터 시스템을 다루는 기술 블로그입니다. 분야별 학습 노트가 개념을 체계적으로 쌓아 가는 문서라면, 블로그 글은 운영 사례, 장애 분석, 설계 판단을 한 편씩 완결된 글로 다룹니다.

새 글은 [RSS 피드](https://aidc.restack.tech/blog/rss.xml)로 받아 볼 수 있습니다.

## 전체 글

<div class="adcs-blog-index">

<!-- blog:start (generated from post frontmatter by `npm run blog:index` in .site; do not edit by hand) -->

### [EVE-NG로 본 EVPN, 호스트 한 대와 리프 한 대](2026-12-22-evpn-eve-ng.ko.md)

2026-12-22 · Network

EVE-NG에서 가상 PC를 붙일 때와 새 리프가 가입할 때의 경로표와 ARP 캡처를 비교해 EVPN Type 2와 Type 3의 차이를 확인한다.

---

### [스파인을 끊을 때는 무사했는데, 되살리자 응답 13개가 사라졌다](2026-12-22-evpn-spine-recovery.ko.md)

2026-12-22 · Network

EVPN-VXLAN 실험에서 복구 중에 빠진 ping 응답 13개를 추적하고, 그중 하나의 행방을 스파인이 보낸 ICMP 오류에서 확인한다.

---

### [같은 노드에 NVLink가 있는데 KV 캐시는 왜 TCP를 탔을까?](2026-12-18-kv-cache-cuda-ipc-fallback.ko.md)

2026-12-18 · Inference, GPU

같은 노드의 H100 두 장이 NVLink로 연결돼 있는데도 KV 캐시가 TCP를 탄 이유를 Dynamo 실험과 UCX 소스 코드에서 찾는다.

---

### [GPU는 바쁜데 내 응답은 왜 멈췄을까? — 긴 LLM 추론과 KV 캐시 선점](2026-11-26-llm-kv-cache-thrashing.ko.md)

2026-11-26 · Inference, GPU

LLM 서버가 토큰을 계속 만들어도 한 사용자의 응답은 몇 분씩 멈출 수 있다. Stint 논문의 장문 추론 실험으로 스케줄러의 KV 캐시 선점이 출력 공백으로 이어지는 과정과, 이를 가려낼 운영 지표를 살펴본다.

---

### [rm -rf 사고로 손상된 DGX B200 노드 복구기](2026-10-28-dgx-b200-rm-rf-recovery.ko.md)

2026-10-28 · GPU · [English](2026-10-28-dgx-b200-rm-rf-recovery.md)

rm -rf 실수로 시스템 파일이 지워진 DGX B200 노드를 DGX OS 복구 환경과 chroot로 되살린 과정을 돌아본다.

---

### [GPU 인프라 운영과 플랫폼 설계: 하드웨어 장애 분석부터 멀티테넌시까지](2026-10-21-gpu-infrastructure-operations-and-platform-design.ko.md)

2026-10-21 · GPU

하드웨어 장애 진단부터 노드 등록·검증, 멀티테넌트 운영까지 GPU 플랫폼을 반복 가능하게 운영하는 방법을 정리한다.

---

### [HAMi-core 심층 분석: `libvgpu.so`는 GPU를 어떻게 나누는가](2026-07-07-hami-core-deep-dive.ko.md)

2026-07-07 · GPU

HAMi-core의 libvgpu.so가 CUDA·NVML 호출에 개입해 컨테이너가 보는 GPU 메모리와 연산 자원을 나누는 방식을 따라간다.

---

### [DRA와 HAMi로 보는 Kubernetes GPU 분할](2026-07-07-hami-dra-gpu-sharing.ko.md)

2026-07-07 · GPU

Kubernetes DRA가 맡는 GPU 할당과, HAMi가 맡는 GPU 안의 메모리·연산 제한을 나눠서 비교한다.

---

### [Cloud Data Center Network의 지금과 앞으로](2026-06-28-cloud-data-center-network-now-and-next.ko.md)

2026-06-28 · Network

web-scale 클라우드 네트워크에서 AI/ML용 backend fabric으로 넘어가는 흐름을 compute와 storage 구조의 변화에서 짚는다.

---

### [Keeping GPU Workloads NUMA-Local in Kubernetes](2026-06-28-keeping-gpu-workloads-numa-local-in-kubernetes.ko.md)

2026-06-28 · Systems Performance, GPU

kubelet 정책, topology-aware scheduling, workload sizing으로 Kubernetes에서 GPU workload의 NUMA locality를 지키는 방법을 다룬다.

---

### [Never Underestimate Memory Architecture](2026-06-28-never-underestimate-memory-architecture.ko.md)

2026-06-28 · Systems Performance

Grafana Cloud 사례를 바탕으로 NUMA와 shared uncore 자원이 대형 서버와 cloud VM의 성능을 어떻게 좌우하는지 정리한다.

<!-- blog:end -->

</div>
