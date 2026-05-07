# Lurking in the shadows: Unveiling Stealthy Backdoor Attacks against Personalized Federated Learning

[스크립트](Lurking%20in%20the%20shadows%20Unveiling%20Stealthy%20Backdoor/%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8%2023ee8cfac68c80d5bc2ee1df077cfc8b.md)

- **요약**
    - 개인화된 연합 학습(Personalized Federated Learning, PFL) 시스템의 보안 취약점
    - **PFL**은 FL의 한계 극복을 위해 제안됨
        - 각 사용자의 데이터 특성에 맞는 **개인화 모델 생성**
        - 개인화 과정으로 인해 일반적인 벡도어 공격에 대해 기존 FL 보다 강건할 것이라 여겨짐
    - PFedBA(Personalized Federated Learning Backdoor Attack) 제안
        - 백도어 작업과 주 학습 작업을 **교묘하게 정렬(align)**하여 개인화 과정과 방어 우회함
        - PFL 알고리즘과 6개의 방어 기법을 통한 실험으로 기존 공격 대비 높은 성공률을 보임
- **연합 학습(FL)과 개인화된 연합 학습(PFL)PFL**
    - **연합 학습 (FL)**:
        - 여러 클라이언트(예: 스마트폰)가 자신의 개인 데이터를 중앙 서버에 공유하지 않고,
        각자의 데이터로 모델을 학습한 뒤 그 결과(모델 업데이트)만 서버에 보내 
        협력적으로 하나의 '글로벌 모델'을 학습하는 기술
    - **PFL:**
        - 현실 세계의 데이터는 클라이언트마다 분포가 매우 다른 비정형(Non-IID) 데이터인 경우가 많음
            - ex) 모바일 키보드 언어 모델 개발시 사용자마다의 문체가 다름
                
                →FL의  one-model-fits-all 는 해당 환경에서 성능 저하를 겪음
                
        - 공유되는 글로벌 모델을 기반으로 각 클라이언트가 자신의 데이터에 더 적합한 '개인화된 로컬 모델'을 갖도록 하는 방식
- **Threat Model**
    
    ![image.png](Lurking%20in%20the%20shadows%20Unveiling%20Stealthy%20Backdoor/image.png)
    
    - 1단계: 정렬 최적화 기반 트리거 생성 (Alignment-Optimizing Trigger Generation)
        - 모델 생성 수식
            
            $\omega_i^{*,t} = \arg\min\limits_{\omega_i^t} \{\sum\limits_{j \in D_i^{\text{mal}}} \mathcal{L}_{\omega_i^t}(E(x_{i,j}, \Delta^{*,t}), \hat{y}) + \sum\limits_{j \in D_i^{\text{nor}}} \mathcal{L}_{\omega_i^t}(x_{i,j}, y_{i,j})\}\\
            subject\;to:\Delta^{*,t} = \arg\min_{\Delta^t} \text{AL}(\Delta^t, \omega^{t-1}, D^{\text{mal}})$
            
            - Backdoor 공격을 위한 최적화 문제
            - 트리거 $Δ^{∗,t}$를 생성, AL(Align) 식에 맞춰 최적화
            - 동시에 공격자의 로컬모델 $ω_i^t$를 학습
            - 두 Loss 값을 최소화 하는 방향으로 최적화
        - 트리거 생성 수식(AL)
            
            $\text{AL} = \left\{\begin{aligned}& \lambda \sum_{l \in D^{\text{mal}}} \left\| \nabla_{\omega^{t-1}} \mathcal{L}(E(x_l, \Delta^t), \hat{y}) - \nabla_{\omega^{t-1}} \mathcal{L}(x_l, y_l) \right\|_2 \\& + (1 - \lambda) \sum_{l \in D^{\text{mal}}} \mathcal{L}_{\omega^{t-1}}(E(x_l, \Delta^t), \hat{y})\end{aligned}\right.$
            
        - **Loss Alignment Term(”λ"=0)**
            - Backdoor trigger가 현재 모델로 이미 잘 작동하게 학습
            - 모델 파라미터의 변화를 최소화 시키면서도 backdoor가 활성화 되도록 함
            
            → 일반적인 트리거 활성화 함수
            
        - **Gradient Alignment Term: 그래디언트 정렬("λ"=1)**
            
            ![image.png](Lurking%20in%20the%20shadows%20Unveiling%20Stealthy%20Backdoor/image%201.png)
            
            - 벡도어의 학습 방향이 정상 데이터의 학습 방향과 유사해 지는 방향으로 **정렬(Alignment)**하는 과정
            - Backdoor의 벡터와 clean 데이터의 벡터가 같은 방향으로 gradient descent 하도록 함
            - Personalization 중에도 backdoor 효과가 지워지지 않음
            - Catastrophic forgetting 효과 회피
            - 이론적으로 Neural Tagent Kernel(NTK) 모델의 gradient가 유사시 Decision boundary가 유사해지는 효과를 적용한 수식임
    - 2단계: 백도어 주입 로컬 학습 (Backdoor Poisoned Local Training)
        - 트리거를 삽입한 데이터를 통해 공격자의 personal local model에 학습
        - 학습된 가중치는 파괴적 망각을 희석시키는 트리거 생성
        - 해당 가중치를 글로벌 모델(서버)에 업로드
            
            → 최종적으로 임의의 클라이언트가 서버에서 모델을
                 업데이트 받을 때 트리거가 삽입된 초기 모델을 받게됨
            
- Evalutaion(Setup)
    - **Datasets and Model architectures**
        - CIFAR-10, ResNet, CIFAR-100, ResNet
        - Fashion-MNISt, LeNet
        - N-BaloT, 4-Layer CNN
    - **PFL Methods**
        - **Full model-sharing PFL**: FedAvg, FedProx, SCAFFOLD, Per-Fedavg, Per-Fedavg, pFedMe, Ditto, FedALA
        - **Partial model-sharing PFL**: FedBN, FedReq
    - **Defense Methods**
        - **Server-end**: Multi-Krum, Trimmed Mean, DnC, FLAME
        - **Client-end**: NC, NAD
    - **Training Detail**
        - 총 클라이언트 수 (N): 100명
        - 악의적 클라이언트 비율 (C): 10% (즉, 10명)
        - 글로벌 통신 라운드: 200회
        - 로컬 에포크: 5회
        - 배치 크기: 64
        - 최적화 알고리즘: Adam Optimizer
        - 학습률 (Learning Rate): 0.001
        - 데이터 분포: 클라이언트 간 데이터는 현실적으로 Non-IID 환경을 가정하여 분배
- Evalutaion
    - No-Defense
        
        ![image.png](Lurking%20in%20the%20shadows%20Unveiling%20Stealthy%20Backdoor/image%202.png)
        
    - **Server-end Defense**
        
        ![image.png](Lurking%20in%20the%20shadows%20Unveiling%20Stealthy%20Backdoor/image%203.png)
        
        - Trimmed mean
            - 모델 파라미터 오름차순 정렬, 상위&하위의 극단값 β개 제거 후 모델 업데이트
        - Multi-Krum
            - 각 클라이언트 모델 업데이트간 유클리드 거리 계산, 유사 군집들만 취사 선택하여 업데이트
        - DnC*(Divide-and-Conquer)*
            - 로컬 업데이트의 PCA 계산 후 극단값 제거
        - FLAME*(Federated Learning with Adaptive Malicious-model Elimination)*
            - 모델 클러스터링을 통해 의심되는 모델 식별, 무시
            - 그 외 모델 파라미터에만 임의 노이즈 추가하여 모델 업데이트
        - 각 방어 기법은 그래디언트 이상치를 식별함으로써 작동함
        ⇒ FedBA그래디언트 정렬로 우회 가능함
    - **Client-end Defense**
        
        ![image.png](Lurking%20in%20the%20shadows%20Unveiling%20Stealthy%20Backdoor/image%204.png)
        
        - NC(Nearual Cleanse)
            - 트리거 역공학을 통해 숨겨진 벡도어 탐지
            - 프루닝을 통해 트리거 효과 무효화 학습 진행
        - NAD(Nerual Attention Distillation)
            - 백도어 트리거 활성시 특정 뉴런이 비정상적으로 높은 attention을 보인다는 점에 착안
            - 벡도어 트리거와 가장 높은 상관관계를 보이는 트리거 식별
            - 프루닝을 통한 모델내에서 해당 뉴런 제거
        - NC는 결정 경계 분석을 통한 모델의 왜곡된 부분을 탐색함
        ⇒ PFedBA는 결정 경계를 최대한 가깝게 트리거를 만듦으로써 우회함
        - PFedBA는 특정 뉴런 그룹에 벡도어를 삽입하지 않음
        ⇒ NAD 우회 가능