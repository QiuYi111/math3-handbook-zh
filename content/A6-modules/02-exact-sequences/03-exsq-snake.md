---
title: 蛇引理
---

## 该陈述

取一个像@eq:exsq-ses-map那样行正合的映射图。映射$a$、$b$和$c$都有核与余核，并且各行的映射会在它们之间诱导出映射。如果$a(x) = 0$，那么$b(f(x)) = f'(a(x)) = 0$，所以$f$把$\ker a$映入$\ker b$；同样地，$g$把$\ker b$映入$\ker c$。在余核上，$f'$把$\operatorname{im} a$映入$\operatorname{im} b$，因此诱导出$\bar f': \operatorname{coker} a \to \operatorname{coker} b$，而$g'$诱导出$\bar g': \operatorname{coker} b \to \operatorname{coker} c$。**蛇引理**再增加一个映射，把这两行三项接起来。

::: theorem thm:exsq-snake (蛇引理)
设
$$ \begin{array}{ccccccccc} & & A & \xrightarrow{f} & B & \xrightarrow{g} & C & \to & 0 \\ & & \downarrow a & & \downarrow b & & \downarrow c & & \\ 0 & \to & A' & \xrightarrow{f'} & B' & \xrightarrow{g'} & C' & & \end{array} $$
设$R$-左模的交换图，每一行都正合。存在同态$\delta: \ker c \to \operatorname{coker} a$，使得
$$ \ker a \xrightarrow{\ f\ } \ker b \xrightarrow{\ g\ } \ker c \xrightarrow{\ \delta\ } \operatorname{coker} a \xrightarrow{\ \bar f'\ } \operatorname{coker} b \xrightarrow{\ \bar g'\ } \operatorname{coker} c $$ {#eq:exsq-snake}
是正合的。如果$f$是单射，那么$\ker a \to \ker b$也是单射。如果$g'$是满射，那么$\operatorname{coker} b \to \operatorname{coker} c$也是满射。
:::

::: lean thm:exsq-snake
:::

对于短正合行，这两个额外条件都成立，而@eq:exsq-snake变成一个首尾都是$0$的六项正合序列。@fig:exsq-opening把该序列画成一条蛇：先沿着核走，再向下穿过图，最后沿着余核走。

## 连接同态

映射$\delta$分四步构造，如图@fig:exsq-snake-chase所示。设$z \in \ker c$。

1. 因为$g$是满射，选择$y \in B$使得$g(y) = z$成立。
2. 然后 $g'(b(y)) = c(g(y)) = c(z) = 0$。
3. 由底行的正合性，$b(y) = f'(x)$，其中$x \in A'$是唯一的，因为$f'$是单射。
4. 令$\delta(z) = x + \operatorname{im} a$，即$x$在$\operatorname{coker} a$中的类。

兰兰的映射$\delta$是这个图的**连接同态**。

::: figure fig:exsq-snake-chase {fig=a6-exsq-snake-chase width=0.9}
四步构造连接映射。1：取$z$∈$\ker c$。2：把它提升为$y$∈$B$，使$g(y) = z$。3：$b(y)$映到$g'(b(y)) = 0$∈$C'$，于是存在$x$∈$A'$使$b(y) = f'(x)$。4：$\delta(z)$是$x$在$\operatorname{coker} a$中的类。
:::

第1步中的选择不会改变这个类。另一个提升是$y_1 = y + f(u)$，其中$u \in A$，因为$y_1 - y \in \ker g = \operatorname{im} f$。于是$b(y_1) = f'(x) + b(f(u)) = f'(x + a(u))$，所以$y_1$得到$x + a(u)$，它与$x$属于同一类。映射$\delta$是同态：如果$y_1$和$y_2$分别是$z_1$和$z_2$的提升，那么$y_1 + y_2$提升$z_1 + z_2$，$ry_1$提升$rz_1$，而第3步是线性的。

::: proof
我们证明在$\ker c$和$\operatorname{coker} a$处的精确性，这两个地方是$\delta$出现的位置。其他位置是@exr:exsq-snake-ends。

在$\ker c$处。如果$z = g(y)$且$y \in \ker b$，就在第1步中取这个$y$：于是$b(y) = 0$，从而$x = 0$且$\delta(z) = 0$。反之，设$\delta(z) = 0$。那么第3步得到的$x$是$a(u)$，其中$u \in A$。元素$y - f(u)$也是$z$的提升，且$b(y - f(u)) = f'(x) - f'(a(u)) = 0$。所以$z$是$y - f(u) \in \ker b$的像。

在$\operatorname{coker} a$处。如果$\delta(z)$是$x$的类，那么$f'(x) = b(y)$属于$\operatorname{im} b$，所以$\bar f'$把$x$的类映到$0$。反之，设$\bar f'$把$x \in A'$的类映到$0$，从而$f'(x) = b(y)$对某个$y \in B$成立。于是$c(g(y)) = g'(b(y)) = g'(f'(x)) = 0$，所以$z = g(y)$属于$\ker c$，并且对这个$y$做第1到第4步，得到$x$的类就是$\delta(z)$。
:::

## 整数上的一个例子

设$m, n \geq 1$，并设$d = \gcd(m, n)$。在同态序列$0 \to \mathbb{Z} \xrightarrow{m} \mathbb{Z} \to \mathbb{Z}/m \to 0$上乘以$n$，得到短正合序列的一个映射（@ex:exsq-multiplication）。在$\mathbb{Z}$上，它的核是$0$，余核是$\mathbb{Z}/n$。在$\mathbb{Z}/m$上，它的核是满足$m \mid nx$的$x$组成的集合，共有$d$个元素；它的像$(n\mathbb{Z} + m\mathbb{Z})/m\mathbb{Z} = d\mathbb{Z}/m\mathbb{Z}$有$m/d$个元素，所以其余核是$\mathbb{Z}/d$。蛇形序列为
$$ 0 \to 0 \to 0 \to \mathbb{Z}/d \xrightarrow{\ \delta\ } \mathbb{Z}/n \xrightarrow{\ m\ } \mathbb{Z}/n \to \mathbb{Z}/d \to 0 . $$
中间的映射是乘以$m$，因为$\bar f'$由这一行的第一个映射诱导。所以蛇引理说，$\delta$是单射，且其像是在$\mathbb{Z}/n$上乘以$m$的核。@fig:exsq-snake-example画出了$m = 4$、$n = 2$的情形。

::: figure fig:exsq-snake-example {fig=a6-exsq-snake-example width=0.95}
在$0 \to \mathbb{Z} \xrightarrow{4} \mathbb{Z} \to \mathbb{Z}/4 \to 0$上乘以$2$的蛇引理。三个核分别是$0$、$0$和$\{0, 2\}$，三个余核的阶都是$2$。连接映射把$2$送到$1$，前两个余核之间的映射是$0$，最后一个映射是同构。所以六个项是$0 \to 0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$。
:::

在图中，$z = 2$升到$y = 2$，然后升到$b(y) = 4 = f'(1)$，而$\delta(2)$是$1$在$\mathbb{Z}/2$中的类。

## 计算蛇形结构

对于有限阿贝尔群，每一步都可以通过搜索完成，并且结果可以验证。

::: algorithm alg:exsq-snake (有限阿贝尔群的蛇形图)
输入：写成循环群直和的有限阿贝尔群$A, B, C, A', B', C'$，以及短正合序列映射中的各同态，每个同态由生成元的像给出。输出：@eq:exsq-snake的六个项和映射$\delta$。

1. 验证各行是短正合的，并且方块交换。
2. 逐一检验每个元素，列出$a$、$b$、$c$的核；对像的每个陪集取最小元素，列出三个余核。
3. 对每个$z \in \ker c$，在$B$中搜索满足$g(y) = z$的$y$，并在$A'$中搜索满足$f'(x) = b(y)$的$x$。令$\delta(z)$为$x + \operatorname{im} a$中的最小元素。
4. 逐一检查六个项处的正合性。
:::

::: lean alg:exsq-snake
:::

`examples/A6/exact`中第3步的循环：

```go file=examples/A6/exact/exact.go region=snake
imA := a.Image()
for _, z := range s.KerC {
    var y int // 1. lift z to y in B, with g(y) = z
    for y = 0; g.Apply(y) != z; y++ {
    }
    w := b.Apply(y) // 2. g2(b(y)) = c(z) = 0, so w lies in f2(A')
    var x int       // 3. find x in A' with f2(x) = w
    for x = 0; f2.Apply(x) != w; x++ {
    }
    s.Delta[z] = rep(a.To, imA, x) // 4. delta(z) is the class of x
}
```

测试检查三个图，每个图的竖直映射都是乘以$2$。在$0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$中，六个项的阶为$2$和$\delta(1) = 1$。在$0 \to \mathbb{Z}/3 \to \mathbb{Z}/9 \to \mathbb{Z}/3 \to 0$中，映射是同构，六个项全为零。第三个图是在中间项为$\mathbb{Z}/2 \oplus \mathbb{Z}/2$的分裂序列上乘以$2$，相应的阶为$2, 4, 2, 2, 4, 2$和$\delta = 0$。每种情形下，阶都满足$|\ker a| \, |\ker c| \, |\operatorname{coker} b| = |\ker b| \, |\operatorname{coker} a| \, |\operatorname{coker} c|$，正如@sec:exsq-index对所有有限群的正合序列所证明的那样。

::: check chk:exsq-snake
1. 在第3步中，为什么$x$是唯一的？
2. 对分裂序列$0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$乘以$2$时，为什么$\delta = 0$？
3. 用$m = 6$、$n = 4$的例子求$d$和六个项。
:::
