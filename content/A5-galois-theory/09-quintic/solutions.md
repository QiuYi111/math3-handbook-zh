---
title: 答案与解法
---

## 自我检测

::: answer chk:quin-general
1. $t_1^2 + t_2^2 + t_3^2 = (t_1 + t_2 + t_3)^2 - 2(t_1t_2 + t_1t_3 + t_2t_3) = e_1^2 - 2e_2$.
2. 一个对换会改变$\delta$的符号，而一个3循环保持其符号，因此当$K$的特征不为2时，该子群是$A_3$。根据基本定理，$E(\delta)$是$A_3$的不动域，其在$E$上的次数为$[S_3 : A_3] = 2$。
3. 基本定理从一个伽罗瓦扩张出发，起初我们既不知道$F/E$是伽罗瓦扩张，也不知道其群结构。阿廷定理则从一个有限的自同构群$S_n$出发，并构造出具有该群的伽罗瓦扩张$F/F^{S_n}$。
:::

::: answer chk:quin-abel-ruffini
1. 是的，它的群 $S_4$是可解群，因此根据伽罗瓦准则（@thm:kumm-criterion），它可以由根式解出，而费拉里方法（@thm:kumm-quartic）给出了具体的公式。
2. 五次方程$x^5 - 2$，其群是阶为 20 的$F_{20}$（@prop:kumm-x5-minus-2）。
3. $A_5$的不动域是$E(\sqrt\Delta)$，其中$\sqrt\Delta = \delta = \prod_{i < j}(t_i - t_j)$。它在$E$上是根式扩张，因为$\delta^2 = \Delta$属于$E$。
:::

::: answer chk:quin-example
1. 它在素数 3 处满足艾森斯坦判别法：素数 3 整除$-6$和$3$，不整除首项系数 1，且 9 不整除 3。
2. 这些值是 $-17$、$8$、$3$、$-2$ 和 $23$。在 $(-2, -1)$、$(0, 1)$ 和 $(1, 2)$ 处符号发生变化，因此至少有三个实根。导数 $5x^4 - 6$ 有两个实零点，根据罗尔定理，根的个数最多为三个。所以恰好有三个实根。
3. 一个排列的阶是其循环长度的最小公倍数。这些长度之和为5，当且仅当其中一个长度为5时，它们的最小公倍数才是5。
:::

::: answer chk:quin-prime-degree
1. 这里 $m = 1$，所以 $g = (x^2 + 2)\,x\,(x^2 - 4) = x^5 - 2x^3 - 8x$ 和 $f = x^5 - 2x^3 - 8x - 2$。在 2 处是艾森斯坦：素数 2 整除 $-2$、$-8$ 和 $-2$，且 4 不整除 2。
2. 次数 4 不是素数。根据柯西定理，该群有一个 2 阶元，但不一定有 4-循环。而一个 4-循环和一个对换可以生成一个 8 阶群（@exr:quin-s4-not-generated）。
3. 不能。复共轭固定每一个根，因此它对应恒等置换，没有对换。于是该群要像@fig:quin-cos11的五次方程那样，用其他方法求出。
:::

::: answer chk:quin-solvable
1. 这十个元素是五个平移$k \mapsto k + b$和五个映射$k \mapsto -k + b$，其中$b \in \mathbb{Z}/5$。映射$k \mapsto -k$固定 0，把 1 与 4 互换，把 2 与 3 互换，因此它是$(1\ 4)(2\ 3)$。
2. 这个$S_4$中的每一个元素都固定点 5，因此没有元素会将 5 映射到 1。
3. 10 阶传递子群共轭于$D_5$通过@thm:quin-transitive-s5，而它是可解的，所以该五次方程可用根式求解。由@thm:quin-galois-prime, $L = \mathbb{Q}(\alpha, \beta)$对任意两个根都成立。
:::

::: answer chk:quin-beyond
1. 最小多项式是 $f(x - 1) = x^5 - 5x^4 + 10x^3 - 10x^2 + x + 5$。由 @prop:quin-bring与 $g = x + 1$可知，它具有与 $x^5 - 4x + 2$相同的分裂域，因此其 Galois 群是 $S_5$（@thm:quin-example）。
2. 取$\lambda = 2$，则$\lambda^4 = 16$。于是$32z^5 + 32z + 32 = 0$，即$z^5 + z + 1$。
3. 恒等变换给出 1 个。过相对顶点的 6 条轴，每条轴上有 4 个非恒等旋转，共 24 个。过相对面的 10 条轴，每条轴上有 2 个，共 20 个。过相对棱的 15 条轴，每条轴上有 1 个，共 15 个。
:::

## 练习题

::: solution exr:quin-x5-6x-3-roots
设 $f = x^5 - 6x + 3$。则 $f(-2) = -17$、$f(-1) = 8$、$f(0) = 3$、$f(1) = -2$ 和 $f(2) = 23$。所以每个区间 $(-2, -1)$、$(0, 1)$ 和 $(1, 2)$ 中都存在一个根。导数 $5x^4 - 6$仅有两个实根 $\pm(6/5)^{1/4}$，因此由罗尔定理可知 $f$至多有三个实根。根分别接近 $-1.6709$、$0.5055$ 和 $1.4016$。
:::

::: solution exr:quin-x5-5x-12-irreducible
是的，艾森斯坦准则在素数$q$处需要$q \mid 5$和$q \mid 12$，且没有任何素数同时满足两者。系数的平移不会改变不可约性，因为$h(x) \mapsto h(x - 2)$是$\mathbb{Q}[x]$的一个环自同构。这里
$$ f(x - 2) = x^5 - 10x^4 + 40x^3 - 80x^2 + 75x - 10 . $$
素数 5 整除$-10$、$40$、$-80$、$75$ 和$-10$，而 25 不整除 10。因此$f(x - 2)$由艾森斯坦判别法知不可约，$f$也不可约。
:::

::: solution exr:quin-which-transpositions
1. 由@prop:quin-cycle-transposition可知，十个都成立，因为 5 是素数。程序包验证了这一点：对每个$\tau$，`GroupOrder(5, "(1 2 3 4 5)", tau)`都等于 120。
2. 取三对 $\{1, 4\}$、 $\{2, 5\}$ 和 $\{3, 6\}$。6-循环将它们映到 $\{2, 5\}$、 $\{3, 6\}$ 和 $\{4, 1\}$，而 $(1\ 4)$ 将每一对映到自身。因此群的每个元素都将这三对映到这三对。对换 $(1\ 2)$ 将 $\{1, 4\}$ 映到 $\{2, 4\}$，而后者不在其中，所以该群不是 $S_6$。它的阶为 24。
:::

::: solution exr:quin-conjugation-type
非实根成共轭对出现，因为$f(\bar z) = \overline{f(z)}$。所以$5 - r$是偶数，$r$是 1、3 或 5。复共轭固定实根，并交换每一对共轭根。对$r = 5$，它是恒等置换；对$r = 3$，它是一个对换；对$r = 1$，它是两个不相交对换的乘积。
:::

::: solution exr:quin-x5-6x-3-group
这个多项式在 3 处满足艾森斯坦判别法，所以不可约。它恰有三个实根（@exr:quin-x5-6x-3-roots），所以恰有两个非实根。由@thm:quin-prime-two-nonreal并取$p = 5$，其伽罗瓦群是$S_5$。分裂域的次数是$\lvert S_5\rvert = 120$。
:::

::: solution exr:quin-s4-not-generated
1. 按顺序画出顶点为$1, 2, 3, 4$的正方形。4-循环$(1\ 2\ 3\ 4)$是旋转四分之一圈。对换$(1\ 3)$是关于过 2 和 4 的对角线的反射。这两个变换都把正方形的边映到边，所以该群包含在正方形的对称群中，而正方形对称群的阶为 8。它含有一个 4 阶旋转和一个不在旋转中的反射，所以其阶为 8。
2. 用$(1\ 2\ 3\ 4)$的各次幂共轭$(1\ 2)$，得到$(2\ 3)$和$(3\ 4)$。相邻的对换生成$S_4$（@prop:alt-transpositions-generate）。
3. $\sigma = (1\ 2\ 3\ 4)$中把 1 映到 3 的那个幂是$\sigma^2 = (1\ 3)(2\ 4)$。它不是 4-循环，因为 2 整除 4，所以重标号这一步行不通。
:::

::: solution exr:quin-x5-x-1
1. 导数$5x^4 - 1$在$\pm a$处为零，其中$a = 5^{-1/4} \approx 0.6687$。所以$f$在$(-\infty, -a)$上递增，在$(-a, a)$上递减，在$(a, \infty)$上递增。局部极大值$f(-a) = a - a^5 - 1 = \tfrac45 a - 1 \approx -0.465$是负的。所以$f$在$(-\infty, a]$上为负，并且恰有一个实根，位于$(1, 2)$内，因为$f(1) = -1$且$f(2) = 29$。
2. 有一个实根时，有两对共轭根，因此复共轭是两个对换的乘积（@exr:quin-conjugation-type）。@thm:quin-example的证明需要一个对换，但这里没有出现。
3. 模 2，$(x^2 + x + 1)(x^3 + x^2 + 1) = x^5 + 2x^4 + 2x^3 + 2x^2 + x + 1 = x^5 + x + 1$，即$f$，因为$-1 = 1$。设$\pi$是类型为$(2, 3)$的元素，即一个对换乘以一个不相交的 3-循环。那么$\pi^3$就是这个对换。该群是 5 次传递群，因此有一个 5-循环，正如@thm:quin-example证明中那样。由@prop:quin-cycle-transposition可知它是$S_5$。不可约性成立，因为$f$模 5 不可约。设$\beta$是$x^5 - x - 1$在$\mathbb{F}_5$上的一个根。Frobenius 映射把$\beta$映到$\beta^5 = \beta + 1$，所以它的各次幂把$\beta$依次移到$\beta, \beta + 1, \dots, \beta + 4$。这是五个不同的共轭元，所以$\beta$在$\mathbb{F}_5$上的次数为 5。如果$f$在$\mathbb{Z}$上能分解成首一多项式之积，那么模 5 后仍是这样的分解。
:::

::: solution exr:quin-x5-2-two-roots
域$\mathbb{Q}(\alpha, \alpha\zeta)$包含$\zeta = (\alpha\zeta)/\alpha$，因此它包含$\mathbb{Q}(\alpha, \zeta)$，后者包含全部五个根$\alpha\zeta^k$。它位于分裂域中，因此等于该分裂域。它的次数是 20（@prop:kumm-x5-minus-2）。固定$\alpha$和$\alpha\zeta$的自同构固定$\zeta$，因此固定每个根，从而是恒等映射。这是@thm:quin-galois-prime对可解群的命题 2。$F_{20}$.
:::

::: solution exr:quin-cos11
令$d_k = \zeta^k + \zeta^{-k}$。二项式定理给出
$$ c^2 = d_2 + 2, \quad c^3 = d_3 + 3d_1, \quad c^4 = d_4 + 4d_2 + 6, \quad c^5 = d_5 + 5d_3 + 10d_1 . $$
所以$c^5 + c^4 - 4c^3 - 3c^2 + 3c + 1 = d_5 + d_4 + d_3 + d_2 + d_1 + 1$。这是$1 + \zeta + \dots + \zeta^{10} = 0$。关于不可约性：$\zeta$是$x^2 - cx + 1$在$\mathbb{Q}(c)$上的根，所以$[\mathbb{Q}(\zeta) : \mathbb{Q}(c)] \le 2$且$[\mathbb{Q}(c) : \mathbb{Q}] \ge 5$。$c$的最小多项式整除这个五次多项式，并且次数至少为 5，所以就是这个五次多项式。
:::

::: solution exr:quin-septic
由于$\lvert g\rvert \ge 135 > 2$在六个点$\pm 1, \pm 3, \pm 5$成立，多项式$f = g - 2$在这些点处的符号与$g$相同。在$-5, -3, -1, 1, 3, 5$处的符号是$-, +, -, +, -, +$，有五次变号。因此$f$在五个区间中各有一个根。系数$-18$、$24$、$128$和$-2$都是偶数，且4不整除2，所以$f$在2处是Eisenstein的，因而不可约。它恰好有五个实根，因此有两个非实根；由@thm:quin-prime-two-nonreal取$p = 7$，其群是$S_7$，阶为5040。
:::

::: solution exr:quin-compute-search
1. `RealRoots`给出：$x^5 - 4x + 2$有 3 个实根，$x^5 - x - 1$有 1 个，七次多项式有 5 个；测试`TestRealRoots`会检查这一点。
2. `Search(20)`返回 96 个三项式，其中$x^5 - 4x + 2$对应素数 2，$x^5 - 6x + 3$对应素数 3。由艾森斯坦判别法，每个都不可约，次数都是素数 5，且都恰有两个非实根。所以由@thm:quin-prime-two-nonreal可知，其群是$S_5$。
3. 只用`RealRoots`、不用其他测试来数，得到 422 个有三个不同实根的三项式。并非所有都不可约。当$b = 0$时，多项式$x(x^4 + a)$在$a < 0$时有三个实根$0, \pm\lvert a\rvert^{1/4}$。而$x^5 - 20x - 19$有根$-1$。用计算机代数系统在 422 个中找出 348 个不可约的。
:::

::: solution exr:quin-lean-s5
该引理需要$5 \le \#(\mathrm{Fin}\ n)$作为基数，而`simpa`由此推出$5 \le n$。

```lean
example (n : ℕ) (hn : 5 ≤ n) : ¬ Group.IsSolvable (Equiv.Perm (Fin n)) := by
  apply Equiv.Perm.not_isSolvable
  simpa using hn
```

对于$n = 5$，Mathlib 也收录了这一特例：`Equiv.Perm.not_isSolvable_fin_5`。
:::

::: solution exr:quin-transitive-transposition
这个关系是自反且对称的。如果$(i\ j)$和$(j\ k)$在$G$中，且$i \neq k$，那么$(j\ k)(i\ j)(j\ k) = (i\ k)$也在$G$中，因此它是传递的。对任意$\sigma \in G$，有$\sigma(i\ j)\sigma^{-1} = (\sigma(i)\ \sigma(j))$，所以$\sigma$把每个类映到某个类上。由于$G$在点上是传递的，它在类上也是传递的，因此各个类的大小都相同，同为$s$，且$s$整除$p$。$G$中的对换给出一个含两个点的类，所以$s = p$。于是有一个类包含所有点，每个对换都属于$G$，且$G = S_p$。
:::

::: solution exr:quin-cycle-gcd
设$d = b - a$，并把点按模$n$来读。用$\sigma^j$作共轭把$(a\ b)$映到$(a + j\ \ b + j)$，所以群$H$包含每一个$(i\ \ i + d)$。

若$\gcd(d, n) = 1$，则$\sigma^d$是$n$轮换，即$i \mapsto i + d$。它的相邻对换$(i\ \ i + d)$都属于$H$，因此沿$\sigma^d$重标号后，它们生成$S_n$（@prop:alt-transpositions-generate）。

若$e = \gcd(d, n) > 1$，就把点按模$e$分成$e$个类。由于$e \le d < n$，类至少有两个，且每个类至少含两个点。轮换$\sigma$把含$i$的类映到含$i + 1$的类，而$(a\ b)$保持每个类不变，因为$a \equiv b \pmod e$。所以$H$把类映到类。对换$(1\ 2)$不满足这一点：它把含 1 的类映到一个集合，这个集合含 2 和含 1 的类中的另一点。所以$H \neq S_n$。
:::

::: solution exr:quin-solvable-prime
1. 导群$N'$是$N$的特征子群，因此在$G$中正规。由于$N$可解且非平凡，故$N' \neq N$，再由极小性得$N' = \{e\}$。所以$N$是阿贝尔群。设$q$是整除$\lvert N\rvert$的素数。满足$x^q = e$的元素$x$构成$N$的特征子群，由 Cauchy 定理知它非平凡。由极小性，它是$N$。
2. 对$g \in G$，$g$把$i$的$N$轨道满射到$g(i)$的$N$轨道，因为$gNg^{-1} = N$。由于$G$是传递的，所有$N$轨道大小相同，且整除$p$。它不为 1，因为$N \ne \{e\}$移动了某个点。所以$N$是传递的，$p$整除$\lvert N\rvert$，且$q = p$。在阿贝尔传递群中，$i$的稳定子也固定每个$n \in N$的$n(i)$，因此它固定每个点，是平凡的。于是由轨道–稳定子定理得$\lvert N\rvert = p$。
3. 把点按$\mathbb{Z}/p$编号，使$N$的一个生成元$\sigma$为$k \mapsto k + 1$。对$\pi \in G$，有$\pi\sigma\pi^{-1} = \sigma^a$，其中某个$a \neq 0$，即$\pi(k + 1) = \pi(k) + a$。结合$b = \pi(0)$可得$\pi(k) = ak + b$。如同@thm:quin-galois-prime的证明中那样，有两个不动点的这样的映射是恒等映射。
:::

::: solution exr:quin-general-discriminant
每个$\sigma$置换无序对$\{i, j\}$，所以$\sigma(\delta) = \varepsilon(\sigma)\delta$，其中$\varepsilon(\sigma) = \pm 1$，且$\varepsilon$是同态。对$(1\ 2)$，因子$t_1 - t_2$变号。对$k > 2$，因子$t_1 - t_k$和$t_2 - t_k$互换。所以$\varepsilon((1\ 2)) = -1$。所有对换彼此共轭，因此$\varepsilon$在每个对换上取$-1$，且$\varepsilon = \operatorname{sgn}$。

所以 $A_n$ 固定 $\delta$，而奇置换不固定，因为在特征 0 下 $\delta \neq -\delta$。由基本定理，$A_n$ 的不变域在 $E$ 上的次数为 $[S_n : A_n] = 2$。它包含 $E(\delta)$，由于 $\delta \notin F^{S_n} = E$，它不是 $E$。所以两者相等。最后 $\delta^2$ 被 $S_n$ 固定，因此它属于 $E$。
:::

::: solution exr:quin-abel1826b
1. 由于$\sigma$固定$u \in E$，有$\sigma(r)^p = u = r^p$，所以$\sigma(r) = \zeta^{k(\sigma)}r$，其中$\zeta \in K$是一个本原$p$次单位根。由于$\sigma$固定$\zeta$，有$\sigma\tau(r) = \zeta^{k(\tau)}\zeta^{k(\sigma)}r$，所以$k$是到$\mathbb{Z}/p$的同态。它不平凡，因为$r \notin E = F^{S_5}$，所以它是满射。
2. 该核是$S_5$的正规子群，指数为$p$。$S_5$的正规子群为$\{e\}$、$A_5$和$S_5$（@cor:alt-normal-sn），所以该核是$A_5$，且$p = 2$。于是$\sigma(r) = \operatorname{sgn}(\sigma)r$，所以$r/\delta$被$S_5$固定，属于$E$。
3. 在$E(\delta)$上，同样的论证给出从$A_5$到$\mathbb{Z}/q$的满同态，其核将是$A_5$的正规子群，指数为$q$。由于$A_5$是单群，这样的子群不存在。所以每个后续的根都在$E(\delta)$中，这条根式塔始终不离开$E(\delta)$。但$t_1 \notin E(\delta)$，因为$E(\delta)$的不动群是$A_5$，它移动$t_1$。
:::

::: solution exr:quin-ruffini1799
1. 根满足$t_1 + t_2 = -b$和$t_1t_2 = c$。所以$(t_1 - t_2)^2 = (t_1 + t_2)^2 - 4t_1t_2 = b^2 - 4c$，且$\sqrt{b^2 - 4c} = \pm(t_1 - t_2)$。
2. 取$\mathbb{Q} \subseteq \mathbb{Q}(i) \subseteq \mathbb{Q}(i, \sqrt[3]{2})$，它的根式指数为 2 和 3。分裂域$\mathbb{Q}(\sqrt[3]{2}, \omega)$的群是$S_3$，它只有一个指数为 2 的子群，所以它唯一的二次子域是$\mathbb{Q}(\sqrt{-3})$。它不包含$i$。因此这条根式塔中的根式$i$不是根的有理函数。
3. 伽罗瓦并不要求根式落在分裂域$L$中。由@prop:kumm-radical-galois-closure，根式塔位于一个根式扩张$M$中，该扩张在$K$上是伽罗瓦扩张，且其群可解。限制映射把$\operatorname{Gal}(M/K)$满射到$\operatorname{Gal}(L/K)$，而可解群的商群可解。
:::
