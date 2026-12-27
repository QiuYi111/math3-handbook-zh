---
title: 练习
---

::: exercise exr:bsdm-traces-37 {level=1}
设$E$为$y^2 + y = x^3 - x$。数出$E$在$\mathbb{F}_2$、$\mathbb{F}_3$和$\mathbb{F}_5$上的点数，并求出$a_2$、$a_3$、$a_5$以及@eq:bsdm-partial-product的因子$N_p/p$。
:::

::: exercise exr:bsdm-conductor-32 {level=1}
设$E$为$y^2 = x^3 - x$。（a）求$\Delta$和$c_4$，并证明2是唯一的不好的素数。（b）解释为什么该方程在2处是最小的。（c）证明在2处的约化是加性的，所以$E$不是半稳定的。（d）由泰特的算法，导子为$32$[@cremona1997]。这用到@def:bsdm-conductor的哪一部分？
:::

::: exercise exr:bsdm-frey-odd {level=1}
取@fig:bsdm-frey中的示例值$A = 3$、$B = 5$，于是$C = 8$，曲线为$y^2 = x(x - 3)(x + 5)$。求$\Delta$和$c_4$。证明在3和5处的约化是乘性的，如同@prop:bsdm-frey-discriminant的（b）部分所述。
:::

::: exercise exr:bsdm-lean-flt-four {level=1 lean=true}
Mathlib 把`FermatLastTheoremFor 4`证明为`fermatLastTheoremFour`。利用它在 Lean 中证明：对非零自然数$a$、$b$、$c$，有$a^4 + b^4 \ne c^4$，然后对非零整数成立。这涵盖@thm:bsdm-flt的证明中的哪一部分？
:::

::: exercise exr:bsdm-gamma0-cosets {level=1}
（a）证明$\Gamma_0(2)$在$\mathrm{SL}_2(\mathbb{Z})$中的指数为3，陪集代表元为$I$、$S$和$ST$。（b）求代表元$I$或$ST^j$，其中$-5 \le j \le 5$，使其$\Gamma_0(11)$-陪集包含$\begin{pmatrix} 1 & 0 \\ 4 & 1 \end{pmatrix}$。
:::

::: exercise exr:bsdm-parity {level=1}
设 $w(E) = -1$。将 $s = 1$ 代入 @eq:bsdm-functional-equation，并推导出 $L(E, 1) = 0$。弱形式则如何预测 $E(\mathbb{Q})$？
:::

::: exercise exr:bsdm-local-37 {level=2}
对于 37a，模 37 的约化是非分裂乘法的。（a）证明在 37 处的局部因子为 $(1 + 37^{-s})^{-1}$，且 $a_{37^k} = (-1)^k$。（b）求出 $a_{74}$ 和 $a_{111}$。（c）证明 $y^2 + y = x^3 - x$ 在 37 处的约化在有限域 $\mathbb{F}_{37}$ 上恰好有 39 个点，包括节点，无需列出这些点。
:::

::: exercise exr:bsdm-level-eleven-ten {level=2}
（a）展开$q(1 - q)^2(1 - q^2)^2 \cdots (1 - q^{10})^2$到$q^{10}$，其中因子$(1 - q^{11n})^2$不影响结果。检查系数为$1, -2, -1, 2, 1, 2, -2, 0, -2, -2$。（b）对 11a3，取$a_2 = -2$、$a_3 = -1$、$a_5 = 1$和$a_7 = -2$，并用@prop:bsdm-local-factor为$n \le 10$构造$a_n$。比较两者。
:::

::: exercise exr:bsdm-frey-disc {level=2}
对于$y^2 = x^3 + (B - A)x^2 - ABx$，计算$b_2$、$b_4$、$b_6$和$b_8$，然后求$\Delta = -b_2^2b_8 - 8b_4^3 - 27b_6^2 + 9b_2b_4b_6$。不借助根式证明$\Delta = 16A^2B^2(A + B)^2$，并由此推出弗雷曲线的$\Delta = 16(abc)^{2p}$。
:::

::: exercise exr:bsdm-root-number-six {level=2}
设$E_6$为$y^2 = x^3 - 36x$，这是同余数为6的曲线，其导数为$N = 576$。（a）验证$P = (-3, 9)$在$E_6$上，且满足$x(2P) = 25/4$。由第3章推出$P$的阶为无穷大。（b）$E_6(\mathbb{Q})$的秩为1@cremona1997。弱形式和@eq:bsdm-parity分别预测什么根数？（c）程序求出$w = -1$和$L'(E_6, 1) = 1.902460049018$。这与（b）以及@thm:cnum-parity对$n \equiv 6 \pmod 8$的规则一致吗？
:::

::: exercise exr:bsdm-compute {level=2 compute=true}
用`examples/T4/lseries`中的`Partial`计算11a3、37a、389a和5077a在61个界$X = 10^{3 + k/20}$、$0 \le k \le 60$处的$P_E(X)$。对点$(\log\log X, \log P_E(X))$用最小二乘法拟合一条直线，并将斜率与秩比较。在9个界$X = 10^{k/4}$、$4 \le k \le 12$上重复拟合。哪个范围给出的斜率更接近秩？
:::

::: exercise exr:bsdm-l-eleven {level=2}
对于11a3，使用@eq:bsdm-l-one与$w = 1$和$e^{-2\pi/\sqrt{11}} = 0.1504008$，由项$n \le 7$计算$L(E, 1)$。将部分和与$\Omega_E/25 = 0.2538418609$比较。多少项能给出六位小数？
:::

::: exercise exr:bsdm-convergence-product {level=3}
给出@eq:bsdm-l-function的欧拉乘积在$\operatorname{Re} s > 3/2$时收敛的第二个证明。（a）设$x_p$为复数，每个素数对应一个，满足$\sum_p |x_p| < \infty$和$x_p \ne -1$。证明当$X \to \infty$时，$\prod_{p \le X}(1 + x_p)$收敛到非零极限。（b）将素数$p$处的局部因子写成$1 + x_p(s)$，并证明对$\sigma = \operatorname{Re} s > 3/2$有$|x_p(s)| \le 8p^{1/2 - \sigma}$。（c）推出对$\operatorname{Re} s > 3/2$有$L(E, s) \ne 0$。
:::

::: exercise exr:bsdm-frey-two {level=3}
证明@prop:bsdm-frey-discriminant的（c）部分。（a）将$x = 4X$和$y = 8Y + 4X$代入@eq:bsdm-frey，证明它变为
$$ Y^2 + XY = X^3 + \frac{B - A - 1}{4}X^2 - \frac{AB}{16}X , $$
当$A \equiv 3 \pmod 4$且$32 \mid B$时，其系数为整数。（b）证明新方程满足$\Delta' = (abc)^{2p}/2^8$和$c_4' = A^2 + AB + B^2$。（c）推出在2处的约化为乘性约化，且导数为$\prod_{q \mid abc} q$。
:::

::: exercise exr:bsdm-local-factor-roots {level=3}
给出@prop:bsdm-local-factor中界的第二个证明。设$p$为好素数，并写$1 - a_pT + pT^2 = (1 - \alpha T)(1 - \beta T)$。（a）证明$\alpha$和$\beta$互为复共轭，且满足$|\alpha| = |\beta| = \sqrt{p}$。（b）证明$a_{p^k} = \sum_{i + j = k}\alpha^i\beta^j$，并推出$|a_{p^k}| \le (k + 1)p^{k/2}$。（c）证明$a_{p^k} = (\alpha^{k + 1} - \beta^{k + 1})/(\alpha - \beta)$，并将其与用$\sin((k + 1)\theta)$表示的公式联系起来。
:::

::: exercise exr:bsdm-deduce-flt {level=3}
补全@thm:bsdm-flt证明中的约化步骤。（a）证明$x^p + y^p = z^p$的正整数解可化归为满足$\gcd(x, y, z) = 1$的解，且其各项两两互素，其中恰有一项为偶数。（b）利用$p$为奇数，求出$(x, y, -z)$的一个排列和一个公共符号，使$(a, b, c)$成为正规解。（c）验证@prop:bsdm-frey-discriminant的证明没有用到$a$、$b$、$c$的正性。（d）写出@fig:bsdm-proof-map中的推理链，并指出每一步所用的引用结果。
:::

::: exercise exr:bsdm-birch1965 {level=4 source=birch1965}
本奇和斯温纳顿-戴尔研究了曲线$y^2 = x^3 - Dx$[@birch1965]。（a）设$p \equiv 3 \pmod 4$，其中$p \nmid 2D$。通过将$x$与$-x$配对，证明$N_p = p + 1$。（b）由此推出，对这样的$p$，@eq:bsdm-partial-product的因子对每个$D$都是$1 + 1/p$，因此只有素数$p \equiv 1 \pmod 4$能区分这些曲线。（c）对$D = 1$，程序给出$L(E, 1) = 0.6555143886$和$\Omega_E = 5.2441151086$。计算$L(E, 1)/\Omega_E$。利用$\#E(\mathbb{Q})_{\mathrm{tors}} = 4$和$c_2 = 2$[@cremona1997]，@eq:bsdm-strong预测Ш③的阶是多少？
:::

::: exercise exr:bsdm-frey1986 {level=4 source=frey1986}
弗雷发现，他的曲线的判别式相对于其导数来说过大 [@frey1986]。（a）取$A = 3$、$B = 32$、$C = 35$，它们满足正规解的条件，只是不是$p$次幂。利用@exr:bsdm-frey-two求出$y^2 = x(x - 3)(x + 32)$的最小判别式$\Delta'$和导数$N$。计算$\log|\Delta'|/\log N$。（b）对于由满足$p \ge 5$的解得到的弗雷曲线，证明$\log|\Delta'|/\log N \ge 2p - 8\log 2/\log 6$。（c）斯皮罗猜想：每条曲线的最小判别式都满足$|\Delta| \le C_\varepsilon N^{6 + \varepsilon}$，其中$C_\varepsilon$只依赖于$\varepsilon > 0$。解释为什么有无穷多个素数$p$的解会与这个猜想矛盾。
:::

## 谈谈它

1. @fig:bsdm-opening的乘积不收敛，却能预测这个猜想。它们衡量的是什么？
2. @prop:bsdm-37-check与真值吻合到十位数字。既然第12.6节已经涵盖了秩1的情形，这算多少证据？
3. 讲解它：用@fig:bsdm-proof-map向一位只知道费马大定理陈述的朋友解释，为什么判别式为$16(abc)^{2p}$的曲线不可能存在。
4. 项目：把@fig:bsdm-ranks中的搜索扩展到$|a_4|, |a_6| \le 400$，并使用`Survey`，找出导数小于1000时出现了哪些新的秩2类。
