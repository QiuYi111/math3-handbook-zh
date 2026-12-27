---
title: 答案与解法
---

## 自我检测

::: answer chk:coh-examples
1. 这些值是 $\delta g([0,1]) = 2$, $\delta g([1,2]) = -1$, $\delta g([0,2]) = 1$, $\delta g([3,4]) = 2$, $\delta g([4,5]) = -3$ 和 $\delta g([3,5]) = -1$。内三角形周围的和是 $2 - 3 + 1 = 0$，这对每个上同调边界都是如此。
2. 它什么也没说。图中没有三角形，因此不存在$2$-余链，对定义在边上的任意函数$f$，$\delta f = 0$都成立。
3. 设顶点为$0, 1, 2, 3$，$f$是$1$-上循环。令$g(0) = 0$，并对$i = 1, 2, 3$令$g(i) = f([0, i])$。对$0 < i < j$，三角形$[0, i, j]$上的上循环条件为$f([i, j]) - f([0, j]) + f([0, i]) = 0$，所以$f([i, j]) = g(j) - g(i)$。又有 $f([0, i]) = g(i) - g(0)$。所以 $f = \delta g$。
:::

::: answer chk:coh-coefficients
1. 由@lem:coh-tensor-rules、$\mathbb{Z}/4 \otimes \mathbb{Z}/6 \cong \mathbb{Z}/\gcd(4, 6) = \mathbb{Z}/2$和$(\mathbb{Z} \oplus \mathbb{Z}/3) \otimes \mathbb{Z}/6 \cong \mathbb{Z}/6 \oplus \mathbb{Z}/3$。
2. 在$\mathbb{Z} \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$、$k \otimes b \mapsto k b$下，元素$2 \otimes 1$映到$0$，所以它是$0$。群$2 \mathbb{Z}$经由$\mathbb{Z}$同构于$2 k \mapsto k$，而该同构把$2 \otimes 1$映到$1 \otimes 1$，后者不是$0$。因此包含映射$2 \mathbb{Z} \to \mathbb{Z}$是单射，但把它与$\mathbb{Z}/2$作张量积后是$0$。
3. 系数为$\mathbb{Z}/2$的链在$\mathbb{Z}/2$度和$1$度上是$0$。边的边界是$v - v = 0$。因此$H_0(S^1; \mathbb{Z}/2) \cong H_1(S^1; \mathbb{Z}/2) \cong \mathbb{Z}/2$，其他群是$0$。
:::

::: answer chk:coh-ext
1. 由@prop:coh-ext-cyclic和@prop:coh-tor-cyclic，$\operatorname{Ext}(\mathbb{Z}/6 \oplus \mathbb{Z}, \mathbb{Z}/4) \cong \mathbb{Z}/\gcd(6, 4) \oplus 0 = \mathbb{Z}/2$，以及$\operatorname{Tor}(\mathbb{Z}/6 \oplus \mathbb{Z}, \mathbb{Z}/4) \cong \mathbb{Z}/2$。
2. $\operatorname{Ext}(\mathbb{Z}/n, \mathbb{Q}) \cong \mathbb{Q}/n \mathbb{Q} = 0$，因为每个有理数都是另一个有理数的$n$倍。$\operatorname{Tor}(\mathbb{Z}/n, \mathbb{Q})$是满足$n x = 0$的$x \in \mathbb{Q}$的集合，所以它是$0$。
3. 映射 $\mathbb{Z} \to \mathbb{Z}/2 \oplus \mathbb{Z}/3$，$1 \mapsto (1, 1)$是满射，因为 $(1, 1)$的阶为 $6$。它的核是 $6 \mathbb{Z}$。所以 $0 \to \mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/2 \oplus \mathbb{Z}/3 \to 0$是一个自由分解。
:::

::: answer chk:coh-cohomology
1. 在度$0$和$1$，余链为$\mathbb{Z}$；且$\delta v^*$在边$e$上取值为$v^*(\partial e) = v^*(v - v) = 0$。因此$H^0(S^1) \cong H^1(S^1) \cong \mathbb{Z}$，其余群为$0$。
2. $0$-上循环是在每个路径连通分支上取常值的函数（@exr:coh-h0）。所以$H^0(X; \mathbb{Z}/3) \cong (\mathbb{Z}/3)^2$。
3. 由@eq:coh-rp2-delta，$\delta (a^* + c^*) = (- \sigma^* + \tau^*) + (\sigma^* + \tau^*) = 2 \tau^*$。这不是整系数下的$0$，所以$a^* + c^*$不是余循环。在系数取$\mathbb{Z}/2$时它是$0$，所以$a^* + c^*$是余循环。
:::

::: answer chk:coh-uct
1. 由@eq:coh-uct-space、$H^0 \cong \mathbb{Z}$、$H^1 \cong \operatorname{Hom}(\mathbb{Z}^2 \oplus \mathbb{Z}/3, \mathbb{Z}) \cong \mathbb{Z}^2$、$H^2 \cong \operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}) \oplus \operatorname{Ext}(\mathbb{Z}^2 \oplus \mathbb{Z}/3, \mathbb{Z}) \cong \mathbb{Z}/3$和$H^3 \cong \operatorname{Ext}(\mathbb{Z}/4, \mathbb{Z}) \cong \mathbb{Z}/4$。$H^n$群对$n \ge 4$是$0$。
2. 取$G = \mathbb{Z}/2$时，上同调在度数$0$到$3$依次为$\mathbb{Z}/2$、$(\mathbb{Z}/2)^2$、$\mathbb{Z}/2 \oplus 0$和$\operatorname{Ext}(\mathbb{Z}/4, \mathbb{Z}/2) \cong \mathbb{Z}/2$。由@thm:coh-uct-homology，同调在度数$0$到$3$依次为$\mathbb{Z}/2$、$(\mathbb{Z}/2)^2$、$\mathbb{Z}/4 \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$和$\operatorname{Tor}(\mathbb{Z}/4, \mathbb{Z}/2) \cong \mathbb{Z}/2$。$\mathbb{Z}/3$在两者中都消失。
3. 第一步需要$B_{n-1}$是自由的，以便@eq:coh-uct-split分裂，且其对偶是正合的。没有自由群，该定理不成立。在度$0$处为$\mathbb{Z}/2$、其余处为$0$的复形有$H_0 = \mathbb{Z}/2$，但其取值于$\mathbb{Z}$的余链全为$0$。因此$H^1 = 0$，而公式给出$\operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}/2$。
:::

::: answer chk:coh-computations
1. 由@eq:coh-rpn，对$k = 0, \dots, 5$，$H^k(\mathbb{R}P^5)$是$\mathbb{Z}, 0, \mathbb{Z}/2, 0, \mathbb{Z}/2, \mathbb{Z}$；对$k = 0, \dots, 6$，$H^k(\mathbb{R}P^6)$是$\mathbb{Z}, 0, \mathbb{Z}/2, 0, \mathbb{Z}/2, 0, \mathbb{Z}/2$。所有更高阶的群都是$0$。
2. 由@exr:coh-lens取$d = \gcd(6, 4) = 2$可知，在度数$0$到$3$，这些群为$\mathbb{Z}/4, \mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/4$，在此之外为$0$。
3. 由@eq:coh-uct-z、$H^1(N_3) \cong \mathbb{Z}^2$和$H^2(N_3) \cong \mathbb{Z}/2$可知。
:::

::: answer chk:coh-circle-maps
1. 球面$S^2$是单连通的，所以由@prop:coh-h1-hom得$H^1(S^2) \cong \operatorname{Hom}(\pi_1(S^2), \mathbb{Z}) = 0$。由@thm:coh-circle-maps，集合$[S^2, S^1]$只有一个元素。
2. 该映射是@eq:coh-torus-map中的$f_{3, -1}$。它沿$a$的环绕数为$3$，沿$b$的环绕数为$-1$，所以$\Theta[f]$是在$a$上取值$3$、在$b$上取值$-1$的类。
3. $H^1(S^1 \vee S^1) \cong \mathbb{Z}^2$，因此存在可数多个类，每个对应一对整数。一个类由映射在两个圆上的度数给出。
:::

## 练习题

::: solution exr:coh-tensor-zero
在任何张量积中，$a \otimes 0 = a \otimes (0 + 0) = 2 (a \otimes 0)$，因此$a \otimes 0 = 0$，同样地$0 \otimes b = 0$。在$\mathbb{Z}/2 \otimes \mathbb{Z}/3$中，
$$ a \otimes b = 3 (a \otimes b) - 2 (a \otimes b) = a \otimes 3 b - 2 a \otimes b = a \otimes 0 - 0 \otimes b = 0 . $$
元素$a \otimes b$生成该群，因此它是$0$。对于$\gcd(m, n) = 1$，选取整数$s$、$t$，满足$s m + t n = 1$。则$a \otimes b = s (m a \otimes b) + t (a \otimes n b) = 0$对$a \in \mathbb{Z}/m$和$b \in \mathbb{Z}/n$成立。
:::

::: solution exr:coh-h0
没有$(-1)$-上链，所以$H^0(X; G)$是$0$-上循环构成的群。一个$0$-上链是从$X$的点到$G$的函数$\varphi$。对于奇异$1$-单形$\sigma$，它是一条道路，$(\delta \varphi)(\sigma) = \varphi(\sigma(1)) - \varphi(\sigma(0))$。所以$\varphi$是上循环，当且仅当它在每条道路的两端取相同的值，也就是说，它在每个道路分量上是常值的。

空间$X = \{ 0 \} \cup \{ 1/k : k \ge 1 \}$是可数的，其中的路径是常路径，因为其像集是连通的。因此每个点都是一个路径分量。那么$H_0(X)$在可数集合$X$上是自由的，所以它是可数的。但$H^0(X; \mathbb{Z})$是所有函数$X \to \mathbb{Z}$的群，而仅取值于$\{ 0, 1 \}$的函数就已经构成一个不可数的集合。
:::

::: solution exr:coh-delta-squared
写$g_i = g(i)$。然后$\delta g$在$g_1 - g_0$上取值$[0, 1]$，在$g_2 - g_1$上取值$[1, 2]$，在$g_2 - g_0$上取值$[0, 2]$。在三角形上，
$$ \delta \delta g ([0, 1, 2]) = (g_2 - g_1) - (g_2 - g_0) + (g_1 - g_0) = 0 . $$
一般来说，$\delta \delta \varphi = \varphi \circ \partial \circ \partial = \varphi \circ 0 = 0$对每个余链$\varphi$成立。
:::

::: solution exr:coh-lean-hom
元素$1 \in \mathbb{Z}/2$满足$1 + 1 = 0$。因此$2 f(x) = f(x + x) = f(0) = 0$在$\mathbb{Z}$中对每个$x$成立，且$f(x) = 0$。

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.Tactic

example (f : ZMod 2 →+ ℤ) : f = 0 := by
  apply AddMonoidHom.ext
  intro x
  have hx : x + x = 0 := by
    revert x
    decide
  have h : f x + f x = 0 := by
    rw [← map_add, hx, map_zero]
  rw [AddMonoidHom.zero_apply]
  omega
```
:::

::: solution exr:coh-sphere-wedge
空间$S^2 \vee S^4$有一个CW结构，在维度$0$、$2$和$4$上各有一个胞腔。没有两个胞腔处于相邻的维度，所以所有胞腔边界都是$0$。由@thm:cell-cellular-singular可知，当$n = 0, 2, 4$时，$H_n(S^2 \vee S^4)$是$\mathbb{Z}$，否则是$0$。由@prop:coh-free-case可知，当$n = 0, 2, 4$时，$H^n(S^2 \vee S^4)$是$\mathbb{Z}$，否则是$0$。环面$H_n = \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$在$n = 0, 1, 2$（@prop:cell-surfaces）时成立，所以$H^n(S^1 \times S^1)$是$\mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$。

由@prop:cell-cpn可知，$\mathbb{C}P^2$在每个维度$0$、$2$、$4$上也各有一个细胞，且具有相同的群结构。因此，上同调群无法区分这两个空间。它们不互为同伦等价，但证明需要下一章中的上同调乘积。
:::

::: solution exr:coh-ext-tor-cyclic
使用分解$0 \to \mathbb{Z} \xrightarrow{m} \mathbb{Z} \to \mathbb{Z}/m \to 0$。由@prop:coh-ext-cyclic的证明可知，$\operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/n) \cong (\mathbb{Z}/n) / m (\mathbb{Z}/n)$。子群$m (\mathbb{Z}/n)$由$d$生成，所以商群是阶为$d$的循环群。它由同态$F_1 = \mathbb{Z} \to \mathbb{Z}/n$的类生成，其中$1 \mapsto 1$。由@prop:coh-tor-cyclic知，$\operatorname{Tor}(\mathbb{Z}/m, \mathbb{Z}/n)$是满足$m x = 0$的$x \in \mathbb{Z}/n$的集合。这些元素都是$n/d$的倍数，构成一个阶为$d$的循环群，由$n/d$生成。

对于第二部分，写出$A \cong \mathbb{Z}^b \oplus \mathbb{Z}/t_1 \oplus \cdots \oplus \mathbb{Z}/t_s$（@thm:fab-structure）。由@prop:coh-tor-cyclic可知，$\operatorname{Tor}(\mathbb{Z}, \mathbb{Q}/\mathbb{Z}) = 0$，且$\operatorname{Tor}(\mathbb{Z}/t, \mathbb{Q}/\mathbb{Z})$是满足$t x = 0$的$x \in \mathbb{Q}/\mathbb{Z}$的集合。这个集合由$1/t$的类生成，它是阶为$t$的循环群。所以$\operatorname{Tor}(A, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/t_1 \oplus \cdots \oplus \mathbb{Z}/t_s$，它是$A$的挠子群。
:::

::: solution exr:coh-klein
系数在$\mathbb{Z}/2$中时，符号消失。每一个$\delta a^*$、$\delta b^*$和$\delta c^*$都是$\sigma^* + \tau^*$，且$\delta v^* = 0$。所以$H^0(K; \mathbb{Z}/2) \cong \mathbb{Z}/2$。上链$x a^* + y b^* + z c^*$是上循环，当$x + y + z = 0$在$\mathbb{Z}/2$中成立时。这些上循环构成一个阶为$4$的群，且在度$1$中没有上边缘。所以$H^1(K; \mathbb{Z}/2) \cong (\mathbb{Z}/2)^2$，基为$a^* + c^*$、$a^* + b^*$。在度$2$中，上边缘是$0$和$\sigma^* + \tau^*$，所以$H^2(K; \mathbb{Z}/2) \cong \mathbb{Z}/2$，由$\sigma^*$的类生成。

由@thm:coh-uct与$H_0(K) = \mathbb{Z}$，$H_1(K) = \mathbb{Z} \oplus \mathbb{Z}/2$及$H_2(K) = 0$得：
$$ H^1(K; \mathbb{Z}/2) \cong \operatorname{Hom}(\mathbb{Z} \oplus \mathbb{Z}/2, \mathbb{Z}/2) \cong (\mathbb{Z}/2)^2 , \qquad H^2(K; \mathbb{Z}/2) \cong \operatorname{Ext}(\mathbb{Z} \oplus \mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2 . $$
两种方法结果一致。
:::

::: solution exr:coh-lens
第9.6节的胞腔上链复形，系数在$\mathbb{Z}/k$中，是
$$ \mathbb{Z}/k \xrightarrow{0} \mathbb{Z}/k \xrightarrow{m} \mathbb{Z}/k \xrightarrow{0} \mathbb{Z}/k . $$
所以$H^0$和$H^3$是$\mathbb{Z}/k$。$H^1$是$\mathbb{Z}/k$上乘以$m$的核，即$k/d$的倍数，是阶为$d$的群。$H^2$是$(\mathbb{Z}/k) / m (\mathbb{Z}/k)$，而$m (\mathbb{Z}/k)$由$d$生成，所以$H^2 \cong \mathbb{Z}/d$。由@prop:coh-cellular可知，这些是奇异群。

由@thm:coh-uct和$H_* = \mathbb{Z}, \mathbb{Z}/m, 0, \mathbb{Z}$得：$H^1 \cong \operatorname{Hom}(\mathbb{Z}/m, \mathbb{Z}/k) \cong \mathbb{Z}/d$（@prop:modh-hom-cyclic），$H^2 \cong \operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/k) \cong \mathbb{Z}/d$，及$H^3 \cong \operatorname{Hom}(\mathbb{Z}, \mathbb{Z}/k) \cong \mathbb{Z}/k$。
:::

::: solution exr:coh-hom-z2-z
一个同态 $f \colon \mathbb{Z}/2 \to \mathbb{Z}$满足 $2 f(1) = f(0) = 0$，因此 $f(1) = 0$且 $f = 0$。一个同态 $\mathbb{Z}/2 \to \mathbb{Q}/\mathbb{Z}$将 $1$映射到一个具有 $2 x = 0$的元素 $x$，即映射到 $0$或映射到 $1/2$的类。两种选择都给出同态，所以 $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/2$。

这里$H_0(\mathbb{R}P^2) = \mathbb{Z}$，$H_1(\mathbb{R}P^2) = \mathbb{Z}/2$，且$H_2(\mathbb{R}P^2) = 0$（@prop:shom-rp2）。在度$1$中，@thm:coh-uct给出正合列$0 \to \operatorname{Ext}(\mathbb{Z}, \mathbb{Z}) \to H^1(\mathbb{R}P^2) \xrightarrow{\operatorname{ev}} \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) \to 0$。两个外侧群都是$0$，第一个是因为$\mathbb{Z}$是自由的。所以$H^1(\mathbb{R}P^2) = 0$。在度$2$中，映射$\operatorname{ev}$映到$\operatorname{Hom}(H_2(\mathbb{R}P^2), \mathbb{Z}) = 0$，所以由@prop:coh-ext-cyclic得$H^2(\mathbb{R}P^2) \cong \operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}/2$。取$G = \mathbb{Q}/\mathbb{Z}$时，@thm:coh-uct给出$H^0 \cong \mathbb{Q}/\mathbb{Z}$和
$$ H^1(\mathbb{R}P^2; \mathbb{Q}/\mathbb{Z}) \cong \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/2 , \qquad H^2(\mathbb{R}P^2; \mathbb{Q}/\mathbb{Z}) \cong \operatorname{Ext}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) . $$
最后一个群是$(\mathbb{Q}/\mathbb{Z}) / 2 (\mathbb{Q}/\mathbb{Z}) = 0$，因为$\mathbb{Q}/\mathbb{Z}$中的每个元素都是另一个元素的两倍。所以这些系数下，挠元出现在度$1$，其中$\operatorname{ev}$能检测到它。
:::

::: solution exr:coh-mv-torus
$A$和$B$各是一个环带，所以同伦等价于$S^1$，其中$H^0 \cong H^1 \cong \mathbb{Z}$。交集是两个环带，其中$H^0 \cong H^1 \cong \mathbb{Z}^2$。这些空间的所有$H^2$都是$0$。@thm:coh-cohomology-axioms的序列是
$$ 0 \to H^0(T) \to \mathbb{Z}^2 \xrightarrow{\alpha} \mathbb{Z}^2 \to H^1(T) \to \mathbb{Z}^2 \xrightarrow{\beta} \mathbb{Z}^2 \to H^2(T) \to 0 . $$
映射$\alpha$是两个限制之差，即$(x, y) \mapsto (x - y, x - y)$。$A \cap B$的每个分量的核心圆，在$A$中同伦于$A$的核心，在$B$中同伦于$B$的核心。当这些核心取相同定向时，$\beta$也是$(x, y) \mapsto (x - y, x - y)$。所以$\ker \alpha \cong \mathbb{Z}$、$\operatorname{coker} \alpha \cong \mathbb{Z}$、$\ker \beta \cong \mathbb{Z}$和$\operatorname{coker} \beta \cong \mathbb{Z}$。这给出$H^0(T) \cong \mathbb{Z}$和$H^2(T) \cong \mathbb{Z}$，以及短正合列$0 \to \mathbb{Z} \to H^1(T) \to \mathbb{Z} \to 0$。由于右群是自由的，它分裂，所以$H^1(T) \cong \mathbb{Z}^2$。这与@prop:coh-free-case和$H_*(T) = \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$一致。
:::

::: solution exr:coh-ext-compute
程序包`examples/G5/cohomology`有函数`Coker`和`ExtZ`，对$P$和$P^T$应用Smith标准形。它的函数`Ext`和`Tor`把@prop:coh-ext-cyclic和@prop:coh-tor-cyclic的最大公约数规则应用到每个循环直和项。

对于$P$，其行分别为$(2, 4)$和$(6, 8)$，各元素的最大公约数是$2$，行列式为$-8$，因此其Smith标准形为$\operatorname{diag}(2, 4)$。然后$A \cong \mathbb{Z}/2 \oplus \mathbb{Z}/4$，且$\operatorname{Ext}(A, \mathbb{Z}) \cong \operatorname{Ext}(A, \mathbb{Z}/4) \cong \operatorname{Tor}(A, \mathbb{Z}/4) \cong \mathbb{Z}/2 \oplus \mathbb{Z}/4$。

对于$P$，其行为$(2, 0)$、$(0, 3)$和$(0, 0)$，$A \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}$，且$\operatorname{Ext}(A, \mathbb{Z}) \cong \mathbb{Z}^2 / P^T \mathbb{Z}^3 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$。取$q = 4$时，$\operatorname{Ext}(A, \mathbb{Z}/4) \cong \operatorname{Tor}(A, \mathbb{Z}/4) \cong \mathbb{Z}/2$，因为$\gcd(3, 4) = 1$，且自由部分不贡献。
:::

::: solution exr:coh-cohomology-compute
程序包`examples/G5/cohomology`的方法`Cohomology`遵循@alg:coh-coboundary，而`CohomologyModP`用$\mathbb{Z}/p$上的秩做同样的事。函数`UCT`遵循@alg:coh-uct。测试`TestTwoMethods`在环面、$\mathbb{R}P^2$、Klein瓶和$S^1 \vee S^1$上运行两种方法，系数为$\mathbb{Z}$、$\mathbb{Z}/2$、$\mathbb{Z}/3$和$\mathbb{Z}/5$。结果是第9.5节的表。对于系数$\mathbb{Z}/3$和$\mathbb{Z}/5$，两个不可定向曲面失去挠部分：$\mathbb{R}P^2$给出$\mathbb{Z}/p, 0, 0$，Klein瓶给出$\mathbb{Z}/p, \mathbb{Z}/p, 0$。同一测试在$\mathbb{R}P^5$、$\mathbb{R}P^6$、以及$L(4, r)$和$L(5, r)$的胞腔复形上比较两种方法，测试`TestProjective`从上链检查所有$n \le 6$的@eq:coh-rpn。
:::

::: solution exr:coh-uct-proof
按@thm:coh-uct的证明，写出$Z_n$、$B_n$。序列@eq:coh-uct-split分裂，因此$C_{n+1} = Z_{n+1} \oplus D_{n+1}$，而$\partial$将$D_{n+1}$同构地映到$B_n$上。对自由有限秩群的包含$B_n \subseteq Z_n$应用 Smith 标准形（@thm:snf-smith），存在$Z_n$的一组基$z_1, \dots, z_k$和整数$d_1, \dots, d_r \ge 1$，使得$d_1 z_1, \dots, d_r z_r$是$B_n$的一组基。令$c_i \in D_{n+1}$为满足$\partial c_i = d_i z_i$的元素。那么$c_i$构成$D_{n+1}$的一组基。在每个次数都这样做，就把$C$写成链复形$\mathbb{Z} z_i$（$i > r$）的直和，其中$\mathbb{Z}$位于次数$n$，而$\mathbb{Z} c_i \xrightarrow{d_i} \mathbb{Z} z_i$对应$i \le r$。

当$\mathbb{Z}$位于次数$n$时，同调在次数$n$为$\mathbb{Z}$，上同调在次数$n$为$G = \operatorname{Hom}(\mathbb{Z}, G)$。定理成立。当$\mathbb{Z} \xrightarrow{d} \mathbb{Z}$位于次数$n + 1$和$n$时，同调在次数$n$为$\mathbb{Z}/d$。上链在次数$n$和$n + 1$为$G \xrightarrow{d} G$。因此由@prop:coh-ext-cyclic得$H^n = \{ g : d g = 0 \} \cong \operatorname{Hom}(\mathbb{Z}/d, G)$和$H^{n+1} = G / d G \cong \operatorname{Ext}(\mathbb{Z}/d, G)$。定理再次成立。

同调、上同调、$\operatorname{Hom}(\cdot, G)$和$\operatorname{Ext}(\cdot, G)$都把有限直和映成直和（对$\operatorname{Ext}$而言是@prop:coh-ext-cyclic）。所以@eq:coh-uct对$C$成立。
:::

::: solution exr:coh-hom-ext-sequence
由于$F_0$和$F_1$是自由的，从$F_i$出发的同态可以在一组基上自由取值。所以$\operatorname{Hom}(F_i, \cdot)$把短正合列$0 \to G' \to G \to G'' \to 0$映成短正合列。把$\operatorname{Hom}(F_0, G) \xrightarrow{r^*} \operatorname{Hom}(F_1, G)$看作次数$0$和$1$上的上链复形。于是得到上链复形的短正合列
$$ 0 \to \operatorname{Hom}(F, G') \to \operatorname{Hom}(F, G) \to \operatorname{Hom}(F, G'') \to 0 . $$
由@def:coh-ext，它在次数$1$的上同调为$\operatorname{Ext}(A, \cdot)$。在次数$0$为$\ker r^*$。在$r(F_1) = \ker q$上为零的映射$F_0 \to G$以唯一的方式经由$q$分解。所以$\ker r^* \cong \operatorname{Hom}(A, G)$。长正合列@eq:coh-long-exact是六项序列，它以$0$结尾，因为复形在次数$2$处为$0$。

对于第二个消解，以$\alpha = 1$乘@thm:coh-ext-well-defined得到映射$f_0$、$f_1$。对每个系数群，它们诱导出两个复形之间的上链映射，而且这些映射与系数的映射可交换。由@eq:coh-long-exact的自然性，两个六项序列相符。由定理，$\operatorname{Ext}$上的映射是同构，且不依赖于选择，所以该序列的映射不依赖于消解。

对于$0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$，该序列为
$$ 0 \to \operatorname{Hom}(A, \mathbb{Z}) \xrightarrow{n} \operatorname{Hom}(A, \mathbb{Z}) \to \operatorname{Hom}(A, \mathbb{Z}/n) \to \operatorname{Ext}(A, \mathbb{Z}) \xrightarrow{n} \operatorname{Ext}(A, \mathbb{Z}) \to \operatorname{Ext}(A, \mathbb{Z}/n) \to 0 . $$
对于$A = \mathbb{Z}/m$和$d = \gcd(m, n)$，它是$0 \to 0 \to 0 \to \mathbb{Z}/d \to \mathbb{Z}/m \xrightarrow{n} \mathbb{Z}/m \to \mathbb{Z}/d \to 0$。
:::

::: solution exr:coh-h1-direct
设$\varphi$是一个$1$-上循环。关于奇异单纯形的三个事实给出以下结论。

1. 常值$1$-单纯形$\kappa_1$是常值$2$-单纯形$\kappa_2$的边界，因为$\partial \kappa_2 = \kappa_1 - \kappa_1 + \kappa_1$。所以$\varphi(\kappa_1) = (\delta \varphi)(\kappa_2) = 0$。
2. 从$\lambda$到$\lambda'$的端点固定的路径同伦，是正方形上的一个映射。把正方形切成两个三角形，得到一个$2$-链，其边界是$\lambda - \lambda'$加上常值$1$-单纯形。所以$\varphi(\lambda) = \varphi(\lambda')$。
3. 对于满足$\lambda(1) = \mu(0)$的路径$\lambda$和$\mu$，存在奇异$2$-单纯形$\tau$，其各个面为$\mu$、$\lambda \cdot \mu$和$\lambda$，使得$\partial \tau = \mu - \lambda \cdot \mu + \lambda$。于是$\varphi(\lambda \cdot \mu) = \varphi(\lambda) + \varphi(\mu)$。结合第 1 和第 2 项，对反向路径有$\varphi(\bar{\lambda}) = - \varphi(\lambda)$。

由第 2 和第 3 项，$[\gamma] \mapsto \varphi(\gamma)$是良定义的同态$\pi_1(X, x_0) \to \mathbb{Z}$。若$\varphi = \delta g$，则对每个闭路$\varphi(\gamma) = g(x_0) - g(x_0) = 0$，所以该同态只依赖于$\varphi$的同伦类。

对每个$x \in X$选取一条从$x_0$到$x$的路径$\alpha_x$，其中$\alpha_{x_0}$取常值路径。假设$\varphi(\gamma) = 0$对所有闭路成立。对从$x$到$y$的路径$\sigma$，闭路$\alpha_x \cdot \sigma \cdot \bar{\alpha}_y$给出$\varphi(\sigma) = \varphi(\alpha_y) - \varphi(\alpha_x)$。所以$\varphi = \delta g$，其中$g(x) = \varphi(\alpha_x)$，且该映射是单射。为证满射，设$\psi \colon \pi_1(X, x_0) \to \mathbb{Z}$是同态，并令$\varphi(\sigma) = \psi[\alpha_{\sigma(0)} \cdot \sigma \cdot \bar{\alpha}_{\sigma(1)}]$。对奇异$2$-单纯形$\tau$，它的三个面的闭路组成一个闭路，该闭路可经由$\tau$零伦，所以$(\delta \varphi)(\tau) = 0$。对$x_0$处的闭路$\gamma$，有$\varphi(\gamma) = \psi[\gamma]$。
:::

::: solution exr:coh-circle-graphs
令$w(f) = (\deg (f \circ \gamma_e))_e$。映射的同伦给出闭路$f \circ \gamma_e$的同伦，所以$w$在类上有定义（@prop:fgrp-circle-classes）。由@eq:coh-degree-product，它是同态。

*满射。* 给定整数$n_e$，令$f = 1$在$T$上成立，并在边$e$上让$f$绕$n_e$圈，如同@thm:coh-circle-maps证明的第 1 步。于是$w(f) = (n_e)$。

*单射。* 设$w(f) = 0$。由@thm:svk-graph-free，$x_0$处的每个闭路都同伦于闭路$\gamma_e$及其逆的乘积。所以对每个闭路$\gamma$，$f \circ \gamma$的次数为$0$，并且它零伦。图是道路连通的且局部道路连通的，所以由@thm:covr-lifting-criterion，$f$提升到$\tilde{f} \colon X \to \mathbb{R}$。于是$F_s = \exp \circ ((1 - s) \tilde{f})$是从$f$到常值映射$1$的同伦。

图的上链是$\mathbb{Z}^V$和$\mathbb{Z}^E$。由于$X$连通，$\ker \delta^0$是常值函数，所以$\delta^0$的秩为$V - 1$。由@thm:coh-uct，$H^1(X) \cong \operatorname{Hom}(H_1(X), \mathbb{Z})$是自由的，其秩为$E - (V - 1)$。所以@thm:coh-circle-maps的两边都是$\mathbb{Z}^{E - V + 1}$。
:::

::: solution exr:coh-alexander
如果$\varphi$和$\varphi'$在覆盖$\mathcal{U}$和$\mathcal{U}'$的小元组上为零，那么$\varphi + \varphi'$在由集合$U \cap U'$构成的覆盖的小元组上也为零。任何$\mathcal{U}$-小元组的每个面都是$\mathcal{U}$-小的，所以$\delta \varphi$也是局部为零的。因此局部为零的函数构成子复形。

局部为零的$0$-上链在每一点都为零，因为每一点都属于覆盖中的某个集合。所以次数$0$的商是$\bar{C}^0$，而$H^0_{AS}$是由满足$\delta \varphi$局部为零的$\varphi \colon X \to G$组成的群。也就是说，存在开覆盖$\mathcal{U}$，使得只要$x_0$和$x_1$属于$\mathcal{U}$中的同一个集合，就有$\varphi(x_1) = \varphi(x_0)$。这恰好当且仅当$\varphi$是局部常值的。

在$X = \{ 0 \} \cup \{ 1/k \}$上，局部常值函数在$0$附近是常值的，所以对所有充分大的$k$，它在$1/k$处取值为$\varphi(0)$。这样的函数由有限个值确定，所以$H^0_{AS}(X; \mathbb{Z})$是可数的。由@exr:coh-h0，$H^0(X; \mathbb{Z})$是不可数的。Alexander 理论能看到极限点$0$，而奇异上同调看不到。
:::

::: solution exr:coh-group-extensions
把扩张写成$0 \to G \xrightarrow{i} E \xrightarrow{p} A \to 0$，把消解写成$0 \to F_1 \xrightarrow{r} F_0 \xrightarrow{q} A \to 0$。

*类。* 由于$F_0$是自由的，$q$提升为满足$p f_0 = q$的$f_0 \colon F_0 \to E$（@thm:modh-free-universal）。于是$p f_0 r = q r = 0$，所以对某个$f_1 \colon F_1 \to G$有$f_0 r = i f_1$。另一个提升是满足$g \colon F_0 \to G$的$f_0 + i g$，它把$f_1$变成$f_1 + g r = f_1 + r^* g$。所以$f_1$在$\operatorname{Ext}(A, G)$中的类是良定义的。扩张的等价把提升变成提升，所以等价的扩张给出相同的类。对分裂扩张$E = G \oplus A$，提升$f_0 = (0, q)$给出$f_1 = 0$。

*满射。* 给定$\phi \colon F_1 \to G$，令$E_\phi$为$G \oplus F_0$模去元素$(\phi(x), - r(x))$所张成的子群后的商。令$i(g)$为$(g, 0)$的类，并令$p$把$(g, y)$的类映到$q(y)$。映射$p$是良定义的且是满射。若$q(y) = 0$，则$y = r(x)$，且$(g, r(x))$的类是$(g + \phi(x), 0)$，所以$\ker p = i(G)$。若$(g, 0) = (\phi(x), - r(x))$，则$r(x) = 0$，所以$x = 0$且$g = 0$，从而$i$是单射。把$y$映到$(0, y)$的类的提升$f_0$给出$f_0 r = i \phi$。所以$E_\phi$的类是$\phi$。

*单射。* 给定扩张$E$，带有提升$f_0$和映射$f_1$，把$(g, y)$的类映到$i(g) + f_0(y)$的映射$E_{f_1} \to E$是良定义的，因为$i f_1 (x) - f_0 r(x) = 0$。它在$G$上和$A$上是恒等映射，所以由@prop:exc-five-lemma它是同构。如果两个扩张有相同的类，我们可以选取它们的提升，使$f_1$相同，于是两者都等价于$E_{f_1}$。

对$A = G = \mathbb{Z}/p$和分辨率$\mathbb{Z} \xrightarrow{p} \mathbb{Z}$，取$\phi(1) = k$。对$k = 0$，扩张分裂。对$k \ne 0$，$(0, 1)$的类$y$的$p y$等于$(0, p)$的类，即$i(k) \ne 0$，所以$E_\phi \cong \mathbb{Z}/p^2$。$p$个扩张是分裂扩张，以及当$j = 1, \dots, p - 1$时，其第一个映射为$1 \mapsto j p$、第二个映射为约化的序列$0 \to \mathbb{Z}/p \to \mathbb{Z}/p^2 \to \mathbb{Z}/p \to 0$。它们彼此不等价，尽管它们的中项群是同构的。
:::
