---
title: 练习
---

::: exercise exr:lbd-number {level=1}
求$12/35$在$\operatorname{Spec}\mathbb{Z}$上的除子。哪些有理数的除子为$0$？
:::

::: exercise exr:lbd-line-function {level=1}
求$xy/(x + y)^2$在$\mathbb{P}^1_k$上的除子，使用齐次坐标$x, y$，并验证其次数。
:::

::: exercise exr:lbd-cubic {level=1}
设$C \subset \mathbb{P}^2_k$是由次数为$3$的不可约形式$F$定义的曲线。求它在$\operatorname{Cl}(\mathbb{P}^2_k)$中的类，并求一个函数，说明对三条直线有$C \sim L_1 + L_2 + L_3$。
:::

::: exercise exr:lbd-two-lines {level=1}
求$\mathbb{P}^2_k$在去掉两条不同直线后的类群，以及该开集上的所有单位。
:::

::: exercise exr:lbd-square {level=2}
设$A = \mathbb{Z}[\sqrt{-5}]$、$w = 1 + \sqrt{-5}$和$P = (2, w)$如@sec:lbd-opening所示。

1. 计算$P^2$，并找出一个生成元。
2. $\widetilde{P}$的转移函数是$D(6)$上的$g = w/2$。证明带有$D(2)$上的单位$v_2$和$D(3)$上的单位$v_3$的$g^2 = v_3/v_2$。
:::

::: exercise exr:lbd-quadric-class {level=2}
设$k$是一个域。证明$\operatorname{Cl}(\mathbb{P}^1_k \times_k \mathbb{P}^1_k) \cong \mathbb{Z}^2$，并找出生成元。求对角线的类。
:::

::: exercise exr:lbd-open-affine-space {level=2}
设$U$是$\mathbb{A}^n_k$的非空开子集。证明$\operatorname{Cl}(U) = 0$和$\operatorname{Pic}(U) = 0$。对$\mathbb{A}^n_k$的每个既约（integral）又正规的闭子概形，是否也成立？
:::

::: exercise exr:lbd-two-sections {level=2}
取$\mathbb{P}^1_k$上$\mathcal{O}(2)$的两个截面$x_0^2, x_0x_1, x_1^2$。对每种选择，判断它们是否生成$\mathcal{O}(2)$。描述它们在$\mathbb{P}^1_k$上或在基点之外给出的到$\mathbb{P}^1_k$的态射，以及它的像。
:::

::: exercise exr:lbd-segre {level=2}
求$\mathcal{O}(1)$在塞格雷嵌入$\mathbb{P}^m_k \times_k \mathbb{P}^n_k \to \mathbb{P}^{mn + m + n}_k$下以及在由所有次数为$d$的单项式给出的韦罗内塞嵌入$\mathbb{P}^n_k \to \mathbb{P}^N_k$下的拉回。哪些$\mathbb{P}^n_k$上的除子是韦罗内塞嵌入下超平面的拉回？
:::

::: exercise exr:lbd-random-functions {level=2 compute=true}
设$k = \mathbb{F}_p$，设$f, g \in k[t]$为次数不超过$8$的非零多项式。

1. 编写一个程序，求$f/g$在$\mathbb{P}^1_k$上的除子，每个首一不可约多项式对应一项，点$\infty$也对应一项。对$1000$个随机对检验，并在$p = 2, 3, 5$时验证次数为$0$。
2. 找出一个函数，使它除去因子$[\kappa(x) : k]$后的阶数之和不等于$0$。
3. 证明：随机取一个次数不超过$8$的多项式，且包含$0$，它平均在$\mathbb{F}_p$中有一个零点，其中重根只计一次。与程序结果比较。
:::

::: exercise exr:lbd-lean {level=2 lean=true}
在 Lean 中陈述并证明：离散赋值环的阶$v$满足$v(ab) = v(a) + v(b)$，其中取值为$\infty$，对应元素$0$。
:::

::: lean exr:lbd-lean
:::

::: exercise exr:lbd-cone-n {level=3}
设$k$是一个域，$n \geq 1$，$A = k[u, v, w]/(uv - w^n)$。

1. 证明$u \mapsto s^n$、$v \mapsto t^n$、$w \mapsto st$给出了$A$与$k[s, t]$中由满足$a \equiv b \pmod n$的单项式$s^at^b$所张成的子环之间的同构。
2. 证明：即使$k$的特征整除$n$，$A$也是整闭的。
3. 证明@eq:lbd-cone-n和$\operatorname{Cl}(\operatorname{Spec} A) \cong \mathbb{Z}/n$。
:::

::: exercise exr:lbd-ample-quadric {level=3}
设$k$是一个域，$X = \mathbb{P}^1_k \times_k \mathbb{P}^1_k$。证明：$\mathcal{O}(a, b)$是全局生成的当且仅当$a, b \geq 0$，是丰沛的当且仅当$a, b > 0$。证明每个丰沛的$\mathcal{O}(a, b)$相对于$k$都是非常丰沛的。
:::

::: exercise exr:lbd-cusp {level=3}
设$C \subset \mathbb{P}^2_k$是带有尖点$c = (0 : 0 : 1)$的曲线$y^2z = x^3$，$\nu : \mathbb{P}^1_k \to C$是态射$t \mapsto (t^2 : t^3 : 1)$。可逆层$\mathcal{L}$在$C$上的*次数*是满足$\nu^\ast\mathcal{L} \cong \mathcal{O}(d)$的$d$。

1. 证明$\nu$在$C \setminus \{c\}$上是同构，且$\mathcal{O}_{C, c}$由满足$g'(0) = 0$的$g \in k[t]_{(t)}$组成。
2. 对$a \in k^\times \cup \{\infty\}$，令$P_a = \nu(a)$。证明$\mathcal{O}_C(P_a) \cong \mathcal{O}_C(P_b)$仅当$a = b$时成立。由此推出：对每个域$k$，$\operatorname{Pic}(C)$与$\mathbb{Z}$不同构。
3. 证明次数的核同构于$k$的加法群。
:::

::: exercise exr:lbd-point-ideal {level=3}
设$k$是一个域。

1. 证明$k[x, y]$中没有极大理想是可逆的。
2. 设$\widetilde{X}$是$\mathbb{A}^2_k$在原点处的爆破，例外除子为$E$。证明$\operatorname{Pic}(\widetilde{X}) \cong \mathbb{Z}$，其生成元为$\mathcal{O}(E)$。
3. 哪些经过原点的曲线$C$的拉回$b^{-1}(C) = E + C'$中，$C'$不包含$E$？
:::

::: exercise exr:lbd-constant-maps {level=3}
设$k$是一个域，$0 \leq m < n$。证明每个$k$-态射$\mathbb{P}^n_k \to \mathbb{P}^m_k$都是常值映射，即它经由$\mathbb{P}^m_k$的一个有理点分解。
:::

::: exercise exr:lbd-two-origins {level=3}
设$X$是$k$上带有两个原点$o_1$和$o_2$的直线（@ex:schm-two-origins）。

1. 证明$\operatorname{Pic}(X) \cong \mathbb{Z}$。
2. 求$\mathcal{O}_X(o_1)$和$\mathcal{O}_X(o_2)$的类。
3. $X$上哪些可逆层是全局生成的？其中是否有丰沛的？
:::

::: exercise exr:lbd-claborn {level=4 source=claborn1966}
设$A$是戴德金整环，分式域为$K$。设$T$是$A$的极大理想构成的集合，但并非全部极大理想。设$B$是满足对每个$\mathfrak{p} \notin T$都有$v_{\mathfrak{p}}(x) \geq 0$的$x \in K$构成的集合。

1. 证明：当$\mathfrak{p} \in T$时$\mathfrak{p}B = B$，当$\mathfrak{p} \notin T$时$\mathfrak{p}B \neq B$。
2. 证明：对$B$的每个理想$J$，都有$J = (J \cap A)B$。由此推出：$B$是戴德金整环，其极大理想是$\mathfrak{p}B$和$\mathfrak{p} \notin T$。
3. 证明：$\operatorname{Cl}(B)$是$\operatorname{Cl}(A)$模由$\mathfrak{p} \in T$的类生成的子群所得的商。
4. 摘自原文：对每个自由阿贝尔群$F$，存在戴德金整环$A$，满足$\operatorname{Cl}(A) \cong F$，且其中除$0$外的每一类都包含一个极大理想。由此推出：每个阿贝尔群都是某个戴德金整环的类群。
:::

## 讨论一下

1. “线丛没有函数，但有商。”用$\mathcal{O}(1)$和理想$(2, 1 + \sqrt{-5})$解释这句话。
2. Weil 除子容易画，Cartier 除子容易拉回。找一个 Weil 除子的拉回会带来麻烦的例子。使用锥。
3. 整数环的类群与曲线的类群现在有了同一个定义。关于前者，哪些事实在后者中有对应的版本，哪些没有？

课题：对于满足$n \leq 6$的锥$uv = w^n$，求$0 \leq m < n$时$mL$的生成元，以及它们在顶点处纤维的秩。猜一个规律，并用单项式$s^at^b$证明它。然后对$k[s, t]$中由次数能被$3$整除的单项式张成的子环做同样的事。
