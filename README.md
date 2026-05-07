# Paper Study Archive

> Security and AI Security paper study notes, presentation materials, and implementation records.

이 저장소는 2024.12.06부터 2026.04.17까지 erica ACE Lab에서 진행한 논문 스터디 결과물을 정리한 아카이브입니다.

## Overview

- 작성자: 이재욱
- 기간: 2024.12.06 - 2026.04.17
- 주제: Systems Security, Network Security, Web/Browser Fingerprinting, AI/ML Security, Federated/Split Learning Security
- 주요 참고 기준: NDSS, USENIX Security, IEEE S&P, CCS 등 보안 최상위 학회 및 관련 논문

## Study Index

### AI / ML Security

Backdoor attack, poisoning, adversarial attack, model inversion, federated learning, split learning, model robustness 관련 논문입니다.

| Date     | Title                                                        | Topic                                     | Note                                                         |
| -------- | ------------------------------------------------------------ | ----------------------------------------- | ------------------------------------------------------------ |
| 25.03.13 | An LLM-Assisted Easy-to-Trigger Backdoor Attack on Code Completion Models: Injecting Disguised Vulnerabilities against Strong Detection | Code Model Backdoor                       | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/25%2003%2013%20An%20LLM-Assisted%20Easy-to-Trigger%20Backdoor%20%201ace8cfac68c80659723fcb1e84e0eff.md) |
| 25.04.10 | DeepVenom: Persistent DNN Backdoors Exploiting Transient Weight Perturbations in Memories | DNN Backdoor, Hardware Fault              | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/25%2004%2010%20DeepVenom%20Persistent%20DNN%20Backdoors%20Exploi%201bee8cfac68c8041b977ccaa616f3353.md) |
| 25.05.08 | BELT: Old-School Backdoor Attacks can Evade the State-of-the-Art Defense | Backdoor Attack, Defense Evasion          | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/25%2005%2008%20BELT-Old-School%20Backdoor%20Attacks%20can%20Evad%201fae8cfac68c814089c5cd9c8224fd7c.md) |
| 25.07.09 | LADDER: Multi-Objective Backdoor Attack via Evolutionary Algorithm | Backdoor Attack, Evolutionary Algorithm   | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/25%2005%2021%20LADDER%20Multi-Objective%20Backdoor%20Attack%20vi%201fae8cfac68c8010be9deca904ac2c69.md) |
| 25.07.16 | RAIFLE: Reconstruction Attacks on Interaction-based Federated Learning with Adversarial Data Manipulation | Federated Learning, Reconstruction Attack | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/RAIFLE%20Reconstruction%20Attacks%20on%20Interaction-based%20231e8cfac68c80188a8effdaf1794776.md) |
| 25.07.23 | RAIFLE                                                       | Federated Learning, Reconstruction Attack | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/Raifle%20238e8cfac68c80079484ed773d10e4f4.md) |
| 25.07.30 | Lurking in the Shadows: Unveiling Stealthy Backdoor Attacks against Personalized Federated Learning | Personalized FL, Backdoor Attack          | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/Lurking%20in%20the%20shadows%20Unveiling%20Stealthy%20Backdoor%2023ee8cfac68c801c8f21d12204d1f4a2.md) |
| 25.08.20 | URVFL: Undetectable Data Reconstruction Attack on Vertical Federated Learning | Vertical FL, Reconstruction Attack        | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/URVFL%20Undetectable%20Data%20Reconstruction%20Attack%20on%20V%20252e8cfac68c801ab0b3f886c32d26f2.md) |
| 25.08.27 | PATCHCURE: Improving Certifiable Robustness, Model Utility, and Computation Efficiency of Adversarial Patch Defenses | Adversarial Patch Defense                 | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/PATCHCURE%20Improving%20Certifiable%20Robustness,%20Model%20%2025ae8cfac68c8051adf6f4b9ab2e7335.md) |
| 25.08.27 | Scale-MIA: A Scalable Model Inversion Attack against Secure Federated Learning via Latent Space Reconstruction | Model Inversion, Secure FL                | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/Scale-MIA%20A%20Scalable%20Model%20Inversion%20Attack%20agains%2023be8cfac68c803ca8f3da331f016d38.md) |
| 26.03.06 | Try to Poison My Deep Learning Data? Nowhere to Hide Your Trajectory Spectrum! | Data Poisoning Detection                  | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid%20319e8cfac68c807bada7e30152d47052.md) |
| 26.03.20 | SafeSplit: A Novel Defense Against Client-Side Backdoor Attacks in Split Learning | Split Learning, Backdoor Defense          | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/SafeSplit%20A%20Novel%20Defense%20Against%20Client-Side%20Back%20328e8cfac68c80e79f68cd2411d3f0eb.md) |
| 26.04.03 | SecureSplit: Mitigating Backdoor Attacks in Split Learning   | Split Learning, Backdoor Defense          | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/SecureSplit%20Mitigating%20Backdoor%20Attacks%20in%20Split%20L%20336e8cfac68c8003a064c8bc23351911.md) |

### ML-based Network Security

ML 기반 네트워크 침입 탐지, 악성 트래픽 탐지, 무선 통신 시스템 대상 adversarial attack 관련 논문입니다.

| Date     | Title                                                        | Topic                                | Note                                                         |
| -------- | ------------------------------------------------------------ | ------------------------------------ | ------------------------------------------------------------ |
| 25.02.10 | Explaining Deep Learning-based Network Intrusion Detection Systems for Active Intrusion Responses | NIDS, Explainable AI                 | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/25%2002%2010%20Explaining%20Deep%20Learning-based%20Network%20In%20191e8cfac68c80c7bc74f18cbe8ab762.md) |
| 25.08.27 | Magmaw: Modality-Agnostic Adversarial Attacks on Machine Learning-Based Wireless Communication Systems | Wireless ML, Adversarial Attack      | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/25%2007%2023%20Magmaw%20Modality-Agnostic%20Adversarial%20Atta%20228e8cfac68c8059ba0cdbb46fc113c6.md) |
| 26.04.17 | A Hard-Label Black-Box Evasion Attack against ML-based Malicious Traffic Detection Systems | Traffic Detection, Black-box Evasion | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/A%20Hard-Label%20Black-Box%20Evasion%20Attack%20against%20ML-b%20345e8cfac68c803e80c0d2a3adc35c0f.md) |

### Network / Wireless / Internet Protocol Security

TCP, Wi-Fi, DNS, BGP 등 네트워크 프로토콜과 인터넷 인프라 보안 관련 논문입니다.

| Date     | Title                                                        | Topic                              | Note                                                         |
| -------- | ------------------------------------------------------------ | ---------------------------------- | ------------------------------------------------------------ |
| 25.01.21 | TCP Hijacking in NAT-Enabled Wi-Fi Networks                  | Wi-Fi, TCP Hijacking               | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/25%2001%2021%20TCP%20Hijacking%20in%20NAT-Enabled%20Wi-Fi%20Networ%2017fe8cfac68c80f0a8e8eb7efcff4f57.md) / [Implementation](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/25%2001%2021%20TCP%20Hijacking%20in%20NAT-Enabled%20Wi-Fi%20Networ%20182e8cfac68c80d9ab13cf34c86e6cac.md) |
| 25.??.?? | CHAOS: Exploiting Station Time Synchronization in 802.11 Networks | Wi-Fi, 802.11 Time Synchronization | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/CHAOS%20Exploiting%20Station%20Time%20Synchronization%20in%208%202b1e8cfac68c806e84c8f9f0e8fbb2b2.md) |
| 25.12.05 | Off-Path TCP Hijacking in Wi-Fi Networks: A Packet-Size Side Channel Attack | Wi-Fi, TCP Hijacking, Side Channel | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/Off-Path%20TCP%20Hijacking%20in%20Wi-Fi%20Networks%20A%20Packet-%202bfe8cfac68c8095bf2ac5ba12d839a4.md) |
| 26.01.15 | POPS: From History to Mitigation of DNS Cache Poisoning      | DNS, Cache Poisoning               | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/POPS%20From%20History%20to%20Mitigation%20of%20DNS%20Cache%20Poiso%202e8e8cfac68c80669d96f9947844207f.md) |
| 26.01.22 | BGP Vortex: Update Message Floods Can Create Internet Instabilities | BGP, Routing Instability           | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/BGP%20Vortex%20Update%20Message%20Floods%20Can%20Create%20Intern%202efe8cfac68c80c0a2cff5ff1b7f5ee5.md) |
| 26.02.05 | DNS FLaRE: A Flush-Reload Attack on DNS Forwarder            | DNS, Flush-Reload, Side Channel    | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/DNS%20FLaRE%20A%20Flush-Reload%20Attack%20on%20DNS%20Forwarder%202fde8cfac68c80309fe0e07907d191db.md) |

### Web / Browser / Traffic Fingerprinting

Tor, website fingerprinting, browser fingerprinting, proxy traffic fingerprinting 등 트래픽 프라이버시와 식별 공격 관련 논문입니다.

| Date     | Title                                                        | Topic                                             | Note                                                         |
| -------- | ------------------------------------------------------------ | ------------------------------------------------- | ------------------------------------------------------------ |
| 25.01.03 | MirageFlow: A New Bandwidth Inflation Attack on Tor          | Tor, Bandwidth Inflation                          | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/25%2001%2007%20MirageFlow%20Attack%20on%20Tor%20174e8cfac68c808885d0f2d35717c4e2.md) |
| 25.02.04 | Subverting Website Fingerprinting Defenses with Robust Traffic Representation | Website Fingerprinting                            | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/25%2002%2004%20Subverting%20Website%20Fingerprinting%20Defense%20187e8cfac68c806f8be9e62613575694.md) |
| 25.09.26 | Cascading Spy Sheets: Exploiting the Complexity of Modern CSS for Email and Browser Fingerprinting | CSS, Email Fingerprinting, Browser Fingerprinting | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/Cascading%20Spy%20Sheets%20Exploiting%20the%20Complexity%20of%20%20278e8cfac68c80e4b70ecae32e8cbe81.md) |
| 26.02.12 | The Discriminative Power of Cross-layer RTTs in Fingerprinting Proxy Traffic | Proxy Traffic Fingerprinting, RTT                 | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/The%20Discriminative%20Power%20of%20Cross-layer%20RTTs%20in%20Fi%20304e8cfac68c80f99927e148db96b281.md) |

### Software / Firmware / Supply Chain Security

파일 하이재킹, 펌웨어 취약점 분석, 서드파티 라이브러리 재사용 취약점 탐지 관련 논문입니다.

| Date     | Title                                                        | Topic                                      | Note                                                         |
| -------- | ------------------------------------------------------------ | ------------------------------------------ | ------------------------------------------------------------ |
| 24.12.06 | File Hijacking Vulnerability: The Elephant in the Room       | File Hijacking, System Security            | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/24%2012%2006%20File%20Hijacking%20Vulnerability%20153e8cfac68c80b7b5bcf07ac9b4dfdc.md) |
| 25.09.19 | 바이너리 펌웨어 서비스에서 테인트 스타일 취약점의 확장 가능한 발견 | Firmware Security, Taint Analysis          | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/%EB%B0%94%EC%9D%B4%EB%84%88%EB%A6%AC%20%ED%8E%8C%EC%9B%A8%EC%96%B4%20%EC%84%9C%EB%B9%84%EC%8A%A4%EC%97%90%EC%84%9C%20%ED%85%8C%EC%9D%B8%ED%8A%B8%20%EC%8A%A4%ED%83%80%EC%9D%BC%20%EC%B7%A8%EC%95%BD%EC%A0%90%EC%9D%98%20%ED%99%95%EC%9E%A5%20%EA%B0%80%EB%8A%A5%ED%95%9C%20%EB%B0%9C%EA%B2%AC%20271e8cfac68c80418601fce81d4dbb6d.md) |
| 25.10.10 | Enhancing Security in Third-Party Library Reuse: Comprehensive Detection of 1-day Vulnerability through Code Patch Analysis | Software Supply Chain, 1-day Vulnerability | [Note](%EB%85%BC%EB%AC%B8%EC%8A%A4%ED%84%B0%EB%94%94/Enhancing%20Security%20in%20Third-Party%20Library%20Reuse%20-%20%20287e8cfac68c80258526cca98bb83285.md) |

## Chronological Index

전체 스터디 기록을 날짜순으로 빠르게 확인하기 위한 목록입니다.

| Date     | Title                                                        | Field                                           |
| -------- | ------------------------------------------------------------ | ----------------------------------------------- |
| 24.12.06 | File Hijacking Vulnerability                                 | Software / Firmware / Supply Chain Security     |
| 25.01.03 | MirageFlow: A New Bandwidth Inflation Attack on Tor          | Web / Browser / Traffic Fingerprinting          |
| 25.01.21 | TCP Hijacking in NAT-Enabled Wi-Fi Networks                  | Network / Wireless / Internet Protocol Security |
| 25.02.04 | Subverting Website Fingerprinting Defenses with Robust Traffic Representation | Web / Browser / Traffic Fingerprinting          |
| 25.02.10 | Explaining Deep Learning-based Network Intrusion Detection Systems for Active Intrusion Responses | ML-based Network Security                       |
| 25.03.13 | An LLM-Assisted Easy-to-Trigger Backdoor Attack on Code Completion Models | AI / ML Security                                |
| 25.04.10 | DeepVenom                                                    | AI / ML Security                                |
| 25.05.08 | BELT                                                         | AI / ML Security                                |
| 25.07.09 | LADDER                                                       | AI / ML Security                                |
| 25.07.16 | RAIFLE                                                       | AI / ML Security                                |
| 25.07.23 | RAIFLE                                                       | AI / ML Security                                |
| 25.07.30 | Lurking in the Shadows                                       | AI / ML Security                                |
| 25.08.20 | URVFL                                                        | AI / ML Security                                |
| 25.08.27 | PATCHCURE                                                    | AI / ML Security                                |
| 25.08.27 | Magmaw                                                       | ML-based Network Security                       |
| 25.08.27 | Scale-MIA                                                    | AI / ML Security                                |
| 25.09.19 | 바이너리 펌웨어 서비스에서 테인트 스타일 취약점의 확장 가능한 발견 | Software / Firmware / Supply Chain Security     |
| 25.09.26 | Cascading Spy Sheets                                         | Web / Browser / Traffic Fingerprinting          |
| 25.10.10 | Enhancing Security in Third-Party Library Reuse              | Software / Firmware / Supply Chain Security     |
| 25.??.?? | CHAOS                                                        | Network / Wireless / Internet Protocol Security |
| 25.12.05 | Off-Path TCP Hijacking in Wi-Fi Networks                     | Network / Wireless / Internet Protocol Security |
| 26.01.15 | POPS                                                         | Network / Wireless / Internet Protocol Security |
| 26.01.22 | BGP Vortex                                                   | Network / Wireless / Internet Protocol Security |
| 26.02.05 | DNS FLaRE                                                    | Network / Wireless / Internet Protocol Security |
| 26.02.12 | The Discriminative Power of Cross-layer RTTs in Fingerprinting Proxy Traffic | Web / Browser / Traffic Fingerprinting          |
| 26.03.06 | Try to Poison My Deep Learning Data? Nowhere to Hide Your Trajectory Spectrum! | AI / ML Security                                |
| 26.03.20 | SafeSplit                                                    | AI / ML Security                                |
| 26.04.03 | SecureSplit                                                  | AI / ML Security                                |
| 26.04.17 | A Hard-Label Black-Box Evasion Attack against ML-based Malicious Traffic Detection Systems | ML-based Network Security                       |
