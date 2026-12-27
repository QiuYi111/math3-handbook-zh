---
title: 伽罗瓦判别法
---

本节证明第10.3节中提到的定理A3：一个多项式能由根式求解，当且仅当它的伽罗瓦群是可解群。其中一个方向将根式塔转化为子群链；另一个方向将子群链转化为根式塔。两者均使用基本定理，且都需要先引入单位根。

## 构造一个根式扩张为伽罗瓦扩张

根式塔不必以伽罗瓦扩张结束，正如$\mathbb{Q}(\sqrt[3]{2})$所示。第一步添上共轭元。

::: proposition prop:kumm-radical-galois-closure (一个根式扩张的正规闭包) {lean="none: the construction of a Galois closure that is again a radical extension is long and left to a later pass"}
设$K$是特征为0的域，$R/K$是根式扩张。则存在$M/K$是根式扩张，满足$R \subseteq M$，且$M/K$是伽罗瓦扩张。此外，对任意给定的$n \geq 1$，可以把$M$取成包含一个本原$n$次单位根的域。
:::

::: proof
设$K = K_0 \subseteq \dots \subseteq K_r = R$是根式塔，其中$K_i = K_{i-1}(\alpha_i)$，$\alpha_i^{n_i} \in K_{i-1}$。设$m_i$是$\alpha_i$在$K$上的极小多项式，$M$是$f = (x^n - 1)m_1 \cdots m_r$在$R$上的分裂域。由于$R$在$K$上由$f$的根生成，$M$也是$f$在$K$上的分裂域。所以$M/K$是正规扩张（@thm:sepn-normal-splitting），又是可分扩张（@thm:sepn-char-zero），即伽罗瓦扩张。特征为0时，多项式$x^n - 1$在$M$中有$n$个不同的根，这些根构成循环群（@prop:fab-field-cyclic），因此$M$包含一个本原$n$次单位根$\zeta$。

设$G = \operatorname{Gal}(M/K) = \{\tau_1, \dots, \tau_s\}$。域$M$也是$f$的互异不可约因式之积的分裂域，而这个乘积是可分的。因此由@prop:ftgt-transitive，$m_i$在$M$中的每个根都是某个$j$下的$\tau_j(\alpha_i)$。所以$M$在$K$上由$\zeta$和元素$\tau_j(\alpha_i)$生成。按如下顺序添入它们：
$$ \zeta, \ \tau_1(\alpha_1), \dots, \tau_s(\alpha_1), \ \tau_1(\alpha_2), \dots, \tau_s(\alpha_2), \ \dots, \ \tau_1(\alpha_r), \dots, \tau_s(\alpha_r) . $$
这里$\zeta^n = 1 \in K$。由于$\alpha_i^{n_i} \in K(\alpha_1, \dots, \alpha_{i-1})$，应用$\tau_j$得
$$ \tau_j(\alpha_i)^{n_i} \in K(\tau_j(\alpha_1), \dots, \tau_j(\alpha_{i-1})) , $$
而这个域包含在列表中前面那些元素生成的域内。所以这个列表构成一个根式塔，塔顶是$M$。
:::

所以根式扩张的正规闭包（@def:sepn-normal-closure）包含在一个根式伽罗瓦扩张内；它本身也是根式扩张，证明方法与$n = 1$相同。

## 定理

::: theorem thm:kumm-criterion (伽罗瓦判别法) {lean="none: Mathlib proves only the direction from solvable by radicals to a solvable group, and the converse is left to a later pass"}
设$K$是特征为0的域，$f \in K[x]$不是常数多项式，$L$是$f$在$K$上的分裂域。那么$f$在$K$上可由根式求解，当且仅当$\operatorname{Gal}(L/K)$是可解群。
:::

扩张$L/K$是伽罗瓦扩张，因为$L$也是$f$的互异不可约因式之积的分裂域，而这个乘积是可分的。@fig:kumm-criterion并排展示了证明的两个方向。

::: figure fig:kumm-criterion {fig=a5-kumm-criterion width=0.95}
伽罗瓦判别法的两个方向。从左到右：根式塔$K \subseteq K(\zeta) \subseteq F_1 \subseteq \dots \subseteq M$由基本定理给出一组子群$G \supseteq H_0 \supseteq H_1 \supseteq \dots \supseteq 1$，其商群都是阿贝尔群。从右到左：商群为素数阶的一组子群给出一列固定域塔。一旦有了单位根，每一步都是库默尔扩张。
:::

::: proof
*根式给出可解群。*设$L \subseteq R$，其中$R/K$是根式扩张，并设$n_1, \dots, n_r$是$R$的一个根式塔中各步的指数。令$n = n_1 \cdots n_r$。由@prop:kumm-radical-galois-closure，$R \subseteq M$，其中$M/K$是伽罗瓦扩张，且$M$包含一个本原$n$次单位根$\zeta$。该命题的证明给出一个根式塔
$$ K \subseteq F_0 = K(\zeta) \subseteq F_1 \subseteq \dots \subseteq F_t = M $$
其中$F_i = F_{i-1}(\beta_i)$，$\beta_i^{e_i} \in F_{i-1}$，每个$e_i$是某个$n_j$，所以$e_i$整除$n$。设$G = \operatorname{Gal}(M/K)$，并对$0 \leq i \leq t$设$H_i = \operatorname{Gal}(M/F_i)$。

步骤$F_0/K$是$x^n - 1$的分裂域，所以是伽罗瓦扩张。它的群中每个$\tau$都满足$\tau(\zeta) = \zeta^{a_\tau}$，其中$a_\tau \in (\mathbb{Z}/n)^\times$，且$\tau \mapsto a_\tau$是单射同态。所以$\operatorname{Gal}(F_0/K)$是阿贝尔群。步骤$F_i/F_{i-1}$添入$\beta_i$，其中$\beta_i^{e_i} \in F_{i-1}$，且$F_{i-1}$包含本原$e_i$次单位根$\zeta^{n/e_i}$。由@thm:kumm-pure，它是伽罗瓦扩张，群为循环群。（若$\beta_i = 0$，这一步是平凡的。）

现在对$M/F_{i-1}$应用基本定理（@thm:ftgt-fundamental），由@prop:ftgt-galois-over-intermediate知它是伽罗瓦扩张。由于$F_i/F_{i-1}$是伽罗瓦扩张，$H_i$在$H_{i-1}$中正规，且$H_{i-1}/H_i \cong \operatorname{Gal}(F_i/F_{i-1})$是循环群。同理，$H_0$在$G$中正规，且$G/H_0 \cong \operatorname{Gal}(F_0/K)$是阿贝尔群。因此
$$ G \supseteq H_0 \supseteq H_1 \supseteq \dots \supseteq H_t = 1 $$
是一个阿贝尔因子的次正规列，且$G$是可解群（@def:solv-solvable）。最后，$L/K$是伽罗瓦扩张，因此由基本定理$\operatorname{Gal}(L/K) \cong G/\operatorname{Gal}(M/L)$。可解群的商群仍是可解群（@thm:solv-closure）。

*可解群给出根式。*设$\operatorname{Gal}(L/K)$可解，并令$n = [L : K]$。设$L'$是$x^n - 1$在$L$上的分裂域。那么$L'$是$f \cdot (x^n - 1)$在$K$上的分裂域，所以$L'/K$是伽罗瓦扩张，且$L'$包含一个本原$n$次单位根$\zeta$。令$K' = K(\zeta)$，$H = \operatorname{Gal}(L'/K')$。

限制映射$\tau \mapsto \tau|_L$把$H$映入$\operatorname{Gal}(L/K)$，因为$L/K$是正规扩张。它是单射：$L'$在$K'$上由$f$的根生成，而这些根在$L$中，所以$H$中固定$L$的元素必是恒等元。因此$H$同构于$\operatorname{Gal}(L/K)$的一个子群。所以由@thm:solv-closure，$H$可解，且由拉格朗日定理，$\lvert H\rvert$整除$n$。

由@prop:solv-composition, $H$有序列$H = H_0 \supseteq H_1 \supseteq \dots \supseteq H_s = 1$，每一项都在前一项中正规，且商是素数阶循环群$p_1, \dots, p_s$。设$E_i$是$H_i$的不变域，因此$K' = E_0 \subseteq E_1 \subseteq \dots \subseteq E_s = L'$。对$L'/K'$应用基本定理即得$L'/E_{i-1}$，其群为$H_{i-1}$。由于$H_i$在$H_{i-1}$中正规，扩张$E_i/E_{i-1}$是伽罗瓦扩张，其群为$H_{i-1}/H_i$，是$p_i$阶循环群。每个$p_i$都整除$\lvert H\rvert$，而$n$又整除$E_{i-1}$包含本原$p_i$次单位根$\zeta^{n/p_i}$。由@thm:kumm-cyclic, $E_i = E_{i-1}(\beta_i)$，且$\beta_i^{p_i} \in E_{i-1}$。所以
$$ K \subseteq K(\zeta) \subseteq E_1 \subseteq \dots \subseteq E_s = L' $$
是一个根塔，因为从 $\zeta^n = 1 \in K$ 开始。它以包含 $L$ 的 $L'$ 结束。所以 $f$ 可以用根表示。
:::

这个定理就是**伽罗瓦判别法**。它把关于公式的问题化为关于有限群的问题，而@thm:solv-sn对对称群给出了答案。@fig:kumm-radical-tower展示了$x^5 - 2$的对应关系。

::: figure fig:kumm-radical-tower {fig=a5-kumm-radical-tower width=0.9}
图$\mathbb{Q} \subset \mathbb{Q}(\zeta_5) \subset \mathbb{Q}(\zeta_5, \sqrt[5]{2})$是$x^5 - 2$的根式塔，旁边是它给出的子群链$F_{20} \supset T \supset 1$。第一步添上一个单位根，群是阿贝尔群$F_{20}/T \cong \mathbb{Z}/4$。第二步添上一个五次根，群是循环群$T \cong \mathbb{Z}/5$。
:::

## 推论

特征为0的域上，每个次数不超过4的多项式都可由根式求解。它的伽罗瓦群忠实地置换各根，因此是$S_4$的子群，而$S_4$是可解群（@thm:solv-sn）。@sec:kumm-cubic-quartic沿着这一证明进行，并求出公式。

纯方程可由根式求解，这是理所当然的，由@sec:kumm-pure知它们的群可解。对$x^5 - 2$，群$F_{20}$有链$F_{20} \supset T \supset 1$。

A3中的多项式$x^5 - 4x + 2$在$\mathbb{Q}$上不可由根式求解。A3根据两个事实证明了它的群是$S_5$，这两个事实现已证明。第一，该多项式不可约，次数为5，所以由@prop:ftgt-transitive的第3部分，5整除其群的阶。第二，复共轭把根集映到自身，所以把$L$映到$L$，从而给出群中的一个元素。由于$S_5$不可解（@thm:solv-sn），伽罗瓦判别法说明不存在用根式表示根的方法。第九章对五次一般方程及更高次方程证明了同样的结论。

::: pitfall pit:kumm-roots-of-unity-first (先引入单位根)
在证明的后半部分，塔从$K(\zeta)$开始。这一步不能省略。循环三次域$L$属于$x^3 - 3x + 1$，其可解群为$\mathbb{Z}/3$，但$L$不是$\mathbb{Q}$上的根式扩张（@pit:kumm-contained）。它的塔$\mathbb{Q} \subset \mathbb{Q}(\omega) \subset \mathbb{Q}(\omega, \zeta_9)$经过了$\mathbb{Q}(\omega)$，位于$L$之外。
:::

::: check chk:kumm-criterion
1. 利用@prop:kumm-radical-galois-closure的证明，找出$\mathbb{Q}$的一个根式伽罗瓦扩张，使它包含$\mathbb{Q}(\sqrt[3]{2})$。
2. 对$f = x^4 - 2$在$\mathbb{Q}$上的情形，其群$D_4$的阶为8。写出一个商群阶为2的子群链，并写出相应的域。
3. 为什么证明的后半部分需要$\lvert H\rvert$整除$n$？
:::
