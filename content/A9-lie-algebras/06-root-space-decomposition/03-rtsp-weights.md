---
title: 权重与权重空间
---

对角矩阵具有特征值。对角矩阵所构成的空间中，线性函数取而代之。

## 同时特征子空间

::: definition def:rtsp-weight (权重)
设 $H$ 是半单李代数 $L$ 在 $\mathbb{C}$ 上的一个环面子代数，设 $V$ 是有限维的 $L$-模，设 $\mu \in H^*$。我们定义
$$ V_\mu = \{v \in V : h v = \mu(h)v \ \text{ for all } h \in H\} . $$
当$V_\mu \neq 0$时，函数$\mu$是模$V$关于$H$的**权重**。
:::

::: lean def:rtsp-weight
:::

::: definition def:rtsp-weight-space (权重空间)
如果$\mu$是$V$关于$H$的权重，那么$V_\mu$是$\mu$的**权重空间**。数$\dim V_\mu$是权重$\mu$的重数。
:::

::: lean def:rtsp-weight-space
:::

所以，权重记录了所有$h \in H$在同一个特征向量上的特征值。对于$L = \mathfrak{sl}_2$和$H = \mathbb{C}h$，函数$\mu$由数值$\mu(h)$确定，而$V_\mu$是$h$对应这个数值的特征空间。这就是@def:sltw-weight的权重空间。

::: proposition prop:rtsp-weight-decomposition (按权重空间分解) {lean="none: needs toral subalgebras, which Mathlib does not have"}
设$H$是$L$的环面子代数，设$V$是有限维$L$-模。

1. $V$只有有限多个权重，且$V$是其权重空间的直和。
2. 若$W \subseteq V$是子空间，且对所有$h \in H$都有$hW \subseteq W$，则$W$是空间$W \cap V_\mu$的直和。
:::

::: proof
1. 设$h_1, \dots, h_r$是$H$的一个基。每个$h_i$都是$L$中的半单元素，因此它在$V$上以可对角化算子作用（@thm:ssla-preserve-jordan）。这些算子彼此可交换，因为$H$是阿贝尔的（@prop:rtsp-toral-abelian）。由@lem:rtsp-common-basis可知，$V$有一个基$v_1, \dots, v_d$，使得对某些数有$h_iv_j = \mu_j(h_i)v_j$，这些数定义了函数$\mu_j \in H^*$。由线性性可知，对所有$h \in H$都有$hv_j = \mu_j(h)v_j$。所以$v_j \in V_{\mu_j}$，且$V$是空间$V_{\mu_1}, \dots, V_{\mu_d}$的和。

现在设$v = \sum_j c_jv_j$属于$V_\mu$，其中$\mu \in H^*$。在$hv = \mu(h)v$中比较系数可得：对所有$h$都有$c_j(\mu_j(h) - \mu(h)) = 0$。因此当$\mu_j \neq \mu$时，$c_j = 0$。这表明$V_\mu$是满足$\mu_j = \mu$的$v_j$的张成。所以权重是$\mu_1, \dots, \mu_d$中的不同值，它们的权重空间之和是直和。

2. $h_1, \dots, h_r$中的算子在$W$上的限制彼此可交换且可对角化（@lem:inv-restriction-diagonalizable）。因此$W$有一组公共特征向量基，其中每个特征向量都属于某个$W \cap V_\mu$。这些空间分别位于不同的空间$V_\mu$中，因此它们的和是直和。
:::

::: example ex:rtsp-weights-tensor ($\mathbb{C}^3 \otimes \mathbb{C}^3$的权重)
设$L = \mathfrak{sl}_3$，其对角矩阵空间为$H$。在$\mathbb{C}^3$上，向量$e_i$的权重为$\varepsilon_i$。在张量积上，$h(v \otimes w) = hv \otimes w + v \otimes hw$，所以
$$ h(e_i \otimes e_j) = (h_i + h_j)\, e_i \otimes e_j . $$
九个向量$e_i \otimes e_j$是公共特征向量。权重为$2\varepsilon_i$，重数为$1$；$\varepsilon_i + \varepsilon_j$，对$i < j$，重数为$2$；还有$3 + 3 \cdot 2 = 9$（@fig:rtsp-weight-spaces）。这六个函数在$H$上互不相同：例如，$h = \operatorname{diag}(4, 1, -5)$给出$8, 2, -10, 5, -1, -4$。$\varepsilon_1 + \varepsilon_2$的权重空间由$e_1 \otimes e_2$和$e_2 \otimes e_1$张成。由于在$H$上$\varepsilon_1 + \varepsilon_2 + \varepsilon_3 = 0$，这个权重也是$-\varepsilon_3$。
:::

::: figure fig:rtsp-weight-spaces {fig=a9-rtsp-weight-spaces width=0.85}
$\mathbb{C}^3 \otimes \mathbb{C}^3$的六个权重空间，按列排列。每个$2\varepsilon_i$上方有一根高度为$1$的列，每个$\varepsilon_i + \varepsilon_j$上方有一根高度为$2$的列。每个方格代表一个向量$e_i \otimes e_j$，记作$ij$。
:::

## 伴随模

代数$L$本身是一个$L$-模，其中$x$通过$\operatorname{ad} x$作用。对于$\alpha \in H^*$，它的权重空间是
$$ L_\alpha = \{x \in L : [h, x] = \alpha(h)x \ \text{ for all } h \in H\}, $$ {#eq:rtsp-l-alpha}
当这个空间是$0$时，我们也用符号$L_\alpha$表示。空间$L_0$由与$H$中所有元素都可交换的元素组成。对于$\mathfrak{sl}_3$，权重是$0$以及第6.1节中的六个函数。

$L_\alpha$中的元素把每个模的权重空间移动$\alpha$。对于$\mathfrak{sl}_2$，这就是@prop:sltw-raise-lower：$e$把权重提高$2$，而$f$把权重降低$2$。

::: proposition prop:rtsp-additive (权重相加)
设$H$是$L$的环面子代数，设$\alpha, \beta, \mu \in H^*$，并设$V$是有限维的$L$-模。则
$$ L_\alpha V_\mu \subseteq V_{\mu + \alpha}, \qquad [L_\alpha, L_\beta] \subseteq L_{\alpha + \beta} . $$
若$\alpha \neq 0$且$x \in L_\alpha$，则$x$在$V$上作为幂零算子作用，且$\operatorname{ad} x$是幂零的。
:::

::: proof
设$x \in L_\alpha$、$v \in V_\mu$和$h \in H$。则$h(xv) = [h, x]v + x(hv) = \alpha(h)xv + \mu(h)xv = (\mu + \alpha)(h)\,xv$。所以$xv \in V_{\mu + \alpha}$。第二个包含关系就是伴随模中的第一个包含关系。

设$\alpha \neq 0$。由归纳法得$x^kV_\mu \subseteq V_{\mu + k\alpha}$。函数$\mu, \mu + \alpha, \mu + 2\alpha, \dots$互不相同，且$V$只有有限多个权重。因此当$k$充分大时，$x^kV_\mu = 0$。存在一个$k$，对所有权重$\mu$都成立，并且$V$是它各个权重空间的和。所以在$V$上$x^k = 0$。
:::

::: lean prop:rtsp-additive
:::

@fig:rtsp-additivity展示了$\mathbb{C}^3 \otimes \mathbb{C}^3$上$\alpha = \varepsilon_1 - \varepsilon_2$的第一个包含关系。空间$L_\alpha$是由$E_{12}$张成的一维空间，而$E_{12}$把$e_2 \otimes e_2$映射到$e_1 \otimes e_2 + e_2 \otimes e_1$，后者的权重为$2\varepsilon_2 + \alpha = \varepsilon_1 + \varepsilon_2$。

::: figure fig:rtsp-additivity {fig=a9-rtsp-additivity width=0.7}
$\mathbb{C}^3 \otimes \mathbb{C}^3$在平面上的六个权重。三条箭头表示$L_\alpha$如何借助$\alpha = \varepsilon_1 - \varepsilon_2$移动。若一个权重没有出箭头，则$L_\alpha$把它的权重空间映射到$0$。
:::

## 计算权重空间

对于由矩阵构成的李代数和对角矩阵空间$H$，伴随模的权重不必计算特征值。矩阵$x = \sum x_{ij}E_{ij}$可写成它的各个单一权重部分$\varepsilon_i - \varepsilon_j$分别限制在$H$上所得之和。在$H$上，两个位置可以有相同的权重。此时它们属于同一部分。

::: algorithm alg:rtsp-weights (伴随模的权重空间)
输入：一个李代数$L \subseteq \mathfrak{gl}_n$的基，以及一个对角矩阵空间$H \subseteq L$的基$a_1, \dots, a_r$。输出：$H$在$L$上的权重，以及每个权重对应的权重空间的一组基。

1. 对每个位置$(i, j)$，设$w_{ij}$为$(a_k)_{ii} - (a_k)_{jj}$对$k = 1, \dots, r$取值的列表。
2. 把每个基元素$x$拆分成若干部分：权重$w$所对应的部分，在满足$w_{ij} = w$的位置取$x$的元素，其余位置取$0$。
3. 对每个$w$，收集它的非零部分。如果某部分与之前保留的部分线性无关，就保留它。
4. 返回列表$w$，其中含有被保留的部分。
:::

列表$w$记录了一个权重在$H$的基上的取值。空间$H$通过彼此可交换的可对角化算子作用在$\mathfrak{gl}_n$上，这些算子把$L$映到$L$。它们在$L$上的限制是可对角化的（@lem:inv-restriction-diagonalizable），所以$L$有一组公共特征向量基（@lem:rtsp-common-basis），从而这些部分都位于$L$中。对应于$w$的部分张成$L_w$，因为$L_w$中的每个元素都是基元素的线性组合，并且等于它自己在$w$处的部分。在 Go 中，对角矩阵以列表`diag`的形式给出，函数`position`计算$w_{ij}$。

```go file=examples/A9/roots/roots.go region=weights
spaces := map[string]*Space{}
for _, x := range l.Basis {
    parts := map[string]algebras.Matrix{}
    for i := range x {
        for j := range x[i] {
            if x[i][j].Sign() != 0 {
                w := position(diag, i, j) // the numbers a_k[i] - a_k[j]
                if parts[w.key()] == nil {
                    parts[w.key()] = algebras.Zero(len(x), len(x))
                }
                parts[w.key()][i][j].Set(x[i][j])
                if spaces[w.key()] == nil {
                    spaces[w.key()] = &Space{Weight: w}
                }
            }
        }
    }
    for k, part := range parts {
        spaces[k].add(part) // keeps part when it is independent
    }
}
return spaces
```

::: example ex:rtsp-so3-weights ($\mathfrak{so}_3$中的部分)
设$L$为关于对称形式$B$的代数，其中$B(e_1, e_2) = 1$、$B(e_3, e_3) = 1$，其余值均为$0$。我们将在第6.9节再次遇到它，它是$\mathfrak{so}_3$的一个副本。它的基为$E_{11} - E_{22}$、$E_{13} - E_{32}$、$E_{23} - E_{31}$。设$H$为$a = E_{11} - E_{22}$所在的直线，于是$a_{11} = 1$，$a_{22} = -1$，$a_{33} = 0$。位置$(1, 3)$和$(3, 2)$都有$w = 1$。所以$E_{13} - E_{32}$是权重为$1$的一个部分。同样地，$E_{23} - E_{31}$的权重为$-1$。维数为$1 + 1 + 1 = 3$。
:::

## 基灵形式把互为相反的权重配对

基灵形式会把哪些权重空间放在一起看？只把权重与其相反数放在一起。

::: proposition prop:rtsp-orthogonality (正交权重空间)
设$H$是$L$的环面子代数，其伴随模的权重空间为$L_\alpha$，并设$\alpha, \beta \in H^*$。

1. 如果 $\alpha + \beta \neq 0$，那么 $\kappa(L_\alpha, L_\beta) = 0$。
2. 基灵形式在$L_\alpha$与$L_{-\alpha}$之间形成了非退化配对：对$L_\alpha$中每个非零的$x \neq 0$，都存在$y \in L_{-\alpha}$使得$\kappa(x, y) \neq 0$。因此$\dim L_\alpha = \dim L_{-\alpha}$。
3. $\kappa$在$L_0$上的限制是非退化的。
:::

::: proof
1. 选取$h \in H$，满足$(\alpha + \beta)(h) \neq 0$。设$x \in L_\alpha$和$y \in L_\beta$。该形式是不变的（@prop:kill-invariant），所以
$$ \alpha(h)\kappa(x, y) = \kappa([h, x], y) = -\kappa([x, h], y) = -\kappa(x, [h, y]) = -\beta(h)\kappa(x, y) . $$
所以$(\alpha + \beta)(h)\,\kappa(x, y) = 0$，从而$\kappa(x, y) = 0$。

2. 设$x \in L_\alpha$，对所有$y \in L_{-\alpha}$都有$\kappa(x, y) = 0$。由第1部分，对所有$\beta \neq -\alpha$都有$\kappa(x, L_\beta) = 0$。由于$L$是它各个权重空间的和，$\kappa(x, L) = 0$。半单代数的基灵形式是非退化的（@thm:kill-cartan-semisimple），所以$x = 0$。这表明$x \mapsto \kappa(x, \,\cdot\,)$是单射$L_\alpha \to (L_{-\alpha})^*$，并且$\dim L_\alpha \leq \dim L_{-\alpha}$。对$-\alpha$作同样的论证，就得到另一个不等式。

3. 这是$\alpha = 0$情形的第2部分。
:::

::: lean prop:rtsp-orthogonality
:::

::: check chk:rtsp-weights
1. 求$\mathfrak{sl}_3$的对角矩阵在$\operatorname{Sym}^2(\mathbb{C}^3)$上的权重及其重数。
2. 设$H = 0$。一个$L$-模$V \neq 0$的权重是什么？$L_0$是什么？
3. 设$H$是$z = \operatorname{diag}(1, 1, -2)$在$\mathfrak{sl}_3$中所在的直线。按$z$处的取值及其重数，求伴随模的权重。
:::
