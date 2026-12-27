---
title: 练习
---

::: exercise exr:tors-order-two-x3-4x {level=1}
求$y^2 = x^3 - 4x$在$\mathbb{Q}$上的2阶点。$E(\mathbb{Q})[2]$是否等于整个$E[2]$？
:::

::: exercise exr:tors-two-three-finite {level=1}
$(2, 3)$是$y^2 = x^3 + 1$上的有限阶点吗？对$P = (2, 3)$，计算$2P$和$3P$，并给出它的阶。
:::

::: exercise exr:tors-delta-x3-8 {level=1}
计算$y^2 = x^3 + 8$的$\Delta$。该方程在哪些素数处有坏约化？它在2处和3处是否最小？曲线在2处和3处是否有坏约化？
:::

::: exercise exr:tors-lean-bound {level=1 lean=true}
对于$y^2 = x^3 + 1$，@thm:tors-nagell-lutz给出的界是$y^2 \mid 4 \cdot 0^3 + 27 \cdot 1^2$。在Lean中，分别在$\mathbb{N}$上和$\mathbb{Z}$上，用`decide`证明$3^2 \mid 4 \cdot 0^3 + 27 \cdot 1^2$。然后同样用`decide`证明，具有$0 < y \leq 27$和$y^2 \mid 27$的$y$恰好是1和3。
:::

::: exercise exr:tors-x3-minus-2 {level=2}
用@thm:tors-nagell-lutz证明$y^2 = x^3 - 2$的挠点群是平凡的。由此推出$(3, 5)$的阶是无穷的。在$p = 5$和$p = 7$处用@thm:tors-reduction-injective验证结果。
:::

::: exercise exr:tors-x3-plus-4 {level=2}
通过在$\mathbb{F}_5$和$\mathbb{F}_7$上数点，求$y^2 = x^3 + 4$的挠点群。为什么不能使用$p = 3$？$\#\tilde{E}(\mathbb{F}_3)$会错误地暗示什么？
:::

::: exercise exr:tors-psi3-general {level=2}
设$K$是一个域，其中$2 \neq 0$且$3 \neq 0$，$E : y^2 = f(x) = x^3 + ax + b$是定义在$K$上的椭圆曲线。（a）证明$\psi_3' = 12f$。（b）由此推出$\psi_3$在$\overline{K}$中有四个不同的根。（c）由此推出$E$在$\overline{K}$上恰好有八个3阶点。
:::

::: exercise exr:tors-37a {level=2}
求37a的挠点群，其曲线为$y^2 + y = x^3 - x$。（a）使用它的短形式$Y^2 = X^3 - 16X + 16$和@thm:tors-reduction-injective在$p = 3, 5, 7$处。（b）尽管37a在2处有好约化，为什么（a）不能使用$p = 2$？（c）在$p = 2$和$p = 3$处，用所引用的适用于长方程的定理形式重新求出这个界。
:::

::: exercise exr:tors-x3-plus-4x {level=2}
求出$y^2 = x^3 + 4x$的所有挠点，并用@alg:tors-nagell-lutz证明其挠点群是4阶循环群。
:::

::: exercise exr:tors-order-five {level=2}
塔特正规形式$E(1, 1)$是$y^2 - y = x^3 - x^2$。计算它的判别式和$P = (0, 0)$的倍数，并验证$P$的阶是5，与@prop:tors-tate-normal-form的预测一致。
:::

::: exercise exr:tors-mordell-table {level=2 compute=true}
用@alg:tors-nagell-lutz计算$y^2 = x^3 + k$在$1 \leq |k| \leq 100$范围内的$E(\mathbb{Q})_{\mathrm{tors}}$。对于哪些$k$，存在3阶点？用@prop:tors-order-three-flex解释答案。
:::

::: exercise exr:tors-levels {level=3}
设$p$为素数，并设$P \in E(p)$的层级为$k \geq 1$，其中曲线如@thm:tors-filtration所述。（a）利用定理的第2部分证明：对每个$n \geq 1$，$nP \neq O$，且$nP$的层级为$k + v_p(n)$。（b）再次推出定理的第3部分。（c）把（a）的结果与@fig:tors-filtration对照。
:::

::: exercise exr:tors-filtration-proof {level=3}
补全@thm:tors-filtration的证明中的两个步骤。（a）由@eq:tors-ts-curve导出点$(t_1, s_1)$处的切线斜率，并验证当$t_1 = t_2$且$s_1 = s_2$时它等于$V/U$。（b）令$\mathbb{Z}_{(p)}$为满足$v_p(r) \geq 0$的有理数$r$构成的环。证明$P \mapsto t(P)$诱导了单射同态$E(p^k)/E(p^{5k}) \to p^k\mathbb{Z}_{(p)}/p^{5k}\mathbb{Z}_{(p)}$。（c）由此推出$E(p^k)/E(p^{k+1})$同构于$\mathbb{Z}/p\mathbb{Z}$的一个子群。
:::

::: exercise exr:tors-reduction-proof {level=3}
设$E : y^2 = x^3 + ax + b$，其中$a, b \in \mathbb{Z}$且$p \nmid 2(4a^3 + 27b^2)$。(a) 证明$\tilde{P}$与三元组$(X, Y, Z)$的选取无关，并且它在$\tilde{E}$上。(b) 不用@thm:tors-filtration，证明$E$在$\overline{\mathbb{Q}}$上的三个 2 阶点，若是有理的，约化后仍是三个互不相同的 2 阶点。
:::

::: exercise exr:tors-order-nonzero-y {level=3}
（a）在短形式$y^2 = x^3 + ax + b$上，证明$n \geq 3$阶点满足$y \neq 0$。（b）在$y^2 - xy - 4y = x^3 - 4x^2$上，证明$(4, 0)$的阶是7，因此（a）对长形式不成立。那里用什么坐标条件代替$y \neq 0$？（c）设$a, b \in \mathbb{Z}$，其中$4a^3 + 27b^2$无平方因子。证明除$O$以外的每个挠点都满足$y \in \{0, 1, -1\}$，并求出$y^2 = x^3 + x + 1$的挠点群。
:::

::: exercise exr:tors-psi-degree {level=3}
证明@prop:tors-division-recursion的第1部分。对奇数$n$记$\psi_n = q_n$，对偶数$n$记$\psi_n = y\,q_n$，并对$n$用@alg:tors-division的递推关系进行归纳。验证每一步中两个乘积的次数相同，并且当$n$为奇数时，它们的首项系数相差$n$；当$n$为偶数时，相差4。
:::

::: exercise exr:tors-lutz {level=4 source=lutz1937}
兰兰在$\mathbb{Q}_p$域上证明了该定理，该域由$p$-进数组成，其中$v_p$可扩展为遵循相同规则的赋值。（a）仔细检查@lem:tors-denominators和@thm:tors-filtration，并验证每一步对$a, b \in \mathbb{Z}_p$和$E(\mathbb{Q}_p)$中的点都成立。（b）由此推出$E(\mathbb{Q}_p)$中的有限阶点满足$v_p(x) \geq 0$和$v_p(y) \geq 0$。（c）为什么这能逐个素数地得到@thm:tors-nagell-lutz中的整性？
:::

::: exercise exr:tors-mazur-list {level=4 source=mazur1977}
假设@thm:tors-mazur。（a）证明有4阶和3阶有理点的曲线，其挠点群为$\mathbb{Z}/12\mathbb{Z}$。（b）证明$E[2]$全部为有理点且有3阶点的曲线，其挠点群为$\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/6\mathbb{Z}$。（c）证明挠点群至多有16个点，并且其阶决定了群，只有阶为4、8和12时例外。
:::
