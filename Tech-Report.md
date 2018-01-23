# Tech Report

## 해결하고자 하는 문제

## 해결한 방법

 문제를 처음 접했을 시 `[그림1]`과 같은 사진을 분류 하여야 했는데, 보이는 바와 같이 **노이즈가 많고 해상도가 작다고 판단**되어 **필터를 사용한 노이즈 캔슬링**, **Super-Resolution 모델을 이용한 해상도 증가**를 시도해 봄.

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



## 실험결과, 배울점, 향후발전방향