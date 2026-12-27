---
title: 由计算机分类的平面图案群
---

一个程序可以从几个生成元出发构造一个墙纸群，画出它的图案，并给它命名。程序包`examples/G2/wallpaper`把一个群储存为它格的一个基`U`、`V`，以及一个列表`Reps`，其中点群的每个矩阵对应一个元素$(A, \mathbf{b}_A)$，和@thm:wpg-seventeen的证明中一样。函数`New`在生成元作用下不断补充列表，直到不再新增元素，并把每个平移部分对格取模。当两个矩阵相同、但两者之差是一个格外的向量时，它报错，所以它也检查了@thm:wpg-seventeen的各行都是群。数值是浮点数，每次相等检验都允许$10^{-9}$的误差。

第一个算法是@prop:wpg-reduced-basis的证明。它可以追溯到拉格朗日和高斯对二元二次型的约化[@gauss1801]。

::: algorithm alg:wpg-lattice-reduce (约化平面格点的基)
输入：平面格点的一个基$\mathbf{u}, \mathbf{v}$。输出：同一个格点的约化基。

1. 如果$\lVert \mathbf{v} \rVert < \lVert \mathbf{u} \rVert$，则交换$\mathbf{u}$和$\mathbf{v}$。
2. 设$k$是最接近$\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2$的整数，把$\mathbf{v}$替换为$\mathbf{v} - k\mathbf{u}$。
3. 若$\lVert \mathbf{v} \rVert \ge \lVert \mathbf{u} \rVert$，则返回$\mathbf{u}, \mathbf{v}$。否则交换$\mathbf{u}$和$\mathbf{v}$，并执行第2步。
:::

```go file=examples/G2/wallpaper/wallpaper.go region=lattice-reduce
// Reduce returns a reduced basis of the lattice with the basis u, v: a basis
// with |u| <= |v| and |<u, v>| <= |u|^2/2. Each step subtracts from v the
// multiple of u that makes v shortest, and swaps u and v if v is now shorter.
func Reduce(u, v Vec) (Vec, Vec) {
    if Norm2(v) < Norm2(u) {
        u, v = v, u
    }
    for {
        k := math.Round(Dot(u, v) / Norm2(u))
        v = Sub(v, Scale(k, u))
        if Norm2(v) >= Norm2(u)*(1-eps) {
            return u, v
        }
        u, v = v, u
    }
}
```

第3步的每次交换都会使$\lVert \mathbf{u} \rVert$变小，而格点中比最初的$\mathbf{u}$短的向量只有有限个，所以算法会停止。测试文件在一些基（如$(101, 37)$、$(30, 11)$）上运行该算法，并检查结果是否已约化、张成同一个格点。然后，函数`LatticeType`从@thm:wpg-five-lattices的表格中读出类型。

第二个算法是@fig:wpg-flowchart的手续图（流程图）。

::: algorithm alg:wpg-identify (给一个墙纸群命名。)
输入：一个墙纸群，由它的格的一个基给出，点群的每个矩阵对应一个元素。输出：它的名称。

1. 求$G_0$中旋转矩阵的最大阶数$n$，并判断$G_0$中是否有反射矩阵。
2. 对每个反射矩阵$S$，判断矩阵为$S$的某个元素是不是反射。数一数这样的矩阵：它们对应镜面的方向。
3. 判断是否存在某个元素$(S, \mathbf{b}_S + \boldsymbol{\lambda})$，它是滑移反射，且其轴不是镜面。
4. 对于$n \ge 2$，判断每个阶为$n$的旋转的中心$(I - R)^{-1}(\mathbf{b}_R + \boldsymbol{\lambda})$是否位于镜面上。
5. 按照图表，用这些答案逐步进行。
:::

```go file=examples/G2/wallpaper/wallpaper.go region=identify
// Identify returns the name of a wallpaper group in the international
// notation. It asks the questions of the recognition chart: the largest order
// of a rotation, whether the point group has reflections, the directions of
// the mirrors, the glide axes that are not mirrors, and whether the centres of
// the largest rotations lie on mirrors.
func Identify(g *Group) string {
    refl := len(g.reflections()) > 0
    switch g.Order() {
    case 1:
        switch {
        case !refl:
            return "p1"
        case g.MirrorDirections() == 0:
            return "pg"
        case g.GlideOffMirror():
            return "cm"
        }
        return "pm"
    case 2:
        switch {
        case !refl:
            return "p2"
        case g.MirrorDirections() == 0:
            return "pgg"
        case g.MirrorDirections() == 1:
            return "pmg"
        case g.CentresOnMirrors(2):
            return "pmm"
        }
        return "cmm"
    case 3:
        switch {
        case !refl:
            return "p3"
        case g.CentresOnMirrors(3):
            return "p3m1"
        }
        return "p31m"
    case 4:
        switch {
        case !refl:
            return "p4"
        case g.CentresOnMirrors(4):
            return "p4m"
        }
        return "p4g"
    }
    if !refl {
        return "p6"
    }
    return "p6m"
}
```

步骤2到4只需要有限个$\boldsymbol{\lambda}$。若把$\boldsymbol{\lambda}$换成$\boldsymbol{\lambda} + 2\boldsymbol{\mu}$，其中$\boldsymbol{\mu} \in \Lambda$，则$(S, \mathbf{b}_S + \boldsymbol{\lambda})$的轴会因群中的平移$\tau_{\boldsymbol{\mu}}$而移动，而该平移把镜面映到镜面。因此只需对$\{0, \mathbf{u}, \mathbf{v}, \mathbf{u} + \mathbf{v}\}$中的$\boldsymbol{\lambda}$逐一尝试，并检验每条轴是否被$G$中矩阵为$S$的某个元素逐点固定。在步骤4中，模$\Lambda$的中心至多分成$\lvert\det(I - R)\rvert \le 4$类，而$\boldsymbol{\lambda} = i\mathbf{u} + j\mathbf{v}$（其中$0 \le i, j \le 3$）与所有这些类都相交。

测试文件构造目录中的每一个群，也就是@thm:wpg-seventeen的十七行。它对每个群做旋转$37^\circ$、缩放和平移的相似变换。它还更换格的基，并检查`Identify`是否仍给出相同的名称。它还检查`New`是否按@thm:wpg-crystallographic所述，拒绝阶为$5$、$7$、$8$、$10$和$12$的旋转，并检查@sec:wpg-recognize中每种签名的代价都是$2$。

::: check chk:wpg-compute
1. 用@alg:wpg-lattice-reduce手工处理$\mathbf{u} = (1, 0)$、$\mathbf{v} = (7, 1)$。
2. 为什么`New`对生成元$R_{\pi/2}$和格$\Lambda_6$不适用？
:::
