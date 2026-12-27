---
title: 共轭与自同构
---

将正六边形绕$60°$旋转，再关于水平轴反射，最后逆向旋转回来。结果仍然是一个反射，但其对称轴是被$60°$旋转后的轴（@fig:hom-conjugation）。移动到另一位置，进行某操作后再返回，这种操作称为共轭。它是从群到自身的最有用的映射。

::: figure fig:hom-conjugation {fig=a3-hom-conjugation width=0.55}
一个顶点编号为1到6的正六边形。反射$s$的对称轴经过顶点1和4。由旋转$r$得到的共轭$rsr^{-1}$是关于经过顶点2和5的轴的反射，即$s$的轴经$r$旋转后所得。
:::

## 自同构

::: definition def:hom-automorphism (自同构)
群$G$的**自同构**是从$G$到$G$的同构。$G$的自同构在复合运算下构成群$\operatorname{Aut}(G)$。
:::

两个自同构的复合是一个双射同态，由@prop:hom-basic可知，自同构的逆映射仍然是一个同态。映射的复合是结合的，恒等映射是单位元。因此$\operatorname{Aut}(G)$是一个群。

自同构是对元素重新标号，并保持 Cayley 表不变。由@prop:hom-basic第3部分可知，每个元素都被映到阶相同的元素；这一点对自同构及其逆都适用。自同构在生成元集合上的取值决定它的全部取值，因为它把生成元组成的词映为这些生成元像组成的同样的词。

::: example ex:hom-automorphisms (自同构群)
1. $\mathbb{Z}$的自同构把生成元$1$映为生成元，因此映为$1$或$-1$。$x \mapsto x$和$x \mapsto -x$都是自同构，所以$\operatorname{Aut}(\mathbb{Z})$有两个元素。
2. 在克莱因四元群$V_4 = \{e, a, b, c\}$（@def:grp-klein-four）中，$\{a, b, c\}$中任意两个不同元素的乘积是第三个。因此，对$a$、$b$、$c$的任意置换，只要固定$e$，就保持该表不变，于是$\operatorname{Aut}(V_4)$是$S_3$的一个副本。
3. 对于$\mathbb{Z}/n$中的$k$，映射$\mu_k(a) = ka$是从$\mathbb{Z}/n$到自身的同态。它是自同构当且仅当$k$是单位。对于$n = 5$，四个自同构是$\mu_1, \mu_2, \mu_3, \mu_4$。
:::

::: proposition prop:hom-aut-cyclic (循环群的自同构)
映射$k \mapsto \mu_k$是从单位群$U(n)$（@def:grp-units-mod-n）到$\operatorname{Aut}(\mathbb{Z}/n)$的同构。
:::

证明见@exr:hom-aut-cyclic-proof。证明用到两个事实：自同构$\varphi$由$k = \varphi(1)$决定，且$\varphi(1)$必须是生成元，由@cor:cos-generators可知这意味着$\gcd(k, n) = 1$。所以$\operatorname{Aut}(\mathbb{Z}/n)$有$\varphi(n)$个元素，这里的$\varphi$是欧拉函数。

## 共轭

::: definition def:hom-conjugation (共轭)
设$g$是群$G$中的一个元素。由$g$定义的**共轭**是映射$c_g : G \to G$，$c_g(x) = gxg^{-1}$。如果对某个$G$中的$g$，有$y = gxg^{-1}$，则称元素$x$与$y$**共轭**。
:::

由$g$给出的共轭是同态：$c_g(x)c_g(y) = gxg^{-1}gyg^{-1} = gxyg^{-1} = c_g(xy)$。它是双射，逆映射为$c_{g^{-1}}$。所以$c_g$是自同构。此外
$$ c_g(c_h(x)) = g(hxh^{-1})g^{-1} = (gh)x(gh)^{-1} = c_{gh}(x) . $$
所以映射 $g \mapsto c_g$是从 $G$ 到 $\operatorname{Aut}(G)$ 的同态。形式为 $c_g$ 的自同构称为 **内自同构**，所有内自同构构成子群 $\operatorname{Inn}(G)$，它是 $g \mapsto c_g$ 的像。

共轭改变了观察的角度，而移动保持不变。@fig:hom-conjugation以$D_6$为例说明了这一点。在对称群中，它会重新标记点。

::: example ex:hom-conjugate-permutations (共轭一个置换)
设$\sigma$和$\tau$是$S_n$中的置换。如果$\tau(i) = j$，则
$$ \sigma\tau\sigma^{-1}(\sigma(i)) = \sigma(\tau(i)) = \sigma(j) . $$
所以$\sigma\tau\sigma^{-1}$就是把$\tau$的每个循环中的数$i$都替换为$\sigma(i)$。例如，取$\sigma = (1\ 2\ 3)$和$\tau = (1\ 2)(3\ 4)$，得到$\sigma\tau\sigma^{-1} = (2\ 3)(1\ 4)$。两个不相交对换的乘积的共轭仍是这样的乘积。
:::

同样的结论在$D_n$中也成立，其中$r$是旋转$2\pi/n$。由@prop:grp-dihedral-relations，$sr^{-1} = rs$，所以
$$ rsr^{-1} = r(sr^{-1}) = r(rs) = r^2 s . $$
对于正方形，取$r = (1\ 2\ 3\ 4)$和$s = (2\ 4)$时，这等于$rsr^{-1} = (1\ 3)$，即把$s$按$r$重新标号。

## 中心

::: definition def:hom-center (中心)
群$G$的**中心**是满足$Z(G) = \{ z \in G : zg = gz \text{ for all } g \in G \}$的元素组成的集合，即与每个元素都可交换的元素组成的集合。
:::

一个元素$z$位于中心当且仅当$gzg^{-1} = z$对所有$g$成立，即当且仅当$c_z$是恒等映射。因此$Z(G)$是$g \mapsto c_g$的核，且由@prop:hom-kernel-image知它是一个子群。一个群是阿贝尔群当且仅当$Z(G) = G$。

::: example ex:hom-centers (中心)
1. 在$D_4$中，半周旋转$r^2$与$r$可交换，也与$sr^2 = r^{-2}s = r^2 s$可交换，因此$r^2$与生成元以及所有元素都可交换。旋转$r$和$r^3$不与$s$可交换，因为$rsr^{-1} = r^2 s \neq s$。反射$r^k s$不与$r$可交换，因为$r(r^k s)r^{-1} = r^{k+2} s$。所以$Z(D_4) = \{e, r^2\}$。
2. 在$S_3$中，除了$e$之外，没有其他元素与所有元素都可交换。对换不与$(1\ 2\ 3)$可交换，且$(1\ 2\ 3)$不与$(1\ 2)$可交换。所以$Z(S_3) = \{e\}$。
3. 在$Q_8$中，元素$1$和$-1$与所有元素可交换，且$ij = k \neq -k = ji$。所以$Z(Q_8) = \{1, -1\}$。
:::

::: check chk:hom-automorphisms
1. 列出$\operatorname{Aut}(\mathbb{Z}/6)$的所有元素。
2. 用重新标号的规则计算$(1\ 2\ 3\ 4)(1\ 3)(1\ 2\ 3\ 4)^{-1}$。
3. 为什么自同构把4阶元素映射为4阶元素？
4. 当$G$是交换群时，$\operatorname{Inn}(G)$是什么？
:::
