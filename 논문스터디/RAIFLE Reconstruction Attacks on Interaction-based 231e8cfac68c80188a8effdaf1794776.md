# RAIFLE: Reconstruction Attacks on Interaction-based Federated Learning with Adversarial Data Manipulation

- 논문 전체 내용 정리
    - 메인 연구 주제
    - 이론적으로 분석 가능한 수식 설명
    - 활용 방안(다른 전략과 연결 지을 수 있는지)
    - 보완 가능해 보이는 점

# 간단정리

- 가정
    - 공격자는 연학학습의 중앙 서버 역할을 직접 수행하거나 조작할 수 있다고 가정
        - ex) 서버 제공자 or 권한 탈취
- 공격 목표
    - 공격자는 사용자에게 아이템을 보여주고
    - 사용자는 상호작용을 토대로 로컬 모델을 업데이트, 파라미터 서버에 전송
    - 모델 업데이트를 기반으로 역으로 추정
        
        → 일종의 역추론(reverse inference) 공격
        
- 공격 흐름
    - 모델 파라미터 업데이트 결과를 통해 상호작용을 역추적함
        - 서버가 직접 모델에 **무차별 대입**으로 상호작용을 넣어서 학습 수행
        - 차이를 줄이는 방향으로 **입력 값($\mathcal{I}')$에 대한 최적화**
    - 공격을 강화하기 위해 **서버가 일부러 아이템의 feature를 조작,** 추정이 더 쉬워지도록 만듦(ADM)
        - Fingerprinting이나 Noise Injection을 사용

---

# 01. INTRODUCTION

- 연학학습은 추천시스템(Recommendation System, RS)과 온라인 순위 학습(Online Learning to Rank)로 많이 쓰임
    
    → **상호작용 기반 연합학습(Interaction-based Federated Learning, IFL)** 이라고 정의함
    
- **상호작용 기반 연합학습(Interaction-based Federated Learning, IFL)**
    - 기존 FL과 달리 IFL에서는 사용자들의 고유 데이터가 아닌 서버가 제공한 아이템과의 상호작용을 데이터로 사용한다.
        - ex) RS, OLR
            
            → 웹 검색, 온라인 광고, 전자상 거래 분야에 사용됨
            
    - 다양한 출처의 데이터를 활용하면서도 사용자의 프라이버시와 데이터 소유권을 유지할 수 있는 강점을 가짐
        
        → 민감한 프라이버시 데이터를 활용함
        
        ⇒ 새로운 유형의 프라이버시 위험 초래
        
        - 서버가 사용자에게 제공하는 아이템을 통제할 수 있음
        - 굳이 사용자의 상호작용에 접근할 필요가 없음
            - 검색엔진과 같은 서비스는 사용자 클릭 로그를 몰라도 서비스 제공이 가능함
            - 서버는 사용자 상호작용이나 선호도 정보를 의도치않게 혹은 의도적으로 유출할 수 있음
                
                → 익명성 침해, 민감한 관심사 노출, 맞춤형 광고 활성화등을 유발
                
                ⇒ 사용자 신뢰성 상실
                
    - 위 문제를 바탕으로 RAIFLE이라는 공격 프레임 워크 제안
        - IFL 시스템을 위한 일반적인 재구성 공격 기법임
        - 기존의 gradient inversion 기법처럼 로컬 업데이트와 유사한 시뮬레이션 업데이트를 만들어 확률상 가장 높은 상호작용을 찾아낸다
        - 기존방식과 달리 서버가 아이템의 feature를 조작할 수 있다는 점을 통해 **Adversarial Data Manipulation (ADM)** 이라는 새로운 공격 벡터를 실행 한다
            - **Fingerprint 방법**: 서버가 특정 feature를 선택적으로 유지하거나 0으로 만드는 방식으로 gradient를 통제
            - **Noise Injection 방법**: 아이템의 feature를 랜덤 노이즈로 대체하여 gradient에 구별 가능한 패턴을 남김
            
            ⇒ 이러한 능동적 공격은 기존의 gradient inversion보다 높은 성능을 보이며, Secure Aggregation 및 Private Information Retrieval 등의 프라이버시 강화 기법들을 무력화함
            
        - **목표 정리**
            - IFL 시나리오에서 서버의 제어 권한이 강력한 프라이버시 취약점이 될 수 있음
            - 이를 통한 RAIFLE 프레임 워크 제안, 실제 높은 gradient inversion 공격이 수행될 수 있음
            - 이를 통한 다양한 방어기법들의 효과와 한계 분석
                - ex) 로컬 차등 프라이버시, Secure Aggregation, 데이터 검증, 개인화 등

---

# 02. Background

## A. FL에 대한 공격

### 1) 수동적 공격

- 실질적인 클라이언트의 데이터의 분산성에도 불구하고 많은 연구들은 해당 FL이 역추론 공격에 취약함을 밝혀왔다
- 정직하지만 호기심 많은 서버(공격자)가 사용자로부터 받은 gradient 업데이트 값을 역산함으로써 데이터를 추정할 수 있게 한다
- **수식**
    
    $\underset{X'}{\arg\min} \left[ \mathrm{dist}(\nabla^{X'}_\theta, \nabla^X_\theta) + \rho(X') \right]$
    
    - $X'$: 서버가 추정한 사용자 데이터
    - $X$: 사용자의 실제 데이터
    - $\theta$: 모델 파라미터
    - $\nabla^X_\theta, \nabla^{X'}_\theta$: 각각 실제 데이터 $X$와 추정 데이터 $X'$에 대한 gradient
    - $dist$: gradient 간 거리 척도
    - $\rho$: $X'$에 대한 정규화 항 또는 사전 정보
    
    → 사용자로부터 받은 gradient $\nabla^X_\theta$와 가장 유사한 gradient를 생성하는 $X'$를 찾아냄
    
    → 사용자로컬 데이터 재구성
    
- 기존의 gradient inversion은 CV(컴퓨터 비전)이나 NLP에서 딥러닝 모델을 대상으로 수행됨
    
    → RS와 OLTR에 직접 적용하기에는 차이가 있음
    
    - RS/OLTR의 사용자 상호작용 데이터는 보통 클릭 여부처럼 **구조화된 이산(discrete)** 데이터암
    - 파라미터 수가 적을 수 있으며, 반드시 딥러닝 기반일 필요도 없음

### 2) 능동적 공격

- 수동적 공격(관찰 결과 역추론)과 달리 **연합학습 프로토콜 자체를 조작**하여 공격 성능을 향상시키는 방식
    - ex) 모델 조작 공격
        - FL 모델의 아키텍처나 파라미터를 고의적으로 변경
            
            → 사용자의 업데이트가 더 쉽게 민감한 정보를 포함하도록 유도
            
            ⇒ 수동적 공격보다 더 높은 재구성 품질&Secure Aggregation과 같은 방어기법 우회 가능
            
    - ex) Sybil 공격
        - 가짜 참여자를 만들고 이를 통해 실 사용자를 고립시킴
            
            → 모든 데이터를 0으로 만들면 사용자의 값은 이상치가 되어 분리가 쉬워진다고 함
            
            → Secure Aggregation이나 Differential Privacy 우회 가능
            

### 3) 기타 공격

- DNN은 적대적 노이즈에 매우 민감하다고 알려짐
- 어떤 이미지의 딥러닝 특성을 조작하여 **다른 임의의 이미지처럼 보이도록 만들 수 있음**
    
    → 백도어
    
- NLP 모델도 적대적 입력에 취약하나 특성상 입력이 이산구조이기 때문에 공격 방법이 다름
- 이러한 적대적 노이즈 기반 공격은 전통적인 FL에서는 흔히 사용되진 않았지만, **서버가 아이템을 제어할 수 있는 IFL 환경에서는 매우 효과적**
    - 서버가 사용자에게 보여주는 아이템을 미세하게 조작하면, 이를 통해 gradient를 간접적으로 통제 가능함
        
        → Membership Inference Attack (MIA) 공격
        
        - 특정 데이터가 학습 데이터셋에 포함되어 있었는지를 판별하려는 공격
        - 사용자의 상호작용 여부를 추론하는데 활용가능
            
            ⇒ 역추론 공격
            

## B. 연합학습(FL)에서의 프라이버시 방어 기법

### 1) 차등 프라이버시 (Differential Privacy, DP)

- 형식적으로(Formally) 어떤 무작위화된 메커니즘 $M: X→Z$가 $(\epsilon,\delta)$-차등 프라이버시를 만족한다는것은, 서로 단 하나의 데이터 항목만 다른 두 데이터메이스 $x,x' \in X$에 대해 모든 출력집합 $S⊆Z$에 대해 다음의 불평등을 만족하는것을 의미한다
    
    $\mathbb{P}[M(x) \in S] \leq e^{\varepsilon} \mathbb{P}[M(x') \in S] + \delta$
    
    - $\epsilon \geq 0$: 프라이버시 예산(값이 작을수록 프라이버시 보장이 강해짐)
    - $\delta \in [0,1)$: 우발적 프라이버시 유출 확률
    - $M$: 사용자 디바이스에서의 모델 학습 과정이나 로컬 업데이트를 서버로 전송하기 전 집계 과정
    - 데이터셋 $x$와 $x'$이 거의 같을 때(ex. 1개만 다른 경우) 해당 두 데이터 셋을 가지고 만든 모델 M의 출력 분포가 구분되지 않음을 보장해야함
    - 해당 정의는 중항집중형 DP(Central DP)에 대한 것
        
        → 사용자가 제3의 신뢰된 기관이 자신의 로컬 업데이트를 수집, 집계, 비공개화하는 것을 
            신뢰한다고 가정함
        
        → 본 논문에서는 더 현실적인 모델인 **로컬 차등 프라이버시(LDP)**를 사용함
        
        - 사용자가 어떤 중앙기관도 신뢰하지 않는다는 전제
        - 자신의 모든 데이터를 스스로 비공개화함
        - 형식적으로 LDP는 위 수식이 모든 $x, x'$에서 성립되도록 요구함
        - LDP는 gradient inversion 공격에 효과적으로 대응 할 수 있으나 cost가 크다
        - 실용적인 LDP에서는 $\epsilon$값이 수백 단위어야 모델 성능을 확보할 수 있다
            
            → 이는 DP의 엄격함을 무너뜨리는 모순적인 상황임
            
        - 결론적으로 해당 trade-off의 균형을 맞추는 것은 여전히 난제로 남아 있음

### 2) 보안 집계 (Secure Aggregation, SA)

- **암호학적 기법을 활용**하여, 로컬 업데이트들을 집계(예: 합산)한 후에야 서버에 공유되도록 한다
- 서버가 각 사용자 개별 업데이트를 보지 못하고 오직 **집계된 결과**만 확인할 수 있게함
    
    → **Aggregation을 통한 프라이버시**: 서버가 개별 정보를 알 수 없도록 만듦
    
    → **Shuffling을 통한 프라이버시**: 서버가 업데이트와 사용자를 매칭하지 못하도록 함
    
    ⇒ 아무리 정보를 추론하더라도 임의의 특정 개인의 데이터로 특정하지 못하도록 함
    
    - 그러나 위 방법 또한 **모델 조작 공격**에 취할 수 있다
        - 서버가 집계된 모델을 악의적으로 설계함으로써 aggretation에 영향을 받지 않더라도 개별 사용자 데이터를 추출할 수 있게 만드는 방식임
- 위를 방어하기 위해서는 SA를 **사용자 측에서의 노이즈 추가**와 결합하여 **분산형 차등 프라이버시(Distributed DP)**를 구현해야함
    
    → LDP 보다 더 작은 노이즈로도 프라이버시를 보장할 수 있음
    
    → DP를 유지하며 모델 성능을 보다 잘 유지할 수 있음
    

---

## C. 상호작용 기반 연합학습 (Interaction-based Federated Learning, IFL)

- 사용자들이 서버가 제공하는 아이템들과 상호작용하고 해당 데이터를 이용하여 로컬에서 학습을 수행하는 일종의 연합학습
- 아이템의 종류는 애플리케이션에 따라 달라진다
- 기존 FL과의 차이
    - 서버가 사용자에게 어떤 아이템이 어떻게 제시되는지 통제할 수 있음
    - 보호되어야 할 주요 데이터는 **사용자의 상호작용 기록** 임
- 사용 예시
    - Federated Recommender Systems (연합 추천 시스템)
    - Federated Online Learning to Rank (연합 순위 학습 시스템)

### 1) 연합 추천 시스템 (Federated Recommender Systems, F-RS)

- 사용자가 관심 가질 만한 **상품, 뉴스, 콘텐츠 등을 탐색하도록 돕는 기술**
- 일반적으로 **사용자-아이템 간 상호작용**에 기반
    
    → 이러한 상호작용 정보는 **사용자의 민감한 속성** (예: 나이, 성별 등)**을 노출할 수 있으며** 
        이를 통해 사용자 특정이 가능할 수 있다.
    
- 초기이자 가장 영향력 있는 추천 알고리즘 중 하나는 **협업 필터링(Collaborative Filtering, CF)** 이다
    - CF: 유사한 행동, 취향을 가진 사용자들끼리 아이템을 추천해주는 방식
    - 행렬 분해(Matrix Factorization) 로 구현 가능
        - 사용자-아이템 상호작용 행렬을 다음으로 분해
            - 사용자 임베딩 행렬, 아이템 임베딩 행렬
        - 위를 통해 FCF는 아이템 행렬은 공개 파라미터로, 사용자 행렬은 비공개 **로컬 파라미터**로 유지 및 처리한다.
    - 위 개념은 다음과 같은 방식들로 확장 되었음
        - **FNCF** (Federated Neural Collaborative Filtering)
        - **FedGNN** (Federated Graph Neural Network for Recommendation)
    
    ⇒ 그러나 사용자 임베딩을 비공개로 한다고 해서 프라이버시가 유지되지는 않는다
    
    → 여러 방법으로 추론될 가능성이 존재(이를 논문에서 보임)
    

### 2) 연합 온라인 순위 학습 (Federated Online Learning to Rank, FOLTR)

- 정보 검색 시스템에서 **순위를 예측하는 모델을 학습하는 머신러닝**
- 추천 시스템이나 웹 검색 등에 적용됨
- 접근 방식
    - **Pointwise**: 각 아이템을 관련도 점수(label)와 비교
    - **Pairwise**: 두 아이템을 비교하여 어떤 것이 더 선호되는지를 학습
    - **Listwise**: 전체 순위 리스트를 하나의 단위로 보고 최적화
- 본 논문에서는 사용자 상호작용 기반으로 학습하는 FOLTR(Federated Online LTR)에 중점을 두었음
    - 전통적인 명시적 **명시적 라벨 기반 LTR (explicit relevance)** 과 달리 **사용자의 클릭, 스크롤 등과 같은 암묵적 피드백(implicit feedback)**을 이용함
- **Federated Pairwise Differentiable Gradient Descent (FPDGD)**
    - 기존의 **PDGD (Pairwise Differentiable Gradient Descent)**알고리즘을 FL 환경에 적용한 것
    - SOTA FOLTR기법보다 우수한 성능 순위를 보여준다고 주장함
    - 본 논문에서 다음과 같은 문제점 확인하였음
        - 사용된 라플라스 메커니즘은 중앙 DP만 만족하는 반면, 해당 논문에서 사용된 메커니즘은 LDP를 만족함
        - 저자들은 모델 가중치에 라플라스 메커니즘을 적용할 때 L1-norm이 아닌 L2-norm을 잘못 클리핑 했으며 이는 메커니즘의 요구사항에 어긋난다.
            
            
            | 비교 항목 | L1-norm | L2-norm |
            | --- | --- | --- |
            | 수식 | $\|x\|_1 = \sum_{i=1}^{n} |x_i|$ | $\|x\|_2 = \sqrt{ \sum_{i=1}^{n} x_i^2 }$ |
            | 거리 개념 | Manhattan 거리 | Euclidean 거리 |
            | 특성 | 희소성(sparse 해) 유도 | 부드럽고 균형잡힌 해 |
            | 사용 예 | Lasso, Laplace noise | Ridge, PCA, Gaussian noise |
            | 최적화에서의 경향 | 해가 **0에 가까운 변수**를 많이 만듬 | 변수 전체를 부드럽게 조절 |
            | 분포 관련 | Laplace 분포 ↔ L1 | Gaussian 분포 ↔ L2 |

### 3) IFL에 대한 공격

- 논문 작성시 IFL에서 사용자 상소작용 정보를 탈취하는 프라이버시 공격을 시도한 논문은 하나였다고 함
- IMIA(Interaction Membership Inference Attack)라는 기법 제안
    - **시뮬레이션된 상호작용에 대한 그래디언트를 활용하지 않는 휴리스틱 기반 탐색 방식**이다.
        
        **→ 추론 정확도는 낮았으며**, 성능이 좋지 않았다.
        
    - FRS에만 적용 가능하며 OLTR과 같은 다른 IFL 시나리오는 적용 불가능하였음

# 03. RAIFLE 개요

## A. 위협 모델 (Threat Model)

- 이론적으로 **Private Information Retrieval (PIR)**을 통해 사용자-아이템 매핑을 숨길 수 있지만 이는 높은 cost를 요구함
- 서버가 아이템의 feature를 조작할 수 있는 능력은 **서비스 품질 향상을 위한 실험이나 새로운 feature 구성 등의 사업적/운영적 목적**으로도 정당화될 수 있음

| 기호 | 설명 |
| --- | --- |
| $m$ | 아이템 수 |
| $n$ | 사용자 수 |
| $d$ | 아이템 feature 차원 수 |
| $p$ | 모델 파라미터 수 (보통 $p \geq d$) |
| $\mathcal{X}$ | 아이템의 학습 feature 행렬 ($\mathbb{R}^{m \times d})$ |
| $\hat{\mathcal{X}}$ | 사용자의 업데이트된 아이템 임베딩 |
| $\mathcal{I}$ | 사용자의 실제 상호작용 벡터 ($\mathbb{R}^m$) |
| $\mathcal{I}'$ | 서버가 재구성하려는 상호작용 벡터= 클라이언트 예측 벡터 |
| $\theta$ | 글로벌 모델 파라미터 ($\mathbb{R}^p$) |
| $\hat{\theta}$ | 사용자의 로컬 업데이트된 파라미터 |
| $f$ | 글로벌 모델 함수.  |
| $g$ | 로컬 학습 함수.  |
| $\mathcal{L}_{atk}$ | 공격에서 사용하는 손실 함수 |
| $\nabla_{\mathcal{I}'} g$ | $g$에 대한 $\mathcal{I}'$의 gradient ($m \times p$) |
| $\nabla^2_{\mathcal{I}'} g$ | $g$에 대한 $\mathcal{I}'$의 헤시안 (3차 텐서): $g$에 대한 $\mathcal{I}'$의 곡률  |
| $\nabla_{\mathcal{I}'} \mathcal{L}_{atk}$ | 손실에 대한 gradient ($m \times 1$) |
| $\nabla^2_{\mathcal{I}'} \mathcal{L}_{atk}$ | 손실에 대한 헤시안 ($m \times m$) |

## **B. 기본 재구성 프레임워크 (Basic Reconstruction Framework)**

- **서버 측 조작 없이** RAIFLE의 **상위 수준 접근 방식**을 **베이즈 관점(Bayesian perspective)**에서 제시
    - $f, \theta, u, X, \hat{\theta}$ 가 주어졌을 때
        
        → 사용자의 실제 상호작용 벡터 $\mathcal{I}$를 추정하고자 함
        
- 확률론적 관점에서 문제 정의
    
    $\underset{I'}{\arg\max} \; \Pr(I' \mid X, \theta, \hat{\theta})$
    
    → 서버가 $X, \theta, \hat{\theta}$를 관찰한 상황에서 어떤 상호작용 $\mathcal{I}'$이 가장 가능성이 높은가를 의미
    
    - ex)
        - 어떤 user가 해당 gradient를 유발했는가?
        - 어떤 input이 해당 업데이트를 유발했는가?
- 베이즈 정리 활용
    
    $\Pr(I' \mid X, \theta, \hat{\theta}) \propto \Pr(\hat{\theta} \mid X, \theta, I') \cdot \Pr(I' \mid X, \theta)$
    
    - 사후 확률∝가능도×사전 확률
    - **추론 대상**: $\mathcal{I}'$, 즉 어떤 은닉 정보나 보조 구조 (ex: 데이터 마스킹 패턴)
    - **관측된 것**: 추정된 파라미터 $\hat{\theta}$, 입력 데이터 $X$, 모델 파라미터 $\theta$
        
        ⇒ 이 때 $\mathcal{I}'$의 사후확률은 $\hat{\theta}$가 $X,\theta, \mathcal{I}'$ 하에서 나올 확률과 $I'$자체의 사전확률의 곱에 비례
        
    - 첫번째 항: 관찰한 $\hat{\theta}$가 특정 $\mathcal{I}'$에 의해 발생할 확률
    - 두번째 항: $\mathcal{I}'$에 대한 사전 확률($X$와 $\theta$만 보았을 때 판단한 $\mathcal{I}'$의 확률)
- MAP 추정 관점 (Maximum a Posteriori)
    - 위를 통해 해당 문제는 **최대 사후 확률(MAP)** 추정 문제로 변환됨
        - $\hat{\theta}$, $\mathcal{I}'$, $Pr(\mathcal{I}'|X,\theta)$는 실험에서 **균등 사전**을 사용함
            
            → $\Pr(\hat{\theta} \mid X, \theta, I')$를 최대화 하는데 집중함
            
- 이를 통해 최적화 문제로 변환
    
    $\arg\min_{I'}\ \mathcal{L}_{\text{atk}}\left( \hat{\theta},\ g(X, \theta, \mathcal{I}') \right)$
    
    - $g(X,\theta,\mathcal{I}')$: 서버가 $\mathcal{I}'$를 사용해 생성한 로컬 업데이트 결과
    - $\mathcal{L}_{atk}$: 공격 손실 함수-$\hat{\theta}$와 $\mathcal{I}'$로부터 시뮬레이션된 업데이트간의 L2 거리
- 위 최적화 식에 대한 $\mathcal{I}'$에 대한 값을 찾는 방법
    - 결국에 IFL에서 데이터는 사용자의 상호작용 값이 모두 이산적임을 가정함(클릭, 비클릭, 평점 등)
        
        ⇒ 모든 $\mathcal{I}'$에 대한 조합을 **무차별 대입**하면 해결됨
        
        → 각각의 $\mathcal{I}'$를 생성하고 그 결과과 $\hat{\theta}$에 근접한 경우를 찾아내는 방식
        
    - 그러나 위 가정은 $|\mathcal{I}'|$가 커질 시 계산량이 기하급수적으로 커지며 이는 현실적으로 불가능함
        
        → gradient 기반 동작을 통해 최적화가 필요함
        
        → 학습 알고리즘 $g$가 $\mathcal{I}'$에 대해 미분 가능해야함
        
    - 위의 경우 **자동 미분 기법(Automatic Differentiation, Autodiff)**을 활용하여 $\nabla_{\mathcal{I}'} \mathcal{L}_{atk}$를 계산함
        - RAIFLE은 서버에서만 실행되므로 사용자는 기존 $g$를 그대로 사용하여도 무방함
        - 만약 $g$가 그래디언트 기반 학습 알고리즘 일 시, RAIFLE은 일종의 gradient matching 공격이 됨
    - 이를 위해 RAIFLE의 볼록성(Convexity) 조건이 충족되어야 함
        - $g$가 $\mathcal{I}'$에 대해 이차 미분 가능하고, 공격 손실 함수 $\mathcal{L}_{atk}$가 L2 손실일 때
        - 만약 $\nabla^2_{\mathcal{I}'} g=0$이라면 RAIFLE은 $\mathcal{I}'$에 대해 볼록 함수(convex function)이다
        - 증명
            - 손실함수 $\mathcal{L}_{\text{atk}} = \left\| \hat{\theta} - g(X, \theta, I') \right\|_2^2$의 그래디언트 계산
                
                $\nabla_{I'} \mathcal{L}_{\text{atk}} = -2 \cdot \nabla_{I'} g(X, \theta, I') \cdot \left( \hat{\theta} - g(X, \theta, I') \right)$
                
            - 위 식을 다시 한 번 미분해서 헤시안을 구할시 다음이 유도됨
                
                $\nabla^2_{I'} \mathcal{L}_{\text{atk}} = 2 \cdot \nabla_{I'} g(X, \theta, I') \cdot \nabla_{I'}^{T} g(X, \theta, I')$
                
    - 추가조건: 해의 유일성(strict convexity)
        - $\nabla_{\mathcal{I}'} g$의 rank가 $m$(아이템수) 라면 위 식은 양의 정부호 이다
            
            → 이 경우 RAIFLE은 엄밀히 볼록 하므로 유일한 해 $\mathcal{I}'$를 갖게 됨
            
    - 그러나 현실에서는 위 조건이 만족되지 않을 수 있음
        - 상호작용들이 서로 영향을 받는 경우(ex. pairwise ranking), 해당 조건이 깨짐
            
            → 최적해 $\mathcal{I}'$만을 사용하여 만드는 결과값이 아니기 때문
            
        - 이를 해결하기 위해선 $m$(아이템수)를 $d$(feature 차원 수)나 $p$(모델 파라미터 수)보다 작게 유지하거나 feature간의 다중곤상성을 제거해야함

## C. 적대적 데이터 조작 (Adversarial Data Manipulation, ADM)

- 기본적인 RAIFLE 프레임워크를 확장하여, **Adversarial Data Manipulation (ADM)**이라는 **새로운 공격 벡터**를 도입
- ADM에서는 **연합학습 서버(FL server)가 사용자에게 제시하는 아이템의 feature를 적극적으로 조작 함**
    
    → 상호작용 재구성 공격의 성공률을 높이는 방식임
    
- 기본적인 FL에서는 적용되지 않음, IFL에서만 사용 가능
- **fingerprinting**과 **noise injection**을 통해 구성됨

### 1) Fingerprinting

- 서버가 아이템의 feature를 수정
→ 학습 과정에서 **특정 모델 파라미터가 업데이트되거나 되지 않도록 결정적으로 유도**
    
    ⇒ **업데이트된 파라미터 자체가 일종의 신호 혹은 식별자 역할**을 하게 만들 수 있음
    
- $\theta_j$가 학습을 통해 0이 아닌 값으로 업데이트 되기 위해서는 입력값에 의미있는(non-trivaial)한 값을 가져야함
- 반대급부로 $F_{\theta_j}$에 있는 모든 feature 값들이 0이라면 모델 업데이트는 존재하지 않음($\nabla\theta_j = 0$)
    - 모든 $\nabla\theta_j$를 0이나 0에 가까운 값으로 설정
    - 특정 $\nabla\theta_j$값만 기존 값을 유지
        
        ⇒ 사용자의 입력(이산적)과 같은 값이 나올 때까지 무차별 대입
        

### 2) **Noise Injection (노이즈 삽입)**

- ADM 기법은 최상의 기법이 아닐 수 있음
    - 실행적 측면
        - 각 아이템이 어떤 feature이 할당되는지 설계해야함
        - 또 어떤 feature를 0으로 만들지 설계해야함
            
            ⇒ 복잡함!
            
    - 탐지 가능성
        - feature에 0 값이 많아지면 쉽게 탐지됨(이상 행동)
    - 성능
        - 너무 많은 feature를 0으로 만들면 모델 업데이트의 크기가 줄어들음
            
            → gradient matching 기반 재구성이 더 어려워질 수 있음
            
- 실험결과 **gradient 기반의 federated OLTR 알고리즘**에서, feature를 랜덤 노이즈(가우시안 노이즈, 균등 분포 노이즈)로 대체할 시 재구성 공격이 잘 작동함을 알 수 있었음
- 분석한 결과
    - **각 아이템의 feature가 고유해지므로**, 해당 아이템이 gradient에 미치는 영향이 **더 뚜렷하게 드러남**
        
        → **gradient 기반 재구성에 유리합니다.**
        
    - **신경망(Neural Networks)은 노이즈조차도 잘 학습하고 외워버릴 수 있음**
        
        → 랜덤 노이즈로 된 데이터도 잘 처리함.
        
- 이는 fingerprinting 에 비해 복잡한 설계가 필요하지 않으며 완전히 0으로 채우는 것보다 탐지되기 어렵다.

### 3) **간접 조작 (Indirect Manipulation)**

- 일부 시나리오에 **FL 서버가 아이템의 학습 feature 값을 자유롭게 수정할 수 없는 경우** 존재
- 직접적인 통제는 불가하나 서버는 아이템의 표현(representaion)을 변경함으로써 간접적으로 feature에 영향을 줄 수 있음
    - 아이템의 feature는 사용자 단말에서 **모든 참가자들이 동일하게 합의한 방식**으로 **로컬에서 추출됨**
    - 서버는 단지 **이미지 자체**만 사용자에게 제공 가능
    - 사용자는 해당 이미지를 통해 사전학습된 **컴퓨터 비전 모델**을 이용해 feature를 추출

⇒ 노이즈 인젝션 가능

- 이미지에 작은 변형(perturbation)을 주어 사용자에게서 추출한 feature가 특정 노이즈 벡터와 유사하게 최적화 가능
- 이미지 기반 순위 실험에서 기존의 CV 모델들이 이러한 모델조작에 매운 취약함을 알 수 있었음

## 알고리즘 요약

- 입력:
    - 학습 알고리즘 g
    - 글로벌 모델 파라미터 θ
    - 아이템 표현 X
- 출력:
    - 재구성된 사용자 상호작용 I′
- [1단계: ADM 단계]
    - 적절한 노이즈 분포를 탐색하여 결정
    - X를 조작하여 원하는 노이즈가 포함된 X′ 생성
- [2단계: FL 단계]
    - θ와 X′를 사용자에게 전달
    - 사용자는 X′로 로컬 학습 수행 → 업데이트된 파라미터 $\hat{\delta}$반환
- [3단계: 재구성 단계]
    - 무작위로 초기화된 I′ 설정
    - 다음을 반복:
        - θ′ ← g(X′, θ, I′)
        - ∇I′ ← θ̂와 θ′ 사이의 손실을 I′에 대해 자동미분
        - I′를 ∇I′ 방향으로 업데이트
    - 반복 종료 시점에 최종 I′ 반환

# 04. 구현 세부 사항 (Implementation Details)

## A. 상호작용(interactions)에 대한 미분 가능성 확보

- 보통 추천 시스템(RS)이나 순위 학습(OLTR)에서는 **사용자 상호작용을 이산적(discrete) 값**으로 처리 됨
    
    → 이러한 값들은 대부분 **비미분 가능(non-differentiable)** 함
    
    → 미분 가능하게 만드는 전처리 과정이 필요
    
    → 학습알고리즘 $g$를 다음과 같이 수정
    
    - g에서 사용하는 **최적화 알고리즘이 미분 가능**해야 함
    - 이산적인 상호작용 값을 **연속적인 “정도(degree)” 값**으로 간주해야 함
    - **비미분적인 수식이나 함수는 미분 가능한 함수로 교체**해야 함
- **대표적인 RS/OLTR 학습 방식**별로 수정 방법을 아래와 같이 제시
    - Pointwise 방식
        - 예: 클릭 여부를 0-1로 분류하는 이진 분류 모델
        - 문제가 되는 경우: **0-1 손실 함수**는 미분 불가
        - 해결 방법: **L2 손실 함수**(예: 제곱 오차)로 교체
            
            → $\nabla^2_{\mathcal{I}'} g=0$
            
            → convex 보장됨
            
    - Pairwise 방식
        - 아이템 간 선호도 차이를 기반으로 학습
        - 기존 방식: 클릭-비클릭 쌍만 고려
        - 개선 방법: 선호도 차이를 기반으로 **가중치를 부여한 쌍(pair)** 전체에 대해 손실 계산
        - 결과: 1차 미분은 가능하나 상호작용 연관성에 의해 $\nabla^2_{\mathcal{I}'} g≠0$ 의 가능성 존재
            
            → convex 보장이 어려움
            
    - Listwise 방식
        - 전체 순위 리스트를 통째로 보고 손실 계산
        - 다양한 리스트 기반 손실 함수들이 존재
        - 일부는 상호작용에 대해 자연스럽게 미분 가능하지만,
        - 대부분은 수식을 다시 정의하지 않으면
            
            → **미분 가능 여부가 명확하지 않음**
            
        - 게다가 **연합학습 기반 listwise 알고리즘 연구는 매우 부족**
            
            → 따라서 이 부분은 **향후 연구 과제로 남김**
            

## B. 최적화 알고리즘 및 손실 함수

- 기존의 **gradient inversion 공격** 관련 연구들에서는 종종 다음 조합을 사용하였음
    - **L2 손실 함수** + **L-BFGS 최적화 알고리즘**
    - 또는 **코사인 거리 손실 함수(cosine distance loss)** + **Adam 최적화 알고리즘**
- 본 실험의 손실함수
    - **L2 손실함수**
    - **L-BFGS, Adam**
- 둘 다 좋은 성능을 낼 수 있었음
- PyTorch의 L-BFGS가 일반적으로 더 빠르며, 다만 손실 크기에 따라 종료 조건을 잘 설정해줘야 함
    
    → **이미지 기반이 아닌 시나리오**: L-BFGS 사용 (튜닝 없이 잘 작동함)
    
    → **이미지 기반 시나리오**: Adam 사용 (튜닝 안 한 L-BFGS보다 더 좋은 성능)
    
- 손실함수 측면에서 L2 손실함수는 모든 시나리오에서 잘 작동함
    - L-BFGS 의 경우 로컬 FL에서 사용된 학습률에 따라 손실값을 scale up 할 가능성이 있음
        
        → 입력 gradient를 로컬 학습률로 나눔
        

## C. 노이즈 삽입 기반 ADM

- 노이즈 삽입 기법에 사용하는 노이즈 분포의 특성은 재구성 공격의 성공률을 위해 적절히 설정ㅇ되어야함
- 분포 설정 방법
    - 연합학습(FL) 서버는 **자신의 데이터와 가짜 상호작용(faked interactions)**을 이용해 공격을 시뮬레이션, 효과적인 분포를 탐색함
    - 그리드 서치를 활용해 다음과 같은 결과 나옴
        - 테이블 기반 LTR: 평균 0, 표준편차 0.1의 가우시안 노이즈
        - 이미지 기반 LTR: 평균 0, 표준편차 4.0의 가우시안 노이즈
- Partitioned Noise Injection (노이즈 분할 삽입 기법)
    
    ![image.png](RAIFLE%20Reconstruction%20Attacks%20on%20Interaction-based/image.png)
    
    - 노이즈 벡터를 두개로 나누어 서로 다른 목표벡터 생성
        - 앞 절반을 0으로 설정 / 뒷 절반을 0으로 설정
    - 이렇게 **노이즈를 분할하여 삽입시** 장점
        - 단일 노이즈 벡터만 사용할 때보다 손실을 **더 효과적으로 줄일 수 있음**
            
            → 사용자가 어떤 이미지를 사용했는지, 어떤 feature gradient가 업데이트 되었는지 확인 가능
            
        - 추출된 feature의 수가 많아 최적화가 어려운 경우에도 **학습이 더 안정적으로 이루어짐**

## D. 소프트웨어

- Pytorch
- **DP 적용**을 위해 IBM의 **Diffprivlib Python 라이브러리** 사용
    - 프라이버시 예산 $\epsilon>1$일때 사용 가능한 **Analytical Gaussian 메커니즘 지원**
- **적대적 이미지 조작**(Adversarial Perturbation Attacks)을 위해 **Foolbox 라이브러리** 사용
- **미분 가능한 최적화기**는 **Torchopt 라이브러리** 사용

# 05 ~ 06. 실험 setup&결과

## 실험 설정

1. **연합 추천 시스템 (Federated RS)**
    - **협업 필터링 기반 추천(collaborative filtering)** 알고리즘인 **FNCF**에 집중
    - 사용자마다 개인의 사용자 임베딩 존재, 해당 값은서버에 공유되지 않음
    - 개인 임배딩과 서버가 알고있는 공용 임베딩을 통해 추천 점수 계산
        - 사용자는 $\hat{\theta}$, $\hat{X}$ 서버에 전송
        - 각 차원은 64차원
        - 3층 신경망 FL 모델 사용(128→64→32), ReLU
        - Adam 옵티마이져, 학습률 0.001, 에폭 20
    - 데이터셋
        
        
        | 데이터셋 | 사용자 수 | 아이템 수 | 사용자당 평균 상호작용 수 |
        | --- | --- | --- | --- |
        | MovieLens-100K [27] | 943 | 1,682 | 106.0 |
        | Steam-200K [69] | 12,393 | 5,155 | 10.4 |
        - 각 사용자의 **비상호작용 샘플을 상호작용의 4배 비율**로 무작위 샘플링함
    - 공격
        - NCF는 **개인 사용자 임베딩**과 **공용 아이템 임베딩**을 동시에 사용
            
            → 사용자 상호작용과 개인 임베딩을 동시에 최적화(joint optimization)함
            
            → 모델 파라미터 손실과 아이템 임베딩 손실의 합으로써 최적화함
            
        - ADM은 해당 시나이로에서 사용 X
            
            → 사용자가 상호작용한 아이템마다 임베딩을 서버에 전달하기 때문에, 
                **사실상 완벽에 가까운 상호작용 재구성이 가능** 하기 때문
            
2. **비이미지 기반 연합 순위 학습 (Federated OLTR)**
    - FPDGD 알고리즘을 타깃으로 함
        
        → **Pairwise(쌍 비교)** 기반의 순위 학습(OLTR) 방법
        
    - 연합학습 서버는 훈련 feature를 사용자에게 직접 공유
    - 사용자는 다중 배치 stochastic gradient descent (SGD)로 학습 수행
        - SGD는 하나의 쿼리와 연관된 아이템들로 구성됨
    - 데이터 셋
        
        
        | 데이터셋 | 특성 수 | 질의 수 | 질의당 평균 아이템 수 |
        | --- | --- | --- | --- |
        | MQ2008 (LETOR 4.0) | 46 | 471 | 20.4 |
        | MQ2007 (LETOR 4.0) | 46 | 1017 | 41.5 |
        | MSLR-WEB10K (MSLR) | 136 | 6000 | 120.5 |
    - 공격
        - **RAIFLE + Noise Injection 기반 ADM**을 사용
        - **서버는 모든 학습 feature를 랜덤 노이즈로 교체**:
            - 가우시안 분포 (평균 0.0, 표준편차 0.1)
        - FPDGD를 상호작용에 대해 미분 가능하게 만들기 위하여 
        $I(1−I^T)$ 형태의 **가중치 행렬(weight matrix)** 사용
3. **이미지 기반 연합 순위 학습 (Federated OLTR with images)**
    - 이미지 순위(rank) 시나리오
        
        **→ FL 서버는 사용자에게 이미지를 전송, 사용자는 이를 이분법으로 평가**
        
    - 학습 절차
        - 먼저 사용자는 **사전학습된 객체 분류 모델**로부터 이미지의 feature를 추출하고,
        - 그 feature를 이용해 **선형 또는 신경망 기반 랭킹 모델**을 사용하여
        - **pointwise ranking loss**를 최소화하는 방향으로 **5 에폭 동안 gradient descent**를 수행합니다.
    - 위 상황들과의 비교
        - 서버가 **더 이상 feature를 직접 제어할 수 없음**
        - **이미지 조작은 사람이 눈치채지 못할 정도로 미묘해야 함**
    - ImageNet 사전학습 CV 모델 사용
        
        
        | 모델 | 파라미터 수 | 추출된 feature 차원 |
        | --- | --- | --- |
        | ResNet18 | 1,170만개 | 512 |
        | RegNet Y 800MF | 640만개 | 784 |
        | DenseNet121 | 800만개 | 1,024 |
        | MNasNet 1.3 | 630만개 | 1,280 |
    - 데이터셋
        - **ImageNet-1K (2012)** 검증 셋
        → 총 50,000개의 이미지, 1,000개 클래스에 균등 분포
        - 전처리
            - PyTorch의 vision 모델에 맞춰
                
                → **224×224**로 resize + 중앙 crop
                
                → **ImageNet 표준 정규화(normalization)** 적용
                
    - 공격
        - 각 CV 모델에 대해 노이즈 분할 삽입 기법 적용
        - ADM 수행후 다음과 같이 후처리
            - ImageNet 정규화를 **되돌림(undo)**
            - 픽셀 값을 8-bit 정수(uint8)로 변환
            - **PNG 형식으로 저장** (약 147KB)

## 실험 결과

- 요약
    - 연합 추천 시스템(Federated RS): **IMIA**보다 뛰어남
    - 연합 순위 학습(Federated OLTR): **기존 gradient inversion**보다 뛰어남
    - 대부분의 경우 AUC **0.8 ~ 1.0** 달성
    - **feature를 직접 제어할 수 없는 경우** (예: 이미지 기반 OLTR)에서도 RAIFLE은 여전히 **우수한 성능**
    - **아이템 수가 feature 수보다 많아질수록**, RAIFLE은 **더 좋은 확장성(scalability)**을 보임
    - **모델 파라미터 수가 증가할수록**, RAIFLE은 **이를 잘 활용하여 성능을 높일 수 있음**

## A. Federated RS 결과

![image.png](RAIFLE%20Reconstruction%20Attacks%20on%20Interaction-based/image%201.png)

- 거의 완벽한 복구율을 보임

![image.png](RAIFLE%20Reconstruction%20Attacks%20on%20Interaction-based/image%202.png)

- RAIFLE은 방어가 적용되더라도 **IMIA보다 훨씬 높은 F1 성능** 유지

## B. Federated OLTR (비이미지) 결과

![image.png](RAIFLE%20Reconstruction%20Attacks%20on%20Interaction-based/image%203.png)

- RAIFLE은 **모든 조건에서 기존 gradient inversion 대비 AUC가 크게 우수**
- 특히 **Neural 모델에서 파라미터 수가 많을수록 RAIFLE 성능 더 좋아짐**
- **ADM이 없는 경우**는 거의 랜덤과 비슷한 성능이 나오는 경우도 있음

## **Federated OLTR (이미지 기반) 결과**

![image.png](RAIFLE%20Reconstruction%20Attacks%20on%20Interaction-based/image%204.png)

- 거의 모든 조건에서 기존 기법들(FGSM, Vanilla inversion)보다 우수
- Linear 랭커에서는 아주 근소한 차이 (0.02 AUC 이하)
- 전체적으로 재구성이 더 어려워지지만, RAIFLE은 **가장 덜 영향을 받음**

# 08. RAIFLE 분석 및 논의 요약

## A. FL 성능에 미치는 영향 (Utility Trade-off)

- RAIFLE 공격 자체는 FL 모델 학습에 직접 영향을 주지 않음
- **ADM(Adversarial Data Manipulation)** 은 사용자 데이터를 조작하므로, FL 모델 성능에 악영향 가능
    - 타겟 사용자만 제외하거나 일부 라운드에서만 공격을 실행하여 영향 최소화

## B. 서버 권한이 제한된 경우 (Constrained Server)

- 서버가 **모든 feature를 조작할 수 없는 경우**
    - 50%, 75%만 조작한 실험에서도 공격 성능 감소 관찰됨
    - 특히 **MSLR-WEB10K에서는 50% 조작 시 거의 무작위 수준**
- feature 수가 많아질수록 공격 성능은 감소함

## C. 계산 및 저장 비용 (Overhead)

- 이미지 기반 OLTR 시나리오에서만 고비용
    - 단 이미지 조작은 재사용 가능
        
        → 공격 수행 비용은 낮음
        

### D. 모델 조작 및 다른 공격과의 차이점

| 구분 | 모델 조작 | RAIFLE/ADM |
| --- | --- | --- |
| 기법 요구 | ReLU, CNN 등 특정 구조 | 모델 구조 제약 없음 |
| 목표 | 특정 gradient 유도 | 사용자 상호작용 복원 |
| 적용 한계 | 합의 기반 협력 구조에서는 어려움 | FL 내 서버의 권한 이용 가능 |
- **RAIFLE은 기존 공격 기법(gradient inversion, backdoor 등)과 유사점이 있지만**,
IFL만의 상호작용 기반 구조를 악용하는 새로운 유형의 공격
- 모델에 poisoning이나 backdoor 과 같은 직접적인 위협이 아닌 사용자 정보(privacy)를 추출함

## E. 한계 및 미래 연구 방향

- **현 제한점**:
    - ADM은 수치형 feature에만 적용 가능
    - 자연어 텍스트 등 비연속 표현에는 미적용
    - 사용자 상호작용도 differentiable해야 함
- **향후 확장 방향**:
    - 텍스트, 멀티모달 아이템에 대한 ADM 개발
    - 모델 조작 + 데이터 조작의 결합 가능성 탐색
    - **최적 노이즈 설계 자동화** 연구
    - **은밀한 조작 (조작 예산 제한)** 아래에서도 높은 복원 성능 유지 가능성 탐색

# 09. 결론

- 본 연구는 **Interaction-Based Federated Learning (IFL)** 환경에서의 **사용자 상호작용 복원 공격(reconstruction attack)** 위협을 규명함
- **추천 시스템(RS)**과 **온라인 랭킹 학습(OLTR)** 시나리오에서 공격 가능성을 탐구
- RAIFLE
    - IFL 서버가 보유한 **아이템 제어 권한**을 악용해 **Adversarial Data Manipulation (ADM)**을 수행하는 공격 프레임워크 제안
    - 서버가 **사용자에게 제공하는 아이템을 조작**하여, 이후 얻은 모델 업데이트로부터 **사용자 상호작용을 역추론** 가능하게 함
- 실험 결과
    - 기존 공격기법들보다 우수한 복원 성능 달성
    - OLTR 시나리오에서 강력한 성능을 보임
- 결과 해석
    - **IFL 시스템 내 서버가 악의적일 경우**, 사용자 상호작용이 민감 정보로 유출될 수 있음.
    - 이는 **추천 시스템, 검색 엔진, 광고 플랫폼** 등 실제 서비스에 심각한 프라이버시 위협이 될 수 있음.
- 대응 방안
    - **Differential Privacy (DP)**
    - **Secure Aggregation (SA)**
    - **Manipulation Detection** 등 다양한 방어 기술 논의