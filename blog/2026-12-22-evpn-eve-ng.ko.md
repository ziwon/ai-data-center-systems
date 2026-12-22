---
topics: [network]
description: "EVE-NG에서 가상 PC를 붙일 때와 새 리프가 가입할 때의 경로표와 ARP 캡처를 비교해 EVPN Type 2와 Type 3의 차이를 확인한다."
---

# EVE-NG로 본 EVPN, 호스트 한 대와 리프 한 대

리프 스위치 leaf1의 EVPN 경로표에 프리픽스가 하나 늘었다. BGP 경로는 두 개 늘었다. 패브릭에 호스트 한 대를 더 붙인 걸까, 리프 한 대가 새로 들어온 걸까?

[EVPN Fabric Lab v0.2.0](https://github.com/restack/evpn-fabric-lab/releases/tag/v0.2.0)에서 EVE-NG를 연동하며 둘 다 해 봤다. 한 번은 기존 리프인 leaf2에 가상 PC 한 대를 붙였다. 다른 한 번은 호스트가 없는 leaf3를 같은 VXLAN 네트워크에 가입시켰다. 두 실험에서 라우팅 소프트웨어 FRRouting(FRR)이 집계한 프리픽스 수와 경로 수는 같았다. 차이는 **leaf1이 브로드캐스트를 복제해 보내는 곳**에 있었다.[^hybrid][^native]

| leaf1에서 센 항목 | 가상 PC 추가 | leaf3 가입 |
| --- | ---: | ---: |
| EVPN 프리픽스 | 4 → 5 | 4 → 5 |
| BGP 경로 | 6 → 8 | 6 → 8 |
| 호스트 MAC | 2 → 3 | 2 → 2 |
| 원격 복제 대상 | 1 → 1 | 1 → 2 |

두 번째 실험에서 호스트 A가 호스트 B의 MAC 주소를 묻는 ARP 요청을 세 번 보냈다. B는 줄곧 leaf2에 있었다. 그런데 leaf3의 업링크에서도 그 요청이 세 번 모두 잡혔다.

## 1. 프리픽스 하나에 경로가 두 개인 이유

[EVPN Fabric Lab의 Lab 03](https://evpn.restack.tech/labs/03-evpn-l2/)에서 출발했다. 호스트 A(`hosta`, `192.168.10.11`)는 leaf1에, 호스트 B(`hostb`, `192.168.10.12`)는 leaf2에 연결돼 있다. 둘은 같은 서브넷을 쓴다. 두 리프는 VLAN 10의 이더넷 프레임을 VXLAN으로 감싸서 주고받는다. 이때 네트워크를 구분하는 번호가 VNI 10010이다.

VXLAN 터널의 끝점을 VTEP이라고 한다. leaf1의 VTEP 주소는 `10.254.0.11`, leaf2는 `10.254.0.12`다. leaf1이 알아야 할 정보는 두 가지다.[^evpn]

- **Type 2**로 호스트의 MAC 주소를 배운다. B의 MAC 주소를 목적지로 하는 프레임은 leaf2로 보내면 된다.
- **Type 3**로 같은 네트워크에 참여하는 VTEP을 배운다. 이 경로를 IMET(Inclusive Multicast Ethernet Tag)이라고 부른다. 이 랩에서는 leaf1이 A의 브로드캐스트를 복제해 각 원격 VTEP으로 보낸다.

A와 B가 통신한 뒤 leaf1의 경로표를 읽었다. leaf1이 직접 만든 프리픽스는 A의 Type 2와 leaf1 자신의 Type 3다. 여기에 leaf2가 알린 B의 Type 2와 leaf2의 Type 3까지 합치면 프리픽스가 네 개다.

이 네 프리픽스에 왜 경로가 여섯 개나 있을까? 두 스파인 spine1과 spine2가 모두 BGP 경로 반사기(RR) 역할을 한다. leaf2가 프리픽스 하나를 알리면 leaf1은 같은 광고를 두 스파인에게서 한 번씩 받는다. 로컬 경로 두 개에 원격 경로 네 개를 더하면 여섯 개다. 이후 원격 리프가 새 프리픽스 하나를 두 스파인에 알리면 여덟 개가 된다.

## 2. 가상 PC를 붙이자 Type 2가 하나 늘었다

첫 실험에서는 두 스파인과 두 리프, A와 B를 Containerlab에 그대로 뒀다. EVE-NG 7.4.0-2 Freemium에서는 가상 PC(VPCS) 한 대를 Cloud1에 연결했다. 두 VM의 관리망은 실습 구간과 분리했다.[^cloud]

![EVE-NG의 Networks 창. Cloud1 행에 Network Type이 pnet1, Attached Nodes가 1로 표시돼 있다.](assets/network-evpn-eve-networks.png)

EVE에서 확인할 칸은 **Network Type**이다. Cloud1이라는 이름은 사용자가 정할 수 있다. `pnet1`에 연결하면 이 VM의 두 번째 가상 NIC로 프레임이 나간다. 반대편 Containerlab VM에서는 `make eve-attach`로 IP 주소가 없는 전용 브리지 `br-efl`과 leaf2의 `eth4`를 임시 가상 이더넷 인터페이스 쌍(veth)으로 연결했다. leaf2는 태그 없이 들어온 프레임을 VLAN 10으로 받는다.

VPCS에 `192.168.10.31/24`를 주고 A에게 ping을 보냈다. 응답 다섯 개가 모두 돌아왔다. VPCS의 `show ip`에서 읽은 MAC 주소로 leaf1의 경로표를 찾아보면 새로 생긴 프리픽스가 보인다.[^hybrid]

```text
[2]:[0]:[48]:[00:50:79:66:68:01]
```

맨 앞의 `[2]`가 경로 유형이다. `[48]` 뒤에 48비트 MAC 주소가 있고, 이 경로에는 IP 주소가 붙지 않았다. 이 경로를 전해 준 스파인은 `10.255.0.1`과 `10.255.0.2`다. 두 경로의 다음 홉은 모두 `10.254.0.12`, 원래 B가 있던 leaf2다.

Linux의 MAC 전달표(FDB)에서도 같은 주소를 찾았다. leaf1에는 VPCS의 MAC이 VLAN 10에서 `vx0`로 이어지는 항목과, `vx0`에서 터널 목적지 `10.254.0.12`로 이어지는 항목이 생겼다. **VPCS로 가는 유니캐스트의 목적지는 B로 갈 때와 같다.** Type 3도, 브로드캐스트를 받을 원격 VTEP 목록도 그대로였다.

이번에는 `make eve-check`가 A에서 VPCS로 ping을 보냈다. 요청 다섯 개와 응답 다섯 개가 leaf2의 업링크와 `eth4`, EVE의 VPCS 포트에서 잡혔다. 업링크에서 VXLAN 캡슐을 벗기면 세 지점의 이더넷 프레임 열 개가 바이트 단위로 일치한다.[^echo]

### ping은 다섯 번 성공했는데 검증은 실패했다

실제 EVE를 연결하기 전에 별도 Linux VM에서 VPCS를 띄워 예행연습을 했다. 여기서도 ping은 5회 모두 성공했다. 그런데 `make eve-check`는 실패했다. leaf2의 `eth4`에 새 MAC이 두 개나 잡혔다.

두 번째 MAC의 주인은 Containerlab VM에 방금 만든 veth의 호스트 쪽 포트였다. 이 포트에서 나온 IPv6 링크 로컬 트래픽이 `eth4`로 들어왔다. leaf2는 그 프레임의 출발지 MAC도 학습해 Type 2로 알렸다. IPv4 ping의 성공 여부로는 이 주소가 섞였는지 알 수 없었다.

수정한 `make eve-attach`는 먼저 veth 양 끝이 이번 실행에서 만든 쌍인지 대조한다. 호스트 쪽 포트에 IPv6가 켜져 있으면 그 포트에서만 끈다. leaf2 쪽 `eth4`에서도 IPv6를 끄고 주소가 없는지 확인한 다음 브리지 `br0`에 연결한다.[^veth]

실제 EVE의 VPCS를 연결했을 때 leaf2가 새로 배운 호스트 MAC은 하나였다. `make eve-check`는 14개 항목을 모두 통과했다. VPCS를 멈추고 `make eve-detach`로 veth를 제거하자 그 MAC의 Type 2와 FDB 항목이 사라졌다. 연결 전과 해제 후에 각각 실행한 `make verify`도 86개 항목을 모두 통과했다.

## 3. 호스트가 없는 leaf3로 ARP가 간 이유

두 번째 실험에서는 패브릭 전체를 EVE 안에 만들었다. 앞에서 붙인 VPCS와 Cloud1은 이 랩에 없다. 기본 랩은 노드 6대와 링크 6개다. leaf3를 두 스파인에 각각 연결하면 노드 7대와 링크 8개가 된다. Freemium 한 인스턴스에서 동시에 실행할 수 있는 Docker 노드는 일곱 대라 두 랩을 번갈아 실행했다.[^edition][^native]

![EVE-NG의 7노드 랩. 스파인 두 대가 리프 세 대에 각각 연결된다. leaf1과 leaf2 밑에만 호스트가 있고 오른쪽 leaf3에는 업링크 두 개만 있다.](assets/network-evpn-eve-leaf3.png)

오른쪽 leaf3에서 아래로 내려가는 선이 없다. 이 리프에 호스트를 연결하지 않은 채 두 스파인과 BGP 세션을 맺었다. 그런 다음 leaf3의 VXLAN 인터페이스 `vx0`만 내렸다가 올리고 다시 내렸다.[^join]

leaf1의 FDB에서 `00:00:00:00:00:00`을 찾았다. 이 랩의 `vx0`에서 이 MAC에 딸린 `dst`가 브로드캐스트를 복제해 보낼 원격 주소다. VNI 10010에 해당하는 주소를 중복 없이 세면 다음과 같다.

| leaf3의 `vx0` | leaf1의 복제 대상 | 개수 |
| --- | --- | ---: |
| 내림 | `10.254.0.12` | 1 |
| 올림 | `10.254.0.12`, `10.254.0.14` | 2 |
| 다시 내림 | `10.254.0.12` | 1 |

가운데 단계에서만 leaf1의 경로표에 다음 프리픽스가 생겼다.

```text
[3]:[0]:[32]:[10.254.0.14]
```

이번에는 `[3]`이다. 두 스파인이 전해 준 다음 홉은 모두 leaf3의 VTEP `10.254.0.14`다. 세 단계 내내 Type 2에 실린 호스트 MAC은 A와 B의 두 개뿐이었다.[^replay]

### 바깥 IP는 leaf3, 안쪽 ARP는 호스트 B

leaf3가 가입해 있을 때 A에서 `arping -b`로 B의 MAC 주소를 세 번 물었다. `-b` 옵션은 첫 응답을 받은 뒤에도 요청을 브로드캐스트로 보낸다.[^join] A는 B에게서 응답을 세 번 받았다. leaf3의 두 업링크에서 캡처한 VXLAN 패킷을 합쳐 보니 ARP 요청이 세 개였다. 그중 첫 번째 패킷을 열어 봤다.[^packet]

![leaf3에서 잡은 패킷. 바깥 IPv4 목적지는 leaf3의 VTEP 10.254.0.14이고, 안쪽 이더넷 목적지는 브로드캐스트다. ARP가 찾는 IP는 호스트 B의 192.168.10.12다.](assets/network-evpn-eve-arp.svg)

바깥쪽 IP 헤더를 읽으면 leaf1이 **leaf3로** 보낸 패킷이다. VXLAN 안의 이더넷 목적지는 `ff:ff:ff:ff:ff:ff`다. 그 안의 ARP 요청은 “`192.168.10.12`를 쓰는 호스트의 MAC 주소가 무엇인가?”라고 묻는다. 바로 B의 주소다.

이 랩에서는 leaf1이 이더넷 브로드캐스트를 받으면 VNI 10010의 복제 목록에 있는 각 VTEP으로 한 부씩 보낸다. 그래서 호스트가 없는 leaf3도 사본을 받았다. 다시 `vx0`를 내리자 leaf1에서 leaf3의 Type 3와 `10.254.0.14`를 가리키던 복제 항목이 함께 사라졌다.

## 4. EVE에 다시 가져왔더니 배선만 남았다

패브릭을 EVE로 옮길 때는 호스트부터 켜지지 않았다. EVE가 남긴 메시지는 `docker effective argv0 not absolute: sleep`이었다. 호스트 이미지의 시작 명령을 `sleep infinity`에서 `/bin/sleep infinity`로 바꾸자 부팅됐다. 파일 시스템 레이어 15개는 그대로 썼다.[^native]

그렇게 띄운 랩을 EVE에서 내보낸 뒤 새 폴더로 가져왔다. 같은 자리에 같은 이름의 노드들이 보였다. 그런데 새 컨테이너에는 BGP 설정이 없었다. ZIP 안에 든 파일은 노드와 배선을 담은 `.unl` 하나였다.[^package]

같은 랩에서 노드 전체를 멈췄다가 시작했을 때는 결과가 달랐다. `write memory`로 저장한 FRR 설정은 남았다. 반면 Linux에서 만든 `br0`와 `vx0`는 사라졌고, 패브릭 포트의 MTU는 1600에서 1500으로 돌아갔다.

이 차이 때문에 `make eve-export`는 파일을 두 개 만든다. ZIP에는 EVE로 가져올 토폴로지를, TAR에는 노드별 설정과 복원 스크립트 `restore.py`를 넣었다. 복원할 때는 랩 ID와 아래 모드 중 하나를 지정한다. `--check`를 붙여 사전 검사를 먼저 통과한 뒤 같은 명령에서 `--check`를 빼고 실행한다.

- ZIP을 새로 가져왔으면 `--mode full`로 Linux와 FRR을 함께 설정한다.
- 같은 랩을 재시작해 FRR 설정이 남아 있으면 `--mode linux`로 Linux 쪽만 복원한다.

두 구성 모두 복원 뒤 A에서 B로 `ping -M do -s 1472`를 실행했다. IP 단편화를 막고 데이터 1472바이트를 실었다. 다섯 번 모두 응답을 받았다. 7노드 랩에서는 leaf3의 `vx0`를 다시 조작해 복제 대상 수가 한 곳에서 두 곳으로 늘었다가 한 곳으로 돌아오는 것까지 확인했다. 이미지 준비와 복원 순서는 [EVE 실습 가이드](https://evpn.restack.tech/labs/03-evpn-l2/eve-native/)에 정리했다.[^package]

## 5. 저장된 경로표와 패킷으로 확인하기

두 번째 실험의 경로표와 FDB는 저장소에 JSON으로 들어 있다. EVE나 Docker를 띄우지 않고도 Git과 Python 3만 있으면 읽을 수 있다. 빈 디렉터리에서 아래 명령을 실행한다.[^replay]

```bash
git clone --depth 1 --branch v0.2.0 \
  https://github.com/restack/evpn-fabric-lab.git
cd evpn-fabric-lab
```

```bash
python3 - <<'PY'
import json
from pathlib import Path

root = Path("tests/fixtures/eve/leaf3")
for phase in ("before", "joined", "left"):
    d = root / phase
    rib = json.loads((d / "leaf1.evpn-routes.json").read_text())
    fdb = json.loads((d / "leaf1.fdb.json").read_text())
    flood = {
        row["dst"] for row in fdb
        if row["ifname"] == "vx0" and row.get("src_vni") == 10010
        and row["mac"] == "00:00:00:00:00:00"
    }
    print(phase, rib["numPrefix"], rib["numPaths"], *sorted(flood))
PY
```

각 줄은 단계 이름, 프리픽스 수, 경로 수, 복제할 원격 VTEP 주소 순이다.

```text
before 4 6 10.254.0.12
joined 5 8 10.254.0.12 10.254.0.14
left 4 6 10.254.0.12
```

가운데 줄에만 있는 `10.254.0.14`가 실제 패킷에도 찍혔는지 `tcpdump`로 읽어 보자. 저장소에 넣은 실행에서는 세 요청이 모두 leaf3의 `eth2`에 도착했다.[^packet]

```bash
cd tests/fixtures/eve/leaf3/joined
tcpdump -tnr leaf3-bcast-eth2.pcap -c 1
```

```text
IP 10.254.0.11.42393 > 10.254.0.14.4789: VXLAN, flags [I] (0x08), vni 10010
ARP, Request who-has 192.168.10.12 (ff:ff:ff:ff:ff:ff) tell 192.168.10.11, length 28
```

첫 줄에서 `10.254.0.14`를, 둘째 줄에서 `192.168.10.12`를 찾으면 된다. 두 실험 모두 프리픽스 5개, 경로 8개였다. 가상 PC를 더한 쪽에서는 Type 2에 새 MAC이 보였다. 리프를 더한 쪽에서는 Type 3에 새 VTEP이 보였다. 그 VTEP 주소가 FDB의 `dst`를 거쳐 지금 읽은 패킷의 바깥 목적지까지 이어진다.

## 참고 자료

[^hybrid]: EVPN Fabric Lab v0.2.0, [EVE-NG 하이브리드 실험 기록](https://github.com/restack/evpn-fabric-lab/blob/v0.2.0/docs/integration-results.md#lab-03-eve-ng-hybrid-run). 본문의 VPCS MAC과 포트별 캡처는 첫 실행 `e71797915111`에서 가져왔다. 재확인 실행에서는 업링크 두 개에 프레임이 다섯 개씩 나뉘었다.
[^native]: EVPN Fabric Lab v0.2.0, [EVE 내부의 6노드와 7노드 실험 기록](https://github.com/restack/evpn-fabric-lab/blob/v0.2.0/docs/integration-results.md#lab-03-native-eve-runs). 첫 표의 leaf3 수치는 7노드 랩을 다시 가져온 뒤 `vx0`를 내렸을 때와 올렸을 때를 비교한 값이다.
[^evpn]: [RFC 7432 7.2절](https://www.rfc-editor.org/rfc/rfc7432.html#section-7.2)과 [7.3절](https://www.rfc-editor.org/rfc/rfc7432.html#section-7.3)의 MAC/IP 광고와 IMET 경로 형식. [RFC 8365 9절](https://www.rfc-editor.org/rfc/rfc8365.html#section-9)은 VXLAN을 포함한 오버레이에서 IMET을 사용하는 방법을 설명한다.
[^cloud]: [Cloud1과 VPCS 연결 절차](https://evpn.restack.tech/labs/03-evpn-l2/eve-ng/#connect-the-vpcs-to-cloud1). 두 EVE 화면은 실험 뒤 노드를 정지한 상태에서 찍은 [Lab 03 스크린샷](https://github.com/restack/evpn-fabric-lab/tree/1b6d5fa67ab4b1f4362d6426090254e551f61646/labs/03-evpn-l2/images)이다.
[^echo]: [VPCS와 leaf2의 캡처 원본](https://github.com/restack/evpn-fabric-lab/tree/v0.2.0/tests/fixtures/eve)과 [프레임 대조 테스트](https://github.com/restack/evpn-fabric-lab/blob/v0.2.0/tests/unit/test_eve_recordings.py). VPCS 포트에서 잡은 27개 중 ARP가 7개, 양방향 ping의 요청과 응답이 20개다. 그중 A가 시작한 ping의 10개를 대조했다.
[^veth]: [호스트 쪽 veth의 IPv6 처리 변경](https://github.com/restack/evpn-fabric-lab/commit/0abfbabb1b01846f80681d237c21d32d04b7ae35)과 [브리지 연결 순서](https://github.com/restack/evpn-fabric-lab/blob/v0.2.0/scripts/eve.py#L416-L436). 포트가 처음 올라온 직후에는 브리지 연결 전에도 실습 구간에 IPv6 프레임이 나갈 수 있다.
[^edition]: [EVE-NG 에디션별 기능 비교](https://www.eve-ng.net/index.php/features-compare/)의 Node limits 항목. Freemium의 동시 실행 한도는 인스턴스당 7대이며 VPCS는 별도다.
[^join]: [EVE에서 leaf3의 vx0를 조작하고 ARP를 캡처하는 순서](https://evpn.restack.tech/labs/03-evpn-l2/eve-native/#add-leaf3-and-move-vx0)와 [arping의 -b 옵션](https://man7.org/linux/man-pages/man8/arping.8.html).
[^replay]: [leaf3 가입 전, 가입 중, 이탈 후의 원본 기록](https://github.com/restack/evpn-fabric-lab/tree/v0.2.0/tests/fixtures/eve/leaf3)과 [세 단계의 경로와 FDB를 비교하는 테스트](https://github.com/restack/evpn-fabric-lab/blob/v0.2.0/tests/unit/test_eve_leaf3_recordings.py).
[^packet]: [가입 중의 arping 출력과 업링크 두 곳의 PCAP](https://github.com/restack/evpn-fabric-lab/tree/v0.2.0/tests/fixtures/eve/leaf3/joined). 패킷 그림은 `leaf3-bcast-eth2.pcap`의 첫 프레임을 읽어 그렸다.
[^package]: [배포용 ZIP과 설정 TAR의 복원 결과](https://github.com/restack/evpn-fabric-lab/blob/v0.2.0/docs/integration-results.md#packaged-trial-at-1d17ef3). 앞의 패킷을 얻은 수동 실험과 별도로 `1d17ef3`에서 두 랩을 새로 가져오고 재시작해 검증했다.
