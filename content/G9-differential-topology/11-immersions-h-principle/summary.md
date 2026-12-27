---
title: 本章小结
---

- 正则同伦是只经过浸入的光滑同伦。形式浸入是一类映射：它在切空间上给出的线性映射是单射，但不一定是它的微分（@def:hpri-regular-homotopy，@def:hpri-formal-immersion）。
- 平面内两条正则闭曲线正则同伦，当且仅当它们有相同的转向数（@thm:hpri-whitney-graustein）。在$\mathbb{R}^n$中，当$n \geq 3$时，它们的正则同伦类都相同（当$n = 3$时，@prop:hpri-space-curves；对所有的$n$，@exr:hpri-space-classes）。
- 一阶关系是一组喷流构成的集合。如果每个形式解都能变形为真正的解（@def:hpri-relation，@def:hpri-h-principle），那么它满足h-原理。
- 若$g$位于一个连通开集的凸包内部，则它是该集合中某个光滑闭曲线的平均值。这些闭曲线可以随参数光滑地变化，并且在起点等于$g$的地方保持不变（@lem:hpri-loop）。
- 波纹以$O(1/N)$改变映射。映射在一个方向上的导数成为一个闭曲线的值，而其他方向上的导数则以$O(1/N)$改变（@prop:hpri-corrugation）。
- 开且丰富的（ample）关系满足h-原理，并具有参数。按距离衡量，它在初始映射附近成立，并且可以在闭集附近保持固定值（@def:hpri-ample，@thm:hpri-ample）。
- 当$m < n$时，$M$到$N$的浸入按正则同伦分类，类别由单射丛同伦的同伦类决定（@prop:hpri-immersions-ample，@thm:hpri-smale-hirsch）。
- $S^2$到$\mathbb{R}^3$的所有浸入都正则同伦，所以球面可以翻转（@cor:hpri-smale-sphere，@thm:hpri-eversion）。$\mathbb{R}^{n+1}$中的球面$S^n$只有当$n = 0, 2, 6$时才能翻转（@thm:hpri-which-spheres）。
- 在开流形上，h-原理对许多关系都成立，不需要丰富性条件（@thm:hpri-open-manifolds）。$C^1$类的等距嵌入也是柔性的（@thm:hpri-nash-kuiper）。
- 存在用公式实现的反演，并且区间算术证明了某个阶段没有折痕（@prop:hpri-explicit，@lem:hpri-clear，@alg:hpri-crease-test）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{tn}(c)$ | 正则闭曲线$c$的转向数 | @sec:hpri-regular |
| $\mathcal{R}$ | 一阶关系，1-喷流流形的子集 | @sec:hpri-relations |
| $\operatorname{conv} S$ | 集合 $S$ 的凸包 | @sec:hpri-loops |
| $\overline{\gamma}$ | 闭曲线$\gamma$在一个周期上的平均值 | @sec:hpri-loops |
