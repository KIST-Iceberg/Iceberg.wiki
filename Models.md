# Models
## CNN base
### Super-Resolution with CNN [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/models/CNN/model_sr.py#L1)

### Simple CNN

### Pre-Trained CNN Models [[code]](https://github.com/KIST-Iceberg/Iceberg/blob/072277c096a992e7748df82b2ba713a28a306ac7/models/pretrained/pretrained.py#L1)
 - VGG16
 - VGG19
 - Xception
 - InceptionV3
 - InceptionResNet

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
## Ensemble