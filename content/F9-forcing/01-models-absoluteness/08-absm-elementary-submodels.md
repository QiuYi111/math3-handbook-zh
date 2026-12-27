---
title: 可数初等子模型
---

可数子模型本身也是一种工具，用于讨论大小为$\aleph_1$的集合的命题。

我们以$H(\theta)$代替阶段$V_\beta$，其中$\theta$是正则的不可数基数。由@thm:absm-h-kappa，它是一个满足除幂集公理以外所有ZFC公理的模型；所有公理同时成立。

设$X \preccurlyeq H(\theta)$，即$(X, \in)$是$(H(\theta), \in)$的初等子结构（@def:lsk-elementary-substructure）。我们主要以如下形式使用这一性质。设$b \in H(\theta)$是唯一满足$H(\theta) \models \varphi[a_1, \dots, a_n, b]$的元素，其中$a_1, \dots, a_n \in X$。则$b \in X$。事实上，$H(\theta) \models \exists y\, \varphi[a_1, \dots, a_n]$，因此由塔斯基–沃特判别法（@thm:lsk-tarski-vaught），有某个$b' \in X$满足$\varphi$，且$b' = b$。用文字来说：*在$H(\theta)$中由$X$的元素可定义出来的东西，都在$X$中*。

::: example ex:absm-submodel-elements ($X$里必须有什么)
设$X \preccurlyeq H(\theta)$。空集是可定义的，因此$0 \in X$。$n$的后继可由$n$定义，因此由归纳法得$1, 2, 3, \dots \in X$。集合$\omega$是最小的极限序数，因此$\omega \in X$。集合$X$还包含$\omega + \omega$以及函数$n \mapsto n^2$。若$\theta > \omega_1$，则$\omega_1 \in X$：它是最小的序数$\alpha > 0$，没有从$\omega$到它的满射。$H(\theta)$在这件事上是对的，因为它包含所有从$\omega$到可数序数的满射。

但如果$X$可数，那么$\omega_1$的大多数元素都不在$X$中。所以$X$不是传递的：$\omega_1 \in X$而$\omega_1 \not\subseteq X$。
:::

::: proposition prop:absm-submodels (可数初等子模型)
设$\theta$为一个正则不可数基数，设$X \preccurlyeq H(\theta)$为可数的。

1. $\omega \subseteq X$。若$a \in X$可数，则$a \subseteq X$。
2. $X \cap \omega_1$是一个可数的极限序数。我们用$\delta_X$表示它。
3. 对每个$p \in H(\theta)$，集合
$$ \{X \cap \omega_1 : X \preccurlyeq H(\theta), \ X \text{ countable}, \ p \in X\} $$
在$\omega_1$中包含一个闭无界集。
4. $M$是$X$的坍缩，是一个满足除幂集公理以外所有ZFC公理的可数传递模型。若$\theta > \omega_1$，且$\pi : X \to M$是同构，则对$\alpha < \delta_X$有$\pi(\alpha) = \alpha$，并且$\pi(\omega_1) = \delta_X = \omega_1^M$。
:::

::: proof
*第1部分.* 例中已给出$\omega \subseteq X$。设$a \in X$可数且非空。存在从$\omega$到$a$的函数。它是$H(\theta)$的可数子集，所以由@lem:absm-h-kappa的第3部分，它是$H(\theta)$的元素。所以$H(\theta)$满足“存在从$\omega$到$a$的函数”。由塔斯基–沃特判别法，有某个$f \in X$是这样一个函数。对每个$n \in \omega$，$f(n)$可由$f$和$n$定义，因此$f(n) \in X$。所以$a = \{f(n) : n \in \omega\} \subseteq X$。

*第2部分.* 设$\alpha \in X \cap \omega_1$。则$\alpha$可数，所以由第1部分，$\alpha \subseteq X$。因此$X \cap \omega_1$是序数的传递集，并且它本身就是一个序数。它是可数的，因为$X$可数。若$\alpha \in X$，则$\alpha + 1 \in X$，所以它是极限序数。

*第3部分.* 我们对$\alpha < \omega_1$用递归选取可数集$X_\alpha \preccurlyeq H(\theta)$。$X_0$是任一满足$p \in X_0$的可数初等子模型（@thm:lsk-downward）。设$X_{\alpha + 1}$是包含$X_\alpha \cup \{\delta_{X_\alpha}\}$为其子集的可数初等子模型。这是可能的，因为$\delta_{X_\alpha} < \omega_1 \le \theta$在$H(\theta)$中。对极限$\lambda$，令$X_\lambda = \bigcup_{\alpha < \lambda} X_\alpha$。这是可数集。由塔斯基–沃特判别法，它是初等子模型。事实上，参数$a_1, \dots, a_n \in X_\lambda$都在同一个$X_\alpha$中。若$H(\theta) \models \exists y\, \varphi[a_1, \dots, a_n]$，则在$X_\alpha$中已有见证。

设$\delta_\alpha = X_\alpha \cap \omega_1$。则$\delta_\alpha \in X_{\alpha + 1}$，所以$\delta_\alpha < \delta_{\alpha + 1}$。对极限$\lambda$，有$\delta_\lambda = \bigcup_{\alpha < \lambda} \delta_\alpha$。所以$\alpha \mapsto \delta_\alpha$是从$\omega_1$到$\omega_1$的严格递增连续函数。其值域$C$是无界的，因为$\delta_\alpha \ge \alpha$。它是闭的：若$\gamma < \omega_1$是$C$中元素$\delta_\alpha$的极限，令$\lambda$为这些$\alpha$的上确界。它是小于$\omega_1$的极限序数，且$\gamma = \delta_\lambda \in C$。所以$C$是闭无界集，并且是给定集合的子集。

*第4部分.* 不含幂集公理的ZFC的所有公理在$H(\theta)$中成立，因此在$X$和$M$中也成立。若$\alpha < \delta_X$，则$\alpha \in X$，且$\delta_X \subseteq X$是传递的。所以由@lem:absm-collapse，$\pi(\alpha) = \alpha$。由该引理的第1部分，$\pi(\omega_1) = \{\pi(\alpha) : \alpha \in X \cap \omega_1\} = \delta_X$。$H(\theta)$满足“$\omega_1$是第一个不可数序数”，所以$M$关于$\pi(\omega_1)$也满足这一点。
:::

第3部分的证明用了选择公理，以便为$\omega_1$个子模型做选择。情形$\theta = \omega_1$是允许的。在这种情形下，$H(\theta)$的所有元素都是可数的，所以由第1部分，每个可数的$X \preccurlyeq H(\omega_1)$都是传递的。

@fig:absm-collapse展示了情形$\theta = \omega_3$。

::: figure fig:absm-collapse {fig=f9-absm-collapse width=0.95}
可数的$X \preccurlyeq H(\omega_3)$及其坍缩$M$。上行：$H(\omega_3)$的序数，其中$X$的序数用粗线部分和点表示。$X$包含$\delta_X$以下的所有序数，而不包含从$\delta_X$到$\omega_1$之间的任何序数。下行：$M$的序数。空隙被填平，$\omega_1$映到$\delta_X$，$\omega_2$映到$X \cap \omega_2$的序型。
:::

图中，有序数$\omega_1 + \beta$且$\beta < \delta_X$，它映到$\delta_X + \beta$。$H(\omega_3)$关于$\omega_1$和$\omega_2$所说的，$M$就是关于两个可数序数说的。

## 子模型怎么用

::: example ex:absm-submodel-club (闭无界集一定包含$\delta_X$)
设$C$是$\omega_1$中的闭无界集，$X \preccurlyeq H(\omega_2)$可数，且满足$C \in X$。我们证明$\delta_X \in C$。对每个$\beta < \delta_X$，有$\beta \in X$，并且$H(\omega_2)$满足“存在$\gamma \in C$，使$\gamma \ge \beta$”。因此$X$中有这样的$\gamma$，且$\beta \le \gamma < \delta_X$。所以$C$在$\delta_X$中无界。由于$C$是闭的，$\delta_X \in C$。

若$X$包含可数多个闭无界集，则$\delta_X$属于它们每一个，所以它们的交非空。
:::

文本中常说“取$\theta$足够大”。意思是证明中涉及的所有集合，以及证明用到它们时所需的幂集，都在$H(\theta)$中。

::: check chk:absm-elementary-submodels
1. 设$X \preccurlyeq H(\omega_2)$可数。$\delta_X \in X$成立吗？$\mathcal{P}(\omega) \in X$成立吗？
2. 设$X \preccurlyeq H(\omega_2)$是可数的，设$f \in X$是将$\omega_1$映射到$\omega_1$的函数。证明：对每个$\alpha < \delta_X$，有$f(\alpha) < \delta_X$。
3. 可数$X \preccurlyeq H(\omega_1)$的坍缩是什么？
:::
