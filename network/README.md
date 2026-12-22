# AI Data Center Network

## Table of Contents

- [Chapter 01: Wonders in the Workload](./chap01/README.md)
- [Chapter 02: ‘The Common-Man View’ of AI Data Center Fabrics](./chap02/README.md)
- [Chapter 03: Network Design Considerations](./chap03/README.md)
- [Chapter 04: Optics and Cable Management](./chap04/README.md)
- [Chapter 05: Thermal and Power Efficiency Considerations](./chap05/README.md)
- [Chapter 06: Effective Load Balancing](./chap06/README.md)
- [Chapter 07: RoCEv2 Transport and Congestion Management](./chap07/README.md)
- [Chapter 08: IP Routing for AI/ML Fabrics](./chap08/README.md)
- [Chapter 09: Storage Network Design and Technologies for AI Data Centers](./chap09/README.md)
- [Chapter 10: AI Network Performance KPIs](./chap10/README.md)
- [Chapter 11: Monitoring and Telemetry](./chap11/README.md)
- [Chapter 12: Ultra Ethernet Consortium, UEC](./chap12/README.md)

## Appendix

- [InfiniBand Packet Analysis](./ib-packet-analysis/README.md)
- [RDMA Read/Write examples](./rdma-examples/README.md)
- [GPU Cluster Failure Analysis: ECC, Xid, RDMA, and NCCL Hang](./gpu-cluster-failure-analysis/README.md)
- [Clos Fabric Lab Series](./clos-ebgp-lab/README.md)

## 블로그

AI 데이터센터 네트워크의 설계와 운영을 다룬 글입니다. [블로그 전체 글](../blog/README.md)

<!-- blog:start (generated from post frontmatter by `npm run blog:index` in .site; do not edit by hand) -->

- [EVE-NG로 본 EVPN, 호스트 한 대와 리프 한 대](../blog/2026-12-22-evpn-eve-ng.ko.md)
- [스파인을 끊을 때는 무사했는데, 되살리자 응답 13개가 사라졌다](../blog/2026-12-22-evpn-spine-recovery.ko.md)
- [Cloud Data Center Network의 지금과 앞으로](../blog/2026-06-28-cloud-data-center-network-now-and-next.ko.md)

<!-- blog:end -->

## Resources

### Books

- [AI Data Center Network Design and Technologies](https://www.amazon.com/Data-Center-Network-Design-Technologies/dp/0135436281) (2026.02)
- [Deep Learning for Network Engineers: Understanding Traffic Patterns and Network Requirements in the AI Data Center](https://www.amazon.com/Deep-Learning-Network-Engineers-Understanding/dp/B0F8ZV7SKD) (2026.05)
- [InfiniBand Network Architecture](https://learning.oreilly.com/library/view/infiniband-network-architecture/0321117654/) (2022.10)

### Articles

- [InfiniBand vs RoCEv2 실측 비교 — 대규모 AI 학습 클러스터의 네트워크 선택](https://elice.io/ko/resources/blog/infiniband-vs-rocev2-benchmark) (2026.04)
- [DGX B300 ConnectX-8 기반 800G 네트워크에서 소규모 클러스터를 스위치 없이 구성하는 방법](https://blog.sionic.ai/dgx-b300-direct) (2026.04)
- [A Practical Guide to RoCEv2 Lossless Networks for GPU Clusters](https://www.aicplight.com/blog-news/a-practical-guide-to-rocev2-lossless-networks-for-gpu-clusters-230) (2026.04)
- [InfiniBand Is Losing the Fabric War. Here’s What That Changes for Your Architecture.](https://www.rack2cloud.com/infiniband-vs-rocev2-ai-fabric/) (2026.03)
- [From Megawatts to Gigawatts: The 10 Largest AI Datacenters in the World (2026 Edition)](https://www.terakraft.no/post/from-megawatts-to-gigawatts-the-10-largest-ai-datacenters-in-the-world-2026-edition) (2026.01)
- [AI Data Center Network with Juniper Apstra, AMD GPUs, Broadcom Thor2 NIC, AMD Pollara NIC, and Vast Storage—Juniper Validated Design (JVD)](https://www.juniper.net/documentation/us/en/software/jvd/jvd-ai-dc-apstra-amd/solution_architecture.html) (2025.11)
- [Cisco Data Center Networking Solutions: Addressing the Challenges of AI/ML Infrastructure](https://www.cisco.com/c/en/us/td/docs/dcn/whitepapers/cisco-addressing-ai-ml-network-challenges.html) (2025.10)
- [InfiniBand vs RoCEv2: Choosing the Right Network for Large-Scale AI](https://towardsdatascience.com/infiniband-vs-rocev2-choosing-the-right-network-for-large-scale-ai/) (2025.08)
- [Data center design requirements for AI workloads. A Comprenshive guide](https://www.terakraft.no/post/datacenter-design-requirements-for-ai-workloads-a-comprenshive-guide)
- [RoCE networks for distributed AI training at scale](https://engineering.fb.com/2024/08/05/data-center-engineering/roce-network-distributed-ai-training-at-scale/) (2024.08)
- [Cisco Data Center Networking Blueprint for AI/ML Applications](https://www.cisco.com/c/en/us/td/docs/dcn/whitepapers/cisco-data-center-networking-blueprint-for-ai-ml-applications.html)
- [Network Best Practices for Artificial Intelligence Data Centre](https://www.ciscolive.com/c/dam/r/ciscolive/emea/docs/2024/pdf/BRKDCN-2921.pdf) (2024)
- [How to Choose Between InfiniBand and RoCEv2](https://www.fibermall.com/blog/how-to-choose-between-infiniband-and-roce.htm) (2024.07)
- [Managing the Elephant in the Room for AI Data Centers](https://blogs.juniper.net/en-us/industry-solutions-and-trends/managing-the-elephant-in-the-room-for-ai-data-centers) (2024.03)

### Tutorials and Labs

- [RDMA and InfiniBand Network Tutorial](https://github.com/linlinw5/rdma_ib_tutorial): RDMA, InfiniBand, RoCE, Soft-RoCE, perftest, pingpong, RDMA CM, IB fabric, NCCL RDMA packet analysis를 원리와 실험 중심으로 정리한 실습형 자료

### Talks

- [AI 네트워크 아키텍처 완벽 정리: InfiniBand vs Ultra Ethernet 기술 비교](https://www.youtube.com/watch?v=PPdY5q8osSA) (2026.01)
- [Everything You Wanted to Know About RDMA](https://www.youtube.com/watch?v=6t041Lr5FCY) (2025)

### Links

- [Submarine Cable Map](https://www.submarinecablemap.com/)
- [Open Gridworks](https://opengridworks.com)
- [cloudneta blog](http://blog.cloudneta.net/)
