# SUMMARY

## 0. About Iceberg Challenge
**[Kaggle] Statoil/C-CORE Iceberg Classifier Challenge**  
[Ship or iceberg, can you decide from space?](https://www.kaggle.com/c/statoil-iceberg-classifier-challenge)

## 1. Development environment
OS : Linux 4.4.0-109-generic x86_64
GPU : NVIDIA TITAN Xp
CPU : Intel(R) core(TM) i7-7700K @ 4.20GHz
Tool : Tensorflow(Main), keras by python3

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

### 2) Learning Models
#### Convolution Networks
- ~Super Resolution~
- Custom CNN [code1](https://github.com/KIST-Iceberg/Iceberg/tree/master/models/CNN) [code2](https://github.com/KIST-Iceberg/Iceberg/tree/master/models/CNN_quisutdeus7)
- pre-trained model [code](https://github.com/KIST-Iceberg/Iceberg/tree/master/models/pretrained)
- Channel-wise Convolution
#### Machine Learning
- SVM [code](https://github.com/KIST-Iceberg/Iceberg/blob/master/models/SVM/model_svm.py)
- Logistic Regression [code](https://github.com/KIST-Iceberg/Iceberg/blob/master/models/LogisticRegression/model_LogisR.py)
- FC Layer(DNN) [code](https://github.com/KIST-Iceberg/Iceberg/blob/master/models/FC/model_FC.py)
- ~LGBM~
- and so on
#### Ensemble
- Ensemble model

## 3. Important point
> ***모델마다 다른 결과를 낼 수 있음으로 종합적인 결론을 내는것은 불가능***
- Activation Function에서 ReLU보다 ELU, LeakyReLU 등이 더 좋은 결과 도출 예상
 :arrow_right: 예상과 달리 **ReLU가 여전히 좋은 결과**를 출력 #4 #5 
- Learning rate를 학습하면서 변화([cyclical LR](https://github.com/bckenstler/CLR), [Exponential decay](https://www.tensorflow.org/versions/r0.12/api_docs/python/train/decaying_the_learning_rate))시키면 더 좋은 결과 도출 예상
 :arrow_right: **fixed num(0.001)가 더 좋은 결과**를 출력 #5 

## 4. References
- 
