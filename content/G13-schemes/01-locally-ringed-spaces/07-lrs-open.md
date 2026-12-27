---
title: 开部分与空间的粘合
---

## 开子空间

设$X$是局部环空间，$U \subseteq X$是开集。则$(U, \mathcal{O}_X|_U)$是局部环空间，它在$U$中各点处的茎与原来相同。我们称它为$X$的开子空间。包含映射$j : U \to X$是态射：$j^\flat$是限制映射$\mathcal{O}_X(V) \to \mathcal{O}_X(V \cap U)$，在茎上是恒等映射。对态射$f : X \to Y$，我们用$f|_U$记复合$f \circ j$。

若态射$f : X \to Y$满足$f(X)$包含在开集$V \subseteq Y$中，则它等同于一个态射$X \to V$。事实上，对每个开集$W \subseteq Y$有$f^{-1}(W) = f^{-1}(W \cap V)$，所以$f^\flat_W$是先限制到$W \cap V$，再复合$f^\flat_{W \cap V}$。

::: proposition prop:lrs-glue-morphisms (态射可以粘合) {lean="none: the proof is long and is left to a later pass"}
设$X = \bigcup_i U_i$是局部环空间的开覆盖，设$Y$是局部环空间。设$f_i : U_i \to Y$是态射，且对所有$i, j$，在$U_i \cap U_j$上$f_i = f_j$。则存在唯一的态射$f : X \to Y$，使得对所有$i$都有$f|_{U_i} = f_i$。
:::

::: proof
映射$f_i$给出一个映射$f : X \to Y$。它连续，因为$f^{-1}(V)$是开集$f_i^{-1}(V)$的并。设$h \in \mathcal{O}_Y(V)$。集合$f^{-1}(V) \cap U_i$上的函数$f_i^\flat(h)$在重叠部分相等。因此，$f^{-1}(V)$上恰有一个函数$f^\flat(h)$，它限制到每个集合上就是对应的函数。这是唯一可能的选择，由此得到的环同态与限制映射相容。在$x \in U_i$处有$f^\flat_x = (f_i^\flat)_x$，它是局部同态。
:::

对于固定的$Y$，规则$U \mapsto \{\text{morphisms } U \to Y\}$是$X$上的一个集合层。

## 空间的粘合

“局部环空间的粘合数据”由以下内容组成

- 每个指标集$I$中的$i$对应一个局部环空间$X_i$，
- 每对$(i, j)$对应一个开子集$U_{ij} \subseteq X_i$，满足$U_{ii} = X_i$，
- 每个配对的局部环空间的一个同构 $\varphi_{ij} : U_{ij} \to U_{ji}$

使得对所有 $i, j, l \in I$
$$ \varphi_{ij}(U_{ij} \cap U_{il}) = U_{ji} \cap U_{jl} \quad \text{and} \quad \varphi_{il} = \varphi_{jl} \circ \varphi_{ij} \ \text{ on } U_{ij} \cap U_{il} . $$ {#eq:lrs-space-cocycle}
与层的情形一样，第二个条件给出$\varphi_{ii} = \mathrm{id}$和$\varphi_{ji} = \varphi_{ij}^{-1}$。第一个条件使右边的复合有定义。

::: theorem thm:lrs-glue-spaces (局部环空间的粘合) {lean="none: the statement uses the gluing of locally ringed spaces, which this library has not stated yet"}
给定粘合数据$(X_i, U_{ij}, \varphi_{ij})$满足@eq:lrs-space-cocycle。

1. 存在局部环空间$X$和态射$\psi_i : X_i \to X$，使得$\psi_i$是从$X_i$到$X$的开子空间的同构，集合$\psi_i(X_i)$覆盖$X$，$\psi_i(U_{ij}) = \psi_i(X_i) \cap \psi_j(X_j)$，并且在$U_{ij}$上$\psi_i = \psi_j \circ \varphi_{ij}$。
2. 设$Y$为局部环空间，设$f_i : X_i \to Y$为态射，且对所有$i, j$有$f_i = f_j \circ \varphi_{ij}$在$U_{ij}$上成立。存在唯一的态射$f : X \to Y$，使得对所有$i$有$f \circ \psi_i = f_i$成立。
3. 带有$\psi_i$的空间$X$在保持$\psi_i$的同构意义下唯一。
:::

::: proof
“集合。”在$X_i$的不相交并集上，若$x \in U_{ij}$且$y = \varphi_{ij}(x)$，就称$x \in X_i$与$y \in X_j$等价。这个关系是自反的、对称的，因为$\varphi_{ii} = \mathrm{id}$和$\varphi_{ji} = \varphi_{ij}^{-1}$。为证传递性，设$y = \varphi_{ij}(x)$和$z = \varphi_{jl}(y)$。则$y \in U_{ji} \cap U_{jl} = \varphi_{ij}(U_{ij} \cap U_{il})$。由于$\varphi_{ij}$是单射，$x \in U_{il}$，且$\varphi_{il}(x) = \varphi_{jl}(\varphi_{ij}(x)) = z$。令$X$为这些等价类的集合，令$\psi_i : X_i \to X$把$x$映到它的类。

映射$\psi_i$是单射，因为$\varphi_{ii}$是恒等映射。像集覆盖$X$。一个类同时属于$\psi_i(X_i)$和$\psi_j(X_j)$，当且仅当它有一个代表元在$U_{ij}$中，并且$\psi_i = \psi_j \circ \varphi_{ij}$在$U_{ij}$上成立。

“拓扑。”若对所有$i$，$\psi_i^{-1}(W)$在$X_i$中都是开集，就称$W \subseteq X$为开集。这构成一个拓扑，且$\psi_i$连续。对开集$V \subseteq X_i$，对每个$j$，集合$\psi_j^{-1}(\psi_i(V)) = \varphi_{ij}(V \cap U_{ij})$在$U_{ji}$中是开集，从而在$X_j$中也是开集。所以$\psi_i(V)$在$X$中是开集。因此$\psi_i$是从$X_i$到开集$X_i' = \psi_i(X_i)$的同胚。

“层。”在$X_i'$上有环层$\mathcal{O}_i = (\psi_i)_\ast \mathcal{O}_{X_i}$。在$X_i' \cap X_j'$上，沿$\varphi_{ij}$拉回函数给出环层同构$\theta_{ji} : \mathcal{O}_j \to \mathcal{O}_i$。拉回反过来给出复合的顺序。所以$\varphi_{il} = \varphi_{jl} \circ \varphi_{ij}$给出$X_i' \cap X_j' \cap X_l'$上的$\theta_{li} = \theta_{ji} \circ \theta_{lj}$。这就是层$\mathcal{O}_i$的余循环条件@eq:lrs-cocycle。由@thm:lrs-glue-sheaves，在$X$上存在环层$\mathcal{O}_X$，带有与$\theta_{ji}$相容的同构$\mathcal{O}_X|_{X_i'} \cong \mathcal{O}_i$。所以$\psi_i$是从$X_i$到$X_i'$的环空间同构，且$\psi_i = \psi_j \circ \varphi_{ij}$作为态射的等式成立。$\mathcal{O}_X$的每个茎都同构于某个$\mathcal{O}_{X_i}$的茎，所以它是局部环。

“态射。”在第二部分中，态射$f_i \circ \psi_i^{-1} : X_i' \to Y$在重叠部分一致，因为$f_i = f_j \circ \varphi_{ij}$。由@prop:lrs-glue-morphisms，它们恰好粘合成一个$f$。这里只用到第一部分的性质。所以对另一个具有这些性质的空间$X'$，存在唯一的态射$X \to X'$和$X' \to X$，它们保持来自$X_i$的映射。这些复合也保持这些映射，所以它们是恒等映射。
:::

@fig:lrs-glue展示了两块的情况。那里@eq:lrs-space-cocycle由$\varphi_{21} = \varphi_{12}^{-1}$得出。

::: figure fig:lrs-glue {fig=g13-lrs-glue width=0.95}
一个局部环空间，当它的开部同构时，可粘合成空间 $X$。定义在 $X$ 上的函数是一对函数：$X_1$ 上的 $a$ 和 $X_2$ 上的 $b$，满足在 $U_{12}$ 上 $a = \varphi_{12}^\flat(b)$。
:::

## 沿一个开点的两种粘合

::: example ex:lrs-disjoint-union (不相交并集)
若对一切 $i \ne j$，$U_{ij}$ 均为空，则 $X$ 是各 $X_i$ 的*不相交并*，且 $\Gamma(X, \mathcal{O}_X) = \prod_i \Gamma(X_i, \mathcal{O}_{X_i})$。一个点 $(\{\ast\}, k)$ 的两份拷贝给出含两个点的有限集，其环为 $k \times k$。
:::

::: example ex:lrs-two-gluings (三个点，两个空间)
设$X_1 = \{s_1, \eta_1\}$为环$R_1 \subseteq k(t)$上的有理函数在$t = 0$处定义的@ex:lrs-two-point的空间。设$X_2 = \{s_2, \eta_2\}$为另一个副本，其具有$R_2 \subseteq k(u)$和$u = 0$。开部分为$U_{12} = \{\eta_1\}$和$U_{21} = \{\eta_2\}$。两者之间的同构是域$k(u) \to k(t)$的同构。在以下两种情形中，粘合后的空间有两个闭点$s_1$、$s_2$和一个开点$\eta$。

1. *取 $u \mapsto t$。* 全局函数是一对 $(a, b)$，满足 $a = b$ 在 $k(t)$ 中。因此 $\Gamma(X, \mathcal{O}_X) = R_1$，且每个函数在 $s_1$ 和 $s_2$ 处的值相同。
2. *取 $u \mapsto 1/t$。* 一个全局函数是定义在 $t = 0$ 上的有理函数 $a(t)$，且对于 $u = 0$，$a(1/u)$ 是有定义的。例如，$1/(1 + t)$ 在 $s_1$ 处的值为 $1$，在 $s_2$ 处的值为 $0$。

这两个空间具有同胚的拓扑和同构的茎，但并不同构。因为只有在第二个空间中，全局函数才能在两个闭点处分别取值 $1$ 和 $0$。第三章用同样的两种方式粘合直线，分别得到带两个原点的直线和射影直线。
:::

::: check chk:lrs-open
1. 在@thm:lrs-glue-spaces的证明中，我们何时使用每个$U_{ij}$在$X_i$中的开性？
2. 设 $X$ 由 $X_1$ 和 $X_2$ 沿 $U_{12} \cong U_{21}$ 粘合而成。把 $\Gamma(X, \mathcal{O}_X)$ 写成一个阿贝尔群同态的核。
3. 取三块 $X_1 = X_2 = X_3$，每块都是带环 $\mathbb{C}$ 的单点空间，且对一切 $i, j$ 有 $U_{ij} = X_i$。设 $\varphi_{12}^\flat$ 和 $\varphi_{23}^\flat$ 为复共轭。那么 $\varphi_{13}^\flat$ 必须是什么？
:::
