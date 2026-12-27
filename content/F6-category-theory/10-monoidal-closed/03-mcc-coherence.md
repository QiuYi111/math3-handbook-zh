---
title: 相干性与幺半函子
---

本节陈述麦克莱恩的相干定理：在幺半范畴中，由结合子与单位子构成的所有图示都可交换。然后定义保持幺半结构的函子。

## 相干定理

四个对象有五种括号化方式，即五边形的五个顶点；$n + 1$个对象有$\frac{1}{n + 1} \binom{2n}{n}$种括号化方式（卡塔兰数）。两种括号化之间有许多由结合子和单位子构成的复合。相干定理指出，五边形与三角形使所有这些复合都一致。

为了陈述它，固定变量$x_1, x_2, \dots$。词是由变量和常数$I$通过$\otimes$构成的表达式，例如$(x_1 \otimes I) \otimes (x_2 \otimes x_3)$。两个词之间的形式态射是若干态射的复合，这些态射由$\otimes$从恒等态射以及$\alpha$、$\lambda$、$\rho$的分量及其逆构造。在幺半范畴$\mathcal{C}$中，为变量选定对象后，每个词成为一个对象，每个形式态射成为$\mathcal{C}$中的一个态射。

::: theorem thm:mcc-coherence (相干定理)
设$\mathcal{C}$是幺半范畴。对两个词$W$和$W'$，以及变量的每个$\mathcal{C}$对象选取，从$W$到$W'$的任意两个形式态射都给出$\mathcal{C}$中的同一态射。此外，$\mathcal{C}$通过一个强幺半函子（@def:mcc-monoidal-functor）等价于一个严格幺半范畴。
:::

::: lean thm:mcc-coherence
:::

这是**相干定理**。麦克莱恩于1963年证明了它，并给出了带对称性@maclane1963natural的版本；凯利后来证明，他的一些公理可由其余公理推出。我们给出不含$I$的词的情形的大意。若一个词形如$x_1 \otimes (x_2 \otimes (x_3 \otimes \cdots))$，则称它为右括号化的。应用一个结合子$\alpha$（而非其逆）的步骤会把括号向右移，有限步这样的步骤可把每个词化为右括号化的词。两个不同的第一步可能作用于词的不同部分，这时它们可交换，因为$\otimes$是函子且$\alpha$是自然的。否则它们会在四个因子上重叠，五边形填补这个缺口。按最长路径长度作归纳，从$W$到右括号化词的任意两条这样的路径都一致。于是形式态射$W \to W'$等于从$W$到右括号化词的路径，再接上从$W'$到该词的路径之逆。单位需要用三角形以及由五边形和三角形推出的两个等式$\lambda_{A \otimes B} \circ \alpha_{I, A, B} = \lambda_A \otimes 1_B$和$\lambda_I = \rho_I$。@exr:mcc-coherence要求详细说明第一部分。

该定理让我们可以把$A \otimes B \otimes C$不加括号地写出，并可用$A$表示$I \otimes A$。它只涉及形式态射：当两个不同的词给出同一对象时，混合结合子与恒等态射的图不一定交换。

## 集合中的五边形和三角形

在$(\mathsf{Set}, \times, 1)$中，五边形的五个顶点是嵌套对的集合。沿着@eq:mcc-pentagon的两条边追踪$((A \times B) \times C) \times D$中的元素$(((a, b), c), d)$。短路径先应用$\alpha_{A \times B, C, D}$，再应用$\alpha_{A, B, C \times D}$：
$$ (((a, b), c), d) \mapsto ((a, b), (c, d)) \mapsto (a, (b, (c, d))) . $$
长路径先应用$\alpha_{A, B, C} \times 1_D$，再应用$\alpha_{A, B \times C, D}$，然后应用$1_A \times \alpha_{B, C, D}$：
$$ (((a, b), c), d) \mapsto ((a, (b, c)), d) \mapsto (a, ((b, c), d)) \mapsto (a, (b, (c, d))) . $$
两条路径给出同一元素，所以五边形可交换。@fig:mcc-triangle按同样方式对应三角形。

::: figure fig:mcc-triangle {fig=f6-mcc-triangle width=0.9}
幺半范畴的三角形，以及$(\mathsf{Set}, \times, 1)$中的三角形。左图：结合子$\alpha_{A, I, B}$后接$1_A \otimes \lambda_B$等于$\rho_A \otimes 1_B$，作为映射$(A \otimes I) \otimes B \to A \otimes B$。右图：在$\mathsf{Set}$中，带有乘积和单位元$1 = \{\ast\}$，两条路径都把$((a, \ast), b)$送到$(a, b)$。程序对$A = \{0, 1\}$和$B = \{0, 1, 2\}$的所有六个元素检验了三角形。它还在四个大小分别为$2$、$1$、$3$和$2$的集合的全部$12$个元素上，检验了结合子$((a, b), c) \mapsto (a, (b, c))$的五边形。
:::

对于向量空间，该程序包用矩阵检验五边形。

::: algorithm alg:mcc-pentagon (四个空间的五边形)
1. 设$U$、$V$、$W$和$X$是带选定基的空间，由其维数给出
2. 设$P = \alpha_{U, V, W \otimes X} \, \alpha_{U \otimes V, W, X}$
3. 设$Q = (1_U \otimes \alpha_{V, W, X}) \, \alpha_{U, V \otimes W, X} \, (\alpha_{U, V, W} \otimes 1_X)$，其中$\otimes$按@alg:mcc-kronecker得出
4. 返回是否$P = Q$
:::

::: lean alg:mcc-pentagon
:::

令$N$为四个维数的乘积，三个矩阵乘积需要$O(N^3)$次运算。依据@sec:mcc-monoidal，对所有维度答案都是“是”，函数`Pentagon`在@fig:mcc-pentagon以及@sec:mcc-braided的分次空间中证实了这一点。

```go file=examples/F6/monoidal/monoidal.go region=pentagon
uv, vw, wx := Tensor(u, v), Tensor(v, w), Tensor(w, x)
top := Mul(Assoc(u, v, wx), Assoc(uv, w, x))
bottom := Mul(Kron(Identity(u.Dim()), Assoc(v, w, x)),
    Mul(Assoc(u, vw, x), Kron(Assoc(u, v, w), Identity(x.Dim()))))
```

## 幺半函子

幺半范畴之间的函子可以保持乘积到相差一个态射、到相差一个同构，或精确地保持乘积。

::: definition def:mcc-monoidal-functor (幺半函子)
设$\mathcal{C}$和$\mathcal{D}$是幺半范畴。**松弛幺半函子**$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$是一个函子$F \colon \mathcal{C} \to \mathcal{D}$，带有一个态射$\varphi_0 \colon I \to F(I)$和一个自然变换$\varphi_{A, B} \colon F(A) \otimes F(B) \to F(A \otimes B)$，使得
$$ F(\alpha_{A, B, C}) \circ \varphi_{A \otimes B, C} \circ (\varphi_{A, B} \otimes 1_{F(C)}) = \varphi_{A, B \otimes C} \circ (1_{F(A)} \otimes \varphi_{B, C}) \circ \alpha_{F(A), F(B), F(C)} , $$
$$ F(\lambda_A) \circ \varphi_{I, A} \circ (\varphi_0 \otimes 1_{F(A)}) = \lambda_{F(A)} , \qquad F(\rho_A) \circ \varphi_{A, I} \circ (1_{F(A)} \otimes \varphi_0) = \rho_{F(A)} $$
对所有对象$A$、$B$和$C$成立。当$\varphi_0$和每个$\varphi_{A, B}$都是同构时，称它为**强幺半函子**；当它们都是恒等态射时，称为严格的。Mathlib 和许多文献把强幺半函子称为**幺半函子**，我们沿用这一说法。
:::

::: lean def:mcc-monoidal-functor
:::

下面有三个例子。

1. *遗忘函子。* 设$U \colon \mathsf{Vect}_K \to \mathsf{Set}$遗忘线性结构。取$\varphi(v, w) = v \otimes w$和$\varphi_0(\ast) = 1$，它是从$(\mathsf{Vect}_K, \otimes, K)$到$(\mathsf{Set}, \times, 1)$的松弛幺半函子：第一个等式两边都把$((u, v), w)$送到$u \otimes (v \otimes w)$。它不是强的：$K^2 \otimes K^2$的张量$e_1 \otimes e_1 + e_2 \otimes e_2$不是纯张量，因此不是$\varphi$的值。
2. *自由向量空间。* 由下面的@prop:mcc-free-strong可知，自由向量空间函子是强幺半的。
3. *与集合的乘积。* 从$(\mathsf{Set}, \times, 1)$到自函子范畴$([\mathsf{Set}, \mathsf{Set}], \circ, 1_{\mathsf{Set}})$的函子$M \mapsto M \times -$是强幺半的。在集合$X$处的映射$\varphi_{L, M}$是$(l, (m, x)) \mapsto ((l, m), x)$，在$X$处的$\varphi_0$是$x \mapsto (\ast, x)$。第一个等式两边都把$(l, (m, (n, x)))$送到$((l, (m, n)), x)$。

::: proposition prop:mcc-free-strong (自由向量空间是强幺半的)
对集合$X$，令$K^{(X)}$为以$e_x$（$x \in X$，@ex:fnt-free）为基的自由向量空间。线性映射
$$ \varphi_{X, Y} \colon K^{(X)} \otimes K^{(Y)} \to K^{(X \times Y)} , \quad e_x \otimes e_y \mapsto e_{(x, y)} , \qquad \varphi_0 \colon K \to K^{(1)} , \quad c \mapsto c e_\ast , $$
使$X \mapsto K^{(X)}$成为从$(\mathsf{Set}, \times, 1)$到$(\mathsf{Vect}_K, \otimes, K)$的强幺半函子。
:::

::: proof
映射$(u, v) \mapsto \sum_{x, y} u_x v_y e_{(x, y)}$是双线性的，因此由@thm:tp-universal，它给出一个满足$\varphi(e_x \otimes e_y) = e_{(x, y)}$的线性映射$\varphi_{X, Y}$。满足$\psi(e_{(x, y)}) = e_x \otimes e_y$的线性映射$\psi$定义在一组基上。于是$\varphi \psi$固定每个$e_{(x, y)}$，$\psi \varphi$固定每个$e_x \otimes e_y$，且这些张量张成$K^{(X)} \otimes K^{(Y)}$，因为$u \otimes v = \sum_{x, y} u_x v_y \, e_x \otimes e_y$。所以$\varphi$是同构，$\varphi_0$也是同构。

对映射$f \colon X \to X'$和$g \colon Y \to Y'$，$\varphi \circ (K^{(f)} \otimes K^{(g)})$和$K^{(f \times g)} \circ \varphi$都把$e_x \otimes e_y$送到$e_{(f(x), g(y))}$，所以$\varphi$是自然的。在@def:mcc-monoidal-functor的第一个等式中，两边都把$(e_x \otimes e_y) \otimes e_z$送到$e_{(x, (y, z))}$。在第二个等式中，两边都把$c \otimes e_x$送到$c e_x$，第三个等式同理。这些向量张成源空间，因此等式成立。
:::

::: lean prop:mcc-free-strong
:::

对于有限集合，该命题给出$|X \times Y| = |X| \cdot |Y|$，作为维数的等式。

::: check chk:mcc-coherence
1. 五个对象有多少种括号化方式？写出$W \otimes X \otimes Y \otimes Z$的五边形中长路径经过的四个角。
2. 在$(\mathsf{Vect}_K, \otimes, K)$中，对向量$(a \otimes c) \otimes b$（$c \in K$）检验三角形。
3. 证明两个松弛幺半函子的复合仍是松弛幺半函子，其中$\varphi$是两个映射$\varphi$的复合。
:::
