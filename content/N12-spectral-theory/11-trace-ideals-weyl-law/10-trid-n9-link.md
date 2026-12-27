---
title: 链接至N9：用夹逼法证明韦伊定律
---

## 韦伊定律的两个证明 {#sec:trid-link-n9 link=N9}

N9 证明了@thm:psv-weyl中的韦伊定律，适用于边界测度为零的有界域。其证明将$U$的计数夹在两类网格立方体之间：位于$U$内部的立方体采用狄利克雷条件，与$U$相交的立方体采用诺伊曼条件。它利用@lem:psv-cube（@fig:psv-bracketing）计算立方体的特征值。误差来自与边界相交的立方体。

@thm:trid-weyl-law的证明仅使用狄利克雷侧：下界取$U$内的立方体，如同N9所示，上界则使用自由热核（@prop:trid-heat-upper），无需外层立方体。因此，该结论对任意有限测度的开集成立，例如集合@ex:trid-disks。代价是泰伯里步骤：@thm:trid-karamata对$N(\lambda)$无速率，而@thm:trid-heat-trace对迹的速率是$O(\sqrt t)$。

| | N9, @thm:psv-weyl | 本章，@thm:trid-weyl-law |
| --- | --- | --- |
| 区域 | 有界，边界测度为零 | 开集，有限测度 |
| 上界 | 诺伊曼立方体 | 热核控制 |
| 余项 | 来自边界立方体 | 仅在热迹中 |

@ex:psv-count中的表格列出了正方形和圆盘的计数函数，@sec:trid-computing用同一组特征值计算热迹。
