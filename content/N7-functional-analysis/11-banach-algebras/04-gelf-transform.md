---
title: Gelfand 变换
---

$A$的每一个元素现在都成为紧空间$\Delta(A)$上的连续函数。在本节中，$A$再次是具有单位的交换Banach代数。

::: definition def:gelf-transform (Gelfand 变换)
$a \in A$的**Gelfand 变换**是函数$\hat{a} \colon \Delta(A) \to \mathbb{C}$，其中$\hat{a}(\varphi) = \varphi(a)$。
:::

::: lean def:gelf-transform
:::

对于$A = C(K)$，由@prop:gelf-ck-characters把$\Delta(A)$与$K$等同。于是$\hat{f}(\delta_s) = f(s)$，所以$f$的变换就是$f$本身。

::: theorem thm:gelf-transform (Gelfand 变换的性质)
1. 每一个$\hat{a}$在$\Delta(A)$上连续，且$a \mapsto \hat{a}$是从$A$到$C(\Delta(A))$的代数同态，具有$\hat{1} = 1$。
2. $\hat{a}$的取值范围是$\sigma(a)$。
3. $\lVert \hat{a} \rVert_\infty = r(a) \le \lVert a \rVert$.
4. $a$可逆当且仅当$\hat{a}$没有零。
:::

::: proof
第一部分中，$\hat{a}$依弱星拓扑的定义是连续的。映射$a \mapsto \hat{a}$是线性的，$\widehat{a b}(\varphi) = \varphi(a) \varphi(b) = \hat{a}(\varphi) \hat{b}(\varphi)$，且$\hat{1}(\varphi) = \varphi(1) = 1$。

第二部分中，由@lem:gelf-character-norm可得$\hat{a}(\varphi) = \varphi(a) \in \sigma(a)$。设$z \in \sigma(a)$。则$z - a$不可逆，由@prop:gelf-maximal的第2部分，可得一个满足$\varphi(z - a) = 0$的特征，即$\hat{a}(\varphi) = z$。

第3部分可由第2部分和@prop:gelf-radius推出；第4部分是取$z = 0$时的第2部分。
:::

::: lean thm:gelf-transform
:::

所以，变换将问题“$a$是否可逆？”转化为问题“$\hat{a}$是否为零？”。该变换不必是一一对应的。$\hat{a}$的范数可能小于$\lVert a \rVert$。我们现在计算第11.2节中代数的变换。

## 圆的代数

::: proposition prop:gelf-l1-characters ($\ell^1(\mathbb{Z})$的特征)
对$w \in \mathbb{T}$，映射$\varphi_w(x) = \sum_{n \in \mathbb{Z}} x_n w^n$是$\ell^1(\mathbb{Z})$的特征。每个特征都有这种形式，且$w \mapsto \varphi_w$是从$\mathbb{T}$到$\Delta(\ell^1(\mathbb{Z}))$的同胚。
:::

::: proof
对$|w| = 1$，级数绝对收敛；由第11.1节的分组方法，用$w$代替$e^{i t}$，可得$\varphi_w(x * y) = \varphi_w(x) \varphi_w(y)$。因此$\varphi_w$是特征。设$\varphi$是特征，且$w = \varphi(e_1)$。由@lem:gelf-character-norm得$|w| \le \lVert e_1 \rVert_1 = 1$。又$e_1 * e_{-1} = e_0$，由此得$\varphi(e_{-1}) = 1/w$，并得$|1/w| \le 1$。所以$|w| = 1$，且对每个$n \in \mathbb{Z}$有$\varphi(e_n) = w^n$。每个$x \in \ell^1(\mathbb{Z})$都是和$\sum_n x_n e_n$，在$\ell^1(\mathbb{Z})$中收敛；且$\varphi$连续。因此$\varphi(x) = \sum_n x_n w^n = \varphi_w(x)$。

映射$w \mapsto \varphi_w$是一一对应的，因为$\varphi_w(e_1) = w$。它在弱星拓扑下是连续的，因为每个$w \mapsto \varphi_w(x)$都是关于$w$和$1/w$在$\mathbb{T}$上的多项式的一致极限。紧空间$\mathbb{T}$到豪斯多夫空间$\Delta(\ell^1(\mathbb{Z}))$的连续双射是一个同胚（@thm:tcpt-homeomorphism）。
:::

::: lean prop:gelf-l1-characters
:::

@fig:gelf-circle把特征表示为圆上的点$w$。值$\varphi(e_n) = w^n$确定了所有其他值。

::: figure fig:gelf-circle {fig=n7-gelf-circle width=0.5}
$\ell^1(\mathbb{Z})$的特征$\varphi$是单位圆上的点$w = \varphi(e_1)$。幂值$w^n = \varphi(e_n)$（其中$n = 1, \dots, 5$）绕圆一周，且$w^{-1} = \varphi(e_{-1})$是$w$的镜像。
:::

取$w = e^{i t}$时，$x$的变换为$\hat{x}(\varphi_{e^{i t}}) = \sum_n x_n e^{i n t}$。因此$\ell^1(\mathbb{Z})$的格尔福德变换就是傅里叶级数，而$\Delta(\ell^1(\mathbb{Z}))$是它所在的空间。由@thm:gelf-transform的第2部分，$x$的谱就是其傅里叶级数的值域。@fig:gelf-transform展示了一个例子。

::: figure fig:gelf-transform {fig=n7-gelf-transform width=0.95}
左：$\ell^1(\mathbb{Z})$中的元素$x = e_1 + \frac12 e_{-2}$。右：其变换$e^{i t} + \frac12 e^{-2 i t}$在复平面上的值域，即$\sigma(x)$。曲线绕$0$一周，但不经过$0$，所以$x$可逆。
:::

图中的谱是曲线，而非曲线内部区域。由于$|e^{i t} + \frac12 e^{-2 i t}| = |e^{3 i t} + \frac12| \ge \frac12$，变换无零点。

## 维纳引理

::: theorem thm:gelf-wiener (维纳引理)
设$f(t) = \sum_n c_n e^{i n t}$，且$\sum_n |c_n| < \infty$。又设对每个$t \in \mathbb{R}$都有$f(t) \ne 0$。则$1/f(t) = \sum_n d_n e^{i n t}$，且$\sum_n |d_n| < \infty$。
:::

::: proof
设$x = (c_n) \in \ell^1(\mathbb{Z})$。由@prop:gelf-l1-characters，每个特征都是对某个$t$的$\varphi_{e^{i t}}$，且$\hat{x}(\varphi_{e^{i t}}) = f(t) \ne 0$。由@thm:gelf-transform的第4部分，$x$在$\ell^1(\mathbb{Z})$中有逆元$y = (d_n)$。设$g(t) = \sum_n d_n e^{i n t}$。由@eq:gelf-product，$f g$是$x * y = e_0$的级数，所以$f g = 1$且$g = 1/f$。
:::

::: lean thm:gelf-wiener
:::

证明从未估计$1/f$的系数。全部工作都在格尔丰德–马祖尔定理、佐恩引理和特征的描述中。

## 计算系数

该引理给出$\sum_n |d_n| < \infty$，这正是$1/f$的系数可计算的原因。在$N$个点$t_j = 2 \pi j / N$处取$1/f$的样本，并令
$$ \tilde{d}_n = \frac{1}{N} \sum_{j = 0}^{N - 1} \frac{e^{-i n t_j}}{f(t_j)} = \sum_{m \in \mathbb{Z}} d_{n + m N} . $$
对第二个等式，代入绝对收敛的$1/f(t_j) = \sum_k d_k e^{i k t_j}$，并利用：若$N$整除$k - n$，则$\frac{1}{N} \sum_j e^{i (k - n) t_j}$等于$1$，否则等于$0$。因此对$|n| < N/2$，误差$|\tilde{d}_n - d_n|$不超过$\sum_{|k| > N/2} |d_k|$，而当$N \to \infty$时它趋于$0$。

::: algorithm alg:gelf-inverse ($1/f$的系数)
1. 已知$f$的有限个非零系数$c_n$，以及2的幂$N$
2. 对$j = 0, \dots, N - 1$计算$f(t_j)$；若某个$|f(t_j)| < 10^{-12}$成立，则报告$f$有零点
3. 对值$1/f(t_j)$做快速傅里叶变换，再除以$N$
4. 对$-N/2 < n \le N/2$返回$\tilde{d}_n$
:::

```go file=examples/N7/gelfand/gelfand.go region=inverse
a := make([]complex128, n)
for j := range n {
    t := 2 * math.Pi * float64(j) / float64(n)
    f := complex(0, 0)
    for k, c := range x.C {
        f += complex(c, 0) * cmplx.Exp(complex(0, float64(x.Lo+k)*t))
    }
    if cmplx.Abs(f) < 1e-12 {
        return nil, ErrZero
    }
    a[j] = 1 / f
}
fft(a)
c := make([]complex128, n)
for m := -n/2 + 1; m <= n/2; m++ {
    c[m+n/2-1] = a[(m+n)%n] / complex(float64(n), 0)
}
return c, nil
```

两个有限序列的乘积可由@eq:gelf-product得到，并可用来检验结果。

::: algorithm alg:gelf-convolution (两个有限序列的乘积)
1. 给定$x_n$（$p \le n < p + k$）和$y_m$（$q \le m < q + l$）
2. 对$p + q \le n < p + q + k + l - 1$令$z_n = 0$
3. 对于每一对$(n, m)$，将$x_n y_m$加到$z_{n + m}$上
4. 返回 $z$
:::

```go file=examples/N7/gelfand/gelfand.go region=convolution
z := Seq{Lo: x.Lo + y.Lo, C: make([]float64, len(x.C)+len(y.C)-1)}
for i, a := range x.C {
    for j, b := range y.C {
        z.C[i+j] += a * b
    }
}
return z
```

取$f = 2 + \cos t$和$N = 64$时，值$\tilde{d}_n$与@eq:gelf-two-plus-cos的误差不超过$10^{-12}$。

## 圆盘

在子代数$\ell^1(\mathbb{N})$上有更多特征，因为$e_1$在它里面没有逆元。

::: proposition prop:gelf-disc ($\ell^1(\mathbb{N})$和圆盘代数的特征)
1. 对于$w \in \overline{\mathbb{D}}$，映射$\varphi_w(x) = \sum_{n \ge 0} x_n w^n$是$\ell^1(\mathbb{N})$的一个特征。每个特征都具有这种形式，且$w \mapsto \varphi_w$是$\overline{\mathbb{D}}$到$\Delta(\ell^1(\mathbb{N}))$的同胚。
2. $\mathcal{A}(\mathbb{D})$的特征是$f \mapsto f(w)$在点$w \in \overline{\mathbb{D}}$处的取值；同一映射是从$\overline{\mathbb{D}}$到$\Delta(\mathcal{A}(\mathbb{D}))$的同胚。
:::

::: proof
对第1部分，级数在$|w| \le 1$处绝对收敛，且$\varphi_w$是乘法的，理由同@prop:gelf-l1-characters。设$\varphi$是特征，且$w = \varphi(e_1)$。则$|w| \le 1$，对$n \ge 0$有$\varphi(e_n) = w^n$，并由连续性得$\varphi = \varphi_w$。其余部分同@prop:gelf-l1-characters，只是用$\overline{\mathbb{D}}$代替$\mathbb{T}$。

对第2部分，在$w \in \overline{\mathbb{D}}$处的取值是特征。设$\varphi$是特征，并令$w = \varphi(u)$，其中函数$u(z) = z$。则$|w| \le \lVert u \rVert_\infty = 1$，且对每个多项式$p$有$\varphi(p) = p(w)$。每个$f \in \mathcal{A}(\mathbb{D})$都是多项式$p_k$的一致极限，且$\varphi$连续，所以$\varphi(f) = \lim p_k(w) = f(w)$。该映射是单射，因为它在$u$处的值是$w$。由@prop:wtop-dirac（对$K = \overline{\mathbb{D}}$成立）知它连续，因为限制在$\mathcal{A}(\mathbb{D})$上保持弱星收敛。应用@thm:tcpt-homeomorphism。
:::

::: lean prop:gelf-disc
:::

所以$e_1$在$\ell^1(\mathbb{Z})$中的谱是$\mathbb{T}$，在$\ell^1(\mathbb{N})$中的谱是$\overline{\mathbb{D}}$。一般地，对$x \in \ell^1(\mathbb{N})$，变换是闭圆盘上的幂级数$\hat{x}(w) = \sum_n x_n w^n$。它的值域就是$x$在$\ell^1(\mathbb{N})$中的谱。在$\ell^1(\mathbb{Z})$中，只有圆周上的值起作用。@fig:gelf-disc展示了一个谱这样改变的元素。

::: figure fig:gelf-disc {fig=n7-gelf-disc width=0.95}
左：闭圆盘中半径为$\frac14$、$\frac12$、$\frac34$和$1$的圆。右：$x = e_1 + 0.4 e_2 \in \ell^1(\mathbb{N})$的变换$\hat{x}(w) = w + 0.4 w^2$下这些圆的像。阴影区域是$x$在$\ell^1(\mathbb{N})$中的谱。它在$\ell^1(\mathbb{Z})$中的谱只有外曲线。
:::

在图中，$\hat{x}(0) = 0$，所以$x$在$\ell^1(\mathbb{N})$中不可逆。在圆$|w + 0.4 w^2| = |1 + 0.4 w| \ge 0.6$上，所以$x$在$\ell^1(\mathbb{Z})$中可逆。

::: check chk:gelf-transform
1. 对$x = e_1 + e_{-1}$，求$\sigma(x)$在$\ell^1(\mathbb{Z})$中的值。
2. $e_0 + e_1 + e_2$在$\ell^1(\mathbb{Z})$中可逆吗？
3. 设 $x \in \ell^1(\mathbb{N})$，对每个 $n$有 $x_n \ge 0$。证明 $r(x) = \lVert x \rVert_1$。
:::
