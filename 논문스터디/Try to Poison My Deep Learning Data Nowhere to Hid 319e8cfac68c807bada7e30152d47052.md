# Try to Poison My Deep Learning Data? Nowhere to Hide Your Trajectory Spectrum!

# Abstract

- DaaS 모델에서 상업적 제공업체인 데이터 큐레이터는 수많은 기여자로부터 데이터를 수집, 판매함 → 악의적인 기여자는 해당 상황에서 벡도어를 삽입할 수 있음
- 기존 포이즈닝 탐지의 한계
    - clean data에 의존, poisoning 비율, 트리거 타입, 벡도어 타입에 민감함
    - classification 작업에만 특화 되어 있음
- 포이즈닝 된 샘플의 학습 궤적(training trajectory)을 스펙트럼 도메인에서 분석
    
    → 정상 샘플과의 차이점 발견 → Tellatle 방법 제안
    
    - 단 한번의 과정으로 포이즈닝 샘플 탐지 및 정제(snitize) 할 수 있음
    - 어떠한 clean data도 필요치 않음
    - partial backdoor와 같은 더 어려운 공격 유형 커버 가능
    - 다양한 모달리티(이미지,오디오,텍스트)와 regresssion(비분류 작업)에도 효과적임
        
        → 최소 95.52% 이상의 탐지 정확도, 0..61% 이하의 FPR
        

# Introduction

- **data-centric AI (DCAI)** 라는 개념의 등장으로 데이터의 역할이 더욱 강조되고 있다
    - DCAI는 머신러닝에서 **모델 중심(model-centric)** 전략보다 **데이터 중심(data-centric)** 전략을 강조함
- 데이터의 양을 단순히 증가시키는 것보다 **데이터 품질을 개선하는 것이 대형 언어 모델의 성능에 더 큰 영향을 줄 수 있으며**, 데이터 양 증가의 효과는 점차 감소하는 경향을 보임
- 이러한 고품질 데이터를 확보하는 것은 쉽지 않음
    - 데이터 수집, annotation 작업에는 상당한 노동력,전문 지식, 비공개 접근 권한등이 필요함
        
        → 데이터 제공업체로부터 데이터를 구매하는것이 더 현실적
        
        → 클라이언트 단에서 정보 수집 동의를 통한 데이터 수집과 학습이 더 현실적이다.
        
- 이러한 데이터 생태계의 장점에도 불구하고, **수집된 데이터가 악의적으로 조작되거나 포이즈닝될 가능성**이 존재
    - **모델 무결성(model integrity)의 침해**이며, 특히 **모델에 백도어를 삽입** 당할 수 있음
- 방어 방법은 크게 세가지 범주로 나눠짐
    - **예방 또는 제거(prevention/removal) 방식**
        - **개별 데이터 샘플**, **전체 데이터셋**, 혹은 **모델 자체**에 대해 적용 가능
        → 높은 계산 비용 & 모델 성능 저하
    - **모델 기반 탐지(model-based detection)**
        - **모델 자체를 분석하는 방식**, 모델 개발자마다 **다양한 아키텍쳐 사용
        →** 데이터 큐레이터의 관점에서 비효율적 비현실적 접근임
            (목표는 오염된 데이터 식별이기 때문)
    - **데이터 기반 탐지(data-based detection)**
        - **추론 단계에서 수행**
            - **데이터 모달리티에 제한**을 받음
                - 이미지데이터에만 효과적이거나 이미지에만 적용 가능함
        - **학습 단계에서 수행**
            - **데이터 모달리티에 제한이 없음**
            - 데이터 아웃소싱 환경에 적합
            - 데이터셋 내부에서 포이즈닝 샘플을 식별하고 제거하는것을 목표로 함
            → 이를 위해 단 한번의 데이터 정제 과정을 수행하도록 함
            - 한계
                - 보관된 clean dataset에 의존적
                - ASSET 방법을 제외하고 poisoning rate에 민감함
                - ASSET을 제외하고 트리거 유형에 민감함
                    - SCAn: dynamic trigger에 취약
                    - Beatrix,CT: advanced clean-label-trigger에 취약(Narcissus)
                - 일부 방법들은 classification에만 적용 가능, 
                regression과 같은 비분류에는 적합하지 않음
- **데이터 정제(Data Cleansing)를 위한 요구사항**
    - **RM1: One-Time Cleansing (단일 수행 정제)**
        - 데이터 큐레이터는 **비용 효율성을 보장하기 위해 정제 과정을 단 한 번만 수행해야 함**
    - **RM2: Modality Agnostic (모달리티 독립성)**
        - 데이터 정제 방법은 **이미지에만 국한되지 않고 다양한 데이터 모달리티에 적용 가능해야 함**
    - RM3: Task Agnostic (작업 독립성)
        - 기존 방어 기법들은 주로 **classification 작업에 초점을 맞추고 있지만 비분류 작업에도 적용 가능해야함**
    - **RM4: Poisoning Rate Agnostic (포이즈닝 비율 독립성)**
        - **포이즈닝 비율에 관계없이 효과적이어야 한**
    - **RM5: Attack Agnostic (공격 독립성)**
        - **다양한 공격 전략을 처리**할 수 있을 만큼 **일반적**이어야 함
    - **RM6: No Clean Data Requirement (Clean 데이터 불필요)**
        - **clean dataset에 대한 접근 없이도 효과적으로 동작해야 함**
    
    ⇒ Telltale은 **위의 모든 요구사항을 만족하는 최초의 데이터 정제 방법
            →** 이를 위해 달성 과제를 세가지로 분할함
    
- Telltale Challenges
    - **1: Requirement 2 & 3 해결**
        - 기존 연구는 오염된 데이터셋으로 학습된 모델의 latent representation나 loss 값을 모니터링하는 practive learning 절차를 사용
        - Telltale은 poisoned sample이 남기는 tmporal information, 즉 손실 궤적 분석
        → begin sample의 loss trajectory와는 다름
            - benign sample → **main task**
            - poisoned sample → **backdoor task**
        - loss는 데이터 모달리티와 학습 작업에 독립적인 보편적인 지표 
        → 일반적으로 사용 가능
    - **2: Requirement 4 & 5 해결**
        - loss trajectory를 이용하여 **benign sample과 poisoned sample을 분리하는 것은 쉽지 않음**
            - benign과 poisoned sample의 loss trajectory가 크게 겹치기 때문
            - 노이즈 제거기법을 사용하더라도 거의 불가능
            
            ⇒ spectrum domain에서 더 쉽게 분리 될수 있음
            
        - Telltale: loss trajectory를 time domain에서 spectrum domain으로 변환
        - **모델이 수렴(convergence)한 이후에 trajectory 차이가 더 크게 나타난다는 사실**을 발견
        → 변환의 효과를 높이기 위해 **loss trajectory를 모델 수렴 이후 구간으로 자동으로 잘라(truncate)** 사용
        
        **⇒ poisoning rate 또는 공격 유형과 관계없이 poisoned sample을 분리**
        
    - **3: Requirement 6 해결**
        - clustering 기법 사용
            - 데이터셋이 poisoned 상태라면
                
                → **benign cluster + poisoned cluster** (2개의 cluster)
                
            - 데이터셋이 clean 상태라면
                
                → **1개의 cluster**
                
            
            ⇒ cluster 개수를 사전에 지정(이미 공격 당한지 알 수 있음→ 모순)
            
        - poisoned sample을 outlier로 처리할 수 있는 clustering 알고리즘이 필요
            
            → **DBSCAN**이 이러한 목적에 적합
            

# Insight

**A. Trajectory Sensitivity**

- **Telltale**은 **loss trajectory(손실 궤적)** 를 기준으로 **benign 샘플과 poisoned 샘플을 구별**
    
    → 데이터 모달리티나 작업 유형에 독립적(agnostic)임
    
- benign 샘플과 poisoned 샘플의 loss trajectory 사이에는 분명 차이가 존재하지만, **단순한 경험적 규칙(empirical rule)** 만으로 이를 구별하는 것은 효과적이지 않음
- **poisoned 샘플의 loss trajectory가 크게 변할 수 있으며**, 여러 요소에 여향을 받기 때문임
    - 벡도어 유형
    - 트리거 유형
    - 오염 정도
    
    ⇒ 다양한 요소에 의해 발생하는 **loss trajectory의 민감성(sensitivity)** 문제를 분석하고 완화하기 위해 **파일럿 실험(pilot study)** 을 수행
    
    - CIFAR10, ResNet18&VGG16
- 실험 결과
    
    ![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image.png)
    
    - 각각 **source-class-agnostic backdoor (universal backdoor), source-class-specific backdoor (partial backdoor)**를 의미함
    - universal backdoor는 항상 poisoned loss trajactory가 더 낮음
    - partial backdoor는 benign loss와 poisoned loss가 더 강하게 얽혀(entanlged)있음
        
        → benign loss 보다 더 높을 수 있음 → ABL의 가정을 깨트림 → ABL 방어 기법으로 탐지가 되지 않는 경우가 발생 가능
        
        *ABL 기법이란? backdoor sample이 학습 초기 단계에서 일반 샘플과 다른 loss dynamics를 가진다는 점을 이용하여 poisoned sample을 분리해 내는 기법, backdoor sample은 최적화를 통해 더 학습하기 쉽게 설계되어 초기 loss값이 benign sample보다 더 낮다는 가정 하에 설계된 방법임*
        
        - **모델 수렴 이전 (예: 50 epoch 이전)**
            
            → poisoned loss의 **epoch별 분산이 더 크다**
            
        - **모델 수렴 이후**
            
            → poisoned loss의 **분산이 더 작아진다**
            
    
    ![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%201.png)
    
    - dirty-label trigger 뿐만 아니라 optimization 기반 clean-label trigger 실험에서도 동일한 결과가 나옴

**B.** Disentanglement

- loss trajectory가 다양한 요인에 민감
    
    → 단순한 경험적 규칙을 사용하는것은 효과적이지 않음
    
- Li et al이 제안한 최근 연구 에서는 다음과 같은 접근 방식을 사용함
    - clean dataset을 사용하여 benign sample과 poisoned smaple 사이의 loss 차이를 인위적으로 확대 시킴
    
    ⇒  clean dataset 필요(DaaS 환경에서는 존재하지 않을 수 있음)
    
- clean dataset이 있더라고 CT, ASSET과 같은 기법들은 여전히 partial backdoor나 적응형 트리거에 취약하며, 높은 FPR을 보임

**Ineffective Intuition**

![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%202.png)

- benign 샘플과 poisoned 샘플의 loss trajectory는 **변동(fluctuation)과 평균(mean)**에서 차이를 보임
    
    → 전체 loss trajectory를 분석하면 구별 가능할 것이라는 직관
    
    → 직접 실험했을시,  universal backdoor와 **white-square trigger** 조합에서도 실패함(figure a. t-SNE를 통한 차원 축소 및 시각화-CIFAR10&VGG16)
    

**Dimension Reduction(차원 축소)**

- raw loss에 **노이즈가 많을 가능성**을 가정
    
    → **auto-encoder를 이용한 차원 축소(dimension reduction, 30축소)** 를 수행
    
- 목표는 **signal-to-noise ratio를 증가시키는 것**
    
    → figure b를 보다 싶이 효과는 거의 없었음
    

**Spectral Transformation(스펙트럼 변환)**

- loss trajectory는 **time-series signal과 유사**
- time-domain 신호를 spectrum-domain으로 변환시 신호간 차이가 더 뚜렸해짐
    
    **→ loss trajectory를 spectrum domain으로 변환, figure c**
    
- poisoned sample과 같은 경우 조밀한 영역(dense region)에 모여있고, benign 샘플과 명확히 분리된다
    
    → 그럼에도 분리 불가한 일부 영역이 있음
    

**Trajectory Truncation(궤적 절단)**

- 하나의 추가적인 실험적 관찰 사실
    
    ![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%203.png)
    
    > 모델이 **수렴(convergence)** 한 이후에는
    > 
    > 
    > benign sample과 poisoned sample의 **loss trajectory 차이가 더 커진다.**
    > 
    > → figure 6에서 확인 가능
    > 
- 기존과 동일한 설정 에서 실험 시행
    
    → trajectory truncation 이후의 loss trajectory를 보여줌
    
- truncation(절단)이 다음 세 가지 경우에 미치는 영향을 비교
    - raw loss: 5.d
    - dimension-reduced loss: 5.e
    - spectrum-transformed loss: 5.f
    1. full trajectory와 비교했을 때, truncated trajectory (Figure 5d,e)에서는 time domain에서도 poisoned sample이 더 밀집된 영역으로 이동한다.
    2. spectrum domain에서는 poisoned sample이 benign cluster와 완전히 분리된 영역에 위치한다.(full trajectory에서는 나타나지 않음(5c)

# Telltale

## A. Threat Model

- **Attacker**
    - DaaS 환경에서 공격자는 데이터를 제공하는 기여자로 가정
    - 해당 악성 기여자는 제공된 데이터를 poisoning 하는 악의적인 사용자임
    - **optimization 기반 clean-label trigger, partial backdoor**를 포함한 다양한 backdoor 유형 등의 공격 방식을 사용할 수 있음
    - 공격자는 공격 효과를 최대화 하면서도 poisoning rate를 낮게 유지하려고 함
    10%와  같이 높은 오염율을 가정하게 되면 낮은 오염데이터에 대해 강건하지 못함
    - 공격자는 모델학습 절차를 제어하지 못하며, 학습 세부정보를 알 지 못함을 가정
- **Defender**
    - 데이터 제공자, 기여자들로부터 수집된 데이터를 정제하는 책임을 가짐
    - **사용된 트리거나 벡도어 유형을 알지 못함**
    - 기본적으로 방어자는 **reserved clean dataset을 보유하지 않음**
    - 다양한 **데이터 모달리티**와 **비분류 작업**을 고려할 수 있음

## B. Design

![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%204.png)

1. **Trajectory Truncation**
    - 모델 학습이 **수렴(convergence)에 가까워지면 loss trajectory를 잘라낸다(truncate)**
        
        → benign smaple과 poisoned sample 사이의 loss trajectory 차이를 확인 할 수 있음
        
2. **Dimension Reduction**
    - 잘린 loss trajectory의 **차원을 auto-encoder를 이용하여 차원 축소**
        
        → 낮은 차원 공간에 임베딩 시키면 노이즈가 감소하고 이후 단계의 성능향상
        
    - loss trajectory는 **time-series signal**로 표현 될 수 있음
        
        → LSTM encoder 사용하여 차원 축소(lstm 자체가 연속시간 데이터 처리에 적합한 구조이기 때문에 사용)
        
        - **LSTM 기반 encoder-decoder 구조**를 사용하여 **classifier를 학습**
            
            → 데이터의 latent representation (z)를 학습함
            
    - 학습 완료시 encoder 부분만을 사용하여 truncated loss trajectory의 저차원 표현을 얻음
3. **Spectrum Transformation**
    - 차원 축소된 trajectory를 **spectrum domain으로 변환**
    - spectrum 변환은 **Fast Fourier Transform (FFT)** 을 사용하여 수행
        
        → benign sample과 poisoned sample 사이의 구별 가능성(discriminability)을 증가시키기 위해 사용
        
        ⇒ 변환 결과 Amplitude(진폭)와 Phase(위상)를 생성하게 됨
        
4. **Clustering**
    - benign 데이터와 poisoned 데이터는 **두 개의 다른 cluster**를 형성
    - **clustering 알고리즘**을 사용하여 오염 샘플 탐지 및 제거한다
    - **DBSCAN (Density-Based Spatial Clustering of Applications with Noise) 사용**
        - k-means와 같은 다른 clustering 방법 대신 선택
        - DBSCAN은 oulier와 anomaly data를 처리하는데 강력하기 때문
            
            → poisoned sample은 종종 **outlier처럼 행동**하기 때문에 이 특성이 중요
            
        - DBSCAN은 **cluster 개수를 사전에 지정할 필요가 없음**
            - 대부분의 데이터셋이 **clean 상태**이며, 오염 데이터셋은 드물기 때문
            - 만약 clustering 알고리즘이 항상 **2개의 cluster를 강제로 생성하도록 설계시 FPR이 매우 높아질 수 있음**

# EXPERIMENT

- 벤치마킹을 위해 이미지 데이터 모달리티에 초점을 맞췄음
- 오디오 및 텍스트 데이터 모달리티로 일반화 될 수 있음을 보임

## A. Setup

- Dataset: CIFAR10, Tiny-ImageNet-200
- Model: ResNet18
    - Telltale은 데이터 정제 프레임 워크이기 때문에 특정 모델 아키텍쳐에 의존X
    - ResNet18은 구조가 간결하고 학습 효율이 높기 때문에 loss trajectory 관찰이 쉬워 선택
    - 추가 연구는 7-G와 5-B1에 추가 제공
- Clustering parameters
    - DBSCAN용 파라미터(DBSCAN에서 권장하는 값 사용)
        - min_samples: core point로 간주되기 위해 필요한 **이웃 샘플 수** → 4
        - $\epsilon$: 이웃 영역의 반경 → 5
- Metric(평가 지표)
    - BA 공격 측정 지표
        - **Clean Data Accuracy (CDA)**
            - benign sample이 **backdoored 모델에서 올바르게 분류되는 비율**
                
                → clean 모델의 CDA와 유사해야함
                
        - **Attack Success Rate (ASR)**
            - trigger가 포함된 샘플이 공격자가 지정한 target label로 잘못 분류되는 비율
                
                → ASR이 높을수록 backdoor 공격이 성공적임을 의미
                
    - 탐지 성능 평가 지표
        - Detection Accuracy
            - poisoned sample을 정확히 식별한 비율
        - False Positive Rate (FPR)
            - benign sample을 poisoned sample로 잘못 판단한 비율

## B. Universal Backdoor

- **Dirty-Label Trigger**
    - poisoned sample에 trigger를 삽입하는 것 외에도 공격자는 종종 **poisoned sample의 label을 target label로 변경함**
        
        → **dirty-label trigger**라고 한다.
        
    - 반대로 공격자는 **clean-label trigger**를 사용할 수도 있음
        - 오염 샘플의 라벨은 그대로 유지하며, 트리거만 삽입함
            
            → 사람의 육안 검사를 회피할 수 있기에 더 은밀성이 높음
            
    - 본 연구에서는 SOTA clean-label trigger공격을 테스트하였음
        
        → ASSET을 제외한 타 방어기법에서 탐지하기 어려움
        
    - 실험 트리거 타입
        
        ![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%205.png)
        
        - BadNet: patch 트리거
        - Blend: 투명 이미지를 overlay(투명도 $\alpha = 0.1$)
        - WaNet: 패치 대신 이미지 전역구조를 왜곡하여 트리거 생성
        - ISSBA: 오토 인코더 기반 트리거 삽입(steganographic embedding)
    - 오염율 1%를 가정(wanet은 1%로는 asr이 낮기에 5%를 가정)
        
        ![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%206.png)
        
    - telltale 사전 학습
        - dataset: CIFAR10
        - model: ResNet18
        - training epoch: **120**
    - trajectory truncation은 다음 epoch부터 사용
        - BadNet: 93
        - Blend: 87
        - WaNet: 96
        - ISSBA: 96
        
        ![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%207.png)
        
    - backdoor task는 **main task에 영향을 주지 않음**
        
        ![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%208.png)
        
        - backdoored 모델의 **CDA ≈ clean 모델**경향을 보임
        - 실제 공격에서는 높은 rate 대신 낮은 rate를 사용하는것이 합리적임
    - rate별 탐지 결과
        
        ![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%209.png)
        
        - PR과 무관하게 ACC는 매우 높고 FPR이 매우 낮음
            
            → Telltale은 PR에 독립적임(in resnet, vgg)
            
- **Clean-label Trigger**
    - Narcissus기법 사용
        - semantic feature 기반 트리거이며 매우 낮은 pr에서도 작동
            
            → 탐지가 가장 어려운 기법으로 소개함
            
        - ASSET을 제외한 모든 방어 방법이 실패함
        - 공개된 소스코드로 재현
        - 공격 setup
            - dataset: **CIFAR10**
            - OOD dataset: **Tiny-ImageNet-200**
            - model: **ResNet18**
            - poisoning rate: **0.05%**
            - batch size: **4**
        - 공격 결과
            - CDA: 93.11%
            - ASR: 98.02%
    - Telltale
        - 378 에포크 이후 loss trajectory 사용
        - Det. ACC: 96%
        - FPR: 0.61%
    
    ⇒ universal backdoor 및 다양한 트리거 유형에 효과적으로 poisoned sample을 탐지
    
    ⇒ PR과 상관 없이 안정적으로 동작하며 FPR이 매우 낮음
    

## C. Partial Backdoor

- **partial**, 즉 **source-class specific backdoor**를 삽입한 poisoned sample을 탐지하는 것은 **universal backdoor를 탐지하는 것보다 훨씬 더 어려움**
- 우리의 평가에서는 **VGG16 모델**과 **CIFAR10 데이터셋**을 사용하며, **“airplane”을 source class**, **“automobile”을 target class**로 지정한다.
- poisoned sample은 전체 데이터셋의 **1%**를 차지하고, cover sample은 전체 데이터셋의 **2%**를 차지함(airplane이 아닌 class에서 무작위 선택)
    - trigger를 포함하고 있지만 원래의 label을 구대로 유지시킴
    
    ⇒ trigger가 포함된 샘플이 non-source class(즉, airplane이 아닌 클래스)에서 왔을 때 backdoor 효과 억제 ⇒ partial backdoor 구현
    
- epoch 수는 **120**이며, truncation된 trajectory는 **86 epoch부터 120 epoch까지사용**
- 공격 결과
    - CDA: 92.47%
    - ASR: 96.50%
- **non-source class에서 온 trigger-carrying sample이 target class로 오분류되는 비율**이 **2.29%였음**
- Telltale **탐지율: 97.35%, FPR:0.31%**
    
    ⇒ Telltale이 **거의 모든 poisoned sample을 효과적으로 탐지함**을 보여줌
    

⇒ Telltale은 **partial backdoor와 universal backdoor 모두에 대해 동일하게 효과적이다.** 
     또한 **trigger 유형에도 독립적**이므로, 기존 연구에는 없던 **일반성(generality)** 을 제공함

## D. Comparison

- 최신 방어 기법인 ASSET과 CT와 비교
    
    ![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%2010.png)
    
- **ASSET은 benign dataset에 적용될 경우 실용적이지 않은 수준의 FPR**을 보임

![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%2011.png)

- **ASSET은 partial backdoor에 대해서는 효과가 없음**
- **두 기법 모두 classification task에만 적용 가능**
- **ASSET과 CT는 모두 clean data subset에 접근 가능하다는 가정 하에서 동작한다는 것**
- 순수 데이터셋에 대한 FPR이 기존 공격들은 매우 높음
    
    ![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%2012.png)
    

⇒ Telltale은 **두 가지 최신 방법인 ASSET과 CT를 능가함,** 각 방법은 narcissus 트리거, partial backdoor, benign 데이터셋을 포함한 하나 이상의 시나리오를 처리하지 못함

## E. Tiny-ImageNet and ImageNet-1000

이전 실험에서는 CIFAR10을 사용하였다.

이제 평가를 **Tiny-ImageNet**과 **ImageNet-1000** 까지 확장한다.

- **Tiny-ImageNet**: 200개의 하위 클래스를 가진 ImageNet의 부분집합
    - setup
        - **universal backdoor**
        - **ResNet18**
        - **150 epoch 학습**
        - **BadNet / Blend trigger**
        - **poisoning rate = 1%**
    - trajectory truncation범위
        - badnet: 83
        - blend: 90
    - 공격 성능
        - **CDA: 67.21% / 67.51%**
        - **ASR: 99.79% / 99.33%**
    - 탐지 결과
        
        ![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%2013.png)
        
- **ImageNet-1000**: 1000개의 하위 클래스를 가진 ImageNet의 부분집합
    - **partial backdoor**와 **transfer learning**을 사용
    - 사전학습된 **ResNet18 가중치**를 기반으로
    - **30 epoch fine-tuning**
    - trajectory는 **17 epoch부터 끝까지** 사용
    - poisoning rate = **1%**
    - cover rate = **2%**
    - 공격 성능
        - **CDA: 65.15%**
        - **ASR: 100%**
    - non-source class에서 온 trigger-carrying sample이 target label로 잘못 인식될 확률
        
        → 14.13%
        
    - Telltale 탐지 ACC: 98.65%, FPR: 0.75%

⇒ 복잡한 데이터셋에서도 견고함

# 일반화 (GENERALIZATION)

![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%2014.png)

- 오디오
    - Dataset: Mini-Speech Commands, AudioMNIST 사용
    - trigger는 **오디오 명령에 기침 소리(coughing sound)를 섞어 넣음**
    - PR:3%&1%, target label: stop&0
    - 2-layer CNN, AudioNet
    - **150 epoch**와 **50 epoch**
    - 공격 결과
        - **CDA: 87.11% / 94.35%**
        - **ASR: 97.25% / 85.44%**
    - truncation: 104~/27~
    - 탐지 결과
        
        ![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%2015.png)
        
- 텍스트
    - IMDB movie review dataset, TREC text classification dataset
    - Text CNN → 문장 분류
    - 문장 끝에 오탈자 추가를 통한 trigger → 반대 감성으로 분류 되도록
    문장 앞에 ODo단어 추가 → target label: 0
    - PR: 3%
    - **50 epoch**와 **100 epoch**
    - 공격 성능
        - **CDA: 85.44% / 96.00%**
        - **ASR: 100% / 94.20%**
    - truncation: 36~50 / 75~100
    - 탐지 성능 **95.44%의 탐지 정확도, 0.38%의 FPR**
- 회귀 (Regression)
    - 연령 추정 회귀 작업 → appa real face dataset
    - ResNeXt50
    - **오른쪽 아래 모서리에 있는 흰색 사각형**이 trigger → label: 50
    - PR: 1%
    - 80 epoch
    - 공격 결과
        - ASR 100%, mse 4.42
    - truncation: 47~
        - acc 100%, FPR 0.04%

- transfer learning(전이 학습)에서의 detection
    - setup
        - dataset: **CIFAR10**
        - model: **VGG16**
        - dataset size: **5,000 samples**
        - training epoch: **30**
        - universal backdoor
        - poisoning rate: **5%**
            
            (5,000개 중 **250개 poisoned image**)
            
    - backdoored 모델 성능
        - **CDA: 92.59%**
        - **ASR: 98.70%**
    - Telltale 성능
        - **Detection Accuracy: 99.50%**
        - **FRR: 0.51%**

![image.png](Try%20to%20Poison%20My%20Deep%20Learning%20Data%20Nowhere%20to%20Hid/image%2016.png)

Backdoor