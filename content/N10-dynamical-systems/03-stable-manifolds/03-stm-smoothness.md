---
title: 光滑性
---

@thm:stm-unstable-manifold的图像是 Lipschitz 的，但$C^1$映射的不稳定流形应当是$C^1$的，在$p$处与$E^u$相切。为证明这一点，我们让$f$同时作用于切平面和点。导数$Df(x)$把不稳定锥中的一个平面映为另一个这样的平面，这一作用也是压缩。该论证需要一个关于含参压缩的引理。

::: theorem thm:stm-smooth (光滑不稳定流形)
在@thm:stm-unstable-manifold中，映射$\sigma$是$C^1$的，且$D\sigma(0) = 0$，所以局部不稳定集是$C^1$圆盘，在$p$处与$E^u$相切。若$f$是$C^k$的，且$1 \le k \le \infty$，则$\sigma$是$C^k$的。局部稳定集也有同样的结论：它是$C^k$圆盘，在$p$处与$E^s$相切。
:::

集合$W^u_{B_r}(p)$是$p$的*局部不稳定流形*$W^u_{\mathrm{loc}}(p)$，而$W^s_{\mathrm{loc}}(p) = W^s_{B_r}(p)$是其局部稳定流形。由@thm:stm-unstable-manifold，$W^u_{\mathrm{loc}}(p)$中的逆轨道趋于$p$，因此可应用@prop:stm-global，且
$$ W^u(p) = \bigcup_{k \ge 0} f^k\big( W^u_{\mathrm{loc}}(p) \big) , \qquad W^s(p) = \bigcup_{k \ge 0} f^{-k}\big( W^s_{\mathrm{loc}}(p) \big) . $$ {#eq:stm-global-manifolds}
每个$f^k(W^u_{\mathrm{loc}}(p))$都是维数为$E^u$的$C^k$圆盘，且后一个包含前一个。它们的并是$p$的*不稳定流形*，如 N4 中那样。它是$E^u$在光滑且导数单射的映射下的单射像，但它可能任意接近自身，所以不一定是闭集，也不一定是图像。

## 纤维收缩

::: lemma lem:stm-fiber-contraction (纤维收缩)
设$X$和$Y$为完备度量空间，设$T \colon X \to X$为压缩映射，其不动点为$x^*$，且$S \colon X \times Y \to Y$满足对所有$x, y, y'$有$d(S(x, y), S(x, y')) \le \kappa \, d(y, y')$，且$\kappa < 1$成立。设$y^*$为$S(x^*, \cdot)$的不动点，且假设$x \mapsto S(x, y^*)$在$x^*$处连续。则$\Phi(x, y) = (T(x), S(x, y))$的每条轨道收敛于$(x^*, y^*)$。
:::

::: proof
设 $(x_k, y_k) = \Phi^k(x_0, y_0)$，所以 $x_k \to x^*$，且设 $e_k = d(y_k, y^*)$ 和 $\eta_k = d(S(x_k, y^*), S(x^*, y^*))$，其趋近于 $0$。由三角不等式
$$ e_{k+1} \le d\big( S(x_k, y_k), S(x_k, y^*) \big) + d\big( S(x_k, y^*), y^* \big) \le \kappa e_k + \eta_k . $$
所以$e_k \le e_0 + \sup_j \eta_j / (1 - \kappa)$是有界的，且结合$e = \limsup e_k$，不等式得到$e \le \kappa e$，因此$e = 0$。
:::

该引理并不要求$\Phi$是$X \times Y$的压缩，其实它也不必是，因为$S$对$x$的依赖可能仅是连续的。

## 光滑性的证明

::: proof ($k = 1$的@thm:stm-smooth的)
从@thm:stm-unstable-manifold的证明中取$\tilde f = A + \tilde F$。由@prop:hgr-cutoff的证明，$\tilde F$是$C^1$的，且满足$\lVert D\tilde F(x) \rVert \le \delta$；$D\tilde F$在球外为零，所以它一致连续。只需证明$\sigma^*$是$C^1$的。

*平面。* 设$L$是满足$\lVert P \rVert \le 1$的线性映射$P \colon E^u \to E^s$的集合，设$E$是满足$\lVert E \rVert \le \delta$的线性映射。@lem:stm-graph-image的证明只在最后一句用到$F$的有界性。把它用于线性映射$A + E$以代替$f$，可知$A + E$把$P \in L$的图像映为一个线性映射的图像，记此线性映射为$(A + E)_* P \in L$。把@prop:stm-global-graph证明中的估计在$E^u$的单位球上取，得到$\lVert (A + E)_* P - (A + E)_* Q \rVert \le (\lambda + 2\delta) \lVert P - Q \rVert$。

*纤维压缩。* 设$\Lambda$是从$E^u$到$L$的连续映射的空间，赋以一致距离，它是完备空间。对$\sigma \in \Sigma$和$P \in \Lambda$，设
$$ S(\sigma, P)(c) = D\tilde f(x)_* \, P(a) , \qquad a = g^{-1}(c) , \quad x = a + \sigma(a) , $$ {#eq:stm-plane-transform}
其中$g$是$\sigma$在@lem:stm-graph-image中给出的映射。因此$S$把$\sigma$的图像中点$x$处的平面映为$f(x)$处的平面。它在$P$中是常数为$\lambda + 2\delta$的压缩。它对$\sigma$连续：对$\sigma, \tau \in \Sigma$，两个映射$g$之差至多为$\delta d(\sigma, \tau)$，因此由@lem:stm-graph-image，它们的逆之差至多为$\mu^{-1} \delta d(\sigma, \tau)$，而$D\tilde F$一致连续。由@lem:stm-fiber-contraction，$(0, 0)$在$\Phi(\sigma, P) = (\Gamma\sigma, S(\sigma, P))$下的轨道收敛于$(\sigma^*, P^*)$。

*导数。* 设 $(\sigma_j, P_j) = \Phi^j(0, 0)$。我们通过归纳法证明 $\sigma_j$ 是 $C^1$，且具有 $D\sigma_j = P_j$，这在 $j = 0$ 时成立。假设它对 $j$ 成立。映射 $g(a) = \tilde f_u(a + \sigma_j(a))$ 的导数是 $A_u + D\tilde F_u(x)(I + P_j(a))$，由于 $\lVert A_u^{-1} D\tilde F_u(x)(I + P_j(a)) \rVert \le \lambda \delta < 1$，该导数可逆。因此 $g^{-1}$ 是 $C^1$，由 @thm:bder-inverse-function 得出，且 $\sigma_{j+1} = \tilde f_s \circ (I + \sigma_j) \circ g^{-1}$ 是 $C^1$。其图像为 $\tilde f(\text{graph } \sigma_j)$。该图像在点 $\tilde f(x)$ 处的切平面是映射 $D\tilde f(x)$ 作用下点 $x$ 处切平面的像，而该切平面是函数 $P_j(a)$ 的图像。所以 $D\sigma_{j+1} = P_{j+1}$ 由 @eq:stm-plane-transform 得出。

因此$\sigma_j \to \sigma^*$，且$D\sigma_j \to P^*$一致。如果一列$C^1$映射的导数一致收敛，那么这列映射的一致极限是$C^1$，其导数是导数的极限；这就是@prop:nsp-derivative-limit，其证明用的是中值不等式，在多个变量时同样成立。所以$\sigma^*$是$C^1$的，且 $D\sigma^* = P^*$。在$c = 0$处有$x = 0$和$D\tilde f(0) = A$，因此$P^*(0) = A_* P^*(0) = A_s P^*(0) A_u^{-1}$。映射$P \mapsto A_s P A_u^{-1}$的常数是$\lambda^2 < 1$，所以它唯一的不动点是$0$，并且$D\sigma^*(0) = 0$。
:::

对于$k \ge 2$，把阶数不超过$k$的导数作为新的纤维加上去，每个纤维上都作用着一个压缩映射，其常数涉及$\lambda^{k}$及低阶导数。细节见[@hirsch1977]和[@palis1982]；这里直接使用这一结果，不加证明。对稳定流形，把以上所有内容应用于$f^{-1}$。

一维不稳定流形可由@thm:stm-smooth算出。在$p$附近，它是一条与不稳定特征向量$v$相切的曲线，所以从$p + s_0 v$到$f(p + s_0 v)$的一小段线段离它的距离在$O(s_0^2)$以内。由@eq:stm-global-manifolds，这段*基本线段*的迭代覆盖了$W^u(p)$在$v$那一侧的分支；而且当它被推出去时，误差会缩小，因为差值的稳定部分会收缩。

::: algorithm alg:stm-unstable (不稳定流形的一支)
1. 输入：一个平面映射 $f$，一个鞍点 $p$，其不稳定特征值为 $\mu$，单位特征向量为 $v$，起点 $s_0$，间距 $h$，片段数 $m$；若 $\mu < 0$，则将$f$替换为$f \circ f$
2. $a \leftarrow p + s_0 v$，$b \leftarrow f(a)$，且对$t \in [0, 1]$令$z(t) = a + t(b - a)$
3. 对于$k = 0, \dots, m - 1$：计算$f^k(z(0))$和$f^k(z(1))$；当$|f^k(z(t_0)) - f^k(z(t_1))| > h$成立时，对每个参数区间$[t_0, t_1]$作二分；按$t$的顺序追加点$f^k(z(t))$
4. 返回一条折线，它从$a$出发，沿$W^u(p)$的分支经过$a$
:::

```go file=examples/N10/manifold/manifold.go region=unstable
a := Vec{p[0] + s0*v[0], p[1] + s0*v[1]}
b := g(a)
seg := func(t float64) Vec { return Vec{a[0] + t*(b[0]-a[0]), a[1] + t*(b[1]-a[1])} }
iter := func(z Vec, k int) Vec {
    for i := 0; i < k; i++ {
        z = g(z)
    }
    return z
}
curve := []Vec{a}
for k := 0; k < pieces; k++ {
    // stack of parameter intervals, processed left to right
    type item struct {
        t0, t1 float64
        z0, z1 Vec
        depth  int
    }
    z0, z1 := iter(seg(0), k), iter(seg(1), k)
    stack := []item{{0, 1, z0, z1, 0}}
    for len(stack) > 0 {
        it := stack[len(stack)-1]
        stack = stack[:len(stack)-1]
        if Dist(it.z0, it.z1) > h && it.depth < maxDepth {
            tm := (it.t0 + it.t1) / 2
            zm := iter(seg(tm), k)
            stack = append(stack, item{tm, it.t1, zm, it.z1, it.depth + 1},
                item{it.t0, tm, it.z0, zm, it.depth + 1})
            continue
        }
        curve = append(curve, it.z1)
    }
}
return curve, nil
```

各段正好接上，因为一段的最后一个点$f^k(b)$正是下一段的第一个点$f^{k+1}(a)$。每增加一个新点，要计算$k$次$f$，所以第$k$段的代价随$k$和该段的长度增长。这个程序用@prop:stm-parabola的逆映射来检验这个方法，并求出它的不稳定流形$y = x^2$，误差在$10^{-6}$以内。它还在 Hénon 映射上做了检验，其中采样点的像与曲线的距离在$3 \cdot 10^{-3}$以内。@fig:stm-opening就是这样画出来的。

::: check chk:stm-smoothness
1. 对于$E = 0$，证明$A_* P = A_s P A_u^{-1}$，并求迭代值$(A_*)^j P$。
2. 为什么@alg:stm-unstable使用$f \circ f$而不是$\mu < 0$？
3. 抛物线$y = x^2$是@eq:stm-parabola-map的稳定流形。直接验证它在$0$处与$E^s$相切，并给出全局不稳定流形。
:::
