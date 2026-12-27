---
title: 本章小结
---

- 一个词是由字母和$I$组成的带括号的表达式。它的平词是其字母序列（@def:mlch-word）。自由单子范畴$\mathcal{F}(S)$以词为对象，以$\alpha$、$\lambda$和$\rho$的形式复合为态射（@def:mlch-free）。在单子范畴中选定一组对象$X_s$，恰好给出一个从$\mathcal{F}(S)$出发的严格单子函子（@prop:mlch-free）。
- 模自函子是一个函子$F$，连同同构$\gamma \colon F(X) \otimes Y \to F(X \otimes Y)$和两条法则（@def:mlch-module-endofunctor）。两个这样的函子之间的态射由它在$I$上的值唯一确定（@lem:mlch-value）。它们在复合下构成一个严格单子范畴$\mathcal{E}(\mathcal{C})$（@prop:mlch-endofunctors-strict）。
- 在严格单子范畴中，$\alpha$、$\lambda$和$\rho$都是恒等（@def:mlch-strict）。函子$A \mapsto A \otimes -$是从$\mathcal{C}$到$\mathcal{E}(\mathcal{C})$的单子等价，因此每个单子范畴都等价于一个严格单子范畴（@thm:mlch-strictification）。
- 平词相同的两个词之间恰好有一个形式态射，平词不同的两个词之间没有形式态射（@thm:mlch-coherence）。因此，每个形式图在每个单子范畴中都是交换的（@cor:mlch-diagrams）。
- 该定理没有讨论平词偶然取值相同的图，也没有讨论还出现其他映射的图（@ex:mlch-not-formal）。无论怎样选取积，可数集的骨架都不是严格的（@prop:mlch-isbell）。有些单子范畴不等价于一个严格且骨架化的范畴（@prop:mlch-skeletal）。
- 对于松弛单子函子，从因子$F(X_1), \dots, F(X_n)$得到它们的积$F$的所有方式都一致（@thm:mlch-iterated）。每个强单子函子在对两个范畴都作严格化后，都会变成严格单子函子（@prop:mlch-strict-functor）。
- 对于$n$个因子，从左括号到右括号的路径有$n - 2$到$(n - 1)(n - 2)/2$步（@prop:mlch-routes）。这些括号分组是关联多面体的顶点。
- 协整定理还有两个证明。其一通过五边形和方块闭合括号图的面。其二将每个词化为正规形式，Mathlib 用它来实现战术 `monoidal`。

## 记号

| 记号 | 含义 | 章节 |
| --- | --- | --- |
| $\bar v$ | 词$v$的平词，即它的字母序列 | @sec:mlch-formal |
| $r(p)$ | 序列$p$的标准形式，所有括号都在右边 | @sec:mlch-formal |
| $\mathcal{F}(S)$ | 集合$S$上的自由单子范畴 | @sec:mlch-formal |
| $\operatorname{ev}_X$ | 从$\mathcal{F}(S)$出发的严格函子，把每个字母$s$映到$X_s$ | @sec:mlch-formal |
| $v(X)$ | 对象$\operatorname{ev}_X(v)$，是对象$X_s$的积 | @sec:mlch-formal |
| $(F, \gamma)$ | 一个模自函子，连同它的结构映射 | @sec:mlch-cayley |
| $\mathcal{E}(\mathcal{C})$ | $\mathcal{C}$的模自函子构成的严格单子范畴 | @sec:mlch-cayley |
| $\Lambda$ | 从$\mathcal{C}$到$\mathcal{E}(\mathcal{C})$的等价$A \mapsto A \otimes -$ | @sec:mlch-strictification |
| $\varphi_v$ | 单子函子关于词$v$的标准映射 | @sec:mlch-functors |
| $[\mathbf{X}]$ | 对象序列$\mathbf{X}$的积，所有括号都在右边 | @sec:mlch-functors |
| $m(w)$ | 词$w$的度量，每一步都会使它减小 | @sec:mlch-rewriting |
