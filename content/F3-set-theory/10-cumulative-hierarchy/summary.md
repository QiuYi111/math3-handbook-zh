---
title: 本章小结
---

- 这些阶段是$V_0 = \emptyset$、$V_{\alpha + 1} = \mathcal{P}(V_\alpha)$和$V_\lambda = \bigcup_{\alpha < \lambda} V_\alpha$（@def:cum-stage）。每个阶段都传递，阶段不断增长（@prop:cum-stage-transitive）。有限阶段分别有$0, 1, 2, 4, 16, 65536$个成员，$V_\omega$是遗传有限集构成的可数集合（@prop:cum-stage-sizes）。
- 传递闭包$\operatorname{TC}(x)$是包含$x$（@def:cum-transitive-closure）的最小传递集。借助它，基础公理将每个集合置于某个阶段（@thm:cum-foundation-hierarchy）。
- $x$的秩是满足$x \subseteq V_\alpha$的最小$\alpha$（@def:cum-rank）。成员的秩更小，$\operatorname{rank}(x) = \sup\{\operatorname{rank}(y) + 1 : y \in x\}$，且$\operatorname{rank}(\alpha) = \alpha$（@prop:cum-rank-properties）。
- 基础公理给出$\in$-归纳（@thm:cum-epsilon-induction）和$\in$-递归；秩和传递闭包都是$\in$-递归。
- 日常数学的对象层级很低：$\omega \in V_{\omega + 1}$和$\mathbb{R} \in V_{\omega + 6}$。对于极限序数$\lambda > \omega$，$V_\lambda$是没有替换公理的ZFC的模型，而$V_{\omega + \omega}$不满足替换公理（@prop:cum-zermelo-model）。
- 一个不可达基数是不可数的正则强极限基数（@def:cum-inaccessible）。如果$\kappa$是不可达的，则$V_\kappa$是ZFC的一个模型（@thm:cum-inaccessible-model），因此若ZFC一致，则ZFC不能证明$\kappa$的存在。
- 对任意有限组公式，存在任意大的序数$\alpha$，使阶段$V_\alpha$反射这组公式（@def:cum-reflects，@thm:cum-reflection）。因此，如果ZFC一致，它就没有有限的公理组（@cor:cum-not-finite）。
- `examples/F3/hfset`中的程序计算编码集合的阶段、秩和传递闭包（@alg:cum-stage、@alg:cum-rank、@alg:cum-transitive-closure）。
