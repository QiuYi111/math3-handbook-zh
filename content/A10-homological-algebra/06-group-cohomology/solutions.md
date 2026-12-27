---
title: 答案与解法
---

## 自我检测

::: answer chk:grco-opening
1. 对于平凡作用，$\{a : sa = a\} = \mathbb{Z}/3$；而$b + sb = 2b$给出全部。$0$是唯一的不动点，所以两个群$T^2(A)$都是$0$，因此每种作用对应一个群：$C_6$和$S_3$。
2. 对于平凡作用，$T^2 = \mathbb{Z}/2\mathbb{Z}$。$0$的类给出$\mathbb{Z} \times C_2$，$1$的类给出$\mathbb{Z}$，其中$A = 2\mathbb{Z}$。当$s = -1$时，只有$0$是不动点，且只有一个群，即无限二面体群。
3. 作用是取逆，所以对所有$b$都有$b + sb = 0$，且所有元素$bu$的平方都相同。
:::

::: answer chk:grco-definition
1. $\mathbb{Z}[G]^G$中的元素在所有$g$处的系数都相同。当$G$有限时，不动点为$\mathbb{Z} \cdot \sum_g g$；当$G$无限时，不动点为$0$。两种情况下的余不变量都是$\mathbb{Z}[G]/I_G = \mathbb{Z}$。
2. 由$0 = f(gg^{-1}) = f(g) + gf(g^{-1})$得$f(g^{-1}) = -g^{-1}f(g)$。又有$f(g^2) = f(g) + gf(g)$。
3. $(dc)(g, h) = gc - c + c = gc$.
:::

::: answer chk:grco-cyclic
1. $H_0 = \mathbb{Z}/2$。由于$N = 0$且$s - 1 = -2$，奇数次的是$A^G/NA = 0$，偶数次的是$\mathbb{Z}/2$。
2. 这里 $N = 1 + \zeta_3 + \zeta_3^2 = 0$，并且 $A^G = 0$。所以偶数组是 $0$。奇数组是 $A/(\zeta_3 - 1)A$，它有 $3$ 个元素，因为 $\zeta_3 - 1$ 的范数是 $3$。
3. 有限阶元素 $n > 1$ 生成一个子群 $C_n$。分解 @eq:grco-free 也由 $\mathbb{Z}[C_n]$ 上的自由模组成，所以 $H^2(C_n, \mathbb{Z})$ 就会是 $0$。但它是 $\mathbb{Z}/n$。
:::

::: answer chk:grco-h1
1. 同态的个数是 $G \to A$。两个同态共轭，当且仅当它们相等，因为主交叉同态是 $0$。
2. 交叉同态由 $a = f(s)$ 和 $a + sa = 0$ 给出，所以 $a = (x, -x)$。共有 $3$ 个补群。由 @cor:grco-annihilate，它们组成一个类，因为 $2$ 在 $A$ 上可逆。
3. 它是 $f(n) = n$ 的类，对应 $\mathbb{Z}$ 对 $\mathbb{R}$ 的平凡作用。所有主交叉同态都是 $0$。换一种说法，平移没有不动点。
:::

::: answer chk:grco-h2
1. 由 @prop:grco-cyclic-extensions，它是 $A^G/NA = \mathbb{F}_2/0$。这两个扩张是 $C_2 \times C_2$ 和 $C_4$。
2. （开头的“单数类”是残缺句，建议对照原文补出主语，如“类的集合就是”）与 $n$ 互素的整数 $a$ 的类。设 $E = \mathbb{Z}$，其核为 $n\mathbb{Z}$，并设 $s$ 是 $k$ 的像。那么 $u$ 在 $s$ 之上是 $k$ 模 $n$。所以 $u^n$ 是 $nk$，即核的生成元的 $\pm k$ 倍。这里 $k$ 可以是任意与 $n$ 互素的整数。
3. $\mathbb{Z}/2$ 的唯一自同构是 $1$，且它们的阶互素。所以 $E \cong \mathbb{Z}/2 \times C_3 \cong C_6$。
:::

::: answer chk:grco-subgroups
1. $\mathbb{Z}^2$ 是所有函数 $C_2 \to \mathbb{Z}$ 构成的模，所以它是 $\operatorname{Coind}_1^{C_2}\mathbb{Z}$。所以 $H^0 = \mathbb{Z}$，其他所有群都是 $0$。
2. 乘以 $[G : H]$ 作用于 $\mathbb{Z}$ 上。
3. 这是一个阶为 $2$ 的子群，由 @cor:grco-sylow 可知，因为 $2$ 零化 $A$。
:::

::: answer chk:grco-cup
1. 由 @prop:grco-cup-rules 的第 4 部分，取 $A = B = \mathbb{Z}$ 和 $p = q = 1$，可得 $x \cup x = -(x \cup x)$。
2. 它是满射，但一般不是单射。对于 $A = \mathbb{Z}$，它是 $\mathbb{Z} \to \mathbb{Z}/n$。核是 $NA$。
3. 它是连续同态 $\widehat{\mathbb{Z}} \to \mathbb{Z}/n$ 构成的群。每个同态由它在 $1$ 处的值决定，所以它是 $\mathbb{Z}/n$。
:::

::: answer chk:grco-galois
1. $(3 + 4i)/5 = (2 + i)^2/((2 + i)(2 - i)) = (2 + i)/(2 - i)$。所以 $c = 2 - i$ 是一个解。
2. 和 $b = \sum f(\tau)\tau(c)$ 是 $L^\times$ 的一个元素，但它不一定是单位根，即使 $c$ 是单位根时也是如此。
3. 第一种情况，$G_k = 1$。第二种情况，$G_k$ 的阶为 $2$，它在 $\mathbb{F}_p$ 上可逆，且 @cor:grco-annihilate 适用。
:::

::: answer chk:grco-brauer
1. $f(\sigma^{-1}, \sigma)^{-1} u_{\sigma^{-1}}$，因为 $u_{\sigma^{-1}}u_\sigma = f(\sigma^{-1}, \sigma)$。在有限维代数中，左逆也是右逆。
2. 对于 $p = 5$ 是，因为 $5 = N(2 + i)$。对于 $p = 3$ 否：如果 $3$ 是两个有理数平方的和，那么 $3c^2 = a^2 + b^2$，其中整数没有公因子。由于 $-1$ 不是模 $3$ 的平方，素数 $3$ 整除 $a$ 和 $b$，从而也整除 $c$。
3. $1$、$2$、$3$ 和 $6$，因为 $6$ 零化 $H^2(G, L^\times)$。数字 6 并没有说明其中哪些会出现。
:::

## 练习题

::: solution exr:grco-order-five
由 @ex:grco-cyclic，当 $n = 0, \dots, 4$ 时，$H^n(C_5, \mathbb{Z})$ 是 $\mathbb{Z}, 0, \mathbb{Z}/5, 0, \mathbb{Z}/5$，而 $H_n(C_5, \mathbb{Z})$ 是 $\mathbb{Z}, \mathbb{Z}/5, 0, \mathbb{Z}/5, 0$。由于 $5$ 在 $\mathbb{Q}$ 上可逆，故 $H^0(C_5, \mathbb{Q}) = \mathbb{Q}$ 及其他群都是 $0$。
:::

::: solution exr:grco-degree-one
$H^1(G, \mathbb{Z}) = \operatorname{Hom}(G, \mathbb{Z})$，且有限阶元素映到 $0$。同样的论证适用于每个由有限阶元素生成的群，例如无限二面体群。
:::

::: solution exr:grco-permutation
在 $\mathbb{Z}[X]_G$ 中，一个轨道上的点变得相等，没有其他关系。所以它是轨道集合上的自由阿贝尔群。元素 $\sum n_x x$ 是不变的，当且仅当 $n$ 在轨道上是常数，并且只有有限多个 $n_x$ 不等于 $0$。所以 $\mathbb{Z}[X]^G$ 以有限轨道的和为自由生成元。
:::

::: solution exr:grco-one-value
1. 由归纳法，$f(s^k) = (1 + s + \cdots + s^{k-1})a$。对于 $k = n$，这等于 $f(1) = 0$，所以 $Na = 0$。
2. 用对 $k \geq 1$ 成立的公式定义 $f(s^k)$。把 $k$ 换成 $k + n$ 时，和增加 $s^kNa = 0$，所以 $f$ 在 $C_n$ 上定义良好。$k + l$ 的和等于 $k$ 的和加上 $s^k$ 倍的 $l$ 的和，后者即 @eq:grco-crossed。
:::

::: solution exr:grco-four-group
1. 设 $u(v)$ 是 $f$ 的截面，满足 $u(0) = 1$。那么 $u(v)^2 = f(v, v)$。另一提升在 @ex:grco-q8 的记号下是 $-1$ 倍的 $u(v)$，且它的平方相同，因为 $\mathbb{F}_2$ 是阶为 $2$ 的中心元素。所以 $q$ 只依赖于该扩张。
2. 若 $q = 0$，则 $E$ 中每个元素的平方都是 $1$。所以 $E$ 是阿贝尔群，也是 $\mathbb{F}_2$ 上的向量空间，并且该扩张分裂。映射 $f \mapsto q$ 是加性的，所以在类上是单射。在 @ex:grco-q8 的坐标下，余链 $xx'$、$yy'$ 和 $yx'$ 是上链，因为它们是双线性的，且作用平凡。它们给出 $q = x^2$、$y^2$ 和 $xy$。它们的和是满足 $q(0) = 0$ 的八个函数：在 $(1, 0)$、$(0, 1)$ 和 $(1, 1)$ 处的值分别为 $\alpha$、$\beta$ 和 $\alpha + \beta + \gamma$。
3. 函数 $q$ 在三个元素 $v \neq 0$ 中的 $k$ 处取值为 $1$，于是 $E$ 有 $2k$ 个阶为 $4$ 的元素。当 $k = 0$ 时，它是 $C_2^3$（一个类）；当 $k = 1$ 时，它是 $D_4$（三个类）；当 $k = 2$ 时，它是 $C_4 \times C_2$（三个类）；当 $k = 3$ 时，它是 $Q_8$（一个类）。
:::

::: solution exr:grco-automorphisms
1. 设 $g = \pi(x)$ 和 $h = \pi(y)$。则 $\alpha_f(xy) = f(g) \cdot gf(h) \cdot xy = f(g) \cdot xf(h)x^{-1} \cdot xy = \alpha_f(x)\alpha_f(y)$。由于 $f(1) = 0$，它在 $A$ 上是恒等映射。其逆是 $\alpha_{-f}$。反之，设 $\alpha$ 是这样的自同构。则 $\alpha(x)x^{-1} \in A$，且对 $a \in A$ 有 $\alpha(ax)(ax)^{-1} = a\alpha(x)x^{-1}a^{-1} = \alpha(x)x^{-1}$。所以对函数 $f$ 有 $\alpha(x)x^{-1} = f(\pi(x))$，且第一次计算表明 $f$ 是交叉的。
2. $axa^{-1} = a \cdot xa^{-1}x^{-1} \cdot x = (a - \pi(x)a)x$。所以这些就是 $\alpha_f$，其中 $f$ 是主的。
3. 设 $A = \mathbb{Z}/4$ 为旋转群。每个 $a = f(s)$ 都给出一个交叉同态，因为 $N = 0$，并且当且仅当 $a$ 为偶数时它是主的。所以 $r \mapsto r$，$s \mapsto rs$ 是所需类型的自同构。
:::

::: solution exr:grco-finite
群 $C^n(G, A)$ 是 $\lvert G \rvert^n$ 个 $A$ 的乘积，所以它是有限生成的，它的子群和商群也是有限生成的。所以 $H^n(G, A)$ 是有限生成的阿贝尔群。对于 $n \geq 1$，它被 $\lvert G \rvert$（@cor:grco-annihilate）零化，所以是有限的。
:::

::: solution exr:grco-inner
1. 设 $\Phi\colon F_n \to A$ 是 $f$ 的 $G$-线性映射。元组 $[x_1 | \cdots | x_n]$ 右乘 $g^{-1}$ 得到 $g^{-1}[gx_1g^{-1} | \cdots | gx_ng^{-1}]$。所以 $f^g$ 的映射是 $c \mapsto \Phi(cg^{-1})$。映射 $c \mapsto cg^{-1}$ 是 $G$-模的复形 $F \to F$ 之间的态射，它覆盖 $\mathbb{Z}$ 上的恒等映射。所以它与恒等映射同伦（@thm:resl-comparison）。
2. 现在 $f^g = g^{-1}f$，所以 $g^{-1}$ 在 $H^n(G, A)$ 上的作用是恒等映射，$g$ 的作用也是恒等映射。但它也以 $m$ 作用。
3. 矩阵 $-1$ 位于中心，并以 $m = -1$ 作用。所以 $2$ 零化该群。此外 $3$ 也零化它，因为 $3$ 零化该模。所以它是 $0$。
:::

::: solution exr:grco-normalized
1. 设 $g_i = g_{i+1}$。在 $d(g_0, \dots, g_n)$ 中，不含 $g_i$ 且不含 $g_{i+1}$ 的项相等且符号相反。其余各项仍有两个相等的相邻项。所以 $dD_n \subseteq D_{n-1}$。在 @thm:grco-bar 的证明中，同伦 $h$ 把 $D_n$ 映到 $D_{n+1}$，所以它作用在 $F/D$ 上，且 $F/D \to \mathbb{Z}$ 仍可缩。模 $F_n/D_n$ 在所有 $g_i \neq 1$ 成立的 $[g_1 | \cdots | g_n]$ 上自由。
2. 归一化的余链是 $F_n/D_n \to A$ 的同态，所以这些余链通过 @eq:grco-resolution 计算 $H^n(G, A)$。商 $F \to F/D$ 是 $\mathbb{Z}$ 上的恒等映射给出的两个自由分解之间的态射，所以它是同伦等价。所以归一化余链的包含在上同调上是同构。
:::

::: solution exr:grco-rational
1. 第一个断言是 @cor:grco-annihilate，第二个是 $0 \to \mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z} \to 0$ 的长正合序列。
2. $H^2(G, \mathbb{Z}) \cong \operatorname{Hom}(G, \mathbb{Q}/\mathbb{Z}) = \operatorname{Hom}(G^{\mathrm{ab}}, \mathbb{Q}/\mathbb{Z})$。对阶为 $n$ 的循环群，它有 $n$ 个元素，而有限阿贝尔群是循环群的乘积。对于 $S_3$，最大的阿贝尔商是 $C_2$，所以 $H^2(S_3, \mathbb{Z}) = \mathbb{Z}/2$。
:::

::: solution exr:grco-coprime
设 $m = [E : N]$。阶为 $m$ 的子群与 $N$ 的交只有 $1$，所以它是补群。

1. 设 $M = N_E(P) \neq E$。由于 $E = NM$，有 $M/(M \cap N) \cong E/N$，其阶为 $m$。由归纳法，$M \cap N$ 在 $M$ 中有补。它的阶为 $m$。
2. 若$N = 1$，则取$E$。否则令$P \neq 1$为$N$的一个Sylow子群，令$Z$为其中心。则$Z \neq 1$，因为$P$是$p$-群。它在$E$中是正规的，因为用$x \in E$作共轭会把$P$映到$P$，从而把$Z$映到$Z$。由归纳法，$N/Z$在$E/Z$中有补子群$K/Z$，且$K$的阶为$\lvert Z \rvert m$。由@thm:grco-schur-zassenhaus，阿贝尔群$Z$在$K$中有补子群。它的阶为$m$。
3. 设$N \neq 1$，令$A$为$N$的导出列中最后一个$\neq 1$的项。它是阿贝尔的，且在$E$中正规。设$H$和$H'$是$N$的补子群。则$HA/A$和$H'A/A$是$N/A$在$E/A$中的补子群。由归纳法，它们共轭，因此经过一次共轭后有$HA = H'A$。在这个群中，$H$和$H'$是$A$的补子群，所以由@thm:grco-schur-zassenhaus可知它们共轭。

若$N$不可解，则由费特-汤普森定理，$\lvert N \rvert$为偶数。因此$m$为奇数，$E/N$可解。此时补子群也共轭，只需再用一次归纳法。
:::

::: solution exr:grco-periodic
1. 由@thm:grco-shapiro，$H^n(H, B) \cong H^n(G, \operatorname{Coind}_H^GB) \cong H^{n+d}(G, \operatorname{Coind}_H^GB) \cong H^{n+d}(H, B)$。
2. 设$P$和$P'$分别为两个因子的分解@eq:grco-periodic。复形$P \otimes P'$是$\mathbb{Z}$上的复形，由$\mathbb{Z}[C_p] \otimes \mathbb{Z}[C_p] = \mathbb{Z}[C_p \times C_p]$上的自由模组成，它是$\mathbb{Z} \otimes \mathbb{Z} = \mathbb{Z}$的分解，正如@prop:grco-cup-rules第4部分所述。在$n$次，它是各$P_i \otimes P'_{n-i}$的直和，所以是秩为$n + 1$的自由模。对到$\mathbb{F}_p$的同态，元素$s - 1$和$N$分别作用为$0$和$p = 0$。因此所有微分都是$0$，维数为$n + 1$。
3. 对具有周期上同调的群，值$\dim H^n(G, \mathbb{F}_p)$只取有限多个。它们有限，由@exr:grco-finite可知。由第1部分，对其子群也成立，所以$C_p \times C_p$不在其中。在阶为$8$的群中，只有$C_8$和$Q_8$没有子群$C_2 \times C_2$。
:::

::: solution exr:grco-gaussian
1. 由@cor:grco-cyclic-algebra可知，该群是$\mathbb{Q}^\times/N(\mathbb{Q}(i)^\times)$，且$N(a + bi) = a^2 + b^2$。所有平方都是范数。因此，该群是$\mathbb{F}_2$上的向量空间，且$-1$，素元生成它。素元$2 = 1 + 1$是一个范数，每个$p \equiv 1 \pmod 4$（@thm:ufd-two-squares）也是范数。现在设$x = \pm p_1 \cdots p_r$，其中不同的素元为$p_j \equiv 3 \pmod 4$，是一个范数。则$x > 0$。假设$r \geq 1$，并将$xc^2 = a^2 + b^2$写成整数形式。由@thm:ufd-gaussian-primes知，$p_1$是$\mathbb{Z}[i]$中的素元，它同时整除$a + bi$和$a - bi$，且整除次数相同。因此，$p_1$整除$a^2 + b^2$的偶次幂，但整除$xc^2$的奇次幂。这是一矛盾。所以这些类是独立的。
2. $3$的循环代数，其中$i^2 = -1$、$u^2 = 3$、$iu = -ui$。它的类不是$0$。由韦德伯恩定理，次数为$2$的代数若不是矩阵代数，就是除代数。另一个代数的类是$-1$，与它不同。
:::

::: solution exr:grco-koszul
1. 对$\mathbb{Z} = \langle s \rangle$，令$P$为@thm:grco-free的分解$0 \to \mathbb{Z}[s^{\pm 1}] \xrightarrow{s - 1} \mathbb{Z}[s^{\pm 1}]$，令$P'$为$t$的分解。如@exr:grco-periodic所示，$P \otimes P'$是$\mathbb{Z}$在$\mathbb{Z}[G]$上的自由分解，其秩为$1$、$2$、$1$。采用张量积的符号后，这些映射恰为给定映射：$e_s \otimes e_t$映到$(s - 1)e_t - (t - 1)e_s$。
2. 在$\operatorname{Hom}_G(-, \mathbb{Z})$上所有映射都是$0$。因此，群在度数$0$、$1$、$2$和$0$上的$\mathbb{Z}$、$\mathbb{Z}^2$、$\mathbb{Z}$分别为。
3. 函数$f$是双线性的，所以是上循环。设$K$为第1部分的复形。映射$e_s \mapsto [s]$、$e_t \mapsto [t]$和$e_s \otimes e_t \mapsto [s | t] - [t | s]$构成$K \to F$的一部分，它是$\mathbb{Z}$上恒等映射之上的同态，因为由@eq:grco-bar可得$d([s | t] - [t | s]) = (s - 1)[t] - (t - 1)[s]$。它是同伦等价，所以同构$H^2(G, \mathbb{Z}) \to \mathbb{Z}$是$f \mapsto f(s, t) - f(t, s)$。对我们的$f$，它是$1 - 0 = 1$。在$E_{mf}$中，令$x$和$y$分别为$(0, s)$和$(0, t)$的提升，并令$z = (1, 1)$。则$z$是中心元，且$xy = z^myx$。当$m = 0$时，该群是$\mathbb{Z}^3$；当$m = \pm 1$时，它是对角线上为$1$、下方为$0$的$3$阶整数矩阵群。
:::

::: solution exr:grco-dimension-one
1. 用$0 \to I_G \to \mathbb{Z}[G] \to \mathbb{Z} \to 0$对第一个变量作次数平移：$n \geq 1$时$H^{n+1}(G, A) = \operatorname{Ext}^{n+1}(\mathbb{Z}, A) \cong \operatorname{Ext}^n(I_G, A)$。所以该条件是说，对所有$n \geq 1$和所有$A$，$\operatorname{Ext}^n(I_G, A) = 0$；也就是说，$I_G$是投射的。
2. 对子群$H$用@thm:grco-shapiro。有限循环子群$C_n$若满足$n > 1$，则有$H^2(C_n, \mathbb{Z}) \neq 0$。
3. stallings的主要一步是一个关于端点的定理。设一个有限生成群有多个端点，且除$1$外不含有限阶元素。则它是无限循环群，或是两个群的自由积$\neq 1$。你的报告应说明，取值在$\mathbb{F}_2[G]$中的上同调如何计算端点，以及维数条件为何能给出多于一个端点。两个因子中生成元的个数都减少，归纳法由此终止。
:::

::: solution exr:grco-quillen
1. 由@ex:grco-cyclic，所有群的维数为$1$。设$x$为满足$x(s) = 1$的上循环。上循环$x \cup x$在$(s, s)$处的值为$1$，所以它是@eq:grco-carry的$c_1$，它的类不是$0$。事实上，$x \cup x$是$t$在$H^2(C_2, \mathbb{F}_2)$中的像$\bar t$：由@prop:grco-cyclic-ring，$\bar t$生成这个群，它有两个元素。所以乘以$x^2$在次数$\geq 1$上是同构，在次数$0$上也是同构。因此所有$x^n$都不同于$0$。
2. $r$个@eq:grco-periodic的张量积在度$n$处对每个$(i_1, \dots, i_r)$有一个秩为$1$的自由模，其和为$n$，且所有边界算子变为$0$，如@exr:grco-periodic所示。这样的序列数目为$\binom{n + r - 1}{r - 1}$。
3. 最大的$r$在$Q_8$时是$1$，在$D_4$时是$2$。这与@exr:grco-compute-eight一致：$D_4$的维数像次数为$1$的多项式那样增长，而$Q_8$的维数保持有界。你的报告应说明，与共轭和包含相容的$H^\ast(C_p^r, \mathbb{F}_p)$族中的每个类，在经过$p^k$次幂后，在什么意义下来自$G$。
:::

::: solution exr:grco-compute-eight
测试`TestOrderEight`输出这些维数。

| $G$ | $n = 0$ | $n = 1$ | $n = 2$ | $n = 3$ |
| --- | --- | --- | --- | --- |
| $C_8$ | 1 | 1 | 1 | 1 |
| $C_4 \times C_2$ | 1 | 2 | 3 | 4 |
| $C_2^3$ | 1 | 3 | 6 | 10 |
| $D_4$ | 1 | 2 | 3 | 4 |
| $Q_8$ | 1 | 2 | 2 | 1 |

在度数$1$时，该群是$\operatorname{Hom}(G, \mathbb{F}_2)$，其维数是$G^{\mathrm{ab}}$中偶数阶因子的个数：$C_8$，$C_4 \times C_2$，$C_2^3$，$C_2^2$和$C_2^2$。群$C_4 \times C_2$与$D_4$具有相同的维数，因此这些数值无法区分所有群。
:::

::: solution exr:grco-lean-hilbert
假设与断言是`IsMulCocycle₁`和`IsMulCoboundary₁`的定义。

```lean
import Mathlib

example {K L : Type*} [Field K] [Field L] [Algebra K L]
    [FiniteDimensional K L] (f : Gal(L/K) → Lˣ)
    (hf : ∀ g h, f (g * h) = g • f h * f g) :
    ∃ b : Lˣ, ∀ g, g • b / b = f g :=
  groupCohomology.isMulCoboundary₁_of_isMulCocycle₁_of_aut_to_units f hf
```
:::
