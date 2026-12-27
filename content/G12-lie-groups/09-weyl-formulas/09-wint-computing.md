---
title: 计算
---

一个程序可以将特征标存储为从权重到整数的表格，且不会产生舍入误差。设$G$为半单的。我们通过数字$\mu(\alpha_1^\vee), \dots, \mu(\alpha_\ell^\vee)$来存储权重$\mu$。则有$\rho = (1, \dots, 1)$，且$s_i\mu = \mu - \mu(\alpha_i^\vee)\alpha_i$。

## 特征标

设 $n$ 为 $e^{-\rho}A_{\lambda + \rho}$ 的表。根据 @eq:wint-a-rho，对每个$\alpha \in \Phi^+$都要将其除以$1 - e^{-\alpha}$。若 $q$ 是商，则 $q(\mu) - q(\mu + \alpha) = n(\mu)$。所以
$$ q(\mu) = \sum_{j \ge 0} n(\mu + j\alpha) . $$ {#eq:wint-division}

::: algorithm alg:wint-character (权重及其重数)
输入：一个根系的基和一个支配权重 $\lambda$。输出：$\chi_\lambda$ 的表。

1. 找出带符号$\det(w)$的点$w(\lambda + \rho)$：从$\lambda + \rho$开始，反复应用$s_i$，直到不再出现新点。每应用一次，符号就改变一次。
2. 设表$n$在$w(\lambda + \rho) - \rho$处的值为$\det(w)$。
3. 对于每一个正根$\alpha$，将$n$替换为和@eq:wint-division。
:::

由@lem:wint-dominant知，第一步中的点都不同，因此符号是良定义的。每次除法后，表格都是有限的：特征标与剩余因子的乘积是一个有限和，而除以$1 - e^{-\alpha}$的商即使有有限项，也是唯一的。在列表中，`Orbit`执行了步骤1。

```go file=examples/G12/weyl/weyl.go region=character
func (g Group) Character(lambda Weight) map[Weight]int {
    n := map[Weight]int{} // the numerator times e^(-rho)
    for x, sign := range g.Orbit(add(lambda, 1, g.rho())) {
        n[add(x, -1, g.rho())] = sign
    }
    for _, alpha := range g.PositiveRoots() {
        n = g.divide(n, alpha)
    }
    return n
}

// divide returns n/(1 - e^(-alpha)).
func (g Group) divide(n map[Weight]int, alpha Weight) map[Weight]int {
    q := map[Weight]int{}
    done := map[Weight]bool{}
    for _, x := range g.descending(n) {
        for sum := 0; !done[x]; x = add(x, -1, alpha) {
            done[x] = true
            sum += n[x] // the sum of n over x, x + alpha, x + 2 alpha, ...
            if sum == 0 {
                break
            }
            q[x] = sum
        }
    }
    return q
}
```

键按降序排列，因此求和从每行的顶部开始，方向为$\alpha$。测试将重数之和与@cor:wint-dimension进行比较，比较$SU(n)$（$n \le 5$）、$Sp(n)$（$n \le 4$）、$SO(m)$（$m \le 9$）以及$G_2$。对于$SO(m)$，程序还检查哪些权重在$X^*(T)$中。

## 张量积

一种分解$V(\lambda) \otimes V(\mu)$的方法是去掉最高权重：在两个特征标的乘积中找出一个最大权重，减去其表示的特征标，然后重复进行。有一种更快速的方法。如同@eq:wint-add-box所述
$$ \chi_\lambda\,A_{\mu + \rho} = \sum_\nu (\dim V(\lambda)_\nu)\,A_{\mu + \nu + \rho} , $$ {#eq:wint-tensor}
因为$W$对$V(\lambda)$的权重$\nu$进行置换，并保持其重数。这是@lem:wchf-tensor在群上的性质。左边是$\sum_\kappa n_\kappa A_{\kappa + \rho}$，其中$n_\kappa$是$V(\kappa)$在乘积中的重数。

::: algorithm alg:wint-tensor (张量积的分解)
输入：支配权重 $\lambda$ 和 $\mu$。输出：$V(\kappa)$ 在 $V(\lambda) \otimes V(\mu)$ 中的重数 $n_\kappa$。

1. 计算$\nu$的$V(\lambda)$及其重数$m$。
2. 对每一个$\nu$，令$x = \mu + \nu + \rho$。应用一个满足$x(\alpha_i^\vee) < 0$的$s_i$，直到不再有可应用的情况，每次应用都改变符号。若某个$x(\alpha_i^\vee)$是$0$，则$A_x = 0$，而$\nu$无结果。
3. 否则将$\pm m$加到$n_{x - \rho}$上。
:::

```go file=examples/G12/weyl/weyl.go region=tensor
func (g Group) Tensor(lambda, mu Weight) map[Weight]int {
    parts := map[Weight]int{}
    for nu, m := range g.Character(lambda) {
        x := add(add(mu, 1, nu), 1, g.rho())
        if sign := g.toChamber(&x); sign != 0 {
            x = add(x, -1, g.rho())
            parts[x] += sign * m
            if parts[x] == 0 {
                delete(parts, x)
            }
        }
    }
    return parts
}

// toChamber moves x into the open chamber and returns det(w) of the element
// that was used, or 0 if x lies on a mirror.
func (g Group) toChamber(x *Weight) int {
    sign := 1
    for i := 0; i < len(g.Cartan); i++ {
        switch {
        case x[i] == 0:
            return 0
        case x[i] < 0:
            *x = add(*x, -x[i], g.Cartan[i])
            sign, i = -sign, -1 // start again
        }
    }
    return sign
}
```

第2步会结束，因为每个$s_i$都使$x$在序中变大，且轨道是有限的。在测试中，两种方法对列表中秩不超过$3$的所有群以及小权重的情况都一致。一些结果如下，其中表示用其维数命名：

| 群 | 乘积 | 部分 |
| --- | --- | --- |
| $SU(3)$ | $3 \otimes 3$ | $6 + \bar3$ |
| $SU(3)$ | $3 \otimes 3 \otimes 3$ | $10 + 8 + 8 + 1$ |
| $SU(3)$ | $8 \otimes 8$ | $27 + 10 + \overline{10} + 8 + 8 + 1$ |
| $Sp(2)$ | $4 \otimes 4$ | $10 + 5 + 1$ |
| $G_2$ | $7 \otimes 7$ | $27 + 14 + 7 + 1$ |

## 模式与平均数

文件`unitary.go`列出了具有给定首行的模式。对于所有$66$个划分$\lambda$，它们将不超过$6$的数分成至多$n$部分，且满足$n = 2, 3, 4$；它们与@alg:wint-character具有相同的重数。函数`Moment`由@eq:wint-paths计算出$M_k(n)$，其值填入第9.1节的表格中。该测试还统计了没有长度超过$n$的递增子序列的$k$个元素的排列数目。两个表格一致，习题15说明了原因。

::: check chk:wint-computing
1. 手算$SU(2)$中$\lambda = m\frac\alpha2$的@alg:wint-character。
2. 对$SU(3)$中的$V(1, 0) \otimes V(1, 0)$来@alg:wint-tensor。
3. 为何在@alg:wint-tensor中采用较小表示的权重更好？
:::
