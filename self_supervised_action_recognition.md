 > ~~ [SCSampler: Sampling Salient Clips from Video for Efficient Action Recognition](https://arxiv.org/pdf/1904.04289.pdf)[[tutorial](https://actionclassification-videomodelling.github.io/downloads/LT_tutorial2.pdf)] 

在长视频中，存在大量与视频无关的帧，本文利用一个sampler挑选出显著（相关）的帧，从而降低了运算时间，并提高了performance。~~

### [Self-Supervised Learning  Using the Time Axis](https://actionclassification-videomodelling.github.io/downloads/LT_tutorial3.pdf)

> [Look, Listen and Learn](http://openaccess.thecvf.com/content_ICCV_2017/papers/Arandjelovic_Look_Listen_and_ICCV_2017_paper.pdf)(ICCV 17)

![avc](https://github.com/d-mm/Paper-summary/blob/master/self-avc.png)

视频的audio-visual之间存在correspondence，本文通过audio-visual correspondence预训练任务，发现可以得到更好的visual和audio的表示，在下游任务包括sound classification、image classification取得了sota。

> [Cooperative Learning of Audio and Video Models from Self-Supervised Synchronization](https://papers.nips.cc/paper/8002-cooperative-learning-of-audio-and-video-models-from-self-supervised-synchronization.pdf)(NeuIPS 18)

![avts](https://github.com/d-mm/Paper-summary/blob/master/self-avts.png)

基本思想与上一篇文章相似，利用audio和visual之间的correspondence，不同之处在于这里是audio和visual之间是否同步sync。主要改进点在于采用课程学习（由易到难），负样本的挑选策略，contrastive loss。在下游的audio classification和action recognition任务上取得了较大的提升。

[Learning and Using the Arrow of Time](https://vcg.seas.harvard.edu/publications/learning-and-using-the-arrow-of-time/paper)(CVPR 2018)

![avts](https://github.com/d-mm/Paper-summary/blob/master/self-aot.png)

预训练任务为判断视频的时间方向。

### [SELF-SUPERVISED & MULTI-MODAL VIDEO LEARNING](https://actionclassification-videomodelling.github.io/downloads/CVPR2019-Action-Video-tutorial-self-supervised-and-multimodal-video-modelling.pdf)

> [Self-Supervised Video Representation Learning With Odd-One-Out Networks](https://arxiv.org/pdf/1611.06646.pdf)(CVPR 2017)

![avts](https://github.com/d-mm/Paper-summary/blob/master/self-odd.png)

预训练任务是找到输入样本中odd的那一个，即乱序的。

> [LEARNING VIDEO REPRESENTATIONS USING CONTRASTIVE BIDIRECTIONAL TRANSFORMER](https://arxiv.org/pdf/1906.05743.pdf)

待阅读


