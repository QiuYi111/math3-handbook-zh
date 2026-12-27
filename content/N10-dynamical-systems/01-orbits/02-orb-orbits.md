---
title: 轨道
---

一个点的轨道是其各个状态的列表，每个状态对应一步。本节命名了轨道以及轨道不会离开的集合，并将 N4 的$\omega$-极限集推广到映射上。最后附有一个程序，用于找出轨道末端的周期点。

## 正向轨道与反向轨道

::: definition def:orb-forward-orbit (轨道)
设$f \colon X \to X$为一个映射且$x \in X$。$x$的**正向轨道**是集合$O^+(x) = \{ f^n(x) : n \ge 0 \}$。若$f$是一个同胚，则$x$的**反向轨道**是$O^-(x) = \{ f^{-n}(x) : n \ge 0 \}$，$x$的轨道是$O(x) = O^+(x) \cup O^-(x)$。
:::

我们也将序列$x_n = f^n(x)$称为$x$在$f$作用下的轨道，并将其画成时间序列，表现为点$(n, x_n)$，如@fig:orb-opening所示。集合会遗忘顺序，而序列则保留顺序。当$f$不是单射时，一个点可能有多个前像，也可能没有前像，因而不存在反向轨道。两个正向轨道可能会合并：对于帐篷映射，$T(\frac14) = T(\frac34) = \frac12$。

同胚的轨道行为类似流的轨道（@def:exu-orbit）。若两条轨道相交，则它们相等，因为$f^m(x) = f^n(y)$给出$y = f^{m - n}(x)$。因此轨道把$X$分成互不相交的部分。

::: example ex:orb-squaring
设$f(x) = x^2$作用在$\mathbb{R}$上。则$f^n(x) = x^{2^n}$。当$|x| < 1$时，轨道趋于$0$；当$|x| > 1$时，它趋于$\infty$；点$1$是不动点，$-1$一步就到达$1$。当$x \in (0, 1)$时，轨道递减，且$0$的正确数字位数每步翻倍：$0.5, 0.25, 0.0625, 0.0039, 1.5 \cdot 10^{-5}$。
:::

## 不变集

若$f(A) \subseteq A$，则称集合$A \subseteq X$在$f$下是*前向不变的*；若$f(A) = A$，则称它是*不变的*。这些是 N4 中对流（@def:exu-invariant）的术语，只是用时间-$n$ 映射代替了时间-$t$ 映射。正向轨道是前向不变的；同胚的轨道是不变的。对参数$0 < \mu \le 4$的逻辑映射，区间$[0, 1]$是前向不变的，因为在其上$\mu x (1 - x) \le \mu/4 \le 1$。当$\mu = 4$时它是不变的，因为$f_4(\frac12) = 1$，且$[0, 1]$的像是连通的。

当$X$是紧致时，不变集的闭包也是不变的：由连续性$f(\overline{A}) \subseteq \overline{f(A)} = \overline{A}$，且$f(\overline{A})$是包含$f(A) = A$的紧致集，因此也包含$\overline{A}$。

## 极限集

点的$\omega$-极限集在 N4 的@def:pbt-omega-limit中已有，对映射也有相应的版本。

::: definition def:orb-omega-limit (映射的极限集)
设$f \colon X \to X$连续且$x \in X$。$\omega$-极限集$\omega(x)$是满足以下条件的点$q \in X$的集合：存在整数$n_k \to \infty$，使得$f^{n_k}(x) \to q$。
:::

对于一个同胚，$\alpha$-极限集$\alpha(x)$是$\omega$-极限集$x$的$f^{-1}$。点$q$属于$\omega(x)$，当且仅当$x$的轨道在任意晚的时间再次靠近$q$。在@fig:orb-opening中，$\omega(0.2)$是$\mu = 2.8$的不动点，也是$2$-周期轨的两个点$\mu = 3.3$。对于@ex:orb-squaring的平方映射，$\omega(x) = \{ 0 \}$对应于$|x| < 1$，而$\omega(x)$在$|x| > 1$处为空集。

::: remark
@thm:pbt-limit-set的证明同样适用于映射，只需把时间取为整数。这些证明给出
$$ \omega(x) = \bigcap_{N \ge 0} \overline{ \{ f^n(x) : n \ge N \} } , $$ {#eq:orb-omega-intersection}
所以$\omega(x)$是闭集。若$x$的正向轨道位于紧集$K$内，则$\omega(x)$是$K$的非空紧子集，它是不变的，且$f^n(x)$到$\omega(x)$的距离趋于$0$。为证不变性，设$f^{n_k}(x) \to q$，则$f^{n_k + 1}(x) \to f(q)$，且$f^{n_k - 1}(x)$的一个子列收敛到点$r$，满足$f(r) = q$。有一个性质失去了：$\omega(x)$不必连通。N4 的流从一个极限点连续地移到下一个点，而映射是跳跃的，$\mu = 3.3$的$2$-周期轨就是例证。
:::

## 用 Floyd 方法找出轨道末端的周期

正向轨道有限的点，经过若干步后进入一个周期：存在最小的$\mu \ge 0$和最小的$\lambda \ge 1$，使得$f^{\mu + \lambda}(x) = f^\mu(x)$成立。数$\mu$称为前周期，数$\lambda$称为周期。二倍映射和帐篷映射把$[0, 1]$中分母为$q$的有理数映为分母整除$q$的有理数。这样的有理数只有有限个，所以每个有理点的轨道都是有限的。要求$\mu$和$\lambda$，可以存下轨道，找出第一次重复出现的位置。Floyd 方法不需要存储。让慢指针每次走一步，快指针每次走两步，直到它们在周期内相遇。

::: algorithm alg:orb-orbit (用 Floyd 方法求轨道的周期)
1. 一个定义在点之间可比集合上的映射$f$，一个点$x_0$和一个界限$M$
2. $s \leftarrow f(x_0)$, $r \leftarrow f(f(x_0))$, $k \leftarrow 1$
3. 当 $s \ne r$: 若 $k > M$，报错终止；否则 $s \leftarrow f(s)$，$r \leftarrow f(f(r))$，$k \leftarrow k + 1$
4. $s \leftarrow x_0$，$\mu \leftarrow 0$；当$s \ne r$时：$s \leftarrow f(s)$，$r \leftarrow f(r)$，$\mu \leftarrow \mu + 1$
5. $\lambda \leftarrow 1$，$r \leftarrow f(s)$；当$r \ne s$时：$r \leftarrow f(r)$，$\lambda \leftarrow \lambda + 1$
6. 返回 $\mu$ 和 $\lambda$
:::

步骤 3 之后我们有$f^k(x_0) = f^{2k}(x_0)$，所以$k \ge \mu$且$\lambda$整除$k$。在步骤 4 中，指针$r$从$f^k(x_0)$出发，经过$\mu$步后到达$f^{k + \mu}(x_0) = f^\mu(x_0)$，因为$\lambda$整除$k$。因此两个指针首次在$f^\mu(x_0)$相遇。步骤 5 数出周期的长度。Go 包`iterate`中的函数`Floyd`实现了该算法，适用于任意值可精确比较的类型上的映射。

```go file=examples/N10/iterate/iterate.go region=floyd
slow, fast := f(x0), f(f(x0))
for k := 1; slow != fast; k++ {
    if k > maxSteps {
        return 0, 0, ErrNoCycle
    }
    slow, fast = f(slow), f(f(fast))
}
// Now f^k(x0) = f^{2k}(x0), so lambda divides k. Restart one pointer
// at x0 and move both by one step: they meet at f^mu(x0).
slow = x0
for slow != fast {
    slow, fast = f(slow), f(fast)
    mu++
}
lambda = 1
for fast = f(slow); slow != fast; fast = f(fast) {
    lambda++
}
return mu, lambda, nil
```

包的测试在倍增映射上对每个最简有理数$p/q$运行`Floyd`，其中$q \le 200$。把$q = 2^e q'$写成$q'$为奇数的形式。前周期是$e$，周期是$2$模$q'$的阶，即满足$2^\lambda \equiv 1 \pmod{q'}$的最小$\lambda \ge 1$。例如$\frac{1}{12}$的前周期是$2$，周期是$2$：它的轨道是$\frac1{12}, \frac16, \frac13, \frac23, \frac13, \ldots$。对帐篷映射，测试得到$\frac17$的前周期$1$和周期$3$，其轨道是$\frac17, \frac27, \frac47, \frac67, \frac27, \ldots$。

::: check chk:orb-orbits
1. 求 $\frac15$ 在 $D$ 和 $T$ 作用下的轨道。每种情况下，预周期和周期分别是多少？
2. 求每一个$x \in \mathbb{R}$在$f(x) = x/2$下及在$f(x) = -x$下的$\omega(x)$。
3. $[0, \frac12]$ 在帐篷映射下是否前向不变？$\{ 0, \frac23 \}$ 是否不变？
:::
