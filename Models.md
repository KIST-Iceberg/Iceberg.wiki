# Models
## CNN base
### Super-Resolution with CNN [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/models/CNN/model_sr.py#L1)

> :warning: Code is different then this document

| Layer | Filter | Ksize | Strides | Padding | Output Shape |
|---|---|:---:|:---:|:---:|---|
| input | - | - | - | - | (-1, 75, 75, 3) |
| sr1 | 128 | 3 | 1 | VALID | (-1, 77, 77, 128) |
| sr2 | 256 | 4 | 1 | VALID | (-1, 80, 80, 256) |
| cv1 | 512 | 1 | 2 | SAME | (-1, 40, 40, 512) |
| cv2 | 1024 | 5 | 2 | SAME | (-1, 20, 20, 1024) |
| cv3 | 512 | 3 | 2 | SAME | (-1, 10, 10, 512) | 
| cv4 | 256 | 3 | 2 | SAME | (-1, 5, 5, 256) |
| cv5 | 128 | 3 | 2 | SAME | (-1, 3, 3, 128) |
| reshape | - | - | - | - | (-1, 1152) |
| dense1 | 512 | - | - | - | (-1, 512) |
| dense2 | 64 | - | - | - | (-1, 64) |
| output | 2 | - | - | - | (-1, 2) |

### Simple CNN
> TODO 

### Pre-Trained CNN Models [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/models/pretrained/pretrained.py#L1)
 - VGG16
 - VGG19
 - Xception
 - InceptionV3
 - InceptionResNet

위 5개의 Pre-trained 된 모델에 inc_angle 데이터를 추가하여 학습시킴.
최종적으론 아래 Ensemble 모델에 사용됨. 

### Channel-wise CNN [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/models/CNN/model_sep_layer.py#L1)
각 체널별 Convolution연산 후 추가 데이터와 합쳐서 최종 결과 도출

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

![channel-wise](https://user-images.githubusercontent.com/6357456/35053146-a357f13e-fba9-11e7-9e7c-ec4f6ae85283.png)


## Machine Learning
## Ensemble [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/inspection.py#L13-L24)
위의 다양한 방법으로 얻어진 결과들 중 낮은 Loss를 기록한 모델들을 모아 Ensemble 시킴.