# SecureSplit: Mitigating Backdoor Attacks in Split Learning

# 0. Abstract

- SL은 참여자들이 서로 다른 특징 집합을 유지하면서 동일한 데이터셋을 공유할 수 있도록 함으로써 데이터 프라이버시를 보장하느 협력적 모델학습 프레임 워크임
    - 벡도어에 취약, 임베딩 조작을 통해 학습 모델 변조에 취약함
- 차원 변환 전략인 SecureSplit을 통해 정상 임베딩과 오염 임베딩간의 차이 강조 및 분리를 가능케함
    - 다수결 기반 투표방식을 사용하는 적응형 필터링 기법을 개발, 오염 임베딩을 제거함

# 1. Introduction

- SL은 VILLAIN 공격과 같은 label inference를 활용한 백도어에 취약
    - 대응 방법으론 비잔틴-robust **aggregation** 기법들이 있으나, 충분히 강건하지 못함
- **본 논문의 기여**
    - **Embedding Transformation (임베딩 변환)**
        - **임베딩 공간을 재구성**하여 정상/오염 임베딩 간 **차이를 확대**
        - 차원 축소 + 차원 확장을 결합하여 분리 가능성 증가
    - **Adaptive Majority-based Filtering (적응형 다수결 필터링)**
        - 다수의 정상 임베딩을 기준으로 **오염된 임베딩 탐지**
        - 분산(variance)에 따라 필터링 기준을 동적으로 조정

# 2. Preliminaries and Related Work

- **Split Learning 배경**
    - 생략
- **SL에서의 Backdoor 공격**
    - SL은 각 학습 라운드마다 클라이언트가 embedding을 서버에 전송하는 분산 학습 구조
    - 협력 구조와 빈번한 통신은 보안 취약점을 야기하며, SL은 백도어 공격에 취약함
        - top model을 조작, 특정 입력에 대해 공격자가 원하는 출력 생성을 목적으로 함
    - **데이터 수준의 공격**
        - 악의적인 클라이언트가 자신의 학습 데이터에 **트리거를 삽입하여 학습을 오염**시킴
    - **임베딩 수준의 공격**
        - 데이터가 아닌 **embedding 자체를 조작하여 backdoor 삽입**
        - ex. VILLAIN-label inference로 target class 확인, 임베딩에 트리거 삽입
- **SL에서의 Backdoor 방어 기법**
    - Byzantine-robust aggregation 기법을 적용
        - **Trimmed-mean:** 각 차원에서 **극단값 제거 후 평균 계산**
        - **HDBSCAN**: embedding을 **클러스터링하여 이상값 제거**
        
        ⇒ SL 특화 공격에 효과적이지 않음
        
    - 최신 방어 기법
        - **VFLIP**
            - 식별 + 정제 (identification + purification) 전략
            - 문제점:
                - false positive 높음
                - 정상 embedding도 제거되는 문제
        - **U-shaped SL 전용 방어(SafeSplit)**
            - 클라이언트가 순차적으로 학습하는 구조에서 사용
            - 일반 SL은 병렬 학습, U-shaped SL은 순차 학습으로 적용 불가함

![image.png](SecureSplit%20Mitigating%20Backdoor%20Attacks%20in%20Split%20L/image.png)

![image.png](SecureSplit%20Mitigating%20Backdoor%20Attacks%20in%20Split%20L/image%201.png)

# 3. Problem Statement

- **Threat model**
    - 공격자의 하나 이상의 악의적 클라이언트 제어를 가정
        - 로컬 데이터를 오염시키거나 전송하는 임베딩에 트리거 삽입하는 BA를 시도함
    - 제한된 라벨이 있는 보조 데이터에 접근할 수 있는 공격자를 가정함
    → 데이터의 라벨을 추론하고 정밀한 공격 설계 가능
    - 학습 데이터의 대부분이 정상 데이터라고 가정
- **Defender’s knowledge and goal**
    - 서버가 클라이언트의 데이터, 모델, 또는 공격 전략에 접근할 수 없고 오직 클라이언트로부터 전달된 embedding만을 받는 상황에서도, SL에서의 backdoor 공격에 대해 강건한 방어 기법을 설계

# 4. The SecureSplit Algorithm

- Overview
    - 임베딩 변환과 적응형 필터링을 통해 BA에 대한 강건성 향상을 목적으로 함
        - 임베딩 변환: 임베딩 공간을 재구성, 미묘한 차이를 증폭시킴
        - 적응형 필터링: 의심스러운 임베딩 제거, 오분류 줄이는 방향으로 동적 기준 조절
- **Embedding Transformation for Separation**
    - $𝑚$개의 학습 샘플로 구성된 데이터셋을 고려,
    전체 임베딩 집합을 다음과 같이 표현: $E=\{E_1, E_2,\dots,E_m\}$
    - 각 임베딩 $E_k(k=1,2,\dots, m)$는 $d$차원 벡터임($E\in R^{m\times d}$)
    - SL 환경에서 backdoor 공격은 악의적인 클라이언트의 embedding에 트리거를 삽입하여 그 표현을 변형시키는 것을 포함한다.
        - 𝑬는 정상 embedding($𝑬_{Ben}$)
        - 오염된 embedding($𝑬_{Poi}$)을 모두 포함할 수 있음
    - **UMAP(Uniform Manifold Approximation and Projection)** 사용하여 차원 축소
        - 알고리즘
            - 데이터 조건
                - 데이터는 **저차원 다양체(manifold)** 위에 존재한다
                - 그 다양체는 **국소적으로 균일한(metric space)** 구조를 가진다
                - 데이터의 구조는 **fuzzy topological structure**로 표현 가능하다
            - 파이프라인
                - k-NN 그래프 구성
                - Fuzzy Simplicial set생성
                - 저차원 임베딩 CE 최소화
        - $U \in R^{m\times d}_u$, $U = UMAP(E)$로 정의
        - $U = \{E-1, E_2, \dots, E_m\}$, $E_k$는 차원이 $d_u$인 공간 $R^d_u$에 존재함
        - 차원 축소의 이유
            - UMAP은 데이터의 국소적 기하 구조를 보존하도록 설계되어 있음
            → 원 공간에서의 각 임베딩간 위치관계가 유지됨
            - 차원을 줄임으로써 차이를 가리는 미묘한 노이즈 feature를 제거
            → 구조적 패턴 유지와 탐지 분리성 향상
    - UMAP 특성상 세부 정보 손실이 있을 수 있음
    → **PKT(Polynomial Kernel Transformation)**을 사용하여 차원 확장을 함
        - 고차 feature 간 상호작용을 활용하여 비선형 변환을 도입
        → 정상 임베딩과 오염 임베딩 간 분리 강화
        - 미세 거리차이를 증폭시켜 정상 임베딩에 대한 오탐을 줄임
        - 최종적으로 확장된 임베딩 $H \in R^{m\times d}$는 다음과 같이 정의됨
            - $H = PKT(U)$
            - $H = \{E-1, E_2, \dots, E_m\}$
    - **실증적 분석**
        
        ![image.png](SecureSplit%20Mitigating%20Backdoor%20Attacks%20in%20Split%20L/image%202.png)
        
        - CIFAR-10 데이터셋에서 실험을 수행, 100개씩 생성 정상 임베딩과의 평균거리 분리 비율 정의, $\text{Speration ratio}= \frac{D_{Poi}}{D_{Ben}}$
        - 최종적으로 차원축소후 확장을 통해 임베딩 구별을 가능케 함
- **Adaptive Majority-based Filtering**
    - 다수의 합의(majority consensus)와 일치하는 임베딩을 유지하는 다수 기반 필터링 메커니즘 설계
    - $H$에 포함된 모든 임베딩에 대해 좌표별 중앙값을 계산
        - $𝚲 = Median(𝑬̄₁, 𝑬̄₂, ..., 𝑬̄ₘ)$
        - $𝚲 \in R^d$
    - 임베딩 $\bar{E_k}$가 정상일 가능성이 있는지 $𝚲$와의 거리를 평가함
        - $||\bar{E_k}-𝚲||_2 ≤ R$
    - 개념적으로 $𝚲$는 초구의 중심적 역할을 하며, $R$이내에 있는 임베딩은 정상으로 판단함
        - 간단히 정리하자면, 트리거가 삽입된 임베딩의 개수가 더 작을것이라는 가정하에 미묘한 차이를 가지기에 중앙값을 기준으로 차이를 계산, 임의값 $R$ 보다 크다면 해당 임베딩은 벡도어가 삽입된 것으로 간주함
    - 𝑅을 결정하기 위해, 우리는 최소한 절반 이상의 embedding이 이 구 안에 포함되도록 설정한다. 이를 위해 다음과 같이 계산함
        - $𝑅 = min \{ 𝑅^′ |\;\; |\{ 𝑘 ∈ [𝑚] : ∥𝑬̄ₖ − 𝚲∥₂ ≤ 𝑅′ \}| ≥ 𝑚 / 2 \}$
        → 그럼에도 공격자가 절반이 아닌 극소수인 경우 위 가정시 FPR이 높아질 수 있음
            
            ⇒ 임베딩 분산 $\sigma$를 기반으로 $R$을 적응적으로 조정함
            
        - 𝜎가 작을 경우: 더 많은 정상 embedding을 포함하기 위해 𝑅을 더 크게 확장
        - 𝜎가 클 경우: 공격에 대한 강건성을 유지하기 위해 보수적으로 확장
            
            → $R_{adp}=(1+\frac{1}{a+\sigma})R$
            
    - 최종적으로 $||\bar{E_k}-𝚲||_2 ≤ R_{adp}$로 사용

# 5 Experimental Evaluation

- **Experimental Settings**
    - dataset: cifar-10, MNIST, CINIC-10, imageNette
    - 방어 방법
        - TrMean, MultiKrum, HDBSCAN, DP, MP, ANP, VFLIP
    - 데이터 가정: non-iid 설정
    - 오염 비율: 1%
- 타 방어 방법과 비교
    
    ![image.png](SecureSplit%20Mitigating%20Backdoor%20Attacks%20in%20Split%20L/image%203.png)
    
- pr 별 실험
    
    ![image.png](SecureSplit%20Mitigating%20Backdoor%20Attacks%20in%20Split%20L/image%204.png)
    
- 트리거 크기
    
    ![image.png](SecureSplit%20Mitigating%20Backdoor%20Attacks%20in%20Split%20L/image%205.png)
    
- UMAP 차원 축소 dim 별 실험
    
    ![image.png](SecureSplit%20Mitigating%20Backdoor%20Attacks%20in%20Split%20L/image%206.png)
    
- 임베딩 집계(기존 median) 방법 별 실험
    
    ![image.png](SecureSplit%20Mitigating%20Backdoor%20Attacks%20in%20Split%20L/image%207.png)
    
- 다양한 차원 축소 방법 별 실험
    
    ![image.png](SecureSplit%20Mitigating%20Backdoor%20Attacks%20in%20Split%20L/image%208.png)
    
- SafeSplit 과의 비교
    
    ![image.png](SecureSplit%20Mitigating%20Backdoor%20Attacks%20in%20Split%20L/image%209.png)