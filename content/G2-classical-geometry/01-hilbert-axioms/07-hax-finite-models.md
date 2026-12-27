---
title: 有限仿射平面
---

四点模型@sec:hax-incidence满足射影公理和恰好一条平行线的Playfair公理。它是有限模型家族中的最小成员。本节不涉及顺序与全等概念。

::: definition def:hax-affine-plane (有限仿射平面)
仿射平面是一种射影几何，其中对于每条直线$\ell$和不在$\ell$上的任意一点$P$，恰好存在一条通过$P$且平行于$\ell$的直线。一个**有限仿射平面**是指点的个数为有限的仿射平面。
:::

::: lean def:hax-affine-plane
:::

## 一个域上的平面

设$K$是一个含有$q$个元素的域。在$K$上的仿射平面的点是$(x, y)$，其中$x, y \in K$成立，且有两种类型的直线：对于每一个$m, b \in K$，直线$y = mx + b$；对于每一个$c \in K$，直线$x = c$。

::: proposition prop:hax-plane-over-field (一个域上的平面) {lean="none: this library has not stated it yet"}
对于每个有限域$K$含有$q$个元素，以$K$为基域的仿射平面是一个有$q^2$个点和$q^2 + q$条直线的有限仿射平面。
:::

::: proof
设 $(x_1, y_1) \ne (x_2, y_2)$。若 $x_1 = x_2$，则直线 $x = x_1$同时通过两个点，而任何一条直线 $y = mx + b$均不满足此条件，因为它对每个值 $x$都仅通过一个点。若 $x_1 \ne x_2$，则直线 $y = mx + b$同时通过两个点当且仅当 $m = (y_2 - y_1)/(x_2 - x_1)$ 且 $b = y_1 - m x_1$，且没有任何一条直线 $x = c$同时通过两个点。因此 I₁ 成立。每条直线有 $q \ge 2$ 个点，且 $(0, 0)$、$(1, 0)$、$(0, 1)$ 三点不共线。

两条直线$y = mx + b$和$y = m'x + b'$具有$m \ne m'$，在$x = (b' - b)/(m - m')$处相交。具有$m = m'$和$b \ne b'$的两条直线是平行的。两条直线$x = c$和$x = c'$具有$c \ne c'$，彼此平行，且一条直线$x = c$分别与这两条直线$y = mx + b$相交。因此，与一条直线平行的直线是斜率相同的直线，或是另一些$x = c'$的直线。过直线外一点，恰好有一条这样的直线通过。有$q^2$条$y = mx + b$直线和$q$条$x = c$直线。
:::

对于素数$p$，可得到阶为$p$的$\mathbb{F}_p$上平面。模$4$的整数不构成域，也无法形成平面：点$(0, 0)$和$(2, 0)$同时在两条直线$y = 0$和$y = 2x$上。尽管如此，仍存在一个含四个元素的域。其元素为$0$、$1$、$a$和$a + 1$，满足$1 + 1 = 0$和$a^2 = a + 1$。表格由此规则得出；例如$a(a + 1) = a^2 + a = 2a + 1 = 1$。

## 计数

::: proposition prop:hax-finite-affine-counts (有限仿射平面中的点数) {lean="none: the proof is long and is left to a later pass"}
在有限仿射平面中，存在一个数$n \ge 2$，称为该平面的[阶]{.idx key="finite affine plane!order"}，使得：

1. 每条线有$n$个点；
2. 每个点位于$n + 1$条线上；
3. 有$n^2$个点；
4. 有$n^2 + n$条线。
:::

::: proof
我们约定，两条直线相等时也称它们平行。在仿射平面中，这种关系是传递的。设$k \parallel m$且$m \parallel l$，并设$k$与$l$相交于点$P$。若$P$在$m$上，则$k = m = l$。否则，$k$和$l$都是过$P$且平行于$m$的直线，因此$k = l$。

(1) 先设$\ell$和$m$相交于点$O$。在$\ell$上取一点$A$，在$m$上取一点$B$，二者都不同于$O$，并令$k$为直线$AB$。对$\ell$上的任一点$X$，令$X'$为过$X$且平行于$k$的直线与$m$的交点。这条平行线一定与$m$相交，因为若有一条直线同时平行于$k$和$m$，由传递性就会得到$k \parallel m$，但$k$与$m$只相交于$B$。映射$X \mapsto X'$是从$\ell$到$m$的双射，因为从$m$到$\ell$的同一规则是它的逆映射。所以$\ell$和$m$的点数相同。若$\ell \parallel m$，则过$\ell$上一点和$m$上一点的直线$t$与二者都相交，且$\ell$和$m$的点数都与$t$相同。

(2) 设$P$为一点，$\ell$为不过$P$的一条直线，由 I3 存在这样一条直线。$\ell$的$n$个点$Q$各自确定一条直线$PQ$，并且这些直线互不相同。过$P$的其他每条直线都不经过$\ell$，因此它就是那条平行线。这样共有$n + 1$条直线。

（3）这是@exr:hax-n-squared。

(4) 统计一个点与经过它的直线的配对数量。每个$n^2$点位于$n + 1$条直线上，每条直线有$n$个点，因此直线的总数$L$满足$L n = n^2 (n + 1)$。
:::

所以，四点模型的阶为$2$，含$q$个元素的域上的平面，其阶为$q$。每个有限域的元素个数都是素数幂，并且每个素数幂都对应一个域，因此每个素数幂都是某个仿射平面的阶。不存在阶为$6$或$10$的仿射平面，而阶不是素数幂的平面是否存在，目前无人知晓。

## 通过程序验证公理

有限关联结构就是一个包含若干直线的列表，其中每条直线也是一个点列表。程序 examples/G2/incidence 以这种形式检验公理。它用$0, 1, \dots, N - 1$对点编号。

::: algorithm alg:hax-check-axioms (检查关联公理)
1. 对于每一对点$p < q$，统计包含这两点的直线数量；如果该数量不是$1$，则报告 I1
2. 对于每条直线，若其上的点少于两个，报告 I2；若它包含所有点，报告 I3。
3. 如果没有直线，报告 I3
:::

第2步以程序可用的形式检验I3：存在一条直线，但没有一条直线包含所有点。对于I1和I2，这等价于I3。

```go file=examples/G2/incidence/incidence.go region=check-axioms
// CheckAxioms returns nil when the structure satisfies the three incidence
// axioms: two points lie on exactly one line, a line has two points, and
// three points lie on no line. Otherwise it returns the first failure.
func (s Structure) CheckAxioms() error {
    on := s.on()
    for p := 0; p < s.N; p++ {
        for q := p + 1; q < s.N; q++ {
            k := 0
            for i := range s.Lines {
                if on[i][p] && on[i][q] {
                    k++
                }
            }
            if k != 1 {
                return fmt.Errorf("I1: points %d and %d lie on %d lines", p, q, k)
            }
        }
    }
    for i, l := range s.Lines {
        if len(l) < 2 {
            return fmt.Errorf("I2: line %d has %d points", i, len(l))
        }
        if len(l) == s.N {
            return fmt.Errorf("I3: line %d holds every point", i)
        }
    }
    if len(s.Lines) == 0 {
        return fmt.Errorf("I3: there is no line")
    }
    return nil
}
```

同一个程序包对一条直线$\ell$和直线外的一点$P$，统计过$P$但不过$\ell$的直线条数。它的测试文件验证：三点模型和费诺平面没有平行线，四点模型有一条平行线。它还验证：含$2$、$3$、$4$、$5$和$7$个元素的域上的平面都是仿射平面，且各计数符合@prop:hax-finite-affine-counts。

::: algorithm alg:hax-affine-plane (在域上构建平面)
1. 将点$(x, y)$编号为$xq + y$
2. 对于每个斜率$m$和每个$b$，添加由点$(x, mx + b)$组成的直线
3. 对于每个$c$，添加由点$(c, y)$组成的直线
:::

```go file=examples/G2/incidence/incidence.go region=affine-plane
// AffinePlane returns the affine plane over the field f. The point (x, y)
// has the number x*q + y. The lines are y = m x + b for all m and b, and
// x = c for all c, so there are q*q + q of them.
func AffinePlane(f Field) Structure {
    q := f.Q
    s := Structure{N: q * q}
    for m := 0; m < q; m++ {
        for b := 0; b < q; b++ {
            var l []int
            for x := 0; x < q; x++ {
                y := f.Add[f.Mul[m][x]][b]
                l = append(l, x*q+y)
            }
            s.Lines = append(s.Lines, l)
        }
    }
    for c := 0; c < q; c++ {
        var l []int
        for y := 0; y < q; y++ {
            l = append(l, c*q+y)
        }
        s.Lines = append(s.Lines, l)
    }
    return s
}
```

该域由其加法表和乘法表给出。对于四个元素的域，程序将$a$写为$2$，将$a + 1$写为$3$。加法是两个比特的异或，因为$1 + 1 = 0$和$a + a = 0$。

::: check chk:hax-finite-models
1. 阶为$5$的仿射平面有多少个点？有多少条直线？每个点有多少条直线经过？
2. 在$\mathbb{F}_5$上的平面中，求过$(1, 2)$且平行于$y = 3x + 1$的直线。
3. 在四个元素的域中，计算 $a \cdot a$、$(a + 1)(a + 1)$ 和 $a$ 的逆元。
:::
