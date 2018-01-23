# Tech Report

## 해결하고자 하는 문제
- 캐나다 동해안이나 북극해와 같은 표류하는 빙산가 많은 지역을 항해하는 선박에게 빙하는 사고 위험 요소로 뽑힘.  
- 국제 에너지 회사 *Statoil*과 캐나다 R&D연구소 *C-CORE*는 ***위성 데이터**와 Computer Vision으로   
빙산 감시 시스템을 구축한 상태.  
- 최근 각광받는 **Deep learning(ex. CNN)을 적용해 감시된 대상이 선박인지 빙산인지 식별하는 시스템 구축**을 희망함.

    |기존 시스템 기술|제안 시스템 기술|
    |:---------:|:---------:|
    |Computer Vision|*Deep Learning(CNN)*|

##### *위성 데이터에는 **HH**(가로 전송/수신), **HV**(가로 전송, 세로 수신)의 두 채널 데이터와 해당 **이미지 입사각**이 있음.

## 해결한 방법

 1. 문제를 처음 접했을 시 `[그림1]`과 같은 사진을 분류 하여야 했는데, 보이는 바와 같이 **노이즈가 많고 해상도가 작다고  
판단**되어 **필터를 사용한 노이즈 캔슬링**, **Super-Resolution 모델을 이용한 해상도 증가**를 시도해 봄.

|![그림1](https://user-images.githubusercontent.com/22551761/33949581-4d435cc4-e02a-11e7-9601-19f94de1b338.png)<br>**[그림1]**|
|:---:|
|원본 이미지의 Band_1, Band_2와 그 둘을 `\|Band_1\| * \|Band_2\|`로 합성 한 combined 채널|

| ![그림2](https://user-images.githubusercontent.com/22551761/33949654-81ad7864-e02a-11e7-97ae-82a36637c904.png)<br>**[그림2]**|
|:---:|
| High filter와 Gamma Correction을 적용한 이미지|

| ![그림3](https://user-images.githubusercontent.com/6357456/35267042-4c4a1086-0025-11e8-8142-378132412412.png)<br>**[그림3]**|
|:---:|
|Super-Resolution 모델|

> High-pass filter와 Gamma Correction은 효과가 있었으나, Super-Resolution 모델은 이미지가 커지기 때문에 학습시간이 오래걸리고 Deconv가 생각보다 학습이 잘 되지 않아 변경하기로함.


 2. **VGG16모델을 참고하여 간단한 CNN모델을 학습.**<br>High-pass 와 Gamma Correction을 적용한 데이터로 학습.<br>Learning Rate, Dropout을 0.1~0.3(keras), Activation Function을 ReLU, ELU, LeakyReLU, PReLU 등으로 바꾸면서 테스트함.

> Learning Rate는 cyclic LR, Dropout을 0.3으로, Activation을 ReLU로 했을 때 제일 좋은 결과가 나오나, Overfitting이 심함.


 3. **Kernel에 올라와 있는 글 중 다수 모델의 결과를 Ensemble 시키는 모델 적용.**<br>결과 데이터 또한 Kernel에 다수 있는것과 간단한 VGG16을 학습시켜 얻은 결과와 합침.

> Leader Board Score: 0.1418로 현재 최고 점수를 기록 중, 하지만 우리가 학습한 모델이 아닌 다른사람이 학습한 모델이 대부분이고 공개된 데이터이기 때문에 점수 인플레이션이 일어남.


4. **Inspectionv3을 참고하여 같은 복잡한 CNN모델을 구성함.** <br>

> Overfitting 문제를 해결할 수 없었음. L2 Regularization, Batch Normalization 등을 적용해 보기로 함.

5. Overfitting을 해결하기 위해 **L2 Regularization, Batch Normalization을 적용.**

> Overfitting이 어느정도 해결되었으나, 정확도는 여전히 높지 않음. L2는 Dropout을 사용하면 생략 가능.

6. **Data Augumentation**<br>Train 1604개 Test 약 8000개로 트레이닝 셋이 적음. Flip 및 Rotate로 Train Data를 늘림.

> Overfitting은 줄어들었으나, 학습시간이 오래걸리고 정확도가 낮음. Horizontal Flip만 사용해도 비슷한 결과를 얻음.

7. **Inc_Angle 데이터 활용**<br> 일부 데이터가 `na`로 없었기 때문에 사용하지 않고 있었는데 사용하면 정확도 향상된다는 discuss가 있어서 적용해봄.

> 어느정도 정확도 향상이 있음. Inc_Angle 뿐만 아니라, Band의 Max, Mean 값 또한 정확도 향상에 도움이 되는 것을 확인함.





8. **filter 변경** <br> Iceberg 논문 검색 중 Spekel(Lee) Filter를 사용하여 정확도가 올라간다는 실험결과를 보게되어 적용해봄.

> High-pass 및 Gamma Correction보다 실제로 학습이 빨리 되고, 정확도가 약간 향상됨. Overfitting도 줄어들음.

9. **Multi Model** <br> Single Model로는 한계가 있는 것 같아, CNN, DNN, SVM, Logistic Regression을 학습시켜 Ensemble 시키키로함.

> CNN, DNN은 어느정도 학습이 되나, SVM, Logistic Regression은 학습이 잘 되지 않고 Loss가 높아 Ensemble이 의미가 없음.

10. Keras에서 제공하는 **Pre-Trained Model을 Ensemble**하기로함.<br> InceptionV3, InceptionResNet, Xception, VGG19, VGG16 사용.

> InceptionResNetV2 는 Learder Board Score: 0.3527 을 기록하였으나, 나머지를 Ensemble하면 0.8~로 증가하여 제외함.

11. **Channel-wise Convolution Model** <br>이전까지는 3채널을 합쳐서 학습하였으나, 각각 학습하여 합치는 방식의 모델을 구현함.(*그림4는 다음장 참조*)


**Model Detail**

| Layer | Strides | Output Shape |
|---|---|---|
| Input | - | (-1, 75, 75, 3) |
|Reshape| - | (-1, 75, 75, 1) * 3 |
| Stam 1_*_1 | 1 | (-1, 75, 75, 32) |
| Stam 1_*_maxpool | 2 | (-1, 38, 38, 32) |
| Conv1_*_1 | 1 | (-1, 38, 38, 32) |
| Conv1_*_2 | 1 | (-1, 38, 38, 64) |
| Conv1_*_maxpool | 2 | (-1, 19, 19, 64) |
| Conv2_*_1 | 1 | (-1, 19, 19, 128) |
| Conv2_*_2 | 1 | (-1, 19, 19, 256) |
| Conv2_*_maxpool | 2 | (-1, 10, 10, 256) |
| Image_concat | - | (-1, 10, 10, 768) |
| Imcat_conv_1 | 1 | (-1, 10, 10, 768) |
| Imcat_conv_2 | 1 | (-1, 10, 10, 1024) |
| Imcat_conv_maxpool | 2 | (-1, 5, 5, 1024) |
| Avg_pool | 5 | (-1, 1, 1, 1024) |
| Reshape_and_add_data | - | (-1, 1029) |
| Dense1 | - | (-1, 512) |
| Output | - | (-1, 2) |

**모든 Convolution 연산의 Kernel_size는 3x3, padding은 'same'**  
**모든 Pooling 연산의 padding은 'same'**  

> Leader Board Score: 0.2379의 현제 단일 모델 최고성능을 보임. 그러나 순위권은 0.1초반대 이기 때문에 정확도 향상이 더욱 필요해보임.
> 현재 순위권은 모델의 예측결과 뿐 아니라 이미지를 보고 손으로 라벨링을 하여 Loss를 낮추는것으로 보임.


#### * 참고 : Channel-wise Convolution Model
| ![그림4](https://user-images.githubusercontent.com/6357456/35053146-a357f13e-fba9-11e7-9e7c-ec4f6ae85283.png)<br>**[그림4]**|
|:---:|
|Channel-wise Convolution Model|

## 결론
### 실험결과
- model의 깊이와 학습횟수가 클수록 좋은 결과가 나오는 건 아님.
- 기존 CNN 모델처럼 하나의 image분석이 아닌 각 image를 개별 분석하는게 제일 좋은 정확도를 보임.
- High-pass filter와 Gamma Correction보단 Speckle(Lee) filter라는 SAR Image의 noise filter가 더 좋은 성능을 보임.

### 배울점
1. CNN Customize보단 **데이터 전처리/가공이 중요** ➡️ 데이터 전처리 과정을 얼마나 거치냐에 따라 결과가 많이 달라짐.
2. Kernels, Discussion에 올라오는 Hot issue는 꼭 확인 ➡️ 여러 각도에서 문제 접근을 할 수 있음.
3. Deep Learning 기술보다 기존에 존재한 Computer Vision 기술이 더 좋은 결과를 낼 수 있음.
4. 예상 외의 오류 고려 (ex. tensorflow 오류로 인해 CNN 학습이 Stop)
5. train 단계의 결과가 test단계에서도 비슷하게 나오지 않을 수 있음.

### 향후 발전 방향
- 진행 중인 project(biomaterial관련)에 제작한 Deep Learning model(ex. SVM, Logistic Regression)들을 비교군으로 적용 가능.
- biomaterial관련 Kaggle competition에서 우수 성적을 기대.
- ABB나 타 회사의 moter status data에 맞는 데이터 전처리 및 Deep Learning 기술 적용 기대.
