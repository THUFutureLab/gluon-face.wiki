# Gluon-Face Model_Zoo
### Mobilefacenet Result.

|TestSet|Ours|Insightface|Proposed|
|:---|:---:|:---:|:---:| 
|LFW:| **99.56**|99.50|99.55|
|CFP_FP:| **92.98**|88.94|-|
| AgeDB30:|95.86|95.91|**96.07**|
Reference:
1. Our [code](https://github.com/THUFutureLab/gluon-face) train [script](https://github.com/THUFutureLab/gluon-face/blob/master/scripts/mobilefacenet-arcface.sh) and log/model([Baidu:y5zh](https://pan.baidu.com/s/13Diy2jS1rkbWEZuQ5J8wjg), [Google Drive](https://drive.google.com/file/d/1RXXb19GhjX04ZjmYhsFW1CSMpRyU9CiP/view?usp=sharing)).
2. Insightface [result](https://github.com/deepinsight/insightface/issues/214).
3. Mobilefacenets [papers](https://arxiv.org/pdf/1804.07573.pdf).(No open project)

#### Detials
|Flip|False|True|
|:---|:---:|:---:|
|lfw:| 0.995500+-0.003337|**0.995667+-0.003432**|
|calfw:| 0.951000+-0.012069|**0.973083+-0.022889**|
|cplfw:| 0.882000+-0.014295|**0.938556+-0.045234**|
|cfp_fp:| 0.927714+-0.015309|**0.929880+-0.035907**|
|agedb_30:| **0.958667+-0.008492**|0.934903+-0.033667|
|cfp_ff:|**0.995571+-0.002744**|0.944868+-0.037657|
|vgg2_fp:|0.920600+-0.010920|0.940581+-0.032677|

#### 几点说明
1. Github有些[projects](https://github.com/qidiso/mobilefacenet-V2) train 到了更高的水平,但是用了512的embedding_size,相比而言我们比较的都是完全按照原paper 128 的embedding_size设置的结果,模型大小只有4.1M,
2. 有资源的小伙伴可以利用我们的script进行各样的尝试,如果得到更好的结果可以提pr把结果提交给我们,也欢迎进行讨论.
3. 我们的Pre-trained model是经过L2正则化的,也就是说输出直接是是cos(theta).
4. 说实话感觉paper精度写的太高了,我们没有完全用insightface的setting去跑而使用了一些更新的优化方法,才能勉强到跑paper水平,而且agedb还没到,不喜勿喷吧.
5. Resnet50的model还的等等batch_size跑不到512(8块2080ti跑不动,**穷的真实**),有点头疼,但愿能顺利吧.