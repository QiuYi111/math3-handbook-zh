---
title: 计算
---

## 旋转的角度

@prop:mtor-angles的证明用到A2中的正规形式。对程序来说，有更短的方法。矩阵$S = \frac12(Q + Q^{\mathsf T})$是对称的，并且与$Q$可交换。令$Sx = cx$，其中$|x| = 1$。由于$Q^{\mathsf T} = Q^{-1}$，这说明$Qx + Q^{-1}x = 2cx$，因此$Q(Qx) = 2c\,Qx - x$。所以$Q$保持$x$和$Qx$的张成空间。如果这个张成空间是一个平面，则取$s\,y = Qx - cx$，其中$|y| = 1$且$s > 0$。由于$c = \langle x, Qx \rangle$，向量$y$垂直于$x$，且$c^2 + s^2 = 1$。于是
$$ Qx = cx + sy , \qquad Qy = \tfrac1s\big( Q(Qx) - c\,Qx \big) = \tfrac1s\big( c\,Qx - x \big) = -sx + cy . $$ {#eq:mtor-plane}
所以$Q$把这个平面旋转角度$\theta$，且$\cos\theta = c$，$\sin\theta = s$。

::: algorithm alg:mtor-torus-form (平面与旋转的角度)
输入：$Q \in SO(m)$，其中$m = 2n$或$m = 2n + 1$。输出：$P \in SO(m)$以及满足$P^{\mathsf T}QP = R(\theta_1, \dots, \theta_n)$的角度。

1. 求$\frac12(Q + Q^{\mathsf T})$的正交归一特征向量基。从一个空向量列表$L$开始。
2. 从每个特征向量中减去它在$L$张成空间上的投影。令$x$为其中最长的结果，缩放到长度为$1$。
3. 从$Qx$中减去它在$L$和$x$张成空间上的投影。如果结果是$0$，那么$x$张成一个直线，且$Qx = \pm x$。把$x$放入$L$。否则把结果缩放到长度为$1$。这就是$y$，@eq:mtor-plane给出$(0, \pi)$中的角度。把$x$和$y$放入$L$。
4. 重复步骤2和步骤3，直到$L$包含$m$个向量。
5. 把满足$Qx = -x$的直线两两配对，夹角为$\pi$。把满足$Qx = x$的直线两两配对，夹角为$0$。如果剩下一根直线，就把它放在最后。
6. 将向量填入$P$的列中。若$\det P = -1$，则改变最后一列的符号。对于$m = 2n$，这会改变$\theta_n$的符号。
:::

每一轮之后，$L$的张成空间在$Q$和$Q^{\mathsf T}$下不变。所以第2步中的投影与$S$可交换，每个结果要么是特征向量，要么是$0$。两个角度相等时这也是对的，此时$S$的特征向量不知道平面在哪里。在列表中，`used`是$L$。

```go file=examples/G12/tori/form.go region=planes
    var used [][]float64
    for len(used) < m {
        x := largest(v, used) // of the eigenvectors, minus the part in used
        qx := apply(q, x)
        c := dot(x, qx)
        y := reduce(qx, append(used, x)) // y = sin(angle) times a unit vector
        if sin := length(y); sin > lineSine {
            y = normalize(reduce(normalize(y), append(used, x)))
            planes = append(planes, plane{x, y, math.Atan2(sin, c)})
            used = append(used, x, y)
            continue
        }
        if c > 0 {
            plus = append(plus, x)
        } else {
            minus = append(minus, x)
        }
        used = append(used, x)
    }
```

对@ex:mtor-shift的循环移位，程序返回$144^\circ$和$72^\circ$。对大小至多为$8$的随机旋转，矩阵$P^{\mathsf T}QP$精确到$10^{-12}$。薄弱之处是接近$0$或$\pi$的角度。此时$y$是一个小向量，除以$\sin\theta$，舍入误差会按这个因子增长。程序把满足$\sin\theta \le 10^{-7}$的平面当成两条直线。在带有这类角度的测试中，误差保持在$2 \cdot 10^{-7}$以下，且$P$正交精确到$10^{-12}$。

## 三角形中的位置

对$U \in SU(n)$，一组正交归一特征向量基给出角度，但只能确定到$2\pi$的倍数，而且不计顺序。元素$U$的类对应单纯形$\theta_1 \ge \dots \ge \theta_n \ge \theta_1 - 2\pi$中的一个点，满足$0$。这相当于把$3$替换为$n$，得到@ex:mtor-su3-triangle。求它的方法：把所有角度移到$[0, 2\pi)$中并排序。它们的和是$2\pi k$，其中$k$是整数，因为$\det U = 1$。然后从最大的$k$个角度中减去$2\pi$，再排序。`Alcove`是同一文件中的函数，它完成这件事。

## 李代数的极大环面

现在只给出$G$的李代数的一组基。由@prop:mtor-maximal可知，每个$X \in \mathfrak{g}$都属于某个极大阿贝尔子代数$\mathfrak{t}$。由@eq:mtor-root-spaces可知，若没有根在$X$处取值为$0$，则$\operatorname{ad} X$的零空间是$\mathfrak{t}$。几乎每个元素都具有这一性质。

::: proposition prop:mtor-random (一个随机元素找到环面) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
设$G$是紧致连通李群。对所有不在测度为$0$的集合中的$X \in \mathfrak{g}$，以下结论成立：$\operatorname{ad} X$的零空间$\mathfrak{t}$是极大阿贝尔子代数；关于$\mathfrak{t}$的根满足$\alpha(X) \ne 0$，并且对$\beta \ne \pm\alpha$满足$\alpha(X) \ne \pm\beta(X)$。
:::

::: proof
取极大环面$T_0$，其李代数为$\mathfrak{t}_0$。由@thm:mtor-conjugacy和@prop:mtor-maximal，每个$X$都可写成$\operatorname{Ad}(g)H$，其中$H \in \mathfrak{t}_0$；并且命题对$X$成立当且仅当它对$H$成立。对$H$，命题只在$\mathfrak{t}_0$的超平面上不成立，这些超平面上某个$\alpha$、$\alpha - \beta$或$\alpha + \beta$为$0$。这些线性函数不是$0$，所以这样的超平面$A$只有有限多个，维数为$\dim T_0 - 1$。坏的$X$落在光滑映射$G/T_0 \times A \to \mathfrak{g}$、$(gT_0, H) \mapsto \operatorname{Ad}(g)H$的像中。左边空间的维数为$\dim G - 1$，所以像的测度为$0$（@prop:pou-mini-sard）。
:::

在$\mathfrak{g}$上选取一个内积，使$\operatorname{Ad}(G)$保持它。那么$\operatorname{ad} X$是反对称的，$(\operatorname{ad} X)^2$是对称的。对@prop:mtor-random中的$X$，$(\operatorname{ad} X)^2$的特征空间是$\mathfrak{t}$，以及对每一对$\pm\alpha$都有一个平面。若$y, z$是这个平面的一组正交归一基，则对$H \in \mathfrak{t}$
$$ [H, y] = a(H)z , \qquad [H, z] = -a(H)y , \qquad [H, y - iz] = ia(H)(y - iz) . $$ {#eq:mtor-real-plane}
所以$y - iz$张成根$\alpha$的根空间，且$\alpha(H) = ia(H)$，$\alpha(-iH) = a(H)$。

::: algorithm alg:mtor-maximal-torus (一个最大环面及其根)
输入：$\mathfrak{g}$在不变内积下的一组正交归一基。输出：极大阿贝尔子代数$\mathfrak{t}$的一组正交归一基$H_1, \dots, H_r$，以及所有根的数值$\alpha(-iH_j)$。

1. 把$X$的坐标取为独立的标准正态随机数。计算$\operatorname{ad} X$的矩阵$A$，并计算$A^2$的特征向量。
2. 特征值为$0$的特征向量是$\mathfrak{t}$的基$H_1, \dots, H_r$。
3. 在所有已找到向量的正交补中选取一个特征向量$y$。令$z$为$Ay$，缩放到长度为$1$。
4. 计算$a_j = \langle z, [H_j, y] \rangle$。于是$(a_1, \dots, a_r)$和$(-a_1, \dots, -a_r)$是两个根。
5. 重复步骤3和步骤4，直到用完所有的$\mathfrak{g}$。
6. 验证$H_j$是否可交换，以及$\operatorname{ad} H_j$中各项的平方和是否为$\sum_\alpha \alpha(-iH_j)^2$。若不成立，就另选一个$X$。
:::

```go file=examples/G12/tori/maximal.go region=torus
    var used [][]float64
    for k, value := range values {
        if math.Abs(value) < 1e-9 { // the null space of ad X
            used = append(used, column(k))
            t.H = append(t.H, combine(column(k), basis))
        }
    }
    for len(used) < d {
        y := largest(v, used) // a unit vector of a plane that ad X keeps
        z := apply(a, y)
        scale(z, 1/length(z))
        used = append(used, y, z)
        root := make([]float64, len(t.H))
        for j, h := range t.H {
            hy := bracket(h, combine(y, basis))
            root[j] = inner(combine(z, basis), hy) // [H_j, y] = root[j] z
        }
        t.Roots = append(t.Roots, root, negative(root))
    }
```

数$a_j$依赖于随机的$X$。数$\beta(\alpha^\vee) = 2(\beta, \alpha)/(\alpha, \alpha)$则不依赖，在测试中它们是整数，精确到$10^{-8}$。反射$s_\alpha$置换有限集$\Phi$。$W$中的元素由其置换唯一确定，因为$W$保持$i\mathfrak{z}$中每个点不动。所以程序通过搜索找出$|W|$：从单位元开始，不断乘以反射，直到不再出现新的元素。结果与@prop:mtor-classical一致。

| $\mathfrak{g}$ | $\dim\mathfrak{g}$ | 秩 | $\lvert\Phi\rvert$ | $\lvert W\rvert$ |
| --- | --- | --- | --- | --- |
| $\mathfrak{su}(2)$ | $3$ | $1$ | $2$ | $2$ |
| $\mathfrak{su}(3)$ | $8$ | $2$ | $6$ | $6$ |
| $\mathfrak{su}(4)$ | $15$ | $3$ | $12$ | $24$ |
| $\mathfrak{so}(2)$ | $1$ | $1$ | $0$ | $1$ |
| $\mathfrak{so}(4)$ | $6$ | $2$ | $4$ | $4$ |
| $\mathfrak{so}(5)$ | $10$ | $2$ | $8$ | $8$ |
| $\mathfrak{so}(6)$ | $15$ | $3$ | $12$ | $24$ |
| $\mathfrak{sp}(2)$ | $10$ | $2$ | $8$ | $8$ |
| $\mathfrak{sp}(3)$ | $21$ | $3$ | $18$ | $48$ |

$\mathfrak{su}(4)$与$\mathfrak{so}(6)$的行相同，$\mathfrak{so}(5)$与$\mathfrak{sp}(2)$的行也相同。由@thm:lcor-low-rank可知，这些李代数对同构。

::: check chk:mtor-computing
1. 对$\mathbb{R}^3$的循环移位，手算@alg:mtor-torus-form。从$x = \frac{1}{\sqrt3}(1, 1, 1)$开始。
2. 求$\operatorname{diag}(-1, -1, 1)$所对应的三角形@eq:mtor-alcove中的点。
3. @alg:mtor-maximal-torus的第2步对$\mathfrak{su}(3)$中的$X = \operatorname{diag}(i, i, -2i)$返回什么？
:::
