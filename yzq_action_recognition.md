> [A Key Volume Mining Deep Framework for Action Recognition](https://zpascal.net/cvpr2016/Zhu_A_Key_Volume_CVPR_2016_paper.pdf)(CVPR 2016)

对于一段video clip，通常其中只有一些key volume表达了这个video的类别，若把所有的volume都当做训练样本是不对的。本文提出了一种方法，同时去鉴别key volume和做action classification。本质思想是多实例学习。

> [IDT Action Recognition with Improved Trajectories](https://hal.inria.fr/hal-00873267v2/document)(ICCV 2013)[[project](http://lear.inrialpes.fr/~wang/improved_trajectories)]

DT的改进，改进之处在于消除了camera motion。方法是通过SURF描述子和dense optical flow匹配特征点。

> [C3D Learning Spatiotemporal Features with 3D Convolutional Networks](https://arxiv.org/pdf/1412.0767)(ICCV 2015)

本文提出3D CNN for action recognition，即卷积核为三维的。

> [Two-Stream Convolutional Networks for Action Recognition in Videos](https://papers.nips.cc/paper/5353-two-stream-convolutional-networks-for-action-recognition-in-videos.pdf)(NIPS 2014)

双流法

>  [Temporal Segment Networks: Towards Good Practices for Deep Action Recognition](https://arxiv.org/pdf/1608.00859)(ECCV 2016)

连续的frame采样过于冗余，所以本文丢弃了dense temporal sampling，采用了sparse temporal sampling和video level的supervision，其优点在于可以建模长距离的依赖。具体做法是将一个视频片段分成K个segments。

> [Towards Good Practices for Very Deep Two-Stream ConvNets](https://arxiv.org/pdf/1507.02159)(techique report)([code](https://github.com/bryanyzhu/two-stream-pytorch))

本文将双流法的网络的深度变深，并提出几种方法来缓解过拟合：
1)预训练；
2)更小的学习率；
3)数据增广；
4)更大的dropout。

> [Spatiotemporal Residual Networks for Video Action Recognition](https://papers.nips.cc/paper/6433-spatiotemporal-residual-networks-for-video-action-recognition.pdf)(NIPS 2016)([code](https://github.com/feichtenhofer/st-resnet))

双流法的改进，引入了残差连接（residual connection）和横向连接（lateral connection）。

>  [Rethinking Spatiotemporal Feature Learning:Speed-Accuracy Trade-offs in Video Classification](arx)

> [I3D Quo Vadis, Action Recognition? A New Model and the Kinetics Dataset](arx)

