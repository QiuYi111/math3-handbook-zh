---
title: 伯尔曼形式及其应用
---

上一节的计数是$T$及其幂的系数。许多类是在树的基础上再做一步构造得到的。一个映射是一组由有根树构成的循环，由@eq:lbl-mappings，它的级数是$1/(1 - T)$。已知级数$H$时，这样的类具有级数$H(T)$。本节求$H(T)$的系数。

## 拉格朗日-伯尔曼公式

::: theorem thm:lgi-burmann (拉格朗日-伯尔曼公式) {lean="none: rests on Lagrange inversion"}
设$\phi$为一个形式幂级数，满足$\phi(0) \ne 0$，设$T = x \, \phi(T)$满足$T(0) = 0$，设$H$为一个形式幂级数。

1. 对于$n \ge 1$，
$$ [x^n] \, H(T) = \frac{1}{n} [w^{n-1}] \, H'(w) \, \phi(w)^n . $$ {#eq:lgi-burmann}
2. 对于$n \ge 0$，
$$ [x^n] \, \frac{H(T)}{1 - x \, \phi'(T)} = [w^n] \, H(w) \, \phi(w)^n . $$ {#eq:lgi-burmann-second}
:::

::: proof
1. 记$H(w) = \sum_k h_k w^k$。对$n \ge 1$，常数项$h_0$不计，且对$k > n$，$T^k$中没有$x^n$项。所以由@eq:lgi-powers，
$$ [x^n] \, H(T) = \sum_{k=1}^{n} h_k \frac{k}{n} [w^{n-k}] \, \phi^n = \frac{1}{n} [w^{n-1}] \Bigl( \sum_{k \ge 1} k \, h_k w^{k-1} \Bigr) \phi^n , $$
括号内的和是$H'(w)$。

2. 设$F(x) = \sum_m f_m x^m$为左边。它的分母的常数项为 1，所以$F$是一个幂级数。令$x = \psi(w)$，其中$\psi = w/\phi$如@sec:lgi-formula所示。于是$T(\psi(w)) = w$，并且
$$ F(\psi(w)) = \frac{H(w)}{1 - \psi(w) \, \phi'(w)} . $$
由商法则得$\psi' = (\phi - w\phi')/\phi^2 = (1 - \psi \phi')/\phi$，所以分母是$\phi \, \psi'$。乘以$\psi'/\psi^{n+1}$：
$$ \sum_m f_m \, \psi^{m-n-1} \psi' = \frac{H(w)}{\phi(w) \, \psi(w)^{n+1}} = \frac{H(w) \, \phi(w)^n}{w^{n+1}} . $$
由@prop:lgi-residue，左边的留数是$f_n$，如同用留数法证明中那样。右边的留数是$[w^n] \, H(w) \, \phi(w)^n$。
:::

第一种形式是**拉格朗日-伯尔曼公式**，由 H. H. 伯尔曼在 1790 年代发现。第二种形式往往看起来更简单。对$T = x \, \phi(T)$求导得$T'(1 - x \, \phi'(T)) = \phi(T) = T/x$，所以因子$1/(1 - x \, \phi'(T))$等于$x T'/T$。

::: example ex:lgi-raney-numbers (m 叉树的序列)
令$B = 1 + T$，$T = x \, (1 + T)^m$。由@sec:lgi-plane-trees，这是按内部节点计数的$m$叉树级数。由$k$棵这样的树组成的序列具有级数$B^k = H(T)$，其中$H(w) = (1 + w)^k$。由@eq:lgi-burmann，对$n \ge 1$，
$$ [x^n] \, B^k = \frac{k}{n} [w^{n-1}] \, (1 + w)^{mn + k - 1} = \frac{k}{n} \binom{mn + k - 1}{n - 1} = \frac{k}{mn + k} \binom{mn + k}{n} . $$
对$m = 3$和$k = 2$，合计有$n = 1, 2, 3$个内部节点的三元树对共有$2, 7, 30$对。对$k = 1$，公式再次给出$C^{(m)}_n$。
:::

## 映射与阿贝尔恒等式

::: corollary cor:lgi-mappings (映射) {lean="none: rests on Lagrange-Bürmann"}
设 $T = x \, e^T$。则
$$ \frac{1}{1 - T} = \sum_{n \ge 0} n^n \frac{x^n}{n!} , \qquad e^{bT} = \sum_{n \ge 0} b \, (b + n)^{n-1} \frac{x^n}{n!} , \qquad \frac{e^{bT}}{1 - T} = \sum_{n \ge 0} (b + n)^n \frac{x^n}{n!} $$
对每个数 $b$，其中第二个求和式的第 $n = 0$ 项为 1。
:::

::: proof
这里$\phi(w) = e^w$和$x \, \phi'(T) = x \, e^T = T$。所以@eq:lgi-burmann-second与$H(w) = e^{bw}$相乘得$[x^n] \, e^{bT}/(1 - T) = [w^n] \, e^{(b + n) w} = (b + n)^n/n!$。情形$b = 0$是第一组级数。对于第二组，@eq:lgi-burmann与$H'(w) = b \, e^{bw}$相乘得$[x^n] \, e^{bT} = \frac{1}{n} \cdot \frac{b \, (b + n)^{n-1}}{(n - 1)!}$，适用于$n \ge 1$。
:::

第一个级数说明$[n]$上的映射有$n^n$个。这不意外，但它验证了第八章中映射分解为有根树的循环：由@eq:lbl-mappings描述的结构，对象个数正好对得上。取$b = 1$时，第二个级数是$e^T = T/x$，它给出第八章中的$(n + 1)^{n-1}$个有根森林。同样的方法可以计数连通映射。

::: example ex:lgi-connected-mappings (连通映射)
连通映射是有根树的一个循环，所以它的级数是$C = \log \frac{1}{1 - T}$。取$H(w) = -\log(1 - w)$和$H'(w) = 1/(1 - w)$，由@eq:lgi-burmann得
$$ n! \, [x^n] \, C = (n - 1)! \, [w^{n-1}] \, \frac{e^{nw}}{1 - w} = (n - 1)! \sum_{j=0}^{n-1} \frac{n^j}{j!} . $$
对于$n = 1, 2, 3, 4$这是$1, 3, 17, 142$。
:::

::: theorem thm:lgi-abel (阿贝尔恒等式) {lean="none: rests on Lagrange-Bürmann"}
对所有数 $a, b$ 和 $n \ge 0$，
$$ \sum_{k=0}^{n} \binom{n}{k} \, a \, (a + k)^{k-1} \, (b + n - k)^{n-k} = (a + b + n)^n , $$ {#eq:lgi-abel}
其中$k = 0$项为$(b + n)^n$。
:::

::: proof
由@cor:lgi-mappings，$e^{aT}$和$e^{bT}/(1 - T)$的系数分别是$a \, (a + k)^{k-1}$与$(b + m)^m$分别乘以$x^k/k!$和$x^m/m!$。它们的乘积是$e^{(a + b) T}/(1 - T)$，其系数为$(a + b + n)^n$。两个指数级数相乘时，系数按第八章的二项卷积相乘，这就是@eq:lgi-abel。
:::

对于$n = 2$，左边是$(b + 2)^2 + 2a \, (b + 1) + a \, (a + 2)$，即$(a + b + 2)^2$。对于$a = 1$和$b = 0$，左边计数的是：在集合$K \subseteq [n]$上的一棵有根森林，以及对其余标签的一个映射，两者合并计数。右边计数的是从$[n]$到$[n + 1]$的映射：在映射下，沿路径最终到达$n + 1$的那些点构成森林，这些树的根都映射到$n + 1$。将$a, b$替换为$a/z, b/z$，再乘以$z^n$。由此得到$\sum_k \binom{n}{k} a \, (a + kz)^{k-1} \bigl(b + (n - k) z\bigr)^{n-k} = (a + b + nz)^n$。至于$z = 0$，它就是二项式定理。

## Lambert W 函数

有根带标号树的级数$T$是$w \, e^{-w}$的复合逆。$w \, e^{w}$的逆是同一个级数，但其中两个符号相反。

::: proposition prop:lgi-lambert (Lambert W 函数) {lean="none: rests on Lagrange inversion"}
这个级数
$$ W(x) = -T(-x) = \sum_{n \ge 1} (-n)^{n-1} \frac{x^n}{n!} = x - x^2 + \frac{3}{2} x^3 - \frac{8}{3} x^4 + \dots $$ {#eq:lgi-lambert}
是$w \, e^w$的复合逆：它满足$W(x) \, e^{W(x)} = x$。
:::

::: proof
由$T(y) = y \, e^{T(y)}$取$y = -x$得$-W(x) = -x \, e^{-W(x)}$，即$W e^W = x$。$-T(-x)$中$x^n$的系数为$-(-1)^n n^{n-1}/n! = (-n)^{n-1}/n!$。
:::

满足$W(x) \, e^{W(x)} = x$的函数$W$是 **Lambert W 函数**。其系数的绝对值是$n^{n-1}/n!$，按第11章的斯特林公式，其大小类似于$e^n/(\sqrt{2\pi} \, n^{3/2})$。所以该级数在$\lvert x \rvert \le 1/e$时收敛，且$T(1/e) = 1$，因为$T = 1$满足$T = e^{-1} e^{T}$。因子$n^{-3/2}$表明在$x = 1/e$处有平方根奇点，在那里$\psi(w) = w \, e^{-w}$的导数为0。作为实函数，$w \mapsto w \, e^w$在$(-\infty, -1]$上递减，在$[-1, \infty)$上递增，最小值为$-1/e$。所以在$[-1/e, 0)$上，$W$有两个实分支；这个级数给出的是上支，这一点可由@fig:lgi-lambert看出。

::: figure fig:lgi-lambert {fig=d2-lgi-lambert width=0.9}
$W$的两个实分支：第一色画出$w \ge -1$时的曲线$x = w \, e^w$，第二色画出$w \le -1$时的曲线。两条曲线在$(-1/e, -1)$处相交。虚线和点线分别是级数@eq:lgi-lambert截取到$x^4$和截取到$x^{12}$所得的和。在两条灰线$x = \pm 1/e$之间，它们沿着上支走；在灰线之外，它们就偏离了上支。
:::

函数$W$能用闭式解出许多方程。例如，$y \log y = x$在$y > 1$时的解是$y = e^{W(x)} = x/W(x)$。方程$2^y = 3y$经代换$u = -y \log 2$化为$u \, e^u = -(\log 2)/3$，它的两个实数解分别来自$W$的两个分支。

::: check chk:lgi-burmann
1. 求 $[x^3] \, e^{2T}$ 在 $T = x \, e^T$ 中的值，有两种方法：通过 @cor:lgi-mappings，以及由 $T = x + x^2 + \frac{3}{2} x^3 + \dots$ 得出。
2. 检查 @eq:lgi-abel 是否符合 $n = 1$。
3. 求$w \, e^{2w}$的逆函数的前三项。
:::
