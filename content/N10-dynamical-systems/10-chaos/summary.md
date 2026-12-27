---
title: 本章小结
---

- 当一个映射具有拓扑传递性、稠密的周期点和敏感依赖性时，它是德瓦尼意义下的混沌（@def:chao-devaney，@fig:chao-sensitive）。在无限空间上，前两个条件推出第三个（@thm:chao-banks）。移位映射、倍增映射、帐篷映射、逻辑斯蒂映射$L$在$\mu = 4$时以及猫映射都是混沌的（@prop:chao-examples）。打乱集是一个较弱的概念（@pit:chao-li-yorke）。
- 关于度量$d_n$的分离集和生成集计数在尺度$\varepsilon$下可区分的长度为$n$的轨道（@eq:chao-bowen-metric，@def:chao-separated，@eq:chao-r-s，@fig:chao-separated）。拓扑熵是它们的增长率（@def:chao-entropy）。倍增映射的熵为$\log 2$（@ex:chao-doubling-entropy）。熵在共轭下不变，在半共轭下不增（@thm:chao-entropy-conjugacy）。等距映射的熵为$0$（@prop:chao-rotation），有限型子移位的熵为$\log \lambda$，其中$\lambda$是其矩阵的佩龙根（@thm:chao-sft-entropy）。
- 对区间上的分段单调映射，熵是折段数$\ell(f^n)$的增长率（@eq:chao-laps-sub，@thm:chao-misiurewicz-szlenk，@fig:chao-laps）。像区间表统计单峰映射的折段（@alg:chao-laps）。逻辑斯蒂族的熵随$\mu$增大，并且恰好在倍周期级联之后为正（@fig:chao-entropy-logistic）。
- 李雅普诺夫指数是沿轨道$\log |f'|$的平均值（@eq:chao-mean-log，@def:chao-lyapunov-exponent）。帐篷映射在轨道避开$\frac12$的每一点处，该指数为$\log 2$；$L$在轨道避开$0$的每一点处，上指数为$\log 2$（@prop:chao-tent-exponent，@eq:chao-logistic-derivative）。对逻辑斯蒂族，该指数在窗口内为负，在混沌范围的大部分区域为正（@fig:chao-lyapunov-logistic）。在多维情形中，由奥塞列茨定理，指数来自雅可比矩阵的乘积，QR 步骤可计算它们（@eq:chao-product，@eq:chao-qr，@alg:chao-lyapunov）。
- 捕获区域给出吸引集（@def:chao-attracting-set）。洛伦兹系统有捕获椭球，其流收缩体积，所以其吸引子的体积为$0$（@prop:chao-lorenz-trapping）。洛伦兹对相继极大值给出的映射看起来像帐篷映射（@fig:chao-lorenz-map），塔克证明了该吸引子是奇异的（@thm:chao-tucker）。赫农映射的吸引子在每个尺度上都有结构（@eq:chao-henon，@fig:chao-henon-zoom）。
- 伪轨道在每一步产生小误差（@def:chao-pseudo-orbit）。对猫映射，沿稳定方向和不稳定方向的级数表明，每个$\delta$-伪轨道都被距离不超过$\sqrt3 \delta$的真实轨道所影子（@thm:chao-shadowing，@eq:chao-shadow-u，@eq:chao-shadow-series，@fig:chao-shadowing）。真实轨道不必是典型的（@pit:chao-shadow-typical）。
- 盒计数维数是与一个集合相交的边长为$\varepsilon$的盒子个数（当边长趋于零时）的增长率（@def:chao-box-dimension）。中三分康托集的维数为$\log 2/\log 3$（@prop:chao-box-cantor），由盒计数得赫农吸引子的维数约为$1.23$（@alg:chao-box，@fig:chao-box-counting），但要注意尺度范围（@pit:chao-box-range）。卡普兰-约克维数由指数给出（@eq:chao-kaplan-yorke）。
