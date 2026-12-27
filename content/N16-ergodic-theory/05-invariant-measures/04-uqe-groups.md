---
title: 紧群的旋转
---

紧致度量群是拓扑为紧致且由度量诱导的拓扑群。我们将它写成与单位元$e$的乘积。环面是一个例子，其运算为乘积。

::: definition def:uqe-group-rotation (群的旋转)
设$G$为紧致度量群，$a \in G$。由$a$给出的**群旋转**就是$G$上的映射$R_a(x) = ax$。
:::

它是同胚，其逆映射为$R_{a^{-1}}$。

::: lemma lem:uqe-closure (正幂已经足够)
设$G$为紧致度量群，$a \in G$。$\{ a^n : n \ge 1 \}$的闭包$H$是$G$的阿贝尔子群。
:::

::: proof
乘积的极限等于极限的乘积，因此$H$对乘积封闭，且$H$中的任意两个元素可交换。由紧致性可知存在$n_1 < n_2 < \dots$，使得$a^{n_j}$收敛于某个$h$。我们可以取$n_{j+1} - n_j \ge 2$。则有$a^{n_{j+1} - n_j} \to h h^{-1} = e$和$a^{n_{j+1} - n_j - 1} \to a^{-1}$。所有这些指数均为正数，因此$H$包含$e$和$a^{-1}$，从而每个幂$a^n$在$n \in \mathbb{Z}$条件下成立。若$h' = \lim a^{m_j}$是$H$中的任一元素，则$h'^{-1} = \lim a^{-m_j}$也属于$H$。
:::

N6 断言每个紧群都有哈尔测度而不加证明（@thm:rmk-haar）。在下一个定理中，它由旋转得到。

::: theorem thm:uqe-group-rotation (紧群的旋转)
设$G$为紧致度量群，$a \in G$。下列条件等价。

1. $a^n$（$n \ge 1$）在$G$中稠密。
2. 旋转$R_a$是唯一遍历的。
3. $G$上存在一个博雷尔概率测度，每次左平移$x \mapsto gx$都保持它，并且$R_a$关于它是遍历的。

这时$G$是阿贝尔群，而且$M(G, R_a)$中唯一的元素是$G$的哈尔测度$m$，它满足$m(G) = 1$。
:::

::: proof
从1到其余各部分。由@lem:uqe-closure，$G$是阿贝尔群。令$\mu \in M(G, R_a)$，它由@prop:uqe-set存在。令$g \in G$和$f \in C(G)$。由1，存在$n_j \ge 1$使得$a^{n_j} \to g$。函数$f(a^{n_j} x)$的积分是$\int f \, d\mu$，并且对每个$x$，有$f(a^{n_j} x) \to f(gx)$。由控制收敛定理，$f(gx)$有相同的积分；由@prop:mps-integral，平移$g$保持$\mu$。因此，按@def:rmk-haar所述，$\mu$是$G$的哈尔测度。

现在设$\mu, \nu \in M(G, R_a)$。对$x$中的$\mu$和$y$中的$\nu$，按两种顺序对$f(xy) = f(yx)$积分（@thm:fub-fubini）。由于平移保持这两个测度，一种顺序得到$\int f \, d\nu$，另一种得到$\int f \, d\mu$。所以$\mu = \nu$。这证明了2和最后一条陈述。由@thm:uqe-extreme，$M(G, R_a)$中的唯一元素是遍历的，所以3成立。

从2到1。设幂的闭包$H$不是$G$，取$g \in G \setminus H$。由于$H$是子群，$H$和$Hg$不相交。二者都是紧集，且$R_a$把它们各自映入自身。所以由@prop:uqe-set，$R_a$有两个不变测度。

从3到1。设$m$如3中所述。非空开集$U$满足$m(U) > 0$，因为$G$是有限个平移$gU$的并，而这些平移的测度相同。由@thm:uqe-generic，某个$x \in G$是$m$的典型点。于是满足$n \ge 0$的点$a^n x$与每个这样的$U$相交：否则，就有一个连续函数$f \ge 0$，它在$U$外为$0$，且不恒为$0$，它的平均值为$0$和$\int f \, dm > 0$。所以点$a^n x$稠密，从而幂$a^n = (a^n x) x^{-1}$也稠密。这些点都在$H$中，所以$H = G$。
:::

在情形1中，$R_a$的每个轨道都稠密。因此对紧群的旋转来说，极小、对哈尔测度遍历、唯一遍历这三个说法意义相同。

::: example ex:uqe-torus (环面的旋转)
设 $R_\alpha x = x + \alpha$ 在 $\mathbb{T}^d$ 上。若 $f \in L^2(m)$ 的傅里叶系数为 $c_k$，则 $f \circ R_\alpha$ 的傅里叶系数为 $e^{2\pi i k \cdot \alpha} c_k$。因此，$R_\alpha$ 对于 $m$ 是遍历的，当且仅当对每个 $k \in \mathbb{Z}^d$ 满足 $k \ne 0$，$k \cdot \alpha$ 不是整数。由 @thm:uqe-group-rotation 可知，这同时也是唯一遍历性的条件。对于 $\alpha = (\sqrt2, \sqrt3)$，该结论成立：若 $k_1 \sqrt2 + k_2 \sqrt3$ 是整数，则其平方表明 $2 k_1 k_2 \sqrt6$ 也是整数，所以 $k_1$ 或 $k_2$ 是 $0$，于是两者皆为整数。
:::

## 带进位的计数

让一个$k$进制的计数器有无穷多位，个位写在最前面。于是$x = x_0x_1x_2\ldots \in \Sigma_k$表示$x_0 + x_1 k + x_2 k^2 + \dots$。设$r_n(x) = x_0 + x_1 k + \dots + x_{n-1} k^{n-1}$取值于$\mathbb{Z} / k^n\mathbb{Z}$。得到的序列$(r_n)$满足：对每个$n \ge 1$都有$r_{n+1} \equiv r_n \bmod k^n$。它们构成这些有限群的乘积中的一个闭子群，而这是一个紧致度量群。映射$x \mapsto (r_n(x))_n$在紧致空间$\Sigma_k$上一一且连续，因此是到该子群上的同胚。它使$\Sigma_k$成为紧阿贝尔群，加法向右进位。

::: definition def:uqe-odometer (里程表)
设$k \ge 2$。以$k$为底的**里程表**是群$\Sigma_k$上的旋转$\tau(x) = x + 1$，其中$1$表示序列$1000\ldots$。
:::

用数字表示，$\tau$把第一个不满足$x_j \ne k - 1$的数字改为$x_j + 1$，并把它前面的每个数字都改为$0$（@fig:uqe-odometer）。如果所有数字都是$k - 1$，则$\tau(x) = 000\ldots$。

::: figure fig:uqe-odometer {fig=n16-uqe-odometer width=0.95}
以$2$为底的里程表，取前三位数字。左图：八个柱集作为树的叶子，第一位数字在根处。箭头表示$\tau$，其中黑色箭头表示进位。右图：$\tau$作为$[0, 1)$上的映射，其中画出$x$在$\sum x_i 2^{-i-1}$处。它交换区间。
:::

::: proposition prop:uqe-odometer (里程表是唯一遍历的)
以$k$为底的里程表是极小且唯一遍历的。它的测度$m$对每个长度为$l$的词$w$都满足$m([w]) = k^{-l}$。
:::

::: proof
$1, 2, \dots, k^l$这些数对模$k^l$的所有剩余类都覆盖了，因此$1$的倍数会命中每一个长度为$l$的圆柱。所以它们是稠密的，我们使用@thm:uqe-group-rotation。映射$\tau$将长度为$l$的$k^l$个圆柱循环置换，因为$r_l(\tau(x)) = r_l(x) + 1$。所以它们具有相同的测度。
:::

::: example ex:uqe-trailing-zeros (末尾的零)
在$2$进制中，$n$末尾的零的个数等于$v(n)$，即$n \cdot 1 \in \Sigma_2$开头的零的个数。以恰好$j$个零开头的$x$构成一个长度为$j + 1$的圆柱，其指示函数是连续的。因此，具有$v(n) = j$的$n \le N$的比例趋于$2^{-j-1}$。

函数$v$无界，且@thm:erg-unique-uniform不给出其均值。但$\lfloor N / 2^j \rfloor$个$2^j$的倍数不超过$N$，所以$\sum_{n \le N} v(n) = \sum_{j \ge 1} \lfloor N / 2^j \rfloor$。这介于$N - \log_2 N - 1$与$N$之间。因此，$v$的均值趋于$1$。对于$N = 1000$，其均值为$0.994$。
:::

::: check chk:uqe-groups
1. 设$G$为三个事物六个排列构成的群的群。为什么$G$的任何旋转对于在每个点处质量为$\frac16$的测度都不是遍历的？
2. 计算$\tau(x)$在$3$进制下$x = 2201\ldots$处的值。哪个点被映射到$000\ldots$？
3. $\mathbb{T}^2$上由$(\sqrt2, \sqrt2 + \frac12)$决定的旋转是唯一遍历的吗？
:::
