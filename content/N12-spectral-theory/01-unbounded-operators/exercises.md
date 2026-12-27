---
title: 练习
---

::: exercise exr:ubd-one-over-x {level=1}
在$(0, 1)$上设$g(x) = 1/x$，并设$M_g$作用在$L^2(0, 1)$中。证明：$x^s \in D(M_g)$当且仅当$s > \frac12$；每个在某个区间$(0, \delta)$上为零的$f \in L^2(0, 1)$都属于$D(M_g)$；并且$1 \notin D(M_g)$。$D(M_g)$是闭子空间吗？
:::

::: exercise exr:ubd-c1-not-closed {level=1}
在$D(B) = C^1[0, 1]$上设$B u = u'$，把它看作$L^2(0, 1)$中的算子。设$u_n(x) = \sqrt{(x - \frac12)^2 + \frac1{n^2}}$。证明$u_n \to |x - \frac12|$，并且$B u_n$在$L^2(0, 1)$中收敛。由此推出$B$不是闭的。它可闭吗？
:::

::: exercise exr:ubd-graph-norm-h2 {level=1}
在$H^2(\mathbb{R})$上设$A = -d^2/dx^2$，采用N8的变换和范数。证明
$$ \frac{16 \pi^4}{1 + 16 \pi^4} \lVert u \rVert_{H^2}^2 \le \lVert u \rVert_A^2 \le 16 \pi^4 \lVert u \rVert_{H^2}^2 $$
对所有$u \in H^2(\mathbb{R})$成立，且两个常数都不能改进。
:::

::: exercise exr:ubd-rationals-range {level=1}
求$\mathbb{R}$（带勒贝格测度）上指示函数$\mathbf{1}_{\mathbb{Q}}$的本性值域，以及它在$L^2(\mathbb{R})$上的乘法算子的谱。然后证明：对$\sigma$有限测度空间上的任意可测$g$，每个满足$\mu \{ g = z \} > 0$的$z$都属于$g$的本性值域。
:::

::: exercise exr:ubd-closed-inverse {level=2}
证明@prop:ubd-closed-inverse。然后证明：一个闭的单射$A$，若其值域是闭的但不是$\mathcal{H}$的全部，则它在$\operatorname{ran} A$上有有界逆；并给出一个$\mathcal{H} = \ell^2$的例子。
:::

::: exercise exr:ubd-closed-sum {level=2}
证明@prop:ubd-closed-sum。使用$\mathcal{H} \oplus \mathcal{H}$中的映射$\Phi(x, y) = (x, y + T x)$，证明$\Phi$有界且有有界逆，并且$\Phi(\Gamma(A)) = \Gamma(A + T)$成立。再证明$A$和$A + T$在$D(A)$上的图范数等价。
:::

::: exercise exr:ubd-closure-cc {level=2}
设 $A_{00} u = u'$ 在 $D(A_{00}) = \{ u \in H^1(0, 1) : u(0) = u(1) = 0 \}$ 上。证明 $A_{00}$ 是闭集，并且它是 $A_c$ 的闭包。对于第二部分，设 $u \in D(A_{00})$，用满足 $\int_0^1 \varphi_n = 0$ 的函数 $\varphi_n \in C_c^\infty(0, 1)$ 在 $L^2$ 中逼近 $u'$，并进行积分。
:::

::: exercise exr:ubd-boundary-spectrum {level=2}
对于$\alpha \in \mathbb{C}$，在$D(A_\alpha) = \{ u \in H^1(0, 1) : u(0) = \alpha u(1) \}$上设$A_\alpha u = u'$，满足第1.8节的条件。因此$A_0$是@eq:ubd-four-domains的算子，且$A_1 = A_{per}$。证明$A_\alpha$是闭的，并且对于$\alpha \ne 0$
$$ \sigma(A_\alpha) = \{ z \in \mathbb{C} : \alpha e^z = 1 \} = \{ -\log |\alpha| - i \arg \alpha + 2 \pi i k : k \in \mathbb{Z} \} , $$
它的每一个点都是特征值，并求出$R(z)$对应的$\alpha e^z \ne 1$。当$\alpha \to 0$和当$|\alpha| \to \infty$时，谱的行为如何？哪些算子具有空谱，并且是极限情况？
:::

::: exercise exr:ubd-square-domain {level=2}
设$D$为$L^2(0, 1)$中的多项式空间，且$A p = e^x p$作用于$D(A) = D$。证明$A$是稠定且一一对应的，且$D(A^2) = \{ 0 \}$。证明$A$是可闭的，求出$\overline{A}$，并比较$D(A^2)$与$D(\overline{A}^2)$。
:::

::: exercise exr:ubd-closable-graph {level=3}
证明@prop:ubd-closable-criterion中第1部分与第3部分的等价性，无需使用序列。首先证明：子空间$G$是$\mathcal{H} \oplus \mathcal{H}$的图，当且仅当$G \cap (\{ 0 \} \oplus \mathcal{H}) = \{ 0 \}$成立。然后将$\overline{\Gamma(A)}$与闭扩展的图进行比较。
:::

::: exercise exr:ubd-given-spectrum {level=3}
设$K \subset \mathbb{C}$为闭集，可能为空或无界。求一个闭的密集定义算子$A$，使其满足$\sigma(A) = K$。能否使$K$中任一可数稠密子集的每个点都是特征值？
:::

::: exercise exr:ubd-resolvent-norm {level=3}
设$R(z)$为$A_0$的预解式@eq:ubd-volterra-resolvent，且$a = \operatorname{Re} z$。

1. 证明 $\lVert R(z) \rVert = \lVert R(a) \rVert$。
2. 求 $R(a)^*$，并证明$R(a)^* R(a)$的属于特征值$\mu > 0$的特征函数$f$满足$v = R(a)^* R(a) f$，其中$v'' = (a^2 - 1/\mu) v$、$v(1) = 0$和$v'(0) + a v(0) = 0$。
3. 推出：对于$a > 1$，有$\lVert R(a) \rVert = (a^2 - \kappa^2)^{-1/2}$，其中$\kappa$是$\tanh \kappa = \kappa / a$的正根；并且$\lVert R(1) \rVert = 1$。计算$\operatorname{Re} z = 2$和$3$时的$\lVert R(z) \rVert$。
4. 证明当$a \to \infty$时，$\lVert R(a) \rVert \sim e^{a} / (2a)$。
:::

::: exercise exr:ubd-wielandt-banach {level=3 source=wielandt1949}
设$\mathcal{A}$为带单位$1$的巴拿赫代数。

1. 用@thm:ubd-wielandt的方法证明$x y - y x = 1$没有解$x, y \in \mathcal{A}$。
2. 推导出$x y - y x = \lambda 1$在$\lambda \ne 0$条件下无解。
3. 对于$\mathcal{A}$的$n \times n$矩阵，用迹给出另一种证明。为何这种方法不能推广到$\ell^2$上的有界算子？
:::

::: exercise exr:ubd-sum-not-closable {level=3}
设$h \in L^2(0, 1)$，$h \ne 0$，且$N u = u(0) h$对于$u \in H^1(0, 1)$。

1. 证明 $|u(0)| \le \delta^{-1/2} \lVert u \rVert + \delta^{1/2} \lVert u' \rVert$ 对于 $0 < \delta \le 1$。
2. 证明$A = A_{max} + N$在$H^1(0, 1)$上是闭的。
3. 推导出$A$和$B = -A_{max}$是闭算子，它们的和不可闭。
:::

::: exercise exr:ubd-von-neumann {level=4 source=vonneumann1929b}
设$T$是稠定算子，令$D(T^*)$为满足如下条件的$y \in \mathcal{H}$的集合：$x \mapsto \langle y, T x \rangle$在$D(T)$上有界。这就是第二章中伴随算子的定义域。

1. 设$A = M_x$在$L^2(\mathbb{R})$上。证明$D(A^*) = D(A)$。
2. 设$U$是酉算子，$T = U A$定义在$D(T) = D(A)$上。证明$T$是闭的，且$D(T^*) = U D(A)$。
3. 冯·诺依曼证明，对于每一个无界自伴算子$A$，例如$M_x$，都存在一个酉算子$U$，满足$U D(A) \cap D(A) = \{ 0 \}$。由此可推得，存在一个闭且稠密定义的$T$，满足$D(T) \cap D(T^*) = \{ 0 \}$。
:::

::: exercise exr:ubd-wintner {level=4 source=wintner1947}
温特纳通过谱的论证，第一个证明了有界算子不能满足对易关系。下面就是这样一个论证。设$P$和$Q$是$\mathcal{H}$上的有界算子。

1. 若$1 - P Q$可逆，则$1 - Q P$也可逆，其逆为$1 + Q (1 - P Q)^{-1} P$。由此可得$\sigma(P Q) \cup \{ 0 \} = \sigma(Q P) \cup \{ 0 \}$。
2. 假设 $P Q - Q P = c I$ 且 $c \ne 0$。证明 $\sigma(P Q) = \sigma(Q P) + c$，并利用 $\sigma(Q P)$ 是紧致且非空（@thm:sptr-nonempty）得出矛盾。
:::

::: exercise exr:ubd-difference-compute {level=2 compute=true}
使用`Spectrum`和`ResolventNorm`中的`examples/N12/unbounded`。

1. 对于$N = 8, 64, 512$和$\alpha = 1$，计算$\lambda_1$到$-2 \pi i$的距离，并与$2 \pi^2 / N$比较。
2. 验证$\alpha = 0$的所有特征值等于$N$。然后取$\alpha = 10^{-16}$和$N = 32$，求特征值到$N$的距离。
3. 计算相同$N$对应的离散$R(0)$的范数，并将其与$2/\pi$的距离与$1/(N \pi)$进行比较。
:::

::: exercise exr:ubd-lean-closable {level=2 lean=true}
在 Mathlib 中，一个算子是一个`LinearPMap`，记作`E →ₗ.[ℂ] F`，而`LinearPMap.IsClosable`说明图的闭包仍是一个图，这是@prop:ubd-closable-criterion的第3部分。用 Lean 声明一个可闭合的`f`具有一个闭包扩展`g`，且满足`f ≤ g`，并用`f.closure`、`LinearPMap.IsClosable.closure_isClosed`和`LinearPMap.le_closure`证明它。用`LinearPMap.IsClosable.leIsClosable`证明其逆命题，并与`LinearPMap.isClosable_iff_exists_closed_extension`进行比较。
:::

## 讨论一下

- 动量算符是 $-i \, d/dx$，但它作用在哪些函数上？向同学解释为何算符的定义域是算符的一部分，使用 @eq:ubd-four-domains 的四个导数及其谱来说明。
- 谱为空的算子，其预解式可能很大。讨论谱能告诉你关于$A_0$的哪些信息，又隐藏了哪些信息。
- 物理学家常常书写 $[P, Q] = -i$ 并自由地进行计算。讨论此类计算中的哪些步骤需要指定定义域，以及威兰特定理在何处强制要求这一点。
- 项目：在复平面上绘制第1.8节中各矩阵的水平曲线$\lVert (z - D_0)^{-1} \rVert = 10^k$，分别取$N = 16$和$N = 64$，并将它们与$A_0$的预解式范数比较。
