---
topics: [network]
description: "EVPN-VXLAN 실험에서 복구 중에 빠진 ping 응답 13개를 추적하고, 그중 하나의 행방을 스파인이 보낸 ICMP 오류에서 확인한다."
---

# 스파인을 끊을 때는 무사했는데, 되살리자 응답 13개가 사라졌다

호스트 A는 100 ms마다 호스트 B에게 ping을 보냈다. 실험 스크립트(이하 러너)가 spine1의 첫 링크를 내리기 시작했다. 복구를 시작하기까지 약 9.6초 동안 A는 응답 92개를 모두 받았다. 그런데 링크를 다시 올리자 요청 118부터 130까지 13개의 응답이 돌아오지 않았다. 응답이 다시 이어진 것은 첫 복구 명령을 시작하고 1.472초가 지난 뒤였다.[^measure]

| 구간 | 요청 | 응답 | 미수신 |
| --- | ---: | ---: | ---: |
| 장애 | 92 | 92 | 0 |
| 복구 | 34 | 21 | 13 |

이 13개 순번의 패킷 기록은 서로 다른 지점에서 끝난다. 요청 118–129는 leaf1에서 spine1로 나간 것이 마지막 관찰이고, B에 닿은 기록은 없다. 순번 130은 요청이 B에 닿았고, B가 보낸 응답이 돌아오는 길에 spine1에서 막혔다. spine1이 그 응답을 인용해 돌려보낸 ICMP 오류가 캡처에 남아 있다.

공개 저장소 [restack/evpn-fabric-lab](https://github.com/restack/evpn-fabric-lab)의 [Lab 07](https://evpn.restack.tech/labs/07-failure-convergence/)에 기록된 실행 `itbe7fb82242`다. 이 글의 수치와 캡처는 모두 커밋 [`1ecc252`](https://github.com/restack/evpn-fabric-lab/tree/1ecc252b5adf46783014cf901f2fd78584c0cf24)에 들어 있는 기록에서 가져왔다. 이 글을 쓰면서 랩을 새로 실행하지는 않았다.

## 목차

1. [무엇을 끊고 무엇을 되살렸나](#1-무엇을-끊고-무엇을-되살렸나)
2. [다섯 번 모두 복구할 때 손실이 더 컸다](#2-다섯-번-모두-복구할-때-손실이-더-컸다)
3. [요청 117부터 131까지 따라가기](#3-요청-117부터-131까지-따라가기)
4. [프레임 55 읽기](#4-프레임-55-읽기)
5. [복구 중에 읽은 라우터 상태](#5-복구-중에-읽은-라우터-상태)
6. [한 방향이 먼저 열리는 이유](#6-한-방향이-먼저-열리는-이유)
7. [기록으로 직접 확인하기](#7-기록으로-직접-확인하기)
8. [현장에서 두 방향의 손실 가르기](#8-현장에서-두-방향의-손실-가르기)

## 1. 무엇을 끊고 무엇을 되살렸나

Lab 07의 패브릭에는 스파인 두 대(spine1, spine2) 아래에 leaf1, leaf2, border1이 있다. 각 리프는 두 스파인과 /31 링크로 연결되고, 링크마다 IPv4 eBGP 세션을 맺는다. 대규모 데이터센터에서 흔히 쓰는 eBGP 언더레이 구성이다.[^rfc7938] 이 사이트의 [Clos eBGP 실습](../network/clos-ebgp-lab/README.md)도 같은 구조를 다룬다.

호스트 사이의 트래픽은 VXLAN 터널로 리프 사이를 오간다. 터널의 양 끝에서 패킷을 감싸고 푸는 장치를 VTEP(VXLAN Tunnel End Point)이라고 부른다. 이 랩에서는 각 리프가 VTEP이고, 루프백 주소를 VTEP 주소로 쓴다. leaf1은 `10.254.0.11`, leaf2는 `10.254.0.12`다.[^rfc7348] 리프는 eBGP로 이 주소를 두 스파인에 알린다. 정상 상태의 leaf1에는 leaf2 VTEP으로 가는 같은 비용의 다음 홉이 두 개 있고, 흐름 해시로 그중 하나를 고른다(ECMP).

EVPN은 그 위에서 어느 호스트가 어느 VTEP 뒤에 있는지 알린다. 리프들은 두 스파인을 경로 반사기로 삼아 별도의 iBGP 세션을 맺고, 이 세션으로 Type 2와 Type 5 경로를 주고받는다.[^concept][^rfc8365] A(`192.168.10.11`)가 B(`192.168.20.12`)에게 보낸 요청을 leaf1은 tenant-a의 L3VNI 50001로 라우팅하고, 바깥 헤더가 `10.254.0.11 → 10.254.0.12`, UDP 4789인 패킷으로 감싼다. 스파인은 캡슐을 풀지 않는다. 바깥 IPv4 주소만 보고 평범한 라우터처럼 전달한다. 그러니 스파인이 패킷을 넘기려면 목적지 VTEP 주소로 가는 언더레이 경로가 있어야 한다.

`spine-down` 시나리오는 A의 요청이 지나던 스파인을 골라 그 스파인의 패브릭 인터페이스 세 개를 모두 내린다.[^runner] 다섯 번의 시험 모두 spine1이 선택됐다. spine1의 패브릭 포트와 링크 주소는 랩의 인벤토리에 정의돼 있다.[^inventory]

| 포트 | 상대 | 주소 (spine1 / 상대) |
| --- | --- | --- |
| `eth1` | leaf1 `eth1` | `10.0.0.0` / `10.0.0.1` |
| `eth2` | leaf2 `eth1` | `10.0.0.4` / `10.0.0.5` |
| `eth3` | border1 `eth1` | `10.0.0.8` / `10.0.0.9` |

실행 `itbe7fb82242`의 `events.json`에는 각 명령의 시작과 끝 시각이 남아 있다.[^fixture] 시각은 러너의 기준점에서 잰 초다.

| 포트 | 끊기 (`down`) | 되살리기 (`up`) |
| --- | --- | --- |
| `eth1` | 2.771–2.797 | 12.401–12.426 |
| `eth2` | 2.797–2.825 | 12.372–12.401 |
| `eth3` | 2.825–2.851 | 12.344–12.372 |

러너는 spine1에서 `ip link set dev <포트> down`을 차례로 실행했고, 복구할 때는 역순으로 `up`을 실행했다. 러너가 바꾼 것은 이 세 인터페이스의 관리 상태뿐이다. 장애 중에도 spine1의 FRR은 러너의 상태 조회에 응답했다.[^fixture] 세 `up` 명령은 82 ms 안에 모두 끝났다.

러너는 같은 시간에 대조 흐름도 돌렸다. 호스트 C가 leaf1에 있는 자기 게이트웨이 `192.168.10.1`로 보내는 ping이다. 이 흐름은 장애와 복구 동안 leaf1이 자기 접속 포트와 게이트웨이를 계속 처리했는지 확인한다. 스파인은 지나지 않는다. 대조 흐름은 이 실행에서 장애 구간 92개, 복구 구간 34개의 응답을 모두 받았다.

## 2. 다섯 번 모두 복구할 때 손실이 더 컸다

각 흐름은 100 ms마다 번호를 붙인 echo 요청을 보낸다. 러너는 A의 접속 포트(leaf1 `eth3`) 캡처로 요청과 응답을 세고, 1초 안에 응답이 오지 않은 요청을 손실로 센다. 장애 구간은 장애 주입부터 복구 시작까지, 복구 구간은 첫 복구 명령부터 측정 종료까지다. 회복 시간은 구간이 시작된 순간부터 마지막 손실 뒤 세 번 연속 응답의 첫 응답이 도착한 순간까지다. 그리고 그 첫 응답부터 연속 응답이 20개 이어져야 회복으로 인정한다.[^concept] 실행 `itbe7fb82242`에서는 순번 131–150의 응답 20개가 이 조건을 채웠다. 이 시나리오의 회복 한도는 장애와 복구 모두 3초였다.

통합 시험은 두 묶음에 걸쳐 `spine-down`을 여섯 번 시도했다. 그중 `itfa04c5627c`는 장애를 넣기 전에 빠졌다. leaf1에 다른 테넌트의 호스트 D로 가는 MAC/IP 경로가 아직 없어서 러너가 기대한 전달 상태를 기다리다 시간 초과로 멈췄고, 스파인은 끊지 않았다.[^measure] 나머지 다섯 번이 주입 전후 검사를 모두 통과했다. 아래 표와 그림은 실행 순서다.[^results]

| 실행 | 끊을 때 잃은 응답 | 되살릴 때 잃은 응답 | 되살린 뒤 회복 |
| --- | ---: | ---: | ---: |
| `itbe7fb82242` | 0 / 92 | 13 / 34 | 1.472 s |
| `itc569357c09` | 0 / 92 | 13 / 34 | 1.487 s |
| `it1020a63d6e` | 1 / 91 | 12 / 34 | 1.408 s |
| `it7a7a03b952` | 0 / 92 | 13 / 33 | 1.454 s |
| `it392f52a6d5` | 1 / 91 | 12 / 33 | 1.405 s |

![spine-down 시험 다섯 번의 실행별 응답 손실. 링크를 끊을 때는 두 번만 응답을 하나씩 잃었고, 되살릴 때는 다섯 번 모두 12개나 13개를 잃었다.](assets/network-evpn-spine-loss.svg)

분모는 그 구간에 보낸 요청 수다. 복구 구간은 회복 뒤 연속 응답 20개를 확인하면 끝나므로, 분모 자체가 회복 시점에 따라 달라진다. 그래서 손실률보다 손실 개수를 비교하는 편이 낫다.

표본의 크기도 구분해야 한다. 끊을 때 응답을 잃은 시험은 두 번뿐이라 장애 주입 뒤의 회복 시간도 이 두 번에서만 잴 수 있었다. 138.6 ms와 140.5 ms다. 나머지 세 번은 잃은 응답이 없어서 잴 간격이 없었다. 되살릴 때는 다섯 번 모두 간격이 생겼다. 잃은 응답의 중앙값은 다섯 번 기준 13개(범위 12–13개), 회복 시간의 중앙값은 1,453.6 ms(범위 1,404.7–1,487.3 ms)였다.[^measure] `n=2`인 값과 `n=5`인 값을 나란히 놓고 몇 배 차이라고 말하기는 어렵다. 같은 시험 안에서 손실 개수를 비교하는 편이 낫다. 다섯 쌍 모두 복구할 때 더 많이 잃었다.

손실 0개도 조심해서 읽는다. 요청은 100 ms 간격으로만 나간다. 이 실행에서도 요청 25는 첫 번째 `down` 명령이 실행되는 동안 spine1을 지나 왕복했고, 요청 26부터 spine2로 갔다. 100 ms보다 짧은 끊김은 이 측정에 잡히지 않을 수 있다. 또 이 결과는 Linux 호스트 한 대에서 FRR 10.7.1로 돌린 컨테이너 랩의 다섯 번이다.[^compat] 분포를 말하기에는 적은 표본이다. 패킷 캡처가 남은 것은 그중 한 번, `itbe7fb82242`뿐이고, 아래 추적은 모두 이 실행의 기록이다.

## 3. 요청 117부터 131까지 따라가기

러너는 리프와 border1의 인터페이스 14개에서 패킷을 캡처했다. 스파인 안에는 캡처 지점이 없다. 그래서 "마지막 관찰"은 어떤 패킷을 마지막으로 본 탭을 뜻한다. 시각은 첫 복구 명령이 시작된 순간을 0으로 놓고 잰다. 러너는 명령 시각과 캡처 시각을 같은 단조 시계로 환산해 두었다. `events.json`과 `probe.json`은 기준점이 서로 다르므로 두 파일을 섞을 때는 간격만 비교한다.

| 시각 | 관찰 |
| ---: | --- |
| 0 ms | spine1 `eth3`(border1 쪽) `up` 시작 |
| 16 ms | 요청 117 송신. spine2를 거쳐 왕복 성공 |
| 28–57 ms | spine1 `eth2`(leaf2 쪽) `up` |
| 57–82 ms | spine1 `eth1`(leaf1 쪽) `up`. 세 명령 모두 반환 |
| 65 ms | leaf2 `eth1`에서 spine1이 보낸 ARP 요청과 응답 |
| 92 ms | leaf1 `eth1`에서 spine1이 보낸 ARP 요청과 응답 |
| 121 ms | 요청 118이 leaf1 `eth1`을 통해 spine1로 나감 |
| 121–1,264 ms | 요청 118–129가 같은 길로 나감. 그 뒤 어느 탭에서도 다시 보이지 않음 |
| 1,368 ms | 요청 130이 spine1을 거쳐 B에 닿음. 응답 130이 leaf2 `eth1`을 통해 spine1로 나감(프레임 54). 11 µs 뒤 spine1의 ICMP 오류가 도착(프레임 55) |
| 1,472 ms | 응답 131이 spine1을 거쳐 A에 닿음. 회복 기준의 첫 응답 |

요청 117은 eth3를 올리는 동안 나갔다. leaf1은 아직 spine2만 쓰고 있었고 왕복은 성공했다.

요청 118부터 leaf1은 spine1을 다시 썼다. 마지막 `up` 명령이 반환되고 39 ms가 지난 때다. 요청 12개가 차례로 spine1로 나갔지만, leaf2의 `eth1`에는 하나도 나타나지 않았다. leaf2의 다른 포트와 border1에도 없었다. 14개 캡처 모두 커널 수준에서 버린 프레임이 없었다고 기록했다. 이 12개에 대해 기록이 말해 주는 것은 마지막으로 leaf1을 떠나 spine1로 향했다는 사실까지다. 그 너머의 spine1 안은 캡처하지 않았으므로, 요청이 spine1에서 버려졌는지 링크 어딘가에서 사라졌는지는 가를 수 없다.

요청 130은 spine1을 지나 B에 닿았다. B가 응답했고, leaf2는 그 응답을 spine1로 보냈다. 응답 130은 그 뒤 어디에서도 관찰되지 않았다. 대신 leaf2의 `eth1`에 프레임 하나가 더 찍혔다.

요청 131과 그 응답은 모두 spine1을 지나 왕복했다. 이 응답부터 연속 응답이 이어졌고, 러너는 1.472초를 회복 시간으로 기록했다.

## 4. 프레임 55 읽기

라우터가 패킷을 넘기지 못하면 그 패킷의 출발지 주소로 ICMP 오류를 보낼 수 있다. 오류 메시지에는 넘기지 못한 패킷의 앞부분이 그대로 들어 있어서, 받는 쪽은 어떤 패킷이 실패했는지 맞춰 볼 수 있다.[^rfc792] 라우터 요구 사항은 오류 메시지 전체가 576바이트를 넘지 않는 범위에서 원래 패킷을 최대한 많이 담으라고 권한다.[^rfc1812]

이 기록에서 spine1이 받은 응답 130의 바깥 출발지는 leaf2의 VTEP `10.254.0.12`였다. 그래서 spine1의 오류도 leaf2의 VTEP으로 갔다. 오류는 A에게 전달되지 않았고, A의 ping 기록에는 다음 줄만 남았다.

```text
[1797608671.711505] no answer yet for icmp_seq=130
```

이 오류를 볼 수 있는 곳은 leaf2의 `eth1` 캡처뿐이다.

![실행 itbe7fb82242의 순번 130. 요청은 leaf1에서 spine1을 거쳐 leaf2와 B에 닿았다. 응답은 leaf2 eth1에서 spine1로 나갔고(프레임 54), spine1은 leaf2에 ICMP 네트워크 도달 불가 오류를 돌려보냈다(프레임 55). 응답이 leaf1에 닿은 기록은 없다.](assets/network-evpn-spine-reply-130.svg)

TShark로 프레임 55를 풀면 헤더가 다음 순서로 겹쳐 있다.

```text
프레임 55, leaf2 eth1, 240바이트
└ IPv4 10.0.0.4 → 10.254.0.12, 226바이트        spine1의 leaf2 쪽 주소에서 leaf2 VTEP으로
  └ ICMP type 3, code 0                          목적지 도달 불가, 네트워크 도달 불가
    └ IPv4 10.254.0.12 → 10.254.0.11, 198바이트  인용된 패킷. 프레임 54의 IP 데이터그램
      └ UDP 54759 → 4789, VXLAN VNI 50001
        └ Ethernet 02:00:00:00:04:02 → 02:00:00:00:04:01
          └ IPv4 192.168.20.12 → 192.168.10.11, 148바이트
            └ ICMP type 0 (echo reply), 순번 130
```

가장 바깥의 ICMP 헤더는 spine1이 보낸 오류다. 그 안에 인용된 198바이트는 leaf2가 프레임 54로 보낸 IP 데이터그램과 바이트 단위로 같다. 바깥 헤더부터 VXLAN 헤더, 안쪽 Ethernet 헤더, 그리고 순번 130의 echo reply까지 통째로 들어 있다. 인용된 TTL도 leaf2가 보낸 64 그대로다. 저장소의 기록 테스트도 이 두 바이트열을 비교한다.[^fixture] 그래서 이 오류는 응답 130에 대한 것이다.

code 0은 오류를 보낸 라우터가 자기 경로표에서 목적지 네트워크에 도달할 수 없다고 판단했다는 뜻이다.[^rfc792] 인용된 패킷의 목적지는 leaf1의 VTEP `10.254.0.11`이다. 같은 spine1이 약 0.1 ms 전에 요청 130을 leaf2로 넘겼다. 두 관찰을 합치면 그 순간의 spine1은 leaf2 VTEP으로는 패킷을 넘겼고, leaf1 VTEP으로 가는 경로는 찾지 못했다. 이 실행에서 방향별 차이가 패킷으로 직접 확인되는 곳은 이 순간이다.

프레임 55가 설명하는 것은 응답 130의 손실뿐이다. 요청 118–129에 대해서는 이런 인용이 없다. 인용이 없다고 해서 오류 없이 버려졌다고 단정할 수도 없다. 라우터는 ICMP 오류를 보내는 빈도를 제한할 수 있다.[^rfc1812] 또 요청에 대한 오류는 요청의 바깥 출발지인 leaf1의 VTEP으로 가야 한다. spine1에 그 주소로 가는 경로가 없었다면 오류를 보낼 길도 없었을 것이다. 1,368 ms 시점에는 실제로 그 경로를 찾지 못했다.

## 5. 복구 중에 읽은 라우터 상태

leaf1은 왜 121 ms 만에 spine1로 요청을 보냈을까? 패킷만으로는 답할 수 없지만, 러너가 남긴 상태 조회가 단서를 준다. 러너는 복구 뒤 상태가 기대와 맞을 때까지 약 0.7초 간격으로 라우터 상태를 반복해 읽었다.[^fixture] 한 번의 조회 안에서 명령은 차례로 실행된다. leaf1에서는 `show bgp ipv4 unicast 10.254.0.12/32 json`을 먼저 읽고, 이어서 커널의 `ip -j route show 10.254.0.12/32`를 읽었다.

| 조회 시각 | 대상 | 읽은 상태 |
| ---: | --- | --- |
| 복구 직전 | leaf1 BGP | spine2(`10.0.0.2`)를 거치는 경로 1개 |
| 복구 직전 | leaf1 커널 | 다음 홉 `eth2` → `10.0.0.2` 하나 |
| 111–147 ms | spine1 IPv4 세션 | leaf1, leaf2, border1 모두 Established, 받은 경로 0개 |
| 398–435 ms | leaf1 BGP | spine2를 거치는 경로 1개 |
| 435–463 ms | leaf1 커널 | 다음 홉 `eth1` → `10.0.0.0`, `eth2` → `10.0.0.2` 두 개 |
| 790–825 ms | spine1 IPv4 세션 | 세 세션 모두 받은 경로 0개 |
| 1,074–1,110 ms | leaf1 BGP | spine2를 거치는 경로 1개 |
| 1,110–1,138 ms | leaf1 커널 | 다음 홉 두 개 |
| 1,474–1,508 ms | spine1 IPv4 세션 | 세 세션 모두 받은 경로 2개 |
| 1,757–1,794 ms | leaf1 BGP | spine1과 spine2를 거치는 경로 2개 |

복구 전 마지막 조회에서는 BGP와 커널이 모두 spine2 하나만 가리켰다. 복구 뒤 첫 조회와 둘째 조회에서는 BGP 표에 spine2의 경로만 있었다. 그런데 이어서 읽은 커널 경로에는 spine1 쪽 다음 홉이 들어 있었다. 두 다음 홉의 가중치는 모두 1이었고 플래그는 비어 있었다. 커널 경로는 복구 전후 모두 같은 다음 홉 그룹 ID 32를 썼다. BGP가 spine1의 경로를 보여 준 것은 셋째 조회부터다.

spine1의 세 eBGP 세션은 111–147 ms 조회에서 이미 Established였다. 그 조회와 790–825 ms 조회에서 각 이웃에게서 받은 경로 수는 0이었다. 세션이 맺어졌다는 사실과 경로를 받았다는 사실은 따로 확인해야 한다.

이 표는 연속된 표본이다. 각 행은 그 명령이 실행된 구간의 어느 순간을 보여 줄 뿐이고, 조회 사이에 상태가 언제 바뀌었는지는 알려 주지 않는다. 누가 언제 커널에 `eth1` 다음 홉을 넣었는지도 이 기록으로는 알 수 없고, 이를 FRR의 결함으로 볼 근거도 없다. 러너는 spine1의 경로표와 leaf2의 경로를 읽지 않았다. 캡처 필터는 ARP, ICMP, VXLAN(UDP 4789)과 IP 조각만 담았으므로 BGP 메시지도 남아 있지 않다.

## 6. 한 방향이 먼저 열리는 이유

요청과 응답은 바깥 주소가 서로 뒤바뀐 별개의 패킷이고, 다음 홉은 각 방향의 출발 리프가 따로 고른다. 두 방향이 같은 스파인을 지날 필요는 없다. Lab 07의 업링크 절단 기록에서도 요청 24는 spine2를 지났지만 그 응답은 spine1로 향했다.[^measure] 어느 방향이든 spine1을 지나려면 두 가지가 맞아야 한다.

- 요청이 spine1을 지나려면 leaf1이 spine1을 다음 홉으로 고르고, spine1에 leaf2 VTEP으로 가는 경로가 있어야 한다.
- 응답이 spine1을 지나려면 leaf2가 spine1을 다음 홉으로 고르고, spine1에 leaf1 VTEP으로 가는 경로가 있어야 한다.

각 조건은 서로 다른 라우터의 상태다. 그래서 한쪽 조건만 먼저 갖춰질 수 있다. 이 실행에서 leaf1은 121 ms부터 spine1로 요청을 보냈고, 그 무렵과 790–825 ms의 조회에서 spine1이 받은 IPv4 경로는 0개였다. 이 조회는 spine1의 전달 상태를 직접 보여 주지 않는다. 다만 leaf1의 선택이 spine1의 경로보다 먼저 준비됐다고 보면 요청 118–129가 leaf1에서 spine1로 나간 뒤 다시 관찰되지 않은 기록과 들어맞는다. 스파인 안의 관찰이 없으므로 이를 12개 손실의 확정된 원인으로 볼 수는 없다. 1,368 ms의 프레임 55는 응답 방향에서 같은 모양을 직접 보여 준다. leaf2는 spine1로 응답을 보냈고, spine1은 leaf1 VTEP으로 가는 경로를 찾지 못했다.

끊을 때는 사정이 달랐다. 스파인의 인터페이스가 내려가면 리프는 업링크의 캐리어를 잃는다. 이 실행의 조회에서 leaf1의 캐리어 손실은 110 ms 안에, spine1과의 세션 종료는 147 ms 안에, 다음 홉이 하나로 줄어든 상태는 174 ms 안에 관찰됐다.[^results] 모두 조회가 끝난 시각으로 잰 상한이다. 경로를 빼는 결정은 리프가 자기 인터페이스만 보고 내릴 수 있다. 다시 넣는 경로가 쓸모 있으려면 스파인도 반대쪽 VTEP 경로를 가져야 한다. 끊을 때보다 되살릴 때 손실이 컸던 데는 이 차이가 작용했을 수 있다.

이 결론은 이 랩의 조건에 묶여 있다. 다섯 번의 시험은 Linux 호스트 한 대의 veth 링크와 FRR 10.7.1에서 나왔다.[^compat] `spine-down`에서는 BFD 이웃을 설정하지 않았다.[^runner] 하드웨어 스위치나 다른 라우팅 스택, 다른 타이머에서는 순서와 간격이 다를 수 있다. 이 기록이 보여 주는 것은 복구 중에 한 방향만 열린 순간이 실제로 생겼고, 그 순간을 패킷으로 확인할 수 있다는 점이다.

## 7. 기록으로 직접 확인하기

위의 패킷 추적은 Bash, Git, GNU tar(xz 지원), `jq`, TShark만 있으면 다시 볼 수 있다. 랩을 띄우거나 root 권한을 쓸 필요는 없다. TShark 4.2.2와 GNU tar 1.35에서 확인했다. 먼저 글에서 쓴 커밋을 받는다.

```bash
git clone https://github.com/restack/evpn-fabric-lab.git
cd evpn-fabric-lab
git checkout --detach 1ecc252b5adf46783014cf901f2fd78584c0cf24
```

저장소 루트에서 다음을 실행한다. 압축 파일은 풀지 않고 필요한 파일만 표준 출력으로 꺼낸다.

```bash
archive=tests/fixtures/convergence/spine.tar.xz
trial=faults/spine-down/20261218T154417Z-49mtga02

# 순번, 요청이 향한 스파인, 요청의 마지막 관찰 지점, A가 받은 응답 수, 응답의 마지막 관찰 지점
tar -xOJf "$archive" "$trial/probe.paths.json" |
  jq -r '.[] | select(.seq >= 117 and .seq <= 131)
    | [.seq, .req_spine, (.request | last), (.replies_s | length), (.reply | last // "-")] | @tsv'

# leaf2 eth1의 프레임 54와 55
tar -xOJf "$archive" "$trial/wire/leaf2-eth1.pcap" |
  tshark -n -r - -Y 'frame.number == 54 || frame.number == 55' -T fields \
    -e frame.number -e ip.src -e ip.dst -e ip.len -e vxlan.vni \
    -e icmp.type -e icmp.code -e icmp.seq
```

```text
117	spine2	leaf2-eth3	1	leaf1-eth3
118	spine1	leaf1-eth1	0	-
119	spine1	leaf1-eth1	0	-
120	spine1	leaf1-eth1	0	-
121	spine1	leaf1-eth1	0	-
122	spine1	leaf1-eth1	0	-
123	spine1	leaf1-eth1	0	-
124	spine1	leaf1-eth1	0	-
125	spine1	leaf1-eth1	0	-
126	spine1	leaf1-eth1	0	-
127	spine1	leaf1-eth1	0	-
128	spine1	leaf1-eth1	0	-
129	spine1	leaf1-eth1	0	-
130	spine1	leaf2-eth3	0	leaf2-eth1
131	spine1	leaf2-eth3	1	leaf1-eth3
54	10.254.0.12,192.168.20.12	10.254.0.11,192.168.10.11	198,148	50001	0	0	130
55	10.0.0.4,10.254.0.12,192.168.20.12	10.254.0.12,10.254.0.11,192.168.10.11	226,198,148	50001	3,0	0,0	130
```

`leaf2-eth3`과 `leaf1-eth3`은 각각 B와 A의 접속 포트다. 요청 118–129는 leaf1의 spine1 쪽 업링크를 마지막으로 기록이 끊긴다. TShark는 한 프레임에 같은 필드가 여러 번 나오면 바깥부터 쉼표로 이어 붙인다. 프레임 54의 `198,148`은 VXLAN 바깥 IPv4와 안쪽 IPv4의 길이다. 프레임 55에서는 IPv4 헤더가 세 겹이고 ICMP 헤더가 두 겹이다. `3,0`의 앞은 spine1이 보낸 도달 불가 오류, 뒤는 인용된 echo reply다. 순번 130은 인용된 echo reply에만 있으므로 한 번만 찍힌다.

프레임 55의 전체 계층을 보려면 같은 파이프에서 `-T fields` 이하를 `-O ip,icmp`로 바꾼다. 다섯 번 전체의 표는 같은 저장소의 [측정 결과 재생성 절차](https://github.com/restack/evpn-fabric-lab/blob/1ecc252b5adf46783014cf901f2fd78584c0cf24/labs/07-failure-convergence/measurements.md#rebuild-the-report-offline)로 다시 만들 수 있다. 이 절차는 Python 3.11 이상이 필요하고, 결과를 공개된 표와 바이트 단위로 비교한다.

## 8. 현장에서 두 방향의 손실 가르기

ping 손실률 하나로는 요청과 응답 중 어느 쪽이 사라졌는지 알 수 없다. 복구 작업 중에 손실이 보이면 같은 순번의 요청과 응답을 네 지점에서 맞춰 본다. 출발 호스트의 접속 포트, 출발 리프의 업링크, 도착 리프의 업링크, 도착 호스트의 접속 포트다. 개수를 세기보다 ICMP ID와 순번, 또는 흐름의 주소와 포트로 같은 패킷을 짝지어야 한다.

| 관찰 | 손실 구간 | 먼저 확인할 것 |
| --- | --- | --- |
| 요청이 출발 리프 업링크를 떠났지만 도착 리프 업링크에 없다 | 가는 길 | 요청이 향한 스파인에 도착 VTEP으로 가는 경로가 있는지 |
| 요청이 도착 호스트에 닿았고 응답이 도착 리프를 떠났지만 출발 리프에 없다 | 돌아오는 길 | 응답이 향한 스파인에 출발 VTEP으로 가는 경로가 있는지 |
| 리프 업링크에 VXLAN 패킷을 인용한 ICMP 오류가 있다 | 오류를 보낸 라우터 | 인용된 바깥 목적지 VTEP과 오류의 출발지 주소 |
| 어디에도 ICMP 오류가 없다 | 아직 판단할 수 없음 | 오류가 돌아갈 경로가 있었는지, 오류 생성이 제한됐는지 |

리프 업링크 캡처에서 아래 필터로 후보를 고를 수 있다. 이 필터는 터널 안에 실려 가는 테넌트의 ICMP 오류에도 걸린다. 그래서 바깥 패킷 자체가 ICMP 오류인지 따로 확인한다. `ip.proto`의 첫 값이 1이면 바깥 패킷이 ICMP이고, 17이면 바깥은 VXLAN UDP이고 오류는 안쪽 패킷이다. 위의 기록에서는 프레임 55 하나가 `1,17,1`로 찍힌다.

```bash
tshark -n -r uplink.pcap -Y 'icmp.type == 3 && vxlan' -T fields \
  -e frame.number -e ip.proto -e ip.src -e ip.dst -e icmp.code -e icmp.seq
```

스파인과 리프가 Linux와 FRR로 동작한다면 복구 직전과 직후에 두 방향의 경로를 함께 남긴다. 스파인에서는 두 VTEP 주소를 모두 조회하고, 리프에서는 같은 접두사를 BGP와 커널에서 차례로 읽는다.

```bash
# 스파인에서
ip route get 10.254.0.11
ip route get 10.254.0.12

# 리프에서
vtysh -c 'show bgp ipv4 unicast 10.254.0.12/32 json'
ip -j route show 10.254.0.12/32
```

리프의 커널에는 다음 홉이 있는데 BGP 표에는 그 경로가 없다면, 이번 기록과 비슷한 상태를 잡은 것이다. 그 다음 홉 너머의 스파인이 반대쪽 VTEP 경로를 갖고 있는지는 그 스파인에서 따로 확인해야 한다. 대조 흐름을 둔다면 실제로 스파인을 지나는 흐름도 하나 둔다. Lab 07의 대조 흐름은 leaf1의 로컬 서비스를 확인하도록 설계됐으므로 패브릭 복구를 증명하지는 않는다.

복구가 끝났는지는 요청과 응답이 모두 다시 오가는지로 판단한다. 명령의 반환이나 세션의 Established 표시는 그보다 이른 체크포인트다. 이번 실행에서 세 `up` 명령은 82 ms에 끝났지만, 세 번 연속 응답의 첫 응답은 1.472초에 도착했다.

## 참고 자료

[^measure]: restack/evpn-fabric-lab, [Lab 07 measurements](https://evpn.restack.tech/labs/07-failure-convergence/measurements/)와 커밋 `1ecc252`의 [`measurements.md`](https://github.com/restack/evpn-fabric-lab/blob/1ecc252b5adf46783014cf901f2fd78584c0cf24/labs/07-failure-convergence/measurements.md#what-did-the-spine-lose-on-its-way-back). 스파인 복구 손실의 요약, 제외된 시도, 업링크 절단의 응답 24 추적.
[^results]: restack/evpn-fabric-lab, 커밋 `1ecc252`의 [`results.md`](https://github.com/restack/evpn-fabric-lab/blob/1ecc252b5adf46783014cf901f2fd78584c0cf24/labs/07-failure-convergence/results.md). 시도별 판정, 조회 시각, 장애와 복구 구간의 손실과 회복 시간.
[^concept]: restack/evpn-fabric-lab, [When does forwarding recover?](https://evpn.restack.tech/concepts/convergence/)와 커밋 `1ecc252`의 [`convergence.md`](https://github.com/restack/evpn-fabric-lab/blob/1ecc252b5adf46783014cf901f2fd78584c0cf24/docs/concepts/convergence.md#how-precise-is-the-recovery-time). 경로 구성, 응답 기한, 회복 기준, 조회 시각의 해석.
[^runner]: restack/evpn-fabric-lab, [Lab 07 walkthrough](https://evpn.restack.tech/labs/07-failure-convergence/)와 커밋 `1ecc252`의 [`convergence_plan.py`](https://github.com/restack/evpn-fabric-lab/blob/1ecc252b5adf46783014cf901f2fd78584c0cf24/scripts/convergence_plan.py#L42-L46). `spine-down`이 선택된 스파인의 패브릭 포트 세 개를 내리는 부분.
[^inventory]: restack/evpn-fabric-lab, 커밋 `1ecc252`의 [`inventory/fabric.yaml`](https://github.com/restack/evpn-fabric-lab/blob/1ecc252b5adf46783014cf901f2fd78584c0cf24/inventory/fabric.yaml). 노드의 ASN과 VTEP 주소, 스파인 포트와 /31 링크 주소.
[^fixture]: restack/evpn-fabric-lab, [Lab 07 spine repair 기록](https://evpn.restack.tech/reference/fixtures/#lab-07-spine-repair), 커밋 `1ecc252`의 [`spine.tar.xz`](https://github.com/restack/evpn-fabric-lab/blob/1ecc252b5adf46783014cf901f2fd78584c0cf24/tests/fixtures/convergence/spine.tar.xz)와 [기록 테스트](https://github.com/restack/evpn-fabric-lab/blob/1ecc252b5adf46783014cf901f2fd78584c0cf24/tests/unit/test_convergence_recordings.py). 실행 `itbe7fb82242`의 캡처, 명령, 상태 조회 원본.
[^compat]: restack/evpn-fabric-lab, 커밋 `1ecc252`의 [`compatibility.md`](https://github.com/restack/evpn-fabric-lab/blob/1ecc252b5adf46783014cf901f2fd78584c0cf24/docs/compatibility.md#tested-stack). 시험에 쓴 호스트, 커널, 컨테이너 런타임, FRR 버전.
[^rfc7938]: P. Lapukhov, A. Premji, J. Mitchell, [RFC 7938, Use of BGP for Routing in Large-Scale Data Centers](https://www.rfc-editor.org/rfc/rfc7938). eBGP만 쓰는 Clos 언더레이와 ECMP.
[^rfc7348]: M. Mahalingam et al., [RFC 7348, Virtual eXtensible Local Area Network (VXLAN)](https://www.rfc-editor.org/rfc/rfc7348). VTEP과 바깥 IP/UDP 헤더의 구조.
[^rfc8365]: A. Sajassi et al., [RFC 8365, A Network Virtualization Overlay Solution Using Ethernet VPN (EVPN)](https://www.rfc-editor.org/rfc/rfc8365). EVPN을 VXLAN 같은 오버레이의 제어 평면으로 쓰는 방식.
[^rfc792]: J. Postel, [RFC 792, Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792). Destination Unreachable 메시지의 code 0과 원래 데이터그램 인용.
[^rfc1812]: F. Baker, [RFC 1812, Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812). 4.3.2.3절의 인용 길이와 4.3.2.8절의 ICMP 오류 속도 제한.
