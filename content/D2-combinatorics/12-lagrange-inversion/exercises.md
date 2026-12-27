---
title: 练习
---

::: exercise exr:lgi-motzkin-iteration {level=1}
设 $T = x(1 + T^2)$。

1. 用迭代@eq:lgi-iteration求出$T$到$x^7$的系数。
2. 再用@eq:lgi-lagrange找出它们，并证明$[x^{2m+1}] \, T = C_m$和$[x^{2m}] \, T = 0$。
3. $T$计数的对象是哪些平面树？
:::

::: exercise exr:lgi-fuss-small {level=1}
1. 利用@def:lgi-fuss-catalan计算：$C^{(3)}_n$在$n \le 5$时的值，以及$C^{(4)}_n$在$n \le 4$时的值。
2. 画出有2个内部节点的3棵三元树，以及有$m = 4$和2个内部节点的4棵树。
3. 验证$C^{(2)}_n = C_n$和$C^{(1)}_n = 1$。案例$m = 1$包含哪些树？
:::

::: exercise exr:lgi-rooted-small {level=1}
1. 画出 $\{1, 2, 3\}$ 上 9 棵带根标号树，并验证 $3^{3-1} = 9$。
2. $[4]$ 上共有 64 棵带根标号树。其中根为 1 的有几棵？根有三个孩子的有几棵？
3. 求$T = x e^T$的前四个系数，利用@eq:lgi-iteration，并与$n^{n-1}/n!$比较。
:::

::: exercise exr:lgi-inverses {level=1 compute=true}
求每个级数的复合逆的前四个非零系数，使用@thm:lgi-lagrange-inversion与$\phi(w) = w/F(w)$。

1. $F(w) = \sin w$.
2. $F(w) = \log(1 + w)$。用$e^x - 1$核对结果。
3. $F(w) = w e^{-w^2}$.
:::

::: exercise exr:lgi-powers {level=2}
设$P$是平面树的级数，满足$P = x/(1 - P)$。

1. 求$[x^n] \, P^k$由@eq:lgi-powers得出，并对照$P^2$的系数检验至$x^5$。
2. 证明$P - P^2 = x$，因此得$P = (1 - \sqrt{1 - 4x})/2$；再由$P^2 = P - x$重新求出$k = 2$的$[x^n] \, P^k$。
3. 长度为$2n$的 Dyck 路径在部分步骤回到高度 0。把其中恰好有$k$次回到 0 的路径，与$k$的平面树序列配对，并求这种路径的个数。
:::

::: exercise exr:lgi-leaves {level=2}
1. 使用@thm:lgi-lagrange-inversion与$\phi(w) = u + w/(1 - w)$来计算具有$n$个节点和$j$个叶节点的平面树，其中$u$表示一个叶节点。
2. 证明该计数在$n \ge 2$时为$\frac{1}{n} \binom{n}{j} \binom{n - 2}{j - 1}$，并证明它等于@def:smb-narayana的$N(n - 1, j)$。
3. 对$n = 5$由@eq:lgi-degrees的度序列求和，得到相同的计数。
:::

::: exercise exr:lgi-forests-count {level=2 compute=true}
1. 列出根恰为 1 和 2 的$\{1, 2, 3\}$上的森林，并用@thm:lgi-forests验证$k n^{n-k-1}$。
2. 证明$[n]$上所有有根森林的个数为$(n + 1)^{n-1}$：添加一个新顶点$0$，并把它与所有根相连。
3. 由@eq:lgi-burmann从级数$e^{T(x)}$中求出相同的数。
:::

::: exercise exr:lgi-abel-small {level=2}
1. 对$n = 1$和$n = 2$手动检验@eq:lgi-abel。
2. 对$n = 3$，将$a = 1$和$b = 0$代入@eq:lgi-abel，并把两边都理解为函数计数。
3. 由乘积$e^{aT} e^{bT} = e^{(a+b)T}$推出第二个阿贝尔恒等式$\sum_k \binom{n}{k} (k + a)^{k-1}(n - k + b)^{n-k-1} = \frac{a + b}{ab}(n + a + b)^{n-1}$。
:::

::: exercise exr:lgi-degree-counts {level=2}
1. 有多少棵有 10 个节点的平面树，其中有 3 个节点有 2 个子节点，3 个节点有 1 个子节点，4 个是叶节点？
2. 在$[8]$上，度按$3, 3, 2, 2, 1, 1, 1, 1$的顺序给出的标号树有多少棵？
3. 在$[n]$上，是路径的标号树有多少棵？按度为 1 的顶点求和，用@eq:lgi-labelled-degrees检验答案。
:::

::: exercise exr:lgi-schroeder {level=2 compute=true}
考虑那些每个节点要么没有孩子，要么至少有两个孩子的平面树。

1. 用@prop:lgi-lukasiewicz证明：有$j \ge 2$个叶子和$i$个其他节点的这种树的个数为$\frac{1}{i + j} \binom{i + j}{i} \binom{j - 2}{i - 1}$。
2. 对$j \le 6$，计算有$j$个叶子的这种树的个数。它们是小的施罗德数$1, 1, 3, 11, 45, 197$。
:::

::: exercise exr:lgi-cycle-lemma-proof {level=3}
用循环引理证明@thm:lgi-lagrange-powers，不使用@thm:lgi-plane-trees-degrees。按权重$\phi_{c_1} \cdots \phi_{c_n}$把词语$(c_1, \dots, c_n)$分组，并将和$n - k$分入旋转类，用@prop:lgi-lukasiewicz计算每一类中的森林词个数。
:::

::: exercise exr:lgi-residue-powers {level=3}
1. 仿照@thm:lgi-lagrange-inversion的证明，用形式留数直接证明拉格朗日-伯尔曼公式@eq:lgi-burmann。
2. 证明第二种形式@eq:lgi-burmann-second：$[x^n] \, H(T)/(1 - x\phi'(T)) = [w^n] \, H(w)\phi(w)^n$。
3. 利用第 2 部分证明$\sum_n \binom{2n}{n} x^n = 1/\sqrt{1 - 4x}$。
:::

::: exercise exr:lgi-labelled-proof {level=3}
对$n$用归纳法证明@thm:lgi-labelled-degrees。某个$d_i$为 1，设为$d_n = 1$。去掉叶子$n$，对其邻点求和，并利用多项系数满足的递推关系。将此证明与 D1 中的 Prüfer 双射进行比较。
:::

::: exercise exr:lgi-dwass-proof {level=3}
1. 不使用生成函数，用循环引理和家族树的 Łukasiewicz 词证明@thm:lgi-dwass对$k = 1$成立。
2. 对后代分布$p_0 = 1 - p$，$p_2 = p$，求$\mathbb{P}(N = 2m + 1)$，并通过求级数的和证明$\mathbb{P}(N < \infty) = \min\bigl(1, (1 - p)/p\bigr)$。
3. 对参数为$\lambda < 1$的泊松分布，证明$\mathbb{P}(N = n)$按$n^{-3/2} (\lambda e^{1 - \lambda})^n$的速度衰减。
:::

::: exercise exr:lgi-lagrange-paper {level=4 source=lagrange1770b}
兰兰于 1770 年发现他的级数，用来求解方程$\alpha - x + \varphi(x) = 0$，以得到$\alpha$附近的根$x$。阅读他论文的第一部分。用@thm:lgi-burmann的记号叙述他关于根的函数$\psi(x)$的公式，并将其应用于开普勒方程$u - e \sin u = M$，求出$u$到$e^3$阶。
:::

::: exercise exr:lgi-raney {level=4 source=raney1960}
兰兰证明了循环引理，并用它证明了拉格朗日公式。阅读他的论文，说明他的函数复合模式如何对应本章的 Łukasiewicz 词。对级数$B_m(x)$和$B_m = 1 + x B_m^m$，证明他的恒等式：幂$B_m^r$的系数为$\frac{r}{mn + r}\binom{mn + r}{n}$。
:::

::: exercise exr:lgi-gessel {level=4 source=gessel2016}
兰兰的综述汇集了拉格朗日反演的多种形式和证明。阅读其中关于多元公式的部分，并用它来计算红蓝两色节点的平面树的个数：红节点的孩子只能是蓝节点，蓝节点的孩子可以是任意颜色。
:::

::: exercise exr:lgi-lambert-branches {level=4 source=corless1996}
兰兰和合作者命名了朗伯 W 函数，并收集了它的各种应用。阅读他们关于分支和级数的部分。证明$W(x)$在 0 处的级数在$\lvert x \rvert < 1/e$时收敛，并求出$W$在分支点$x = -1/e$附近按$p = \sqrt{2(ex + 1)}$的幂展开的级数，展开到$p^3$。
:::

::: exercise exr:lgi-progeny {level=4 source=dwass1969}
阅读 Dwass 的论文和 Otter 1949 年的论文@otter1949。用局部极限定理证明：对于方差$\sigma^2 > 0$有限、且不集中在格点$d\mathbb{Z}$上的临界后代分布，当$d > 1$时，@eq:lgi-critical成立。然后证明：具有$p_0 > 0$的超临界过程，在条件下最终灭绝时，是一个亚临界过程，其后代概率生成函数为$\phi(qw)/q$，其中$q$是灭绝概率。
:::
