---
title: 答案与解法
---

## 自查

::: answer chk:itp-problem
1. $\det V = (1 - 0)(3 - 0)(3 - 1) = 6$.
2. $\ell_1(x) = \frac{(x - 0)(x - 3)}{(1 - 0)(1 - 3)} = -\frac{1}{2} x (x - 3)$，它在$0$和$3$处的值为$0$，在$1$处的值为$1$。
3. 多项式$q$本身属于$\mathcal{P}_n$，且取给定值，因此插值多项式是唯一的。
:::

::: answer chk:itp-barycentric
1. $\ell(x) = x^2 - 1$，$w_0 = -\frac{1}{2}$，$w_1 = \frac{1}{2}$。第二个形式的分子是$\bigl( f_1 (x + 1) - f_0 (x - 1) \bigr)/(2(x^2 - 1))$，分母是$1/(x^2 - 1)$，所以$p(x) = \frac{1}{2} \bigl( f_0 (1 - x) + f_1 (1 + x) \bigr)$，即那条直线。
2. 共需$5n$次运算：$n + 1$个差、作$n + 1$次除法、两次加法。加入新节点$x_{n + 1}$时，每个旧$w_j$都除以$x_j - x_{n + 1}$，并需要一个新权重，共需$O(n)$次运算。
3. 权重同时出现在分子和分母中，因此可以约去一个公因式。
:::

::: answer chk:itp-newton
1. $f[1, 2] = -\frac{1}{2}$，$f[2, 4] = -\frac{1}{8}$，所以$f[1, 2, 4] = (-\frac{1}{8} + \frac{1}{2})/3 = \frac{1}{8}$。
2. $f[0, 1] = 1$，$f[1, 2] = 3$，$f[0, 1, 2] = 1$，所以$p(x) = 1 + x + x(x - 1) = 1 + x^2$。
3. 它是$0$：插值函数就是$f$本身，其中$x^{n}$的系数是$0$。
:::

::: answer chk:itp-error
1. 这里$\lvert \ell(x) \rvert = \lvert (x - x_0)(x - x_1) \rvert \le h^2/4$，所以误差至多为$\lVert f'' \rVert_\infty h^2/8$。
2. 取$n = 2$、$h = \pi/4$和$\lVert \sin''' \rVert_\infty = 1$，上界为$\frac{1}{3!} \cdot \frac{2! \, h^3}{4} = \frac{h^3}{12} \approx 0.040$。
3. 对于$f \in \mathcal{P}_{n + 1}$，其首项系数为$c$，$f - p_n$属于$\mathcal{P}_{n + 1}$，在节点处为零且首项系数为$c$，因此等于$c \, \ell$。由于$f^{(n + 1)} = (n + 1)! \, c$，任意$\xi$均可成立。
:::

::: answer chk:itp-runge
1. $\lambda_n(x) = \sum_j \lvert \ell_j(x) \rvert \ge \bigl\lvert \sum_j \ell_j(x) \bigr\rvert = 1$.
2. 节点是$1, 0, -1$，权重与$\frac{1}{2}, -1, \frac{1}{2}$成正比。所以$p(x) = \Bigl( \frac{f_0}{2(x - 1)} - \frac{f_1}{x} + \frac{f_2}{2(x + 1)} \Bigr) \Big/ \Bigl( \frac{1}{2(x - 1)} - \frac{1}{x} + \frac{1}{2(x + 1)} \Bigr)$。
3. 由Go的例子$\Lambda_{40} \approx 3.31$，因子$1 + \Lambda_{40}$至多约为$4.3$。
:::

::: answer chk:itp-hermite
1. 由@eq:itp-hermite-error，取$f^{(4)} = 24$和$x^4 - p(x) = x^2 (x - 1)^2$，得$p(x) = 2x^3 - x^2$。
2. $\frac{1}{2}$处的误差是$\frac{1}{16}$。该公式得出$\frac{24}{4!} \ell(\frac{1}{2})^2 = \frac{1}{16}$，数值相同，因为$f^{(4)}$是常数。
3. 共有$3(n + 1)$个条件，而$p \in \mathcal{P}_{3n + 2}$。
:::

::: answer chk:itp-splines
1. 这条直线是$s(x) = x$。右端项$6(d_i - d_{i - 1})$为$0$，所以所有$M_i = 0$。
2. 是的。在$x = 1$处，两段的值都是$1$，斜率都是$3$，二阶导数都是$6$。
3. 自然样条满足$s''(a) = 0 \ne f''(a)$，所以$s \ne f$。
:::

## 练习题

::: hint exr:itp-three-forms
节点$0, 1, 2, 3$的权重是$-\frac{1}{6}, \frac{1}{2}, -\frac{1}{2}, \frac{1}{6}$。
:::

::: solution exr:itp-three-forms
1. $a_0 = 1$，其余各行给出$a_1 + a_2 + a_3 = -1$、$2a_1 + 4a_2 + 8a_3 = 2$、$3a_1 + 9a_2 + 27a_3 = 3$。所以$p(x) = 1 - 5x + 5x^2 - x^3$。
2. 拉格朗日：$p(x) = -\frac{1}{6}(x - 1)(x - 2)(x - 3) - \frac{3}{2} x (x - 1)(x - 3) + \frac{2}{3} x (x - 1)(x - 2)$，因为$f_1 = 0$。牛顿：表中第一列为$-1, 3, 1$，第二列为$2, -1$，第三列为$-1$，所以$p(x) = 1 - x + 2x(x - 1) - x(x - 1)(x - 2)$。
3. 三种形式都给出$p(1.5) = 1.375$：例如牛顿形式中的$1 - 1.5 + 1.5 + 0.375$。
:::

::: hint exr:itp-weights-three
$w_j = 1/\prod_{k \ne j} (x_j - x_k)$.
:::

::: solution exr:itp-weights-three
1. $w_0 = 1/((-1)(-3)) = \frac{1}{3}$, $w_1 = 1/((1)(-2)) = -\frac{1}{2}$, $w_2 = 1/((3)(2)) = \frac{1}{6}$.
2. 在$x = 1$处，各项$w_j/(1 - x_j)$为$\frac{1}{6}, -\frac{1}{2}, -\frac{1}{6}$。分子是$\frac{3}{6} - \frac{1}{2} - \frac{3}{6} = -\frac{1}{2}$，分母是$-\frac{1}{2}$，所以$p(1) = 1$。
3. 由$p(x) = 1 + bx + cx^2$以及$-b + c = 2$和$2b + 4c = 2$，得$p(x) = x^2 - x + 1$，并且$p(1) = 1$。
:::

::: hint exr:itp-table-power
第3部分要求用关于$k$的归纳法证明$f[j, \dots, j + k] = 2^{j}/k!$。
:::

::: solution exr:itp-table-power
1. 各列依次是$1, 2, 4, 8$；然后是$1, 2, 4$；然后是$\frac{1}{2}, 1$；然后是$\frac{1}{6}$。
2. $p(1.5) = 1 + 1.5 + \frac{1}{2} \cdot 1.5 \cdot 0.5 + \frac{1}{6} \cdot 1.5 \cdot 0.5 \cdot (-0.5) = 2.8125$，而$\sqrt{8} = 2.8284$。
3. 当$k = 0$时，它是$2^{j}$。由@eq:itp-divided-rec，$f[j, \dots, j + k] = \bigl( 2^{j + 1} - 2^{j} \bigr)/((k - 1)! \, k) = 2^{j}/k!$。取$j = 0$。
:::

::: hint exr:itp-lebesgue-small
对于三个节点，$\lambda_2$是偶函数，所以只需考察$[0, 1]$，其中只有$\ell_0$改变符号。
:::

::: solution exr:itp-lebesgue-small
1. $\ell_0 = (b - x)/(b - a)$和$\ell_1 = (x - a)/(b - a)$在$[a, b]$上非负，且和为$1$。
2. $\ell_0 = \frac{1}{2} x (x - 1)$，$\ell_1 = 1 - x^2$，$\ell_2 = \frac{1}{2} x (x + 1)$。在$[0, 1]$上，$\lambda_2(x) = \frac{1}{2} x(1 - x) + 1 - x^2 + \frac{1}{2} x (x + 1) = 1 + x - x^2$。由对称性，$\lambda_2(x) = 1 + \lvert x \rvert - x^2$，最大值$\frac{5}{4}$在$x = \pm \frac{1}{2}$处取得。
:::

::: hint exr:itp-vandermonde-columns
在这些运算之后，第$i$行第$j \ge 1$列是$x_i^{j - 1}(x_i - x_0)$。
:::

::: solution exr:itp-vandermonde-columns
从右向左进行时，第$j - 1$列在第$j$列使用它时仍保持不变，而且这些操作不改变行列式。第$0$行变为$(1, 0, \dots, 0)$，所以行列式等于各行$i = 1, \dots, n$、元素为$x_i^{j - 1}(x_i - x_0)$、$j = 1, \dots, n$的行列式的值。从每一行提出因子$x_i - x_0$。剩下的是$x_1, \dots, x_n$的 Vandermonde 行列式，所以$\det V = \prod_{i \ge 1} (x_i - x_0) \det V(x_1, \dots, x_n)$，归纳即得乘积公式。
:::

::: hint exr:itp-sin-five
$\lvert \sin^{(5)} \rvert = \lvert \cos \rvert \le 1$. 将 $n! / 4 = 6$ 与 $[0, 4]$ 上 $\lvert t (t - 1)(t - 2)(t - 3)(t - 4) \rvert$ 的最大值进行比较。
:::

::: solution exr:itp-sin-five
1. 取$n = 4$和$h = \pi/8$，上界为$\frac{1}{5!} \cdot \frac{4! \, h^5}{4} = \frac{h^5}{20} \approx 4.7 \cdot 10^{-4}$。
2. $\lvert t (t - 1) \cdots (t - 4) \rvert$在$[0, 4]$上的最大值约为$3.63$，而不是$6$，所以用$\lvert \ell \rvert$的真实大小得到$3.63 h^5/120 \approx 2.8 \cdot 10^{-4}$。其余差距来自$\lvert \cos \xi \rvert < 1$。
:::

::: hint exr:itp-powers
次数不超过$n$的多项式的插值多项式就是该多项式本身。
:::

::: solution exr:itp-powers
1. $x^{m}$（其中$m \le n$）的插值多项式是$x^{m}$，它的$x^{n}$项系数在$m = n$时为$1$，在$m < n$时为$0$。
2. 由于$\ell(x) = x^{n + 1} - (x_0 + \dots + x_n) x^{n} + \dots$，多项式$q = x^{n + 1} - \ell$属于$\mathcal{P}_n$，且满足$q(x_i) = x_i^{n + 1}$。所以$q$就是插值多项式，它的$x^{n}$项系数为$x_0 + \dots + x_n$。
:::

::: hint exr:itp-cheb-first
$T_{n + 1}$的首项系数是$2^{n}$，且$T_{n + 1}'(\cos \theta) = (n + 1) \sin((n + 1)\theta)/\sin \theta$。
:::

::: solution exr:itp-cheb-first
1. $T_{n + 1}(\cos \theta) = \cos (n + 1) \theta$在$n + 1$个不同的点$x_j$处为零，首项系数是$2^{n}$，所以$\ell = 2^{-n} T_{n + 1}$，且在$[-1, 1]$上有$\lvert T_{n + 1} \rvert \le 1$。
2. $\ell'(x_j) = 2^{-n} (n + 1) \sin((n + 1)\theta_j)/\sin \theta_j$，$\sin((2j + 1)\pi/2) = (-1)^{j}$。所以$w_j = 1/\ell'(x_j) = \frac{2^{n}}{n + 1} (-1)^{j} \sin \theta_j$。
:::

::: hint exr:itp-spline-three
由对称性$s(x) = s(2 - x)$；唯一的未知量是$M_1$。
:::

::: solution exr:itp-spline-three
1. 这里$h = 1$，$d_0 = 1$，$d_1 = -1$，而@eq:itp-spline-system给出$4 M_1 = -12$，所以$M_1 = -3$。由@eq:itp-spline-piece，$s(x) = \frac{1}{2}(3x - x^3)$在$[0, 1]$上成立，且$s(x) = s(2 - x)$在$[1, 2]$上成立。
2. $s'' = -3x$在$[0, 1]$上成立，所以$\int_0^2 s''^2 = 2 \int_0^1 9 x^2 \, dx = 6$。该二次多项式是$2x - x^2$，二阶导数为$-2$，且$\int_0^2 4 \, dx = 8 > 6$。
:::

::: hint exr:itp-hermite-recip
$0, 0, 1, 1$的差商表以$f[0, 0] = -1$、$f[0, 1] = -\frac{1}{2}$、$f[1, 1] = -\frac{1}{4}$开头。
:::

::: solution exr:itp-hermite-recip
1. 下一列是$\frac{1}{2}, \frac{1}{4}$，最后一项是$-\frac{1}{4}$，所以$p(x) = 1 - x + \frac{1}{2} x^2 - \frac{1}{4} x^2 (x - 1)$。
2. $p(\frac{1}{2}) = \frac{21}{32}$和$f(\frac{1}{2}) = \frac{2}{3}$，所以误差是$\frac{1}{96}$。取$f^{(4)}(x) = 24 (1 + x)^{-5}$和$\ell(\frac{1}{2})^2 = \frac{1}{16}$，由@eq:itp-hermite-error得$(1 + \xi)^{-5}/16$，介于$\frac{1}{512}$和$\frac{1}{16}$之间。
3. $(1 + \xi)^{-5} = \frac{1}{6}$，所以$\xi = 6^{1/5} - 1 \approx 0.431$。
:::

::: hint exr:itp-abs-rate
当$n$为偶数时，点$0$是插值节点，因此在$0$两侧的两个间隙中密集取点。以$\log$的误差为纵轴、$\log n$为横轴，拟合一条直线。
:::

::: solution exr:itp-abs-rate
1. 乘积$n \lVert f - p_n \rVert_\infty$的值依次为$0.59688$、$0.59692$、$0.59693$，分别对应$n = 100, 200, 500$，而$n = 1000$时为$0.59693$。因此$\alpha = 1$，且$C \approx 0.597$。
2. 误差在$0$旁边的间隙中最大，约在间隙的$0.4$处。离开$0$的地方，函数是解析的，那里的误差小得多。$0$处的折点把收敛速率限制在$1/n$。
:::

::: hint exr:itp-holladay-clamped
仿照@thm:itp-holladay的证明。现在边界项中的哪个因子变为零？
:::

::: solution exr:itp-holladay-clamped
令$e = g - s$。如同@thm:itp-holladay的证明，只需证$\int_a^b s'' e'' = 0$。分部积分得$\bigl[ s'' e' \bigr]_a^b - \sum_i c_i \bigl( e(x_{i + 1}) - e(x_i) \bigr)$。此时$e'(a) = e'(b) = 0$，因为$g$与$s$的端点斜率相同，并且$e(x_i) = 0$。等号成立必有$e'' = 0$，所以$e$是一次函数，并在各节点处为零；从而$e = 0$。
:::

::: hint exr:itp-lebesgue-lower
取$h = 1$。然后$\lvert \ell'(x_j) \rvert = j! \, (n - j)!$，以及$\lvert \ell(\frac{1}{2}) \rvert = (2n)!/(2 \cdot 4^{n} \, n!)$。
:::

::: solution exr:itp-lebesgue-lower
常数$\Lambda_n$在$x \mapsto a + hx$下不变，因此取$h = 1$。首先$\lvert \ell(\frac{1}{2}) \rvert = \frac{1}{2} \prod_{k = 1}^{n} \frac{2k - 1}{2} = (2n)!/(2 \cdot 4^{n} \, n!)$。由@eq:itp-lj-from-ell、$\lvert \ell_j(\frac{1}{2}) \rvert = \lvert \ell(\frac{1}{2}) \rvert / (\lvert \frac{1}{2} - j \rvert \, j! \, (n - j)!)$和$\lvert \frac{1}{2} - j \rvert \le n$得。与$\sum_j \frac{1}{j! (n - j)!} = \frac{2^{n}}{n!}$相加得
$$ \Lambda_n \ge \lambda_n(\tfrac{1}{2}) \ge \binom{2n}{n} \frac{2^{n}}{2n \cdot 4^{n}} \ge \frac{2^{n}}{2n (2n + 1)} \ge \frac{2^{n}}{8 n^2} . $$
:::

::: hint exr:itp-derivative-node
写$f(x) - p_n(x) = f[x_0, \dots, x_n, x] \, \ell(x)$表示$x$不是节点，除以$x - x_k$，令$x \to x_k$。
:::

::: solution exr:itp-derivative-node
由$f(x_k) = p_n(x_k)$得$f'(x_k) - p_n'(x_k) = \lim_{x \to x_k} (f(x) - p_n(x))/(x - x_k)$。由@thm:itp-error的证明，有$f(x) - p_n(x) = g(x) \, \ell(x)$，其中$g(x) = f^{(n + 1)}(\xi_x)/(n + 1)!$，对某个$\xi_x \in [a, b]$成立。又$\ell(x)/(x - x_k) \to \ell'(x_k) \ne 0$。所以$g(x)$有极限$L$，且$L$介于$f^{(n + 1)}/(n + 1)!$在$[a, b]$上的最小值与最大值之间。由介值定理，存在$\xi \in [a, b]$使$L = f^{(n + 1)}(\xi)/(n + 1)!$。
:::

::: hint exr:itp-clamped-system
首行有$2h_0 > h_0$，末行有$2h_{n - 1} > h_{n - 1}$。第二部分用唯一性。
:::

::: solution exr:itp-clamped-system
1. 第一行的对角元$2h_0$大于$h_0$，最后一行的$2h_{n - 1}$大于$h_{n - 1}$，中间各行正是@prop:itp-spline-system的行。用该证明中按最大$\lvert M_i \rvert$进行的论证可知，矩阵非奇异，因此$M_i$和样条存在且唯一。
2. 三次多项式$f$属于$C^2$，每段都是三次的，取值$y_i$，端点斜率为$\alpha, \beta$。所以它是这组数据的固定端点样条，由第1部分可知它是$s$。
:::
