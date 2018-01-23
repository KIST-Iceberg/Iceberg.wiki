# Tech Report

## 해결하려는 문제
- 캐나다 동해안이나 북극해와 같은 표류하는 빙산가 많은 지역을 항해하는 선박에게 빙하는 사고 위험 요소로 뽑힘.  
 국제 에너지 회사인 *Statoil*과 캐나다 R&D연구소인 *C-CORE*는 ***위성 데이터**와 Computer Vision으로 빙산 감시 시스템을 구축한 상태.  
 최근 각광받는 **Deep learning(ex. CNN)을 적용해 감시된 대상이 선박인지 빙산인지 식별하는 시스템 구축**을 희망함.
 
    |기존 시스템 기술|제안 시스템 기술|
    |:---------:|:---------:|
    |Computer Vision|*Deep Learning(CNN)*|

##### *위성 데이터에는 **HH**(가로 전송/수신), **HV**(가로 전송, 세로 수신)의 두 채널 데이터와 해당 **이미지 입사각**이 있음.

## 해결한 방법

 문제를 처음 접했을 시 `[그림1]`과 같은 사진을 분류 하여야 했는데, 보이는 바와 같이 **노이즈가 많고 해상도가 작다고 판단**되어 **필터를 사용한 노이즈 캔슬링**, **Super-Resolution 모델을 이용한 해상도 증가**를 시도해 봄.

| |
|:---:|
|![그림1](https://user-images.githubusercontent.com/22551761/33949581-4d435cc4-e02a-11e7-9601-19f94de1b338.png)|
|[그림1] 원본 이미지의 Band_1, Band_2와 그 둘을 `\|Band_1\| * \|Band_2\|`로 합성 한 combined 채널|



## 결론
### 실험결과

### 배울점
1. CNN Customize보단 **데이터 전처리/가공이 중요** ➡️ 데이터 전처리 과정을 얼마나 거치냐에 따라 결과가 많이 달라짐.
2. Kernels, Discussion에 올라오는 Hot issue는 꼭 확인 ➡️ 여러 각도에서 문제 접근을 할 수 있음.
3. Deep Learning 기술보다 기존에 존재한 Computer Vision 기술이 더 좋은 결과를 낼 수 있음.
4. 예상 외의 오류 고려 (ex. tensorflow 오류로 인해 CNN 학습이 Stop)

### 향후 발전 방향
- 진행 중인 project(biomaterial관련)에 제작한 Deep Learning model(ex. SVM, Logistic Regression)들을 비교군으로 적용 가능.
- biomaterial관련 Kaggle competition에서 우수 성적을 기대.
- ABB나 타 회사의 moter status data에 맞는 데이터 전처리 및 Deep Learning 기술 적용 기대.