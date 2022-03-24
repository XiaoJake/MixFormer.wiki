单目标跟踪(VOT)领域的新工作 MixFormer——基于 transformer 的简洁的端到端模型。MixFormer打破了传统的跟踪范式，通过模板与测试样本混合的backbone加上一个简单的回归头直接出跟踪结果，并且不使用框的后处理、多尺度特征融合策略、positional embedding等。目前在 LaSOT, TrackingNet, VOT2020, GOT-10k 等多个数据集上取得了 SOTA 效果，其中VOT2020 EAO达到了0.555，LaSOT和TrackingNet的Norm Precision指标达到了79.9%和88.9%。

1. 研究动机
目前视觉跟踪领域流行的 tracker 范式通常是多阶段的 pipeline，主要包括三个组件：（1）CNN backbone 提取 target 和 search area 的特征；（2）一个独立的融合模块来实现 target 和 search area 间的信息交流，使得能够做到 target-aware localization；（3）一个预测头 tracking head 来精确定位目标，估计 bounding box。其中特征融合模块通常是跟踪算法设计的关键，传统的方法中主要使用基于互相关（correlation）的操作（如 SiamFC, SiamRPN, SiamFC++）以及在线更新的方法（如KCF, ATOM, DiMP, FCOT等）。近来受 tranformer 在视觉领域的启发，基于注意力机制的信息融合方法被引入，并取得了非常有效的效果（如 TransT, STARK, TrDiMP, TREG等）。

而即使这些基于 transformer 的模型依然依赖于 CNN 来提取特征，受限于全局建模的能力，使得这些模型并没有在 tracking pipeline 中完全发挥出 self-attention 的能力。于是我们希望克服这个问题，提出了全新的跟踪框架 MixFormer，一改传统的跟踪范式，提出了 MAM 模块，应用 attnetion 机制同时进行特征提取与信息交互，这使得我们的模型极其简洁，没有额外的融合模块。

https://mp.weixin.qq.com/s?__biz=MzUxNjcxMjQxNg==&mid=2247542131&idx=2&sn=6bd5c373189a5e3ac722662bdd88de4b&chksm=f9a157fcced6deea5d7acfe657cb774e94b2f187055aca53857cbcfeaadba6f743aeaafbce9b&mpshare=1&scene=1&srcid=0323Qyijg2yrbyiXKbViDsTi&sharer_sharetime=1648012075781&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.2.6061&platform=win#rd