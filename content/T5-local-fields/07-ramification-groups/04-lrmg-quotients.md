---
title: 商
---

分歧群的链同构于$L$的单位群的滤子的一部分。该映射是$\sigma \mapsto \frac{\sigma(\Pi)}\Pi$。在@prop:lunr-tame-group中我们用它处理驯扩张，那时只需考察模$\Pi$的类。现在我们逐层考察所有层级。回忆$U_L^{(0)} = U_L$，$U_L/U_L^{(1)} \cong \ell^\times$，以及对于$i \geq 1$有$U_L^{(i)}/U_L^{(i + 1)} \cong \ell$（@prop:lcdv-filtration）。

::: theorem thm:lrmg-quotients (链的商) {lean="none: the proof is long and is left to a later pass"}
对每一个$i \geq 0$，该映射
$$ \theta_i \colon G_i/G_{i + 1} \to U_L^{(i)}/U_L^{(i + 1)} , \qquad \sigma \mapsto \frac{\sigma(\Pi)}\Pi , $$ {#eq:lrmg-theta}
是一个单射同态。它不依赖于一致化元$\Pi$的选择。因此$G_0/G_1$同构于$\ell^\times$的一个子群；而对于$i \geq 1$，群$G_i/G_{i + 1}$同构于$\ell$的加法群的一个子群。
:::

::: proof
设$\sigma \in G_i$，其中$i \geq 0$。由@prop:lrmg-lower的第6部分可知，商$\frac{\sigma(\Pi)}\Pi$属于$U_L^{(i)}$，并且它属于$U_L^{(i + 1)}$当且仅当$\sigma \in G_{i + 1}$。

*另一个一致化元。* 它具有形式$u\Pi$，其中$u$是$L$的一个单位。我们有
$$ \frac{\sigma(u\Pi)}{u\Pi} = \frac{\sigma(u)}u \cdot \frac{\sigma(\Pi)}\Pi . $$
这里$\sigma(u) - u$能被$\Pi^{i + 1}$整除，因为$\sigma \in G_i$。所以$\frac{\sigma(u)}u \in U_L^{(i + 1)}$，且类不变。

一个同态。设 $\sigma, \tau \in G_i$。则
$$ \frac{\sigma\tau(\Pi)}\Pi = \frac{\sigma(\tau(\Pi))}{\tau(\Pi)} \cdot \frac{\tau(\Pi)}\Pi . $$
元素$\tau(\Pi)$是一个一致化元。因此第一个因子与$\frac{\sigma(\Pi)}\Pi$属于同一个类。由第一个注记可知，$G_i \to U_L^{(i)}/U_L^{(i + 1)}$的核是$G_{i + 1}$。
:::

对于$i \geq 1$，同构$U_L^{(i)}/U_L^{(i + 1)} \cong \ell$将$1 + a\Pi^i$的类映到$a$的类。这一映射依赖于$\Pi$。当我们写出$\theta_i(\sigma) \in \ell$时，就已经选定了一个一致化元。

::: corollary cor:lrmg-structure (阶) {lean="none: the proof needs the injections of the quotients of the chain into the unit groups, which this library has not stated yet"}
设$p$为$k$的特征。

1. 若$p = 0$，则$G_1 = 1$，且$G_0$是循环群。
2. 若$p > 0$，则$G_0/G_1$是阶与$p$互素的循环群。对于$i \geq 1$，群$G_i/G_{i + 1}$是阶为$p$的循环群的乘积。群$G_1$是$p$-群，并且它是$G_0$中唯一的Sylow$p$-子群。
3. 若$k$有限且有$q$个元素，则$\lvert G_0/G_1 \rvert$整除$q^f - 1$。若$G$是交换群，则它整除$q - 1$。
:::

::: proof
域的乘法群的有限子群是循环群（@prop:fab-field-cyclic）。在特征$p > 0$中，$\ell^\times$中没有阶为$p$的元素，因为$x^p - 1 = (x - 1)^p$。所以第2部分中$G_0/G_1$是阶与$p$互素的循环群，第1部分中它也是循环群。

若$p = 0$，则加法群$\ell$除$0$外没有有限子群。所以$G_1 = G_2 = \dots = 1$。若$p > 0$，则对所有$x \in \ell$有$px = 0$。所以每个满足$i \geq 1$的$G_i/G_{i + 1}$都是$\mathbb{F}_p$上的有限向量空间。$G_1$的阶是这些商的阶的乘积，是$p$的幂。$G_1$在$G_0$中的指数与$p$互素，所以$G_1$是Sylow子群。它是正规的，所以是唯一的。

第3部分中，群 $\ell^\times$ 有 $q^f - 1$ 个元素。设 $G$ 是阿贝尔群，设 $\sigma \in G_0$，且 $\varphi \in G$ 作用于 $\ell$ 为 $\alpha \mapsto \alpha^q$。则 $\varphi\sigma\varphi^{-1} = \sigma$。如同证明 @eq:lunr-tame-relation 所示，这给出 $\theta_0(\sigma)^q = \theta_0(\sigma)$。因此 $\theta_0(\sigma) \in \mathbb{F}_q^\times$。
:::

$G_0/G_1$的阶是$e$中与$p$互素的部分，$G_1$的阶是$e$中$p$的幂。

::: corollary cor:lrmg-solvable (局部域上的伽罗瓦群是可解群) {lean="none: the proof needs the structure of the ramification groups, which this library has not stated yet"}
设$K$为局部域。则$K$的每个有限伽罗瓦扩张的伽罗瓦群都是可解群。
:::

::: proof
考虑由正规子群构成的链 $G \supseteq G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = 1$。商群 $G/G_0 \cong \operatorname{Gal}(\ell/k)$ 是循环群，因为 $k$ 有限。由 @thm:lrmg-quotients 可知，其余商群都是阿贝尔群。因此，根据 @thm:solv-closure 的第3部分，应用 $n + 1$ 次，可知 $G$ 是可解群。
:::

该推论对方程有重要影响。多项式 $g(x)$ 在 $\mathbb{Q}_p$ 上的分裂域具有可解群。因此，在 $\mathbb{Q}_p$ 上，每个方程都可以用根式求解（@thm:kumm-criterion）。特别地，没有定义在 $\mathbb{Q}_p$ 上的多项式具有群 $S_5$，而在 $\mathbb{Q}$ 上存在具有该群的五次多项式。

::: example ex:lrmg-reduction-five (分解群永远不可能是 $S_5$)
多项式 $g(x) = x^5 - 4x + 2$ 在 $\mathbb{Q}$ 上的伽罗瓦群是 $S_5$（@thm:quin-example）。设 $L$ 是它在 $\mathbb{Q}$ 上的分裂域，$w$ 是 $L$ 在 $p$ 上方的一个位。由 @thm:lext-decomposition 知，$L_w/\mathbb{Q}_p$ 的伽罗瓦群是 $S_5$ 的子群 $D_w$。它是可解的。$S_5$ 的可解子群至多有 $24$ 个元素，因此 $L$ 在每个素数 $p$ 上方至少有 $5$ 个位。

取 $p = 2$。则 $g(x)$ 是艾森斯坦多项式。它的根生成 $\mathbb{Q}_2$ 的一个完全分歧的驯扩张，次数为 $5$，即 $\mathbb{Q}_2(\sqrt[5]{\pi'})$，其中 $\pi'$ 是 $\mathbb{Q}_2$ 的一个一致化元（@thm:lunr-tame）。该分裂域也包含 $\zeta_5$，且 $2$ 模 $5$ 的阶为 $4$。因此 $L_w/\mathbb{Q}_2$ 有 $e = 5$ 和 $f = 4$，群 $D_w$ 有 $20$ 个元素，且 $L$ 在 $2$ 上方有 $6$ 个位。
:::

哪些群是可能的？该结构很稳固：一个正规的$p$-群$G_1$，一个阶与$p$互素的循环群$G_0/G_1$，以及一个位于顶端的循环群。

::: example ex:lrmg-a4 (这个群 $A_4$)
假设$G = A_4$对于一个局部域$K$成立。$A_4$的正规子群是$1$，阶为$4$的群$V$，以及$A_4$。群$A_4$没有大于$3$的循环商群，且$V$不是循环群。若$G_1 = 1$，则$G_0$是循环正规子群，因此$G_0 = 1$成立，且$G$是循环群。这不成立。所以$G_1 = V$或$G_1 = A_4$。后者不是$p$-群。故$G_1 = V$且$p = 2$。对于奇数$p$，域$\mathbb{Q}_p$没有群为$A_4$的扩张。对于$p = 2$，要么是$G_0 = V$与$f = 3$，要么是$G_0 = A_4$与$e = 12$。在第二种情形下，$3$整除$q^f - 1$且$f = 1$成立。所以$q \equiv 1 \pmod 3$，且$K = \mathbb{Q}_2$不可能。
:::

::: pitfall pit:lrmg-wild (野不意味着阿贝尔)
商群$G_i/G_{i + 1}$是阿贝尔群，但$G_1$可以是非阿贝尔$p$群。@exr:lrmg-quaternion研究了阶为$8$的四元数群的情况。另外，$G_0$也不必是阿贝尔群，正如$S_3$在$\mathbb{Q}_3$上的例子所示。在@prop:lunr-tame-group中，惯性群是循环群，因为那里$G_1 = 1$。
:::

::: check chk:lrmg-quotients
1. 计算 $\theta_2(\sigma_4)$：取 $\mathbb{Q}_3(\zeta_9)$ 和 $\Pi = \zeta - 1$，把结果看作 $\mathbb{F}_3$ 中的元素。
2. 设$L/\mathbb{Q}_5$是次数为$20$的完全分歧伽罗瓦扩张。$G_0$和$G_1$的阶是多少？
3. 证明：设 $\mathbb{Q}_2$ 的伽罗瓦扩张的伽罗瓦群阶为奇数，则该扩张是驯扩张。
:::
