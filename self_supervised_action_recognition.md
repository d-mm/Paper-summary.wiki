### [1. ICCV tutorial Self-Supervised Learning  Using the Time Axis](https://actionclassification-videomodelling.github.io/downloads/LT_tutorial3.pdf)

> [Look, Listen and Learn](http://openaccess.thecvf.com/content_ICCV_2017/papers/Arandjelovic_Look_Listen_and_ICCV_2017_paper.pdf)(ICCV 17)

视频的audio-visual之间存在correspondence，本文通过audio-visual correspondence预训练任务，发现可以得到更好的visual和audio的表示，在下游任务包括sound classification、image classification取得了sota。

> [Cooperative Learning of Audio and Video Models from Self-Supervised Synchronization](https://papers.nips.cc/paper/8002-cooperative-learning-of-audio-and-video-models-from-self-supervised-synchronization.pdf)(NeuIPS 18)

基本思想与上一篇文章相似，利用audio和visual之间的correspondence，不同之处在于这里是audio和visual之间是否同步sync。主要改进点在于采用课程学习（由易到难），负样本的挑选策略，contrastive loss。在下游的audio classification和action recognition任务上取得了较大的提升。

[Learning and Using the Arrow of Time](https://vcg.seas.harvard.edu/publications/learning-and-using-the-arrow-of-time/paper)(CVPR 2018)

预训练任务为判断视频的时间方向。

### [2. ICCV tutorial SELF-SUPERVISED & MULTI-MODAL VIDEO LEARNING](https://actionclassification-videomodelling.github.io/downloads/CVPR2019-Action-Video-tutorial-self-supervised-and-multimodal-video-modelling.pdf)

> [Self-Supervised Video Representation Learning With Odd-One-Out Networks](https://arxiv.org/pdf/1611.06646.pdf)(CVPR 2017)

预训练任务是找到输入样本中odd的那一个，即乱序的。

### 3. self-supervised learning for video
> [LEARNING VIDEO REPRESENTATIONS USING CONTRASTIVE BIDIRECTIONAL TRANSFORMER](https://arxiv.org/pdf/1906.05743.pdf)(ICLR 2019 666被拒)

目前用self-supervised做action-classification中performance最好的模型。主要工作是将BERT从自然语言拓展到了video-level，为了解决图像没有固定类别的问题，将softmax loss改成了NCE loss。损失函数是去最大化video frame和对应的句子之间的互信息 + MLM loss + NCE loss。

> [Shuffle and Learn: Unsupervised Learning using Temporal Order Verification](https://arxiv.org/pdf/1603.08561)(ECCV 2016)

self-supervised比较早期的一篇工作，预训练任务是判断3张图片的顺序是否乱序（order verification），即一个二分类任务。预训练后的网络比random initialization效果好。

> [Unsupervised Representation Learning by Sorting Sequences](https://arxiv.org/pdf/1708.01246)(ICCV 2017)

和上一篇论文类似，不同之处有两点：
1)这里是一个多分类问题，类别数目为n!/2；
2)增加了pairwise的feature extraction部分。

> [Self-supervised Spatiotemporal Learning via Video Clip Order Prediction](http://openaccess.thecvf.com/content_CVPR_2019/papers/Xu_Self-Supervised_Spatiotemporal_Learning_via_Video_Clip_Order_Prediction_CVPR_2019_paper.pdf)(CVPR 2019)

将上一篇论文的工作从video frame拓展到了video clip，网路从2d拓展到了3d。尝试了3种网络，c3d，r3d，r(2+1)d.

> [Self-supervised Spatio-temporal Representation Learning for Videos by Predicting Motion and Appearance Statistics](https://arxiv.org/pdf/1904.03597.pdf)(CVPR 2019)

上述几篇的自监督任务基本和order有关，这篇的自监督任务是预测motion和appearance的statistics，比如largest motion direction等

> [Self-Supervised Spatiotemporal Feature Learning via Video Rotation Prediction](https://arxiv.org/pdf/1811.11387)

预训练任务为预测图像旋转的角度。

> [Video Representation Learning by Dense Predictive Coding](http://openaccess.thecvf.com/content_ICCVW_2019/papers/HVU/Han_Video_Representation_Learning_by_Dense_Predictive_Coding_ICCVW_2019_paper.pdf)(ICCV 2019 workshop)[[code](https://github.com/TengdaHan/DPC)]

基本思想是利用时间t之前的若干帧去预测t之后的帧，采用了seq2seq的结构，loss函数是NCE函数。




