---
title: 表示与模
---

## 表示

::: definition def:lalg-representation (表示)
李代数$L$在向量空间$V$上的**表示**是李代数同态$\rho : L \to \mathfrak{gl}(V)$。
:::

::: lean def:lalg-representation
:::

所以对所有$x, y \in L$有$\rho([x, y]) = \rho(x)\rho(y) - \rho(y)\rho(x)$。$\mathfrak{sl}_n$、$\mathfrak{so}_n$或$\mathfrak{sp}_{2n}$作为$\mathfrak{gl}_n$或$\mathfrak{gl}_{2n}$的子代数，其包含映射是一个表示，即自然表示。$\mathfrak{gl}(V)$在$V$上的恒等映射也是一个表示。零映射是平凡表示。

::: proposition prop:lalg-adjoint (伴随表示)
对每个李代数$L$，映射$\operatorname{ad} : L \to \mathfrak{gl}(L)$，$x \mapsto \operatorname{ad} x$，是一个表示，即**伴随表示**。它的核是中心$Z(L)$。
:::

::: proof
该映射是线性的。雅可比恒等式@eq:lalg-jacobi-leibniz的形式给出$[x, [y, z]] = [[x, y], z] + [y, [x, z]]$，重新整理后为
$$ (\operatorname{ad}[x, y])(z) = [x, [y, z]] - [y, [x, z]] = (\operatorname{ad} x \operatorname{ad} y - \operatorname{ad} y \operatorname{ad} x)(z) . $$
所以$\operatorname{ad}[x, y] = [\operatorname{ad} x, \operatorname{ad} y]$，而按定义核为$Z(L)$。
:::

::: lean prop:lalg-adjoint
:::

::: example ex:lalg-adjoint-sl2 ($\mathfrak{sl}_2$的伴随表示)
在$e, h, f$基底下，由@eq:lalg-sl2-table可知，$\operatorname{ad} e$将$e, h, f$映射至$0, -2e, h$，而$\operatorname{ad} f$将它们映射至$-h, 2f, 0$。所以
$$ \operatorname{ad} e = \begin{bmatrix} 0 & -2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}, \qquad \operatorname{ad} h = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{bmatrix}, \qquad \operatorname{ad} f = \begin{bmatrix} 0 & 0 & 0 \\ -1 & 0 & 0 \\ 0 & 2 & 0 \end{bmatrix} . $$ {#eq:lalg-ad-sl2}
然后 $\operatorname{ad} e \operatorname{ad} f - \operatorname{ad} f \operatorname{ad} e = \operatorname{diag}(2, 2, 0) - \operatorname{diag}(0, 2, 2) = \operatorname{ad} h$，正如 @prop:lalg-adjoint 对于 $[e, f] = h$（@fig:lalg-adjoint）所承诺的。
:::

::: figure fig:lalg-adjoint {fig=a9-lalg-adjoint width=0.95}
上述矩阵对@eq:lalg-ad-sl2的作用体现在直线上的$f$$h$$e$上。其中$\operatorname{ad} e$向右移动一步，$\operatorname{ad} f$向左移动一步，$\operatorname{ad} h$按$-2$$0$$2$进行缩放。
:::

当$Z(L) = 0$时，伴随表示是单射，所以$L$是矩阵李代数。第5章叙述的阿多定理说明，这对每个有限维李代数都成立。

## 模

::: definition def:lalg-module (李模块)
李代数$L$上的**李模**是一个向量空间$V$，带有一个双线性映射$L \times V \to V$，$(x, v) \mapsto x \cdot v$，使得对所有$x, y \in L$和$v \in V$都有$[x, y] \cdot v = x \cdot (y \cdot v) - y \cdot (x \cdot v)$。
:::

::: lean def:lalg-module
:::

我们也称它为$L$-模，并记$xv$为$x \cdot v$。在$V$上的表示$\rho$和在$V$上的模是同一回事，其中$xv = \rho(x)v$。模$V$的子模是子空间$W$，满足对一切$x \in L$有$xW \subseteq W$。模同态是线性映射$\varphi : V \to W$，满足$\varphi(xv) = x\varphi(v)$。

::: definition def:lalg-irreducible (不可约李模块)
$L$上的**不可约李模**是指非零李模$V$，它的子模只有$0$和$V$。
:::

::: lean def:lalg-irreducible
:::

伴随模的子模是满足$[L, I] \subseteq I$的子空间$I$，这些子空间正是理想。因此简单李代数（例如由@thm:lalg-sl2-simple可知的$\mathfrak{sl}_2$）的伴随模是不可约的。对每个域，$\mathfrak{sl}_2$的自然模$k^2$都是不可约的。若子模$W$含有$v = (a, b) \ne 0$，则$ev = (b, 0)$和$fv = (0, a)$都在$W$中，所以$W$包含$\mathbf{e}_1$或$\mathbf{e}_2$。由于$f\mathbf{e}_1 = \mathbf{e}_2$和$e\mathbf{e}_2 = \mathbf{e}_1$，$W = k^2$。第二章求出$\mathfrak{sl}_2$在$\mathbb{C}$上的所有有限维不可约模，每个维数对应一个。

## 由旧模构造新模

::: proposition prop:lalg-new-modules (模块的构造)
设$V$和$W$是李代数$L$上的模。下列各项都是$L$上的模。

1. $V$的子模$U$，以及带有$x(v + U) = xv + U$作用的商空间$V/U$。
2. 直和 $V \oplus W$ 与 $x(v, w) = (xv, xw)$。
3. 对偶空间 $V^*$ 与 $(x\varphi)(v) = -\varphi(xv)$。
4. 张量积 $V \otimes W$ 与 $x(v \otimes w) = xv \otimes w + v \otimes xw$。
:::

::: proof
在第1部分中，由于$xU \subseteq U$，$V/U$上的作用是定义良好的。模规则在第1和第2部分成立，因为它在$V$和$W$中成立。

对于第3部分，该作用是双线性的。对$x, y \in L$和$v \in V$，$(x(y\varphi))(v) = -(y\varphi)(xv) = \varphi(yxv)$。所以
$$ (x(y\varphi) - y(x\varphi))(v) = \varphi(yxv - xyv) = -\varphi([x, y]v) = ([x, y]\varphi)(v) . $$

对于第4部分，映射$(v, w) \mapsto xv \otimes w + v \otimes xw$是双线性的，所以@thm:tp-universal给出$x$在$V \otimes W$上的作用。先作用$x$，再作用$y$：
$$ x(y(v \otimes w)) = xyv \otimes w + yv \otimes xw + xv \otimes yw + v \otimes xyw . $$
在$x(y(v \otimes w)) - y(x(v \otimes w))$中，中间两项相互抵消，剩下的结果是$[x, y]v \otimes w + v \otimes [x, y]w = [x, y](v \otimes w)$。纯张量张成$V \otimes W$，因此该规则在整个空间上成立。
:::

::: lean prop:lalg-new-modules
:::

对于$V = k^n$，在对偶基中，$x$在$(k^n)^*$上作用的矩阵是$-x^{\mathsf T}$（@exr:lalg-dual-module）。

第10章构造一个结合代数$U(L)$，按@def:lmod-left-module的意义，它的左模正是$L$上的李模。

::: check chk:lalg-representations
1. 对于满足$[x, y] = y$的代数，写出$\operatorname{ad} x$和$\operatorname{ad} y$在基$x, y$下的矩阵。
2. 维数为$2$的平凡模是不可约的吗？
3. 令$L$通过$x(v \otimes w) = xv \otimes xw$作用在$V \otimes W$上。模规则的哪一部分不成立？
:::
