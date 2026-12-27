---
title: 分解表示
---

由@cor:chor-multiplicity，分解变成计算：与不可约特征取内积。本节对$S_4$的作用这样做，使用第3.1节的类及其大小。

## $S_4$的五个不可约特征

群$S_4$有两个线性特征$1$和$\operatorname{sgn}$。映射$S_4 \to S_3$把三角形的平面表示提升为@exr:rgal-lift-s4的次数为$2$的特征$\chi_2$。标准表示给出$\chi_3$，它与$\operatorname{sgn}$的乘积给出$\chi_3' = \operatorname{sgn} \cdot \chi_3$。

| 共轭类 | $1$ | $(1\ 2)$ | $(1\ 2)(3\ 4)$ | $(1\ 2\ 3)$ | $(1\ 2\ 3\ 4)$ |
|---|---|---|---|---|---|
| 大小 | $1$ | $6$ | $3$ | $8$ | $6$ |
| $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $\operatorname{sgn}$ | $1$ | $-1$ | $1$ | $1$ | $-1$ |
| $\chi_2$ | $2$ | $0$ | $2$ | $-1$ | $0$ |
| $\chi_3$ | $3$ | $1$ | $-1$ | $0$ | $-1$ |
| $\chi_3'$ | $3$ | $-1$ | $-1$ | $0$ | $1$ |

每行的范数都是$1$。例如，$\langle \chi_2, \chi_2 \rangle = \frac{1}{24}(4 + 0 + 3 \cdot 4 + 8 \cdot 1 + 0) = 1$。所以由@thm:chor-irreducibility，这五个特征都不可约；它们两两不同，因此这五个表示两两不等价。下面的@cor:chor-regular表明$S_4$没有其他不可约表示。立方体的旋转构成$S_4$（@sec:rgal-examples），它们作用在$\mathbb{R}^3$上，迹为$3, -1, -1, 0, 1$。所以这个作用是$\chi_3'$，而不是$\chi_3$。

## 点、边和面

在四个点上，$\pi = 4, 2, 0, 1, 0$。于是$\langle \pi, \pi \rangle = \frac{1}{24}(16 + 6 \cdot 4 + 0 + 8 \cdot 1 + 0) = 2$，所以$\pi$是两个不可约特征之和，且$\pi = 1 + \chi_3$。

群$S_4$也是顶点为$1, 2, 3, 4$的正四面体的全部对称构成的群。它作用于六条边$\{i, j\}$。对换$(1\ 2)$固定边$\{1, 2\}$和$\{3, 4\}$，$(1\ 2)(3\ 4)$也固定这两条边。$3$-循环和$4$-循环不固定任何边。所以边的特征为$\varepsilon = 6, 2, 2, 0, 0$，且
$$ \langle \varepsilon, \varepsilon \rangle = \tfrac{1}{24}(36 + 6 \cdot 4 + 3 \cdot 4) = 3. $$
所以$\varepsilon$是三个互不相同的不可约特征的和。它与表格各行的内积为$1, 0, 1, 1, 0$。例如，$\langle \varepsilon, \chi_2 \rangle = \frac{1}{24}(12 + 0 + 3 \cdot 2 \cdot 2 + 0 + 0) = 1$。因此$\varepsilon = 1 + \chi_2 + \chi_3$，且维数一致：$6 = 1 + 2 + 3$。

三个部分可以在边上的函数空间$\mathbb{C}^6$（@fig:chor-decompose）中看到。对于顶点上的函数$f$，函数$F(\{i, j\}) = f(i) + f(j)$构成$\mathbb{C}^4 = 1 + \chi_3$的一个副本。在对边上取相同值的函数，构成三对对边的置换表示的一个副本，其特征为$3, 1, 3, 0, 1 = 1 + \chi_2$。这两个副本在常值函数处相交，即$4 + 3 - 1 = 6$。

::: figure fig:chor-decompose {fig=a8-chor-decompose width=0.95}
四面体六条边上的函数分解为$1 + 2 + 3$。左：一个常数函数。中：在对边取相同值、且总和为$0$的函数，来自部分$\chi_2$。右：函数$\{i, j\} \mapsto f(i) + f(j)$，其中$f = (1, 1, -1, -1)$，来自部分$\chi_3$。边上的数字是函数值。
:::

立方体的旋转会置换它的三对相对面。在与$S_4$的同构下，五个共轭类分别是：恒等、绕棱轴的半转、绕面轴的半转、三阶旋转、四阶旋转。一条棱轴连接两条对棱的中点。这些类的元素分别固定$3, 1, 3, 0, 1$对面。这又是特征$1 + \chi_2$。在对面上的作用的核由$1$和三个绕面轴的半转组成，所以这个作用是一个映射$S_4 \to S_3$，其核为$V_4$，如@exr:rgal-lift-s4所示。

第3.2节的平方以相同方式分裂。对于$S_3$，平面的对称平方$3, 1, 0$与$1, 0, 1$、$1$、$\operatorname{sgn}$以及平面的内积为$1 + \chi$。在$S_3$以旋转和反射作用的坐标系中，不变直线由$x^2 + y^2$张成。对于$S_4$，标准表示的对称平方$6, 2, 2, 0, 0$是边特征$1 + \chi_2 + \chi_3$。外平方$3, -1, -1, 0, 1$是$\chi_3'$。

群也通过共轭作用在自身上，即$g \cdot x = gxg^{-1}$。元素$g$固定$x$当且仅当它们交换，所以这个置换特征标$\kappa$是$g \mapsto |C_G(g)|$，即中心化子的阶。对$S_3$，它在$1$的共轭类上分别取$6, 2, 3$（$(1\ 2)$和$(1\ 2\ 3)$）。于是
$$ \langle \kappa, 1 \rangle = \tfrac{1}{6}(6 + 6 + 6) = 3, \quad \langle \kappa, \operatorname{sgn} \rangle = \tfrac{1}{6}(6 - 6 + 6) = 1, \quad \langle \kappa, \chi \rangle = \tfrac{1}{6}(12 + 0 - 6) = 1, $$
所以$\kappa = 3 \cdot 1 + \operatorname{sgn} + \chi$，次数为$3 + 1 + 2 = 6$。轨道解释了这一点。每个轨道是一个类，并给出其自身的置换表示。类$\{1\}$给出$1$。类$\{r, r^2\}$，其中反射相互交换，给出$1 + \operatorname{sgn}$。三个反射像三个点一样被置换，因此给出$1 + \chi$。

## 正则特征

::: corollary cor:chor-regular (正则特征)
设$\chi_{\mathrm{reg}}$为正则表示的特征。对每个不可约特征$\chi$，有$\langle \chi_{\mathrm{reg}}, \chi \rangle = \chi(1)$。所以$\operatorname{Irr}(G)$是有限的，有$\chi_{\mathrm{reg}} = \sum_{\chi \in \operatorname{Irr}(G)}\chi(1)\chi$，并且$|G| = \sum_{\chi \in \operatorname{Irr}(G)}\chi(1)^2$。
:::

::: proof
**正则特征**在$1$处取值为$|G|$，其余元素处为$0$（第3.1节）。所以$\langle \chi_{\mathrm{reg}}, \chi \rangle = \frac{1}{|G|}|G|\overline{\chi(1)} = \chi(1)$。由@cor:chor-multiplicity知，每个不可约表示在正则表示中出现$\chi(1) \ge 1$次。次数为$|G|$的表示至多有$|G|$个不可约分量，所以不可约特征只有有限多个。分解给出$\chi_{\mathrm{reg}} = \sum_\chi \chi(1)\chi$，它在$1$处的值给出$|G| = \sum_\chi \chi(1)^2$。
:::

::: lean cor:chor-regular
:::

对于$S_4$，$1 + 1 + 4 + 9 + 9 = 24$。所以表格中的五个特征就是$\operatorname{Irr}(S_4)$的全部：第六个特征会使总和至少增加$1$。A6的@thm:artw-sum-of-squares，从$\mathbb{C}[G]$的结构得到了同样的和。这里只需一个内积就得到了它。

## 精确计算

特征值落在$\mathbb{Q}(\zeta_m)$中，其中$m$是$G$的指数，且$\zeta_m = e^{2\pi i/m}$，由@prop:chor-basic可知。程序包`examples/A8/characters`把这样的值存为$\zeta_m$上次数小于$m$的有理系数多项式，并用模分圆多项式$\Phi_m$的余数来比较两个值。该多项式在$\mathbb{Q}$上不可约。A4第6章证明了$m$为素数幂时的情形，A5第7章证明了所有$m$的情形。所以两个值相等当且仅当它们的余数相等。复共轭把$\zeta_m^k$映到$\zeta_m^{-k}$。

::: algorithm alg:chor-inner (类函数的内积)
输入：$G$的各个类及其大小，以及两个在$\mathbb{Q}(\zeta_m)$中取值的类函数$\varphi$、$\psi$。输出：$\langle \varphi, \psi \rangle$。

1. 从$s = 0$开始。
2. 对每个类$C$，把$|C|\,\varphi(C)\overline{\psi(C)}$加到$s$上。
3. 返回 $s/|G|$。
:::

```go file=examples/A8/characters/characters.go region=inner
m := phi[0].M
s := Int(m, 0)
for c, size := range cl.Size {
    s = s.Add(phi[c].Mul(psi[c].Conj()).Scale(big.NewRat(int64(size), 1)))
}
return s.Scale(big.NewRat(1, int64(len(cl.G.Elems))))
```

::: algorithm alg:chor-decompose (分解一个特征)
输入：一个特征$\chi$和一组不可约特征$\psi_1, \dots, \psi_k$。输出：重数$a_i = \langle \chi, \psi_i \rangle$，或失败。

1. 对每个$i$，用@alg:chor-inner计算$a_i$。若$a_i$不是至少为$0$的整数，则失败。
2. 若$\chi - \sum_i a_i\psi_i$不等于$0$，则该列表会遗漏$\chi$的一个不可约特征。
3. 返回 $a_1, \dots, a_k$。
:::

```go file=examples/A8/characters/characters.go region=decompose
mult := make([]int64, len(irr))
rest := append([]Cyc(nil), chi...)
for i, psi := range irr {
    r, ok := Inner(cl, chi, psi).Rational()
    if !ok || !r.IsInt() || r.Sign() < 0 {
        return nil, false
    }
    mult[i] = r.Num().Int64()
    for c := range rest {
        rest[c] = rest[c].Sub(psi[c].Scale(r))
    }
}
for _, v := range rest {
    if !Equal(v, Int(v.M, 0)) {
        return mult, false
    }
}
return mult, true
```

测试把$S_4$实现为其$4$个点、$6$条边和$3$个成对划分的置换，并计算共轭类。它们检验表格中的五个特征是否正交归一，边是否给出重数$1, 0, 1, 1, 0$，以及正则特征是否给出$1, 1, 2, 3, 3$。它们还检验了$A_4$和$C_4$在$\mathbb{Q}(\zeta_3)$和$\mathbb{Q}(i)$中取值的特征。

::: check chk:chor-decompose
1. 把$S_4$在$\{1, 2, 3, 4\}$的三个成对划分上的置换特征分解。
2. 为什么对每个特征$\chi$，$\langle \chi, \chi \rangle$必须是整数？
3. 一个群的不可约次数为$1, 1, 1, 3$。它的阶是多少？
:::
