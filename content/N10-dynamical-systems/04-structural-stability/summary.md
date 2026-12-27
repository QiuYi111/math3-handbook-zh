---
title: 本章小结
---

- $C^1$距离@eq:sst-c1-distance将值的距离与导数的距离相加（@def:sst-c1-distance）。若任意在该距离下接近它的映射都与其共轭，则称该映射是结构稳定的（@def:sst-structurally-stable）。$C^0$距离太弱：在$x/2$附近存在具有任意多个不动点的映射（@ex:sst-c0-too-weak）。圆周上的旋转与恒等映射均不稳定。
- 双曲不动点在小$C^1$变化下仍存在。它保持相同的双曲类型，且移动距离至多为@eq:sst-move（@thm:sst-persistence）。在一个族中，它沿一条$C^1$分支@eq:sst-branch移动，直到遇到折点，此时$f'(p) = 1$（@ex:sst-fold-family，@fig:sst-persistence）。
- 两个没有内部不动点、且将点向同一方向移动的区间递增映射是共轭的，其共轭由基本域构造（@lem:sst-fundamental-domain）。因此，定义在$[0, 1]$上、不动点为双曲型的递增微分同胚是结构稳定的（@thm:sst-interval）。
- 环面上的猫映射 $f_A$（@def:sst-cat-map，@fig:sst-cat-map）具有稠密的周期点，即坐标为有理数的点，而 $f_A^k$ 有 $\lambda^k + \lambda^{-k} - 2$ 个不动点（@lem:sst-lattice-count，@prop:sst-cat-periodic）。它在 $N \times N$ 网格上的周期等于 $A$ 模 $N$ 的阶，当 $N \ge 3$ 时，等于皮萨诺周期的一半（@alg:sst-cat-period，@fig:sst-cat-periods）。
- 过$0$的猫映射的稳定线与不稳定线在环面上稠密（@prop:sst-cat-dense-lines，@fig:sst-cat-lines）。依据哈特曼-格罗布曼定理在周期映射空间中的收缩性质，猫映射是结构稳定的（@thm:sst-cat-map）。它以常数$\frac14$具有扩张性，因此单位元附近的共轭是唯一的（@def:sst-expansive，@prop:sst-expansive）。
- 圆周上度数为$d$的扩张映射通过极限@eq:sst-expanding-limit与$x \mapsto dx$共轭，且是结构稳定的（@def:sst-expanding，@thm:sst-expanding）。当$d = 2$时，该共轭从每一步所经过的弧中读出二进制数字（@eq:sst-coding，@alg:sst-circle-conjugacy，@fig:sst-expanding）。
- 流通过拓扑等价进行比较，这种等价保持轨道及其方向，但不保持时间。鞍连接在微小变化下会断裂（@def:sst-saddle-connection，@prop:sst-saddle-connection，@fig:sst-opening），中心也是如此（@prop:sst-center，@fig:sst-center）。在闭的可定向曲面上，一个流是稳定的，当且仅当其平衡点和周期轨道都是双曲的且数量有限，不存在鞍连接，也没有其他非游荡点（@thm:sst-peixoto）。
- 一个 Morse-Smale 系统的非游荡集由有限多个双曲平衡点和周期轨道组成，并具有横截的稳定流形与不稳定流形（@def:sst-morse-smale）。在曲面上，具有非退化临界点且无鞍连接的梯度流就是这样的系统（@ex:sst-torus-gradient，@fig:sst-morse-smale）。Morse-Smale 系统是稳定的（@thm:sst-palis-smale），但对于映射在维数至少为$2$时、对于流在维数至少为$3$时，它们不是唯一稳定的系统。
