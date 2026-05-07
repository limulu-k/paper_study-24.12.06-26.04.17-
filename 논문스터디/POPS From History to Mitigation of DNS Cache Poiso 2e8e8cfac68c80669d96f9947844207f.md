# POPS: From History to Mitigation of DNS Cache Poisoning

- **off-path(비경로) 네트워크 기반 DNS 캐시 포이즈닝**
    
    > 공격자가 실제 DNS 질의–응답 트래픽 경로(path)에 존재하지 않은 상태에서(off-path),
    > 
    > 
    > **DNS 프로토콜의 구조적 취약성(특히 식별자 예측 가능성)을 악용하여**,
    > 
    > **재귀 DNS 서버의 캐시에 위조된 DNS 응답을 삽입하는 공격**
    > 
- 리졸버란
    
    ![image.png](POPS%20From%20History%20to%20Mitigation%20of%20DNS%20Cache%20Poiso/image.png)
    
    - 클라이언트를 대신해 도메인 이름을 IP주소로 변환하고 그 결과를 캐시하는 dns 구성요소임
    - 전용 장비라기 보단 기능적으로 존재함, 일종의 역할
    - 클라이언트가 직접 루트서버를 찾고 TLD 서버를 찾고 authoritative 서버에게 까지 질의하기에는 부하가 많아짐
    - 대부분의 OS는 **stub resolver**만 포함하고 실제 질의는 **recursive resolver에게 위임**함
    - 보통 ISP 업자가 운영함
    - DNS 서버랑 다른 개념
        - DNS 서버 ⊃ DNS 리졸버
        - 리졸버는 DNS 서버 역할의 한 종류
    

- 공격자는 권한서버(Authoritative NS)인 것처럼 스푸핑된 UDP응답을 리졸버에 주입해 캐시에 악성 레코드를 저장시키려 함
    - **리졸버**
        
        ![image.png](POPS%20From%20History%20to%20Mitigation%20of%20DNS%20Cache%20Poiso/image%201.png)
        
        도메인 이름을 IP 주소로 변환하기 위해 DNS 질의를 생성하고,
        
        DNS 서버들과 통신하여 최종 결과를 얻는 구성 요소
        
        ⇒ 이름(name)을 주소(address)로 해결하는 역할
        
        절차
        
        1. 사용자가 브라우저에 `www.example.com` 입력
        2. **Resolver가 DNS 질의를 생성**
        3. Resolver가 **재귀 DNS 서버(Recursive Resolver)** 에 질의
        4. 결과(IP 주소)를 받아
        5. 애플리케이션에 반환
- **DNSSEC (Domain Name System Security Extensions)**
    
    > DNS 응답에 대해 암호학적 무결성과 출처 인증을 제공하는
    > 
    > 
    > DNS 프로토콜 확장 규격
    > 
    - 기존 DNS의 문제점
        - UDP기반, 응답인증 X, 선입을 무조건적으로 신뢰함
        
        → 공격자가 먼저 가짜 응답을 보낼 시 성공함
        
    - 아이디어: DNS 응답에 **디지털 서명을 붙이고**, 리졸버가 이를 **검증**하도록 강제
    - **DNSSEC 동작 구조 (요약)**
        1. 권한 DNS 서버는 자신의 DNS 레코드에 **개인키로 서명**
        2. 응답에는 다음이 포함됨: DNS 레코드, RRSIG (서명)
        3. Recursive Resolver는 공개키(DNSKEY)로 서명 검증
        4. 서명이 유효하지 않으면 **캐시에 저장하지 않고 응답 폐기**
        
        → **위조 응답은 서명 검증 단계에서 무조건 실패**
        
    - 문제점
        
        ![image.png](POPS%20From%20History%20to%20Mitigation%20of%20DNS%20Cache%20Poiso/image%202.png)
        
        - 키관리 부담: 웅영 실수시 도메인 시스템 전체 장애 발생 가능
        - 체인 오브 트러스트 문제
            - root ↔ TLD ↔ Domain 간 한 구간이라도 검증이 실패하면 전체 실패 상황이 됨
            
            → 공격 벡터가 늘어남으로써 오히려 역효과가 날 수 있음
            
        - 모든 주체가 DNSSEC를 지원해야함
        - 성능 및 비용 문제
            - 응답크기 증가, udp fragmentaion에 따른 tcp fallback 증가로 인한 cost 상승
            
            → 대규모 ISP 환경에서 부담
            
    
    ⇒ 해당 논문은 IPS/IDS 모듈로 즉시 적용 가능한 방어를 목표로 잡음
    

- **목표 범위**
    - DNS 포이즈닝을 크게 두 분류로 나누며 그중 **IP 주소 위조에 집중함**
        - **권한 있는 네임 서버의 IP 주소 위조**
            - 리졸버가 보낸 쿼리와 일치시키기 위해 DNS 트랜잭션 ID나 소스 포트 같은 
            매개변수를 추측해야함
        - **BGP 하이재킹, MIMT 공격 같은 추측 과정을 건너 뛰는 것,** 아래 항목들은 제외하였음
            - MITM(중간자) 위치, BGP 하이재킹 등 **경로 상 공격**
            - 리졸버 자체 침해, TCP 세션 하이재킹(시퀀스 추측/사이드채널 전제)
            - DNS 구문 취약점 관련 공격 제외
            - TCP 세션 하이재킹

- 공격 타입: S, SFrag, BFrag, SOoB
    - 

- **POPS의 핵심 컨셉: “탐지(느슨하게) + 완화(엄격하게)” 2단 구조**
    - **탐지 모듈**과 **완화(미티게이션) 모듈**로 나뉨
    - 탐지 모듈은 false negative를 줄이는 방향으로 설계, 탐지가 의심으로 분류한 트래픽을 완화 모듈로 보내 UDP 원천적으로 불가능한 TCP로 강제 전환, 재요청을 보냄
    - 탐지가 오탐을 내더라도 서비스는 계속 정상 동작하도록 함
        
        → 약간의 FP가 가능하더라도 미티게이션은 0, FP와 FN는 0
        

- 탐지 모듈: 3개의 룰(Rℓ1, Rℓ2, Rℓ3)
    - 논문은 기존 공격들을 통계적으로 분석하여 포이즈닝 공통 패턴을 3가지로 압축함
    - **Rℓ1) TXID/Port “대량 추측” 징후 탐지 (Heavy hitter 관점)**
        
        ![image.png](POPS%20From%20History%20to%20Mitigation%20of%20DNS%20Cache%20Poiso/image%203.png)
        
        - 동일한 DNS 질의(도메인 기준)에 대해 **응답이 짧은 시간 윈도우(≈1초)에 여러 개** 도착하는데, 그 차이가 **TXID 또는 포트 하나뿐**인 패턴이 반복되면 공격 의심
        - 설정 파라미터: 윈도우 W(ex. 1) / 임계치 $\tau$(ex. 5개)
        - 공격 의심 분류시 이후 동일 쿼리 트래픽을 완화 모듈로 보냄
        - TXID와 같은 경우 $2^{16}$bit 이기 때문에 무차별 대입을 통해 해당 TXID를 추측해야함
            
            → 평균적으로 $2^{16}$시도를 보내야 의미가 있는데 POPS는 5개만 보고 이를 걸러냄
            
    - **Rℓ2) Fragmentation 기반 포이즈닝 차단**
        - Fragmentation 공격
            
            
            ![image.png](POPS%20From%20History%20to%20Mitigation%20of%20DNS%20Cache%20Poiso/image%204.png)
            
            ![image.png](POPS%20From%20History%20to%20Mitigation%20of%20DNS%20Cache%20Poiso/image%205.png)
            
            - 2nd fragment에 악성 RR을 끼워 넣고, 정상 1st fragment와 IPID 매칭으로 재조립되게 만드는 공격
            - 전통적 DNS UDP 응답 최대: **512 byte**이나 EDNS0 도입 이후 일반적으로 **1232 bytes** (IPv6 안전 MTU 기준)을 사용하며 최대 4069까지 허용한다(협상된 크기(일반적으로 1280)를 MTU로 사용함)
            
            ⇒ POPS는 이를 **정책적으로 거의 봉쇄함**
            
        - 첫번째 fragment는 완화 모듈로 보내고
        - 나머지 fragment는 그냥 폐기하고 TCP 연결로 새로 재질의 하게 만듦
            
            ⇒ 공격 벡터 자체를 지워버림
            
    - **Rℓ3) Bailiwick(권한 범위) 위반 응답 탐지**
        
        ![image.png](POPS%20From%20History%20to%20Mitigation%20of%20DNS%20Cache%20Poiso/image%206.png)
        
        - “Bailiwick(권한 범위)”란?
            - 어떤 권한 서버가 **자기 책임 영역(zone)** 안의 정보만 말해야 한다는 원칙
                - ex) `alice.[naver.com](http://naver.com)`을 질의 했을 때 `naver.com` 권한 서버는 `*.naver.com`에 대해서만 신뢰 가능한 정보를 줄 수 있음
            - 이 원칙을 어기는 응답을 **Out-of-Bailiwick(OoB)**라고 함
        - 공격 시나리오
            - Client가 질의한 Domain Name을 리졸버가 ANS에게 질의함
            - 이때 공격자가 이를 스푸핑하여 권한 서버인척 보냄
                
                → 리졸버는 해당 도메인을 클라이언트에게 잘못 줄 뿐만 아니라 
                    공격자가 보낸 도메인 범위에 대한 질의가 올 시 해당 ip로 질의함
                
        - DNS 응답의 answer/auth/additional 에 들어있는 레코드들이 **질의된 도메인의 권한 범위 밖**을 가리키는 경우를 “OoB 공격 가능성”으로 보고 의심 처리
            - 해당 응답들은 완화 모듈로 보내 TCP로 검증(재질의)
- 완화(Mitigation) 모듈: TC 플래그로 “UDP→TCP 강제 전환” + 데이터 삭제
    - 동작 과정
        1. DNS 헤더의 **TC(Truncated) 비트**를 1로 설정 (TC=1)
            
            → **클라이언트에게 TCP를 통해 요청을 재시도하도록 지시**하는 flag
            
        2. answer/auth/additional 섹션의 **데이터를 전부 제거(erase)**
            
            ⇒ 리졸버가 처음 온 fragment에 대한 오남용을 막기 위한 원천 차단
            
        3. 그렇게 “잘린(truncated) 응답”을 리졸버로 포워딩
            
            → 표준 동작에 따라 리졸버는 **TCP로 권한 서버에 재질의**하게 됩니다.
            
    - `TC=1` 를 받았는데도 재 질의 하지 않는리졸버가 2.67% 존재
        
        → POPS와 호환되지 않음
        
    - 각 DNS 응답 패킷에 대해 Rℓ1/Rℓ2/Rℓ3 중 하나라도 매칭되면:
        - action = truncate
        - TC=1 설정, answer/auth/additional 삭제 후 포워딩을 진행함

- 구현
    - **Rl1: Count-Min Sketch(CMS)**
        
        ![image.png](POPS%20From%20History%20to%20Mitigation%20of%20DNS%20Cache%20Poiso/image%207.png)
        
        - 도메인을 d(deep) 만큼의 해시함수로 해싱, 해당 인덱스 증가시킴
            - 고정된 시간 윈도우($W$)마다 전체 초기화 하여 사용
        - 쿼리 빈도 추정을 위해 들어온 도메인 해시, 카운트 값들 중 최소값 선택
            
            → 과대 추정을 할 수 있지만 과소 추정을 해서는 안됨(시스템 운영 코스트가 늘어남)
            
        - 초기화 하는 윈도우$W$ 기간 내의 빈도수가 임계값$\tau$을 넘어서면 공격 트래픽으로 간주하고 완화모듈로 보냄(Rl2,Rl3 모두 동일)
            1. DNS 응답 내용 전부 제거 (Content Erasure)
            2. TC 플래그 강제 설정 (TC = 1)
            3. ‘잘린 응답’을 리졸버로 전달
                
                → UDP 응답 무시, TCP로 재전송
                
    - Rl2
        - **패킷 단편(fragment)** 을 DNS 캐시 중독 공격의 잠재적인 지표로 식별
        - 데이터를 저장하지 않고 패킷의 offset과 MF flag를 모니터링
        - 오프셋이 0고 MF=1인 경우 단편화 탐지
            
            → 완화 모듈로 보냄
            
    - Rl3
        - **Bailiwick 규칙**을 따름
        - 규칙 미준수 패킷은 전부 완화모듈로 보냄

- 기존 논문(Suricata/Snort)와의 비교
    - Suricata/Snort는 도메인 단위 집계와 카운팅과 같은 상태기반 로직이 약해 POPS를 구현하기 어려움
    - POPS는 적은 패킷을 보고 탐지하기에 2~5배정도 빠르게 탐지하며, fragmentation/OoB 같은 변종에서 기존 룰 기반 IDS가 놓치는 케이스를 잡는다고 함

- 기여
    - **탐지 규칙 3개로 공격면을 분류/커버**하고(역사 기반 일반화)
    - **TC=1 + 데이터 삭제**로 “의심 트랜잭션은 TCP로 강제 검증”이라는 간단하지만 강력한 미티게이션을 제시
    - 그 결과 “탐지는 다소 공격적으로, 미티게이션은 엄격하게”라는 설계로 **현실적인 FP를 감내하면서도 캐시 오염을 구조적으로 억제**