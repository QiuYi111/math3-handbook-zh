---
title: 韦伊定理
---

我们希望为每一个子模找到一个补模。当商模是维数为$1$的平凡模时，卡西米尔元就给出这样的补模。线性映射构成的模可以把一般情形化归为这种情形。

## 余维数为$1$的子模

半单代数在每一个维数为$1$的模上作用为$0$。对于$L = [L, L]$（@cor:kill-ideals），因为$\mathfrak{gl}_1$是阿贝尔代数，括号作用为$0$。因此，对于余维数为$1$的子模$W$，商模$V/W$总是平凡的，即$LV \subseteq W$。

::: lemma lem:ssla-codim-one (余维数为一的子模) {lean="none: a step in the proof of Weyl's theorem that uses the Casimir element; Mathlib has neither"}
设$L$是$\mathbb{C}$上的半单李代数。设$V$是有限维的$L$-模，设$W$是它满足$\dim V/W = 1$的子模。则存在维数为$1$的平凡子模$X$，满足$V = W \oplus X$。
:::

::: proof
如我们所见，$LV \subseteq W$。我们对所有半单代数同时关于$\dim W$作归纳。如果$W = 0$，那么$LV = 0$，我们就取$X = V$。

*情形1：$W$不可约。* 设$U$是$W$的子模，满足$0 \neq U \neq W$。则$W/U$在$V/U$中的余维数为$1$，且$\dim W/U < \dim W$。由归纳法可知，存在$V/U$的维数为$1$的子模$\tilde X/U$，满足
$$ V/U = W/U \oplus \tilde X/U . $$
现在 $U$ 在 $\tilde X$ 中的余维是 $1$，且 $\dim U < \dim W$。再次用归纳法，$\tilde X = U \oplus X$ 有一个平凡子模 $X$，其维数为 $1$。$W/U$ 和 $\tilde X/U$ 的和是直和，因此 $W \cap \tilde X = U$。所以 $W \cap X \subseteq U \cap X = 0$。由于 $\dim W + \dim X = \dim V$，我们得到 $V = W \oplus X$。

*情形2：$W$不可约，且$L$在$W$上作用为$0$。* 对于$x, y \in L$，有$xyV \subseteq xW = 0$。因此$[x, y]V = 0$，且$LV = 0$，因为$L = [L, L]$。$W$在$V$中的每一个补空间都是平凡子模。

*情形3：$W$不可约，且$L$在$W$上不作用为$0$。* 设$K$为在$V$上作用的核。它是理想，且$K \neq L$，所以$L' = L/K$是半单的（@cor:kill-ideals，第3部分）。它在$V$中有相同的子模，因此我们可以假设$V$是忠实的。模$W$不必是忠实的，但这无关紧要。设$c = c_V$，由@prop:ssla-trace-nondegenerate可知它存在。

由于$LV \subseteq W$，且$c$是乘积之和$x_iy_i$，所以也有$cV \subseteq W$。在$W$上，$c$是一个数$\lambda$：它与$L$可交换，且$W$是不可约的。在$V/W$上，$c$是$0$。所以$c$在$V$上的迹是$\lambda \dim W + 0$。由@prop:ssla-casimir-scalar可知它是$\dim L \neq 0$，因此$\lambda \neq 0$。

设$X = \ker c$。它是一个子模，且$W \cap X = 0$，因为$\lambda \neq 0$。$c$的像在$W$中，并且包含$cW = W$。所以$\dim X = \dim V - \dim W = 1$且$V = W \oplus X$。模$X$的维数为$1$，所以它是平凡的。
:::

只有情形3用到卡西米尔元。它在$W$上的数是$\lambda \neq 0$，在商上为$0$，所以它的核就是我们寻找的直线（@fig:ssla-codim-one）。

::: figure fig:ssla-codim-one {fig=a9-ssla-codim-one width=0.75}
一个模$V$，含有一个余维数为$1$的不可约子模$W$，以平面形式画出。算子$c$将$W$乘以$\lambda \neq 0$，并把$V$中的每个向量$v$映到$W$。它的核$X$是在$W$外的不变直线。
:::

## 一般情形

对于$L$-模$V$和$W$，$L$作用在线性映射空间$\operatorname{Hom}(V, W)$上：
$$ (x\varphi)(v) = x\varphi(v) - \varphi(xv) . $$ {#eq:ssla-hom-action}
作为算子，$x\varphi = x_W\varphi - \varphi x_V$。这是一个模，因为
$$ x(y\varphi) = x_Wy_W\varphi - x_W\varphi y_V - y_W\varphi x_V + \varphi y_Vx_V . $$
两个中间项相加时，交换$x$和$y$不会改变结果。所以$x(y\varphi) - y(x\varphi) = [x, y]_W\varphi - \varphi[x, y]_V = [x, y]\varphi$。

由@eq:ssla-hom-action，对所有$x \in L$都有$x\varphi = 0$，当且仅当$\varphi$是$L$-模的同态。证明利用引理在@fig:ssla-hom-trick左边的空间中找到这样的$\varphi$。

::: theorem thm:ssla-weyl (韦伊定理) {lean="none: Mathlib has no Weyl theorem on complete reducibility in v4.36.0"}
设 $L$ 是一个在 $\mathbb{C}$ 上的半单李代数，$V$ 是一个有限维的 $L$-模。则 $V$ 的每一个子模 $W$ 都有补模。因此，$V$ 是若干不可约子模的直和。
:::

这个定理是**韦伊关于完全可约性的定理**。

::: proof
若$W = 0$，补空间为$V$。设$W \neq 0$。在$\operatorname{Hom}(V, W)$中取子空间
$$ \mathcal{V} = \{\varphi \mid \varphi|_W = a \operatorname{id}_W \text{ for some } a \in \mathbb{C}\}, \qquad \mathcal{W} = \{\varphi \mid \varphi|_W = 0\} . $$ {#eq:ssla-hom-spaces}
设$\varphi \in \mathcal{V}$满足$\varphi|_W = a \operatorname{id}_W$。对于$x \in L$和$w \in W$，有$(x\varphi)(w) = x(aw) - a(xw) = 0$。因此$x\varphi \in \mathcal{W}$。这表明$\mathcal{V}$和$\mathcal{W}$是子模，且$L\mathcal{V} \subseteq \mathcal{W}$。从$\mathcal{V}$到$\mathbb{C}$的映射$\varphi \mapsto a$的核是$\mathcal{W}$。它是满射，因为$\operatorname{id}_W$可以延拓为一个线性映射$V \to W$。所以$\dim \mathcal{V}/\mathcal{W} = 1$。

由@lem:ssla-codim-one，对所有$x \in L$都有$\mathcal{V} = \mathcal{W} \oplus \mathbb{C}\psi$，且$x\psi = 0$。由于$\psi \notin \mathcal{W}$，我们可以把$\psi$乘以一个数，使得$\psi|_W = \operatorname{id}_W$。那么$\psi : V \to W$是$L$-模的同态，并且是到$W$上的投影。所以$\ker \psi$是子模，且$V = W \oplus \ker \psi$。

第二个结论由关于$\dim V$的归纳法得出。若$V$是$0$或不可约的，则无需再证。模$0$是空和。若$V$有满足$0 \neq W \neq V$的子模$W$，则$V = W \oplus U$，且由归纳法，$W$和$U$都是不可约子模的直和。
:::

::: figure fig:ssla-hom-trick {fig=a9-ssla-hom-trick width=0.9}
左边是模$\mathcal{V}$，由在$W$上为常数$a$的映射$\varphi : V \to W$组成。满足$a = 0$的映射构成$\mathcal{W}$。引理给出不变直线$\mathbb{C}\psi$，它与水平线$a = 1$相交于点$\psi$。右边，这个$\psi$是$V$到$W$上的投影，其核就是补空间。
:::

该证明未使用第5.2节的结果。

这个定理是A6中关于环上模的陈述。设$R \subseteq \operatorname{End}(V)$为所有算子$x_V$的乘积之和再加上$\operatorname{id}$所构成的代数。$V$的$R$-子模就是它的$L$-子模。因此$V$是$R$上的半单模，符合A6（@def:ssm-semisimple-module，@thm:ssm-equivalent）中的定义，A6中关于这类模的结果对$V$成立。

::: example ex:ssla-weyl-v1-v1 ($V(1) \otimes V(1)$的证明)
取 $W = \mathbb{C}w$ 于 $V = V(1) \otimes V(1)$，其中 $w = v_0 \otimes v_1 - v_1 \otimes v_0$ 如 @ex:ssla-v1-v1 所示。不变投影是
$$ \psi(a \otimes b) = \tfrac12\det(a, b)w, $$
其中$\det(a, b)$是以$a, b$为列的矩阵的行列式。它在$W$上是恒等映射，因为$\psi(w) = \tfrac12(1 + 1)w$。它是不变的，因为$\det(xa, b) + \det(a, xb) = \operatorname{tr}(x)\det(a, b) = 0$对所有$x \in \mathfrak{sl}_2$成立。它的核是对称张量构成的空间，即$U \cong V(2)$。

卡西米尔元找到相同的两个子模。它在$0$上是$W$，在$4$上是$U$，所以$U$是其对$4$的特征空间。
:::

## 求一个补模

不变投影是线性方程的解。因此我们可以用计算机求出其补空间，或者得知其不存在。

::: algorithm alg:ssla-complement (一个子模的补模)
输入：李代数在$\mathbb{Q}^n$上的矩阵$X_1, \dots, X_d$，以及一个$n \times r$矩阵$M$，其线性无关的列张成一个子模。输出：补空间的一组基，或回答不存在。

1. 对于每一个$i$，找出$r \times r$矩阵$A_i$，使其满足$X_iM = MA_i$。它是该作用在子模上的矩阵。
2. 为 $r \times n$ 矩阵 $P$ 中的 $rn$ 条目写出线性方程 $PM = I$ 和 $PX_i = A_iP$。
3. 若方程组无解，就回答不存在补模。否则返回$\ker P$的一组基。
:::

矩阵$MP$则是该子模上的不变投影。反之，一个补子模会给出这样的投影，因此第3步得到正确答案。该算法不需要$L$是半单的。在我们的测试中，它在$V(1) \otimes V(1)$中找到补子模$V(2)$，并回答$\mathbb{C}e_1 \subseteq \mathbb{C}^2$在$\mathfrak{b}_2$下没有补子模。对于大模，先在卡西米尔元素的特征子空间上工作更经济，因为每个特征子空间都是一个子模。

一个矩阵 $X_i$ 的方程 $PX_i = A_iP$ 由这个循环写出，其中 `equation` 向系统添加一行零。

```go file=examples/A9/casimir/casimir.go region=complement
for a := range r {
    for j := range n { // entry (a, j) of p x - act p = 0
        row := equation()
        for b := range n {
            row[a*n+b].Add(row[a*n+b], x[b][j])
        }
        for b := range r {
            row[b*n+j].Sub(row[b*n+j], act[a][b])
        }
        rhs = append(rhs, new(big.Rat))
    }
}
```

::: check chk:ssla-weyl
1. 在引理的第3种情形中，证明何时使用了$L$是半单的这一性质？
2. 设$V$是维数为$4$的$\mathfrak{sl}_2$-模，且有一个同构于$V(1)$的子模。$V$可能是什么样的模？
3. 设$W \subseteq V$是半单$L$在$\mathbb{C}$上的子模。$V/W$能否作为子模嵌入$V$？
:::
