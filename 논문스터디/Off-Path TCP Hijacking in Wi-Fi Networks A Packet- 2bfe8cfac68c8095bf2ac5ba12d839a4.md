# Off-Path TCP Hijacking in Wi-Fi Networks: A Packet-Size Side Channel Attack

[번역본](Off-Path%20TCP%20Hijacking%20in%20Wi-Fi%20Networks%20A%20Packet-/%EB%B2%88%EC%97%AD%EB%B3%B8%202c4e8cfac68c80369788e4a147237600.md)

1. (0:00–0:50) **오프닝 & 문제의식**: “암호화해도 길이는 새나?”
2. (0:50–2:00) **핵심 기여 한 장 요약**(무엇을 밝혔나)
3. (2:00–3:20) **배경**: 802.11 프레임/암호화에서 “프레임 길이”가 남는 이유
4. (3:20–4:20) **배경**: TCP 응답이 왜 ‘크기’로 구분되는가(옵션/응답 타입)
5. (4:20–5:20) **위협 모델**: off-path + 같은 Wi-Fi + 키 없이 관측
6. (5:20–6:20) **핵심 인사이트(테이블 의미)**: 프레임 크기 ↔ TCP 반응 매핑(오라클)
7. (6:20–8:10) **공격 개요(4단계)**: 탐지→연결확인→SEQ→ACK
8. (8:10–9:20) **현실 이슈 1**: AP isolation에서도 왜 위험한가(개념만)
9. (9:20–10:20) **현실 이슈 2**: 백그라운드 트래픽/윈도우 이동(공격 신호 품질)
10. (10:20–12:10) **사례 연구**: SSH DoS(19s) / Web 조작(28s)
11. (12:10–13:30) **대규모 평가**: 30 라우터/80 네트워크, 93.75% 취약
12. (13:30–15:00) **대응책 & 결론**: 802.11 패딩 vs TCP 스택 수정, Takeaway

### 근본 원인 및 제안된 대응책

이 취약점의 근본 원인은 **링크 계층에서 Wi-Fi 프레임 크기가 고정되어 있다는 점**에 있습니다.

이 구조적 특성 때문에 상위 계층(TCP)의 반응 차이가

프레임 크기 변화로 “새어 나오는” 것입니다.

저자들은 두 가지 완화 방안을 제안합니다.

1. **802.11 표준 수정** — 암호화된 프레임의 길이에
    
    **동적 패딩(dynamic padding)** 을 적용하여
    
    길이 기반 정보 누출을 방지한다.
    
2. **TCP 스펙 재검토** — 서버가 상황에 따라
    
    응답 패킷 길이가 달라지지 않도록
    
    **일관된 응답 정책**을 도입한다.
    

### 윤리적 고려 사항

실환경 실험 시, 운영 중인 Wi-Fi 네트워크에 피해를 주지 않도록 신중히 설계했습니다.

1. 실험 절차를 관리자에게 사전 설명하고 승인을 받음.
2. 실험 중 다른 사용자의 서비스 품질이나 네트워크 기능에 영향을 주지 않음.
    
    (SSH DoS 실험에서는 연구팀의 노트북과 클라우드 서버만 사용.)
    
3. 실험 종료 후 관리자가 참고할 수 있도록 결과 피드백을 제공함.

본 논문은 Wi-Fi 네트워크에서 관찰 가능한 frame size를 활용하여 off-path 공격자가 TCP hijacking 공격을 수행할 수 있음을 밝히는 새로운 side channel 취약점을 제시합니다. 기존의 WEP, WPA2/WPA3와 같은 다양한 Wi-Fi 보안 메커니즘에도 불구하고, 공격자는 암호화된 frame size로부터 충분한 정보를 추출하여 피해자의 TCP 연결을 가로챌 수 있습니다.

**핵심 방법론 (Core Methodology)**

이 공격은 두 가지 중요한 발견에 기반을 둡니다: (i) TCP 수신자가 생성하는 응답 패킷(예: ACK 및 RST)의 크기가 다양하며, (ii) 이러한 응답 패킷을 포함하는 암호화된 frame은 일관되고 구별 가능한 크기를 가진다는 점입니다. 공격자는 피해자의 암호화된 frame size를 관찰함으로써 피해자의 TCP 연결 상태를 추론하고 하이재킹할 수 있습니다.

공격은 크게 네 단계로 구성됩니다:

1. **Identifying Victim (피해자 식별):**
    - 공격자는 먼저 공용 Wi-Fi 네트워크에 접근하여 WLAN 내의 활성 supplicant를 탐색합니다.
    - ARP 요청을 전송하여 ARP 응답을 수집함으로써 각 활성 supplicant의 `<MAC, IP>` 주소 쌍을 획득합니다.
    - 만약 AP isolation이 활성화되어 ARP 요청이 차단될 경우, 공격자는 피해자의 MAC 주소를 spoofing하여 DHCP 메커니즘을 통해 피해자가 임차한 IP 주소를 획득합니다. DHCP 서버는 일반적으로 이전에 임차한 주소를 다시 할당하려 하므로, 공격자는 피해자의 MAC 주소로 AP에 인증하여 피해자와 동일한 IP 주소를 부여받을 수 있습니다.
    - 획득한 MAC 주소를 사용하여 공유 Wi-Fi channel에서 피해자의 암호화된 frame을 필터링합니다. Wi-Fi 네트워크가 여러 access channel을 제공하는 경우, 공격자는 모든 channel을 스캔하여 피해자가 사용하는 특정 channel을 식별합니다.
    - 결론
        - ARP 응답으로 `<MAC, IP>`를 얻거나(격리 OFF)
        - 최소한 MAC을 먼저 확보하고(격리 ON이면 다른 방법이 필요하다고 논문이 말함)
        - 무선에서 그 MAC이 들어간 프레임만 필터링하고
        - 그 프레임이 나오는 채널을 맞춘다
2. **Detecting TCP Connections (TCP 연결 감지):**
    - 피해자를 식별한 후, 공격자는 피해자 supplicant를 가장하여 (즉, source IP 주소를 피해자의 IP 주소로 설정하여) 서버로 위조된 SYN/ACK 패킷을 전송합니다.
    - 동시에, 공격자는 Wi-Fi channel에서 피해자의 암호화된 frame을 모니터링합니다.
    - RFC 5961에 정의된 challenge ACK 메커니즘을 활용합니다.
        - 만약 위조된 SYN/ACK 패킷의 client port number가 실제 TCP 연결의 client port number와 일치한다면, 서버는 피해자에게 challenge ACK 패킷을 응답합니다. 이 패킷은 link layer에서 68-byte의 암호화된 frame으로 캡슐화되어 AP에서 클라이언트로 전송될 때 공격자에 의해 sniff됩니다.
        - 반대로, 위조된 SYN/ACK 패킷의 client port number가 일치하지 않으면, 서버는 RST 패킷을 응답합니다. 이 RST 패킷은 56-byte의 암호화된 frame으로 캡슐화됩니다.
    - 공격자는 암호화된 frame size(56-byte vs. 68-byte)를 분석하여 client port number의 정확성 여부를 판단하며, 이를 반복적으로 시도하여 정확한 client port number를 식별합니다. 이로써 `[client IP address, client port number, server IP address, server port number]`의 4-tuple 정보를 완성합니다.
3. **Inferring Sequence Number (Sequence Number 추론):**
    - TCP 연결을 감지한 후, 공격자는 클라이언트(피해자 supplicant)를 가장하여 데이터가 포함된 위조된 TCP 패킷을 서버로 전송합니다. 이 패킷들은 추측된 sequence number와 임의의 acknowledgment number를 가집니다.
    - 서버는 전송된 sequence number의 유효성에 따라 다르게 응답합니다:
        - 만약 추측된 sequence number가 `RCV.NXT - 2G` (여기서 `G`는 $2^{30}$를 의미)와 `RCV.NXT - 1` 사이에 있다면, 서버는 SACK-ACK 응답을 반환하며, 이는 80-byte의 암호화된 frame으로 나타납니다.
        - 만약 추측된 sequence number가 수용 가능한 window (`RCV.NXT + RCV.WND`)의 상한을 초과하면, 서버는 68-byte의 암호화된 frame으로 ACK 응답을 보냅니다.
        - 만약 추측된 sequence number는 수용 가능하지만 임의의 acknowledgment number (`SEG.ACK`)가 유효하지 않으면 (`SEG.ACK > SND.NXT`), 서버는 패킷을 silent하게 버립니다.
        - 만약 추측된 sequence number가 수용 가능하고 임의의 acknowledgment number가 challenge window 내에 있다면, 서버는 challenge ACK를 응답합니다.
    - 공격자는 80-byte SACK-ACK 응답의 존재 여부를 관찰하여 추측된 sequence number가 `RCV.NXT - 1`보다 작은지 큰지를 판단합니다. 이 정보를 활용하여 binary search 전략을 통해 정확한 sequence number를 점진적으로 찾아냅니다.
4. **Inferring Acknowledgment Number (Acknowledgment Number 추론):**
    - 정확한 sequence number를 추론한 후, 공격자는 위조된 ACK 패킷을 서버로 전송합니다. 이 패킷들은 추측된 acknowledgment number와 이전에 추론한 서버의 수용 가능한 window 내의 sequence number를 가집니다.
    - RFC 5961에 따라 acknowledgment number space는 세 가지 경우로 나뉩니다:
        - Acknowledgment number가 challenge window (`SND.UNA - 2G`와 `SND.UNA - SND.WND` 사이)에 속하는 경우, 서버는 challenge ACK (68-byte 암호화된 frame)로 응답합니다.
        - Acknowledgment number가 수용 가능한 ACK window (`SND.UNA - SND.WND`와 `SND.NXT` 사이)에 속하는 경우, 서버는 세그먼트를 직접 수용합니다.
        - Acknowledgment number가 `SND.NXT`를 초과하는 경우, 서버는 세그먼트를 묵묵히 버립니다.
    - 공격자는 68-byte 암호화된 frame이 관찰되는지를 확인하여 추측된 acknowledgment number가 서버의 challenge window 내에 있는지를 판단합니다. Challenge window가 전체 acknowledgment number 범위의 약 1/4 (2G) 크기라는 점을 이용하여, 공격자는 binary search 전략으로 challenge ACK window의 하한을 찾아냅니다.
    - 하한이 감지되면, 공격자는 `2G`를 더하여 서버의 `SND.UNA` 값을 얻고, 이는 TCP connection hijacking에 필요한 정확한 acknowledgment number가 됩니다.

**실제 고려 사항 (Practical Considerations)**

- **AP Isolation:** AP isolation이 활성화된 환경에서는 DHCP 메커니즘을 사용하여 피해자의 MAC/IP 주소를 획득하고, AP의 external port를 통해 (예: ICMP ping 메시지로 얻은 IP 주소) 피해자에게 malicious packet을 전송할 수 있습니다.
- **Background Traffic:** Background traffic의 TCP packet이 응답 packet과 동일한 size를 가질 경우 오탐을 유발할 수 있습니다. 이를 완화하기 위해, port number 추론 시 SACK-ACK (80-byte) 응답을 유도하거나, TCP가 full duplex인 점을 활용하여 client-side sequence number를 추론하여 server-side acknowledgment number를 얻는 방식을 사용합니다.
- **Shifting Receive Window:** TCP 연결에 지속적인 traffic이 있는 경우, window가 이동하므로 공격자는 sequence number와 acknowledgment number를 반복적으로 추론해야 합니다. window가 너무 빠르게 이동하면 공격자는 TCP 연결의 다른 끝단을 목표로 삼을 수 있습니다.

**사례 연구 및 평가 (Case Study Attacks & Evaluation)**

- **SSH DoS 공격:** 공격자는 피해자 클라이언트와 SSH 서버 간의 TCP 연결을 reset하여 DoS를 수행합니다. 4-tuple과 정확한 sequence number를 추론한 후, 위조된 RST 패킷을 서버로 전송합니다. 평균 18.78초, 75.76 KB/s의 bandwidth를 사용하여 84%의 성공률을 보였습니다.
- **Web Traffic Manipulation (웹 트래픽 조작):** 공격자는 HTTP 웹 페이지에 malicious data를 주입합니다. 4-tuple, 정확한 sequence number, 수용 가능한 acknowledgment number를 추론한 후, 위조된 TCP 패킷을 피해자 클라이언트에 주입하여 웹 페이지의 정보를 조작합니다. 평균 28초가 소요되었으며, 평균 46.32 KB/s의 bandwidth를 사용하여 70% 이상의 성공률을 보였습니다.
- **실제 환경 평가:** 30개의 인기 wireless router를 테스트한 결과, 모든 router가 이 공격으로부터 피해자를 보호하지 못했습니다. 또한, 80개의 실제 Wi-Fi 네트워크를 대상으로 평가한 결과, 75개 (93.75%)의 네트워크가 취약한 것으로 나타났습니다. 공격 성공률은 무선 간섭(wireless interference), channel contention, frame aggregation과 같은 환경적 요인에 따라 30%에서 80%까지 다양했습니다.

**대응 방안 (Countermeasure)**

이 취약점의 근본 원인은 TCP stack의 일관성 없는 응답과 frame size side channel을 통한 TCP 연결 정보 유출의 결합에 있습니다. 두 가지 주요 대응 방안이 제안됩니다:

1. **802.11 Standard에서의 방어:** AP 또는 supplicant가 암호화된 frame의 size를 동적으로 padding하여 정보 유출을 방지하도록 802.11 표준을 수정합니다. 이는 Wi-Fi 표준 레벨에서의 변경 및 재설계를 요구합니다.
2. **TCP Stacks에서의 방어:** TCP 사양을 개정하여 RST, ACK, SACK-ACK과 같은 다른 유형의 TCP 패킷에 대해 header size를 obfuscating하고, challenge ACK의 트리거 조건을 조정하여 공격자가 응답 패킷 size를 통해 TCP 연결 상태를 추론하기 어렵게 만듭니다.

이 연구는 기존의 Wi-Fi 보안 메커니즘을 우회하고, 순수한 off-path 공격자가 피해자의 TCP 연결을 가로챌 수 있는 새로운 fundamental 보안 취약점을 밝혀냈다는 점에서 중요합니다.