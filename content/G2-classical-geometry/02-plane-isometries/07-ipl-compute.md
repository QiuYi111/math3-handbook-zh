---
title: 用程序表示等距变换
---

程序可以把等距变换存成$(A, b)$的@thm:ipl-affine。用浮点数时，像$A = I$这样的检验会因舍入而出错。我们改用精确的有理数，即 Go 语言中的类型`big.Rat`。很多等距变换的数据都是有理数。交换两个有理点的反射，其矩阵是有理矩阵，依据是@def:ipl-reflection中的公式。当$\cos\theta = 3/5$和$\sin\theta = 4/5$时，旋转矩阵也是如此；其他每个由勾股数三元组得到的旋转矩阵也一样。这些变换相乘，结果仍是有理变换。

包`examples/G2/isom`有一个类型`Isometry`，它包含字段`A`和`B`，以及函数`Compose`、`Reflect`和`Bisector`。调用`Reflect(p, n)`得到关于过点`p`、法向量为`n`的直线的反射；`Bisector(p, q)`得到交换`p`与`q`的反射。

::: algorithm alg:ipl-classify (等距变换的类型)
输入：等距变换$f(x) = Ax + b$，其中$A$∈$O(2)$。输出：它在@thm:ipl-chasles中的类型。

1. 若$\det A = 1$：当$A \ne I$时返回旋转，当$b = 0$时返回恒等变换，否则返回平移。
2. 若$\det A = -1$：当$Ab + b = 0$时返回反射，否则返回滑动反射。
:::

第二步用到$f$的平方。对反向变换$f$，矩阵$A$是某个$S_\varphi$，且$S_\varphi^2 = I$，所以$f(f(x)) = x + (Ab + b)$。反射的平方是恒等变换；向量为$\mathbf{v}$的滑动反射，其平方是$\tau_{2\mathbf{v}}$，不是恒等变换。

```go file=examples/G2/isom/isom.go region=classify
// Classify returns the type of the isometry f, by the theorem of Chasles.
func Classify(f Isometry) Kind {
    if f.A.Det().Sign() > 0 {
        switch {
        case !f.A.IsIdentity():
            return Rotation
        case f.B.IsZero():
            return Identity
        default:
            return Translation
        }
    }
    // f f is the translation by A B + B. It is the identity exactly
    // when f is a reflection.
    if f.A.Apply(f.B).Add(f.B).IsZero() {
        return Reflection
    }
    return Glide
}
```

第二个算法按@thm:ipl-three-reflections的证明进行，用到点$O$、$\mathbf{e}_1$和$\mathbf{e}_2$。

::: algorithm alg:ipl-decompose (把等距变换写成反射的乘积)
输入：等距变换$f$。输出：反射$r_1, \ldots, r_k$，满足$k \le 3$且$f = r_1 r_2 \cdots r_k$。

1. 设 $g = f$，并使列表为空。
2. 依次对$p = O$、$\mathbf{e}_1$、$\mathbf{e}_2$：若$g(p) \ne p$，令$r$为交换$g(p)$与$p$的反射，把$r$加入列表，并用$rg$替换$g$。
3. 返回列表。
:::

```go file=examples/G2/isom/isom.go region=decompose
// Decompose returns reflections r1, ..., rk with k <= 3 and f = r1 r2 ... rk.
// Each step makes one more of the points O, E1, E2 fixed, as in the proof of
// the three reflections theorem.
func Decompose(f Isometry) []Isometry {
    var rs []Isometry
    g := f
    for _, p := range []Vec{V(0, 0), V(1, 0), V(0, 1)} {
        q := g.Apply(p)
        if !q.Equal(p) {
            r := Bisector(q, p)
            rs = append(rs, r)
            g = Compose(r, g)
        }
    }
    return rs
}
```

列表尽可能短。如果$f$是反射且$f(O) \ne O$，则$f$的镜像线是$O$与$f(O)$的垂直平分线，所以第一步就找到$f$本身并停止。后面的步骤也一样。由@cor:ipl-orientation可知，不等于恒等变换的正向变换$f \ne \mathrm{id}$得到偶数个反射，即两个。滑动反射得到三个反射，由@sec:ipl-classification的表可知这是最少的。

该包的测试文件对每种类型的@thm:ipl-chasles都检查这两种算法。它还随机构造至多六次反射的乘积$200$，使用小整数数据。对每个乘积，它检查矩阵是否正交，行列式是否与@cor:ipl-orientation同号，以及`Decompose`中各反射相乘后能还原为原映射。

::: check chk:ipl-compute
1. 手动对$f(x, y) = (y + 1, x + 1)$运行@alg:ipl-classify。
2. 手动对平移$\tau_{(2, 0)}$运行@alg:ipl-decompose。它找出的是哪些镜面？
3. 为什么@alg:ipl-classify在第2步中无需检验$A \ne I$？
:::
