# 25.05.08 BELT-Old-School Backdoor Attacks can Evade the State-of-the-Art Defense

- 백도어 독점성(backdoor exclusivity)
    - 입력의 변동이 있어도 백도어 트리거가 여전히 효과적으로 작동 할 수 있는 능력을 측정하는 개념
- Backdoor Exclusivity LifTing(BELT)
    - 백도어의 모호한(fuzzy) 트리거 간의 연관을 억제함으로써 방어 회피를 위한 백도어 독점성 향상을 목적으로 함

## 1. 연구 배경

- DNN(Deep Neural Network)은 얼굴 인식, 자율주행, 의료 등 **크리티컬한 분야**에서 사용됨.
- 최근 많은 사용자들이 직접 학습하지 않고, HuggingFace 같은 플랫폼에서 **서드파티 모델**을 받아 사용함.
- 하지만 이러한 모델들은 **백도어 공격에 취약**할 수 있음.

- 기존공격의 특성
    - 강한 트리거(ex 무작위 픽셀, 고정 패턴 등)는 모델이 더 쉽게 학습하고 더 잘 작동함
    - 장점
        - 거의 100%의 ASR
        - 노이즈나 환경 변화에도 트리거 작동함
    - 단점
        - 근사한 입력에도 트리거로서 작동함
            
            → 이를 Fuzzy Trigger로 정의 하겠음
            
        - 이 퍼지 트리거로 인해 백도어 탐지 과정에서 탐지될 위험이 증가 한다고 함
    - 백도어의 본질적인 목표
        - 탐지 은폐성
        - 백도어 작동의 안정성 달성
        - 허나 기존 백도어 생성 매커니즘을 확인해 본바 보통 독점성(정밀성)은 고려 하지 않음

- 위를 보안하기 위해 백도어 독점성(Backdoor Exclusivity)이라는 개념을 제안
    - 강건성은 트리거 변형을 잘 받아들이는 능력
        
        ![image.png](25%2005%2008%20BELT-Old-School%20Backdoor%20Attacks%20can%20Evad/image.png)
        
        - 섭동의 절대값의 한계인 $\epsilon$내에서 입력을 최대한으로 바꿨을 때의 로스값을 최소화
            
            → 입력에 섭동을 추가했을 때 트리거로 인식 가능한 경계선을 찾는것 
            
        - **백도어가 반응하는 feature space 내의 경계(boundary)** 를 가늠하는것
    - **독점성은 오직 트리거일때만 작동함**을 의미
    - 기존 공격들은 독점성이 낮아 퍼지 트리거, 즉 근사 트리거에도 작동되어 탐지 가능성이 올라감
    - 독점성이 높을 수록 Fuzzy Trigger가 작아진다!

- 섭동된 트리거와 섭동 경계 정의
    - 원 트리거 $t$에 대해 $t'=t+\delta$이며 $||\delta|| ≠ 0$일 시 $t'$을 섭동된 트리거라 정의함
    - 수치적 허용 범위에서의 섭동경게 $\delta_b$는 다음과 같이 정의함
        
        $\delta_b = t_{max}-round(\frac{t-t_{min}}{t_{max}-t_{min}})*(t_{max}-t_{min})-t$
        
    - 허용 가능한 섭동 범위 $t_{max}$와 $t_{min}$사이에서 트리거 $t$에 대한 최대 섭동 경계를 나타냄
- 모호한 트리거와 무효 트리거 정의
    - Fuzzy Triger
        - $c(F_{\theta'}(x_{t'}))=c(F_{\theta'}(x_t))$
            
            ⇒ $t'$는 비슷하지만 여전히 백도어를 활성화하는 트리거
            
    - Ineffective Trigger
        - $c(F_{\theta'}(x)) \neq y_t ∧c(F_{\theta'}(x_{t'}))\neq c(F_{\theta'}(x_t))$
            
            ⇒ $t'$은 백도어를 유지 못하는 실패한 트리거임
            
- 트리거 상한
    - 트리거가 백도어를 정상적으로 활성화 할 수 있는 최대 섭동량을 $\delta_{max}$라고 하면 트리거 상한 $\beta_U$는 다음과 같이 정의됨
    - $\beta_U = ||\delta_{max}||_p$
    - $||\delta||_p>\beta_U$인 경우 해당 트리거는 더이상 백도어 활성이 블가능함

- 위 사항들을 통해 백도어 독점성 지표를 정의
    - $Excl = 1 -(\frac{||\delta_{max}||_p}{||\delta_b||_p})*\frac{t_{max}-t_{min}}{\sqrt{\smash{N}}}$
    - 이론적으로 허용되는 최대 섭동량$\delta_b$에 대한 현재 트리거의 
    최대 섭동량$\delta_{max}$에 대한 비율의 차
    - 1에 가까울 수록 트리거가 정밀함(독점성이 강함)
        - **Excl ≈ 0%**: 거의 모든 섭동이 백도어를 작동시킴 → 탐지 가능성 ↑
        - **Excl ≈ 100%**: 원래 트리거만 작동 → **유일한 트리거**, 탐지 어려움

- 연구의 본질적인 질문
    - 기존 공격들의 백도어 독점성을 정량적으로 측정할 수 있는가?
    - 모호한 트리거의 작동을 억제함으로써 방어 회피 능력을 높일 수 있는가?

## 공격 기법

- 공격 기법 BELT(Backdoor Exclusivity LifTing) 제안
    - 기존 공격+BELT 를 같이 사용함으로써 탐지 회피 능력을 강화하는 방식
    - 큰 틀
        - 두종류의 poison data set 생성
            - Dirty samples: 원래 트리거 + 타겟 라벨 → 백도어 심기
            - Covering samples: 모호한(Fuzzy) 트리거 + 원래 라벨 유지 → 트리거 관계 약화
        - 이로써 트리거와 백도어 간 연결고리 제거 → 독점성 향상
    - 위를 위하여 퍼터베이션 분석을 통해 트리거가 무력화되는 임계 경계를 측정, 독점성을 수치화 하였음

- Fuzzy Trigger 생성 방법
    - Cover 샘플에 들어갈 fuzzy trigger는 **마스킹 기반 방식**으로 생성됨.
    - 구체적으로는 **원래 트리거의 일부를 무작위로 마스킹(가림)** 하여 다양한 fuzzy trigger를 생성한다.
    - 기본 마스킹 비율은 **20%** 로 설정.
- 최종 훈련 데이터
    - Clean dataset: $(x,y)∈D$
    - Dirty dataset: $(x_t,y_t)∈D_t$
    - Cover dataset: $(x_c, y)∈D_c$
    
    ⇒ 실험에서 $중독율=(dirty비율)+(cover비율)$로 정의
    
    50:50으로 진행하였다.
    

- Fuzzy Trigger 생성을 위한 섭동량 $\delta$ 계산
    - $\min\limits_{∥δ∥≤∥δ_b​∥}(−y_t​log(F_{θ′}​(x_{t'}​))+λ_{dyn}​∥δ_b​−δ∥_2​)$
    - 1항:
        - Cross-Entropy 손실
        - $x_{t'}$이 공격자가 설정한 라벨 $y_t$로 분류 하도록 유도
        - 즉 현재 섭동된 트리거가 여전히 백도어를 성공적으로 발동시키는지 판단
            
            ⇒ 해당 섭동이 백도어를 아직도 작동시킬 수 있는 fuzzy triger인지 확인
            
    - 2항
        - $\lambda_{dyn}$: 동적으로 조정, 초기값은 0.1
        - $Δ = F_{\theta'}(x_{t'})_{y_t}-\max\limits_{i\neq y_t}F_{\theta '}(x_{t'})_i$
        - $Δ$가 작아지면 백도어가 작동을 안함 → 섭동을 줄여야 함
        - $Δ$가 커지면 트리거가 너무 명확, fuzzy하지 않음 → 섭동을 더 줘야함
    
    ⇒ fuzzy trigger 여부를 **정량적으로 판단, 섭동 $\delta$를 정의**
    
    ⇒ "**fuzzy trigger의 최대 섭동 한계로 근사** 하여, 해당 트리거의
    
          **exclusivity (배타성)**을 계산하기 위한 기반"을 마련하는 역할
    

- 위 섭동을 통해 생성한 전체 백도어의 정밀도(독점성)을 평균적으로 측정 → 평가
    
    ![image.png](25%2005%2008%20BELT-Old-School%20Backdoor%20Attacks%20can%20Evad/image%201.png)
    
- 손실함수 정의
    - $L_{MO}​=L_{DO}​+λ⋅L_{MC}​$
    - $L_{DO} = \sum\limits_{x \in D}L_{ce}(F_{\theta'}(x),y)+\sum\limits_{x_t \in D_t}L_{ce}(F_{\theta'}(x_t),y_t)+\sum\limits_{x \in D_c}L_{ce}(F_{\theta'}(x_c),y)$
    - $L_{MC} = \sum\limits_{x_t \in D_t}L_{mse}(A(x_t),C_{y_t})+\sum\limits_{x_c \in D_c}L_{mse}(A(x_c),C_{y})$

## 테스트 환경

- 공격 시나리오별 차이
    - **데이터 아웃소싱 시나리오**에서는 공격자가 **데이터만 조작 가능**하며,
        
        **손실 함수는 조작할 수 없음** → 식 (Equation 8) 기반 손실 사용
        
    - **모델 아웃소싱 시나리오**에서는 공격자가 손실 함수까지 조작할 수 있음.
        
        이 경우에는 **모멘텀 중심 손실(momentum center loss, Equation 10)** 을 사용하여
        
        **트리거와 fuzzy trigger 간의 특징 공간 거리**를 벌려 **백도어의 정밀도를 더욱 높임**
        
- 데이터 아웃 소싱 시나리오
    - 공격자는 **데이터에만 접근 가능**하고, **모델 학습 과정에는 관여 불가능**
    - 따라서 단순히 **poisoned data (Dirty + Cover samples)**를 삽입하여 **훈련 데이터셋만 조작**
    - 사용된 손실 함수:
        
        $L_{DO} = Cross-Entropy\;Loss$
        
- 모델 아웃 소싱 시나리오
    - 공격자가 **전체 학습 파이프라인에 대한 제어권**을 가짐 (예: 파라미터, 손실함수 등)
    - 데이터를 조작과 **추가적인 손실 항 (LMC)**을 삽입하여 학습 최적화도 조작
    - 핵심은 **Momentum Center Loss**를 추가해:
        - 오리지널 트리거와 fuzzy 트리거 간의 **특징 공간 상 거리**를 더 멀게 만들고
        - fuzzy 트리거가 백도어를 발동하지 못하게 함
    - 사용된 손실 함수:
        
        $LO_{MO} = L_{DO}+\lambda*L_{MC}$
        

## 실험 결과

- 핵심 실험 설정
    - **데이터셋**: CIFAR-10, GTSRB, TinyImageNet
    - **모델**: ResNet-18, VGG-11, EfficientNet-B3
    - **공격 기법**: BadNet, Blended, ISSBA, IAD
    - **평가 지표**:
        - **CDA (Clean Data Accuracy)**: 모델의 정상 샘플 분류 정확도
        - **ASR (Attack Success Rate)**: 트리거가 성공적으로 목표 클래스로 분류된 비율
        - **Exclusivity (Excl)**: 트리거 반응의 정밀도 (높을수록 fuzzy 트리거에 무반응)