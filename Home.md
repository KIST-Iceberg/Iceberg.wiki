# SUMMARY

## 0. About Iceberg Challenge
**[Kaggle] Statoil/C-CORE Iceberg Classifier Challenge**  
[Ship or iceberg, can you decide from space?](https://www.kaggle.com/c/statoil-iceberg-classifier-challenge)

## 1. Development environment
| | Detail |
|:---:|---|
| OS | Linux 4.4.0-109-generic x86_64 , Ubuntu 14.04 |
| GPU | NVIDIA TITAN Xp |
| CPU | Intel(R) core(TM) i7-7700K @ 4.20GHz|
| Tool | Tensorflow(Main), keras by python3 |

## 2. Implement
### 1) Data processing 
:link: [data/process.py](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/data/process.py#L1)
#### Pre-processing (filter, etc)
##### Filter
- High-pass Filtering [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/data/process.py#L53)
- Lee(Speckle) Filter [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/data/process.py#L112)
- cor-diff filter (user custom) [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/data/process.py#L123)
##### Feature Scaling
- ~Decibel to Linear~
##### Correction
- Gamma Correction [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/data/process.py#L73)
#### Augmentation
##### Third Channel 
- Combine([HH]*[HV]) [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/data/process.py#L25)
- (HH + HV) / 2 
- -HH + -HV 
##### Transform
- Flip-Flop [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/data/process.py#L214)
- Rotation (30 degree) [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/data/process.py#L157)

### 2) Learning Models [:link:](Models)
#### Convolution Networks
- Super Resolution [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/models/CNN/model_sr.py#L1)
- Custom CNN [[code1]](https://github.com/KIST-Iceberg/Iceberg/tree/master/models/CNN) [[code2]](https://github.com/KIST-Iceberg/Iceberg/tree/master/models/CNN_quisutdeus7)
- pre-trained model [[code]](https://github.com/KIST-Iceberg/Iceberg/tree/master/models/pretrained)
- Channel-wise Convolution
#### Machine Learning
- SVM [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/master/models/SVM/model_svm.py)
- Logistic Regression [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/master/models/LogisticRegression/model_LogisR.py)
- FC Layer(DNN) [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/master/models/FC/model_FC.py)
- ~LGBM~
- and so on
#### Ensemble
- Ensemble model

## 3. Important point
> ***모델마다 다른 결과를 낼 수 있음으로 종합적인 결론을 내는것은 불가능***
- Activation Function에서 ReLU보다 ELU, LeakyReLU 등이 더 좋은 결과 도출 예상  
 :arrow_right: 예상과 달리 **ReLU가 여전히 좋은 결과**를 출력 [#4](KIST-Iceberg/Iceberg#4) [#5](KIST-Iceberg/Iceberg#5) 
- Learning rate를 학습하면서 변화([cyclical LR](https://github.com/bckenstler/CLR), [Exponential decay](https://www.tensorflow.org/versions/r0.12/api_docs/python/train/decaying_the_learning_rate))시키면 더 좋은 결과 도출 예상  
 :arrow_right: **fixed num(0.001)가 더 좋은 결과**를 출력 [#5](KIST-Iceberg/Iceberg#5)  
 :arrow_right_hook: 그러나 epoch 1000회 이상 낮은 LR로 학습시킬 경우 exponential decay 는 효과를 보임
- pre-Super resolution 적용으로 input data argument 적용  
 :arrow_right: input data 용량 증가로 배제함
- 기존 제공하는 데이터만으로는 log loss를 낮추기 힘듬   
:arrow_right: 3번째 channel을 기존 2가지 channel의 combine 결과로 두고 Augmentation #7  
:arrow_right: Rotate 와 Filp은 큰 영향이 없음  
- 배제하고 있던 is_iceberg angle data를 model의 마지막 FC layer에서 concate  
:arrow_right: accuracy가 증가함.
- model의 깊이와 학습횟수에 따라 overffiting 발생  
:arrow_right: 간단한 모델일 수록 초반에는 overfitting이 덜 발생하나 작은 차이가 중요한 문제 이기 때문에 정확도는 높지 않음.  
:arrow_right: 모든 체널은 하나의 이미지처럼 분석하는것이 아닌 채널별 피쳐를 찾아내는 모델이 단일 모델로서는 제일 좋은 정확도를 보임.  
- 실제 submit하는 test.json에 들어있는 image들 중 fake image가 존재  
:arrow_right: ~image crop을 통해서 real image들만 분류~  
:arrow_right: submit 평가에서 fake image에 관한 logloss는 제외라는 official [[Link]](https://www.kaggle.com/c/statoil-iceberg-classifier-challenge/data)
- VGG16/19, capsule net 등 pretrained model의 ensemble 결과가 좋다.  
:arrow_right: _BUT_, LB에 올라가 있는 랭커들의 score를 고려했을 시 neural net만으로는 나올수 없는 수치를 보이는 것으로 추정됨
## 4. References
[1] Keras CNN model [[Link]](https://www.kaggle.com/cbryant/keras-cnn-statoil-iceberg-lb-0-1995-now-0-1516)  
[2] Combining polarimetric channels [[Link]](https://earth.esa.int/c/document_library/get_file?folderId=409229&name=DLFE-5566.pdf)  
[3] Domain 관련 정보 [[Link]](https://www.kaggle.com/dimitrif/domain-knowledge?scriptVersionId=1673839)  
[4] GoogleNet [[Link]](https://norman3.github.io/papers/docs/google_neural_machine_translation)  
