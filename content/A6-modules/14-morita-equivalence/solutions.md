---
title: 答案与解法
---

## 自我检测

::: answer chk:mrt-matrices
1. 模块$R$本身：列模块$R^3$是$M^3$的$M = R$。
2. 六。由@ex:mrt-lattices可知，$q + 3$个左理想属于$q = 3$：$0$，整个环，以及每条$\mathbb{F}_3^2$的四条直线各对应一个。
3. 以$M = R^2$为依据，模块$M^2$是行向量属于$R^2$的$2 \times 2$矩阵构成的集合，因此它作为其自身上的左模块是$M_2(R)$的。
:::

::: answer chk:mrt-equivalences
1. $GF(f) = \eta_{M'} f \eta_M^{-1}$，所以 $F(f) = 0$ 得到 $f = 0$。
2. 简单且有限生成是莫瑞不变的，由@thm:mrt-keeps可知。自由模不是，由@prop:mrt-free-not-kept可知。维数$2$不是：$k^2$变为$M_2(k)$，其维数为$4$。
3. 模块$(k^3)^3$，作为它自身的左模块是$M_3(k)$。
:::

::: answer chk:mrt-progenerators
1. 每张映射$\mathbb{Z}/3 \to \mathbb{Z}$都是$0$，因为$\mathbb{Z}$中没有阶为$3$的元素。因此，没有任何个数的$\mathbb{Z}/3$的复制能映射到$\mathbb{Z}$。
2. 是的：$E_{ij} = E_{i2}E_{22}E_{2j}$对所有$i, j$成立。
3. $\operatorname{End}_R(R) \cong (1R1)^{\mathrm{op}} = R^{\mathrm{op}}$，即为@thm:lmod-end-of-r。
:::

::: answer chk:mrt-theorem
1. $\operatorname{End}_R(R^2)^{\mathrm{op}} \cong M_2(R^{\mathrm{op}})^{\mathrm{op}} \cong M_2(R)$.
2. 第一步：$\operatorname{Hom}_R(P, -)$与无限直和可交换，因为$P$是有限生成的。
3. 不对。这个环是可交换的，所以$ReR = Re = k \times 0$，其中不包含$(0, 1)$。
:::

::: answer chk:mrt-invariants
1. 不对。它们的中心$\mathbb{Q} \times \mathbb{Q}$和$\mathbb{Q}$不相等，因为$\mathbb{Q}$除了$0$和$1$外没有幂等元。使用@thm:mrt-center。
2. $M_3(\mathbb{Q} \times \mathbb{Q}) \sim \mathbb{Q} \times \mathbb{Q}$，所以中心同构于 $\mathbb{Q} \times \mathbb{Q}$：在 $\mathbb{Q} \times \mathbb{Q}$中的数量矩阵。
3. 四，和$\mathbb{Z}/6$一样多，由@prop:mrt-ideals：$0$，$2\mathbb{Z}/6$，$3\mathbb{Z}/6$和$\mathbb{Z}/6$。
:::

::: answer chk:mrt-basic
1. $\mathbb{H}$：与$e = E_{11}$，环$eM_4(\mathbb{H})e$是$\mathbb{H}E_{11}$。
2. 是的，模块$(k \times k)e_1$和$(k \times k)e_2$不相等，因为$e_1$在第一个上作用为$1$，在第二个上作用为$0$。
3. 是的，$M_1(M_2(\mathbb{H})) \cong M_2(\mathbb{H})$；它们也关于$\mathbb{R}$是莫拉等价的，依据@thm:mrt-matrix。
:::

## 练习题

::: solution exr:mrt-simple-modules
由@thm:mrt-matrix，每个模都是$M^3$，其中$M$是$\mathbb{Q}$上的向量空间；$M^3$是单模当且仅当$M$是，也就是当$\dim M = 1$时。所以$\mathbb{Q}^3$是唯一的单模。作为左模，$M_3(\mathbb{Q}) = M^3$，其中$M = \mathbb{Q}^3$，即行在$\mathbb{Q}^3$中的矩阵。它的子模是$L^3$，即行在子空间$L$中的矩阵。所以单左理想是集合$\{cv^{\mathsf{T}} : c \in \mathbb{Q}^3\}$，每个行向量直线$\mathbb{Q}v^{\mathsf{T}}$对应一个，且有无穷多个。
:::

::: solution exr:mrt-center-matrix
矩阵 $AE_{ij}$ 的第 $j$ 列等于矩阵 $A$ 的第 $i$ 列，其余部分为 $0$；矩阵 $E_{ij}A$ 的第 $i$ 行等于矩阵 $A$ 的第 $j$ 行。如果对所有 $i, j$ 都成立，则 $a_{ki} = 0$ 对于 $k \neq i$ 和 $a_{ii} = a_{jj}$ 也成立。因此，中心是所有满足 $a \in \mathbb{Z}$ 的 $aI$ 的集合，同构于 $\mathbb{Z} = Z(\mathbb{Z})$，正如 @thm:mrt-center 对 $M_n(\mathbb{Z}) \sim \mathbb{Z}$ 的预测所示。
:::

::: solution exr:mrt-z2-columns
列模组 $\mathbb{Z}^2$是 $SE_{11}$，第二列的矩阵为 $0$，对于 $S = M_2(\mathbb{Z})$。由 @ex:mrt-matrix-progenerator可知，$E_{11}$是满的，因此 $SE_{11}$是一个正生成器，且 $\operatorname{End}_S(SE_{11}) \cong (E_{11}SE_{11})^{\mathrm{op}} \cong \mathbb{Z}$。一个自由 $S$-模 $S^{(I)}$是一个秩为 $4|I|$的自由阿贝尔群，或无限秩的自由阿贝尔群。群 $\mathbb{Z}^2$的秩为 $2$，所以它不是在 $S$上的自由模。
:::

::: solution exr:mrt-count-f3
$N = M^2$ 对应 $M = \mathbb{F}_3^3$，即行模块，因此到 @thm:mrt-matrix 时，其子模块是 $L^2$ 对应于 $\mathbb{F}_3^3$ 的子空间 $L$。存在 $1 + 13 + 13 + 1 = 28$：空间 $0$、$(27 - 1)/2 = 13$ 直线、$13$ 平面以及整个空间。
:::

::: solution exr:mrt-two-units
$e$ 是一个幂等元，且 $E_{11} = E_{11}eE_{11}$ 位于 $SeS$ 中。由 @ex:mrt-matrix-progenerator、$SE_{11}S = S$，可得 $SeS = S$。环 $eSe$ 是那些在左上角 $2 \times 2$ 块之外的元素属于 $0$ 的矩阵集合，而该左上角块本身是 $M_2(R)$。@cor:mrt-corner 通过 $N \mapsto eN$ 得到 $M_3(R) \sim M_2(R)$。对于 $N = R^3$，$eN$ 是列 $(a, b, 0)$ 的集合，即在 $M_2(R)$ 上的列模 $R^2$。
:::

::: solution exr:mrt-basic-product
原始幂等元$(E_{ii}, 0)$都给出列模$k^2$，而$(0, E_{jj})$给出$k^3$；两者不相等同构，因为$(1, 0)$在第一个上作用为$1$，在第二个上作用为$0$。因此取$e = (E_{11}, E_{11})$。则$eRe = kE_{11} \times kE_{11} \cong k \times k$。
:::

::: solution exr:mrt-k-kk
等价$F$把单模映为单模（@thm:mrt-keeps）。如果$FM \cong FM'$，那么$M \cong GFM \cong GFM' \cong M'$，并且每个单$S$-模$N$都同构于单模$G(N)$的$F$。所以$F$给出单模类之间的双射。单$k$-模的维数是$1$，所以只有一个类。单$(k \times k)$-模$M$是$e_1M \oplus e_2M$，所以它是$k \times 0$或$0 \times k$，且这两者不同构，因为$e_1$在第一个上作用为$1$，在第二个上作用为$0$。所以有两个类，且$k \not\sim k \times k$。
:::

::: solution exr:mrt-z6
由@prop:proj-crt-summands，$R = 3R \oplus 4R$与$3R \cong \mathbb{Z}/2$及$4R \cong \mathbb{Z}/3$。因此$\mathbb{Z}/2$是$R$的一个直接因子，有限生成且投射。每个映射$(\mathbb{Z}/2)^n \to R$的像包含在满足$2x = 0$的元素$x$之中，即包含在$\{0, 3\}$中。所以它不是满射，且$\mathbb{Z}/2$不是生成元。环$R \cong \mathbb{F}_2 \times \mathbb{F}_3$是半单环，且由@prop:mrt-semisimple及其证明可知，投射生成元为$(\mathbb{Z}/2)^a \oplus (\mathbb{Z}/3)^b$满足$a, b \geq 1$。对于$a = 2$、$b = 1$，该环是$M_2(\mathbb{F}_2) \times \mathbb{F}_3$，因为每个从$\mathbb{Z}/2$到$\mathbb{Z}/3$的映射都是$0$。
:::

::: solution exr:mrt-t3
主要步骤是$E_{ai}E_{ii}E_{ib} = E_{ab}$，其中$E_{ai} \in \Lambda$需要$a \leq i$，而$E_{ib} \in \Lambda$需要$i \leq b$。因此，$\Lambda E_{ii}\Lambda$由具有$a \leq i \leq b$的$E_{ab}$张成：

- $\Lambda E_{11}\Lambda$: $E_{11}, E_{12}, E_{13}$，第一行；
- $\Lambda E_{22}\Lambda$: $E_{12}, E_{13}, E_{22}, E_{23}$;
- $\Lambda E_{33}\Lambda$: $E_{13}, E_{23}, E_{33}$，第三列；
- $\Lambda(E_{11} + E_{33})\Lambda = \Lambda E_{11}\Lambda + \Lambda E_{33}\Lambda$，由所有$E_{ab}$构成，除外$E_{22}$。

对于$e = \sum_{i \in I} E_{ii}$，每个$E_{ii} = E_{ii}eE_{ii}$带有$i \in I$都位于$\Lambda e\Lambda$中，因此$\Lambda e\Lambda = \sum_{i \in I} \Lambda E_{ii}\Lambda$。它仅包含$E_{jj}$对应于$j \in I$，所以只有$e = 1$是满的。模块$\Lambda E_{jj}$的维数为$1$、$2$、$3$，因此没有两个是同构的。每个模块都是不可分解的，因为$\operatorname{End}(\Lambda E_{jj}) \cong (E_{jj}\Lambda E_{jj})^{\mathrm{op}} = k$中除了$0$和$1$之外没有幂等元。所以$\Lambda$是基本的。
:::

::: solution exr:mrt-converse
$S$是有限生成的投射$S$-模，因此$P = G(S)$是有限生成且投射的，由@thm:mrt-keeps可知。模$F(R)$是有限生成且投射的，所以它是某个$S^n$的直和因子。则$R \cong GF(R)$是$G(S^n) \cong P^n$的直和因子，由@thm:mrt-keeps的第5部分可知，且$P$是生成元。由于$F$是忠实的，$\operatorname{End}_R(P) \cong \operatorname{End}_S(FG(S)) \cong \operatorname{End}_S(S) \cong S^{\mathrm{op}}$由$\varepsilon_S$和@thm:lmod-end-of-r得出。最后
$$ \operatorname{Hom}_R(GS, M) \cong \operatorname{Hom}_S(FGS, FM) \cong \operatorname{Hom}_S(S, FM) \cong FM , $$
由$f \mapsto F(f)\varepsilon_S^{-1}(1)$。每一步在$M$中都是自然的，且对$S$通过$S \cong \operatorname{End}_R(P)^{\mathrm{op}}$的作用是$S$-线性的。
:::

::: solution exr:mrt-artinian
设$F$、$G$是$R\text{-Mod}$与$S\text{-Mod}$之间的等价关系，且$R$是左阿廷环。模$G(S)$是有限生成且投射的（@thm:mrt-keeps），因此它是某个$R^n$的直接和。于是$S \cong FG(S)$是$F(R^n)$的直接和。模$R^n$是阿廷模，所以$F(R^n)$是阿廷模（由@thm:mrt-keeps可知），其直接和$S$也是阿廷模。因此$S$是左阿廷模。同样的步骤也适用于诺特环的情况。
:::

::: solution exr:mrt-local
由@thm:mrt-morita和@exr:mrt-converse可知，与$R$等价的环是具有$P$的投射生成元的环$\operatorname{End}_R(P)^{\mathrm{op}}$。主要步骤：由@prop:jrad-local-free知，$P$是自由模，$P \cong R^n$，且由于$0$不是生成元，故有$n \geq 1$。于是得到@thm:lmod-end-free，其转置给出$\operatorname{End}_R(R^n)^{\mathrm{op}} \cong M_n(R^{\mathrm{op}})^{\mathrm{op}} \cong M_n(R)$。
:::

::: solution exr:mrt-trace
1. 一个 $R$-线性映射 $f \colon P \to R$ 的像是一个左理想，且 $x \mapsto f(x)r$ 是 $R$-线性的，其像为 $f(P)r$。因此 $\tau(P)$ 是一个双边理想。若 $P$ 是一个生成元，则一个满射映射 $P^n \to R$ 的像包含于 $\tau(P)$，从而包含于 $\tau(P) = R$。若 $\tau(P) = R$，则有 $1 = \sum_{i=1}^n f_i(p_i)$，且 $(x_i) \mapsto \sum_i f_i(x_i)$ 将 $P^n$ 映射到 $R$。因此 $P$ 由 @lem:mrt-generator 生成。
2. $P$ 是自由模 $R^{(I)}$ 的一个和项。设 $f_i \colon P \to R$ 为包含映射的坐标，$p_i \in P$ 为基向量 $e_i$ 的投影。然后 $x = \sum_i f_i(x)p_i$ 表示 $x \in P$，这是一个有限和，由每个 $f_i(x) \in \tau(P)$ 构成。因此 $P \subseteq \tau(P)P \subseteq P$。
3. $\mathbb{Z}/2 \cong Re$ 与幂等元 $e = 3$ 相同，如 $9 = 3$ 在 $\mathbb{Z}/6$ 中。映射 $Re \to R$ 是 $x \mapsto xc$ 与 $c \in eR$ 的组合，由 @prop:mrt-full-idempotent 得出，因此为 $\tau(\mathbb{Z}/2) = ReR = 3R = \{0, 3\}$。
:::

::: solution exr:mrt-basic-unique
环$R$具有有限长度，由@thm:jrad-hopkins-levitzki可知。由@thm:flen-krull-schmidt知，两个分解$R = \bigoplus Re_i = \bigoplus Rf_j$成不可约主模的分解具有相同类及相同的重数。因此，对于两种选择$e$和$e'$，模$Re$和$Re'$都是每类中取一个模的和，且$Re \cong Re'$。由@prop:mrt-full-idempotent知，$eRe \cong \operatorname{End}_R(Re)^{\mathrm{op}} \cong \operatorname{End}_R(Re')^{\mathrm{op}} \cong e'Re'$。

设 $F \colon R\text{-Mod} \to S\text{-Mod}$ 是左 Artin 环的等价。在具有有限长度的左 Artin 环上（由 @thm:jrad-hopkins-levitzki 所述），不可分解的有限生成投射模在同构意义下就是主不可分解模（由 @thm:flen-krull-schmidt 应用于 $R^n$ 的分解因子）。由 @thm:mrt-keeps，$F$ 将 $R$ 的这些模映射到 $S$ 的这些模，且在类上是双射，如 @exr:mrt-k-kk 所示。因此，$F(Re) \cong Sf$，其中 $f$ 是 $S$ 的一个幂等元的选择（如 @thm:mrt-basic 所述）。然后是 $eRe \cong \operatorname{End}_R(Re)^{\mathrm{op}} \cong \operatorname{End}_S(Sf)^{\mathrm{op}} \cong fSf$。
:::

::: solution exr:mrt-morita1958
对于一个左 $R$-模 $M$，$\operatorname{Hom}_R(M, P)$是右 $S$-模，具有 $(f \cdot s)(m) = s(f(m))$。这里 $\operatorname{Hom}_R(R, P) \cong P_S$由 $f \mapsto f(1)$，且 $\operatorname{Hom}_R(P, P) = S_S$。

1. $R$是$P^n$的一个项，因此$P_S = \operatorname{Hom}_R(R, P)$是$\operatorname{Hom}_R(P^n, P) \cong S^n$的一个项：有限生成且投射。$P$是$R^m$的一个项，所以$S_S = \operatorname{Hom}_R(P, P)$是$\operatorname{Hom}_R(R^m, P) \cong P^m$的一个项，且$P_S$是生成元。
2. 主要步骤是映射 $\alpha_M \colon M \to \operatorname{Hom}_S(\operatorname{Hom}_R(M, P), P)$, $m \mapsto (f \mapsto f(m))$。它在 $M$上是自然的且可加的，而 $\alpha_R$在 $\operatorname{Hom}_R(R, P) \cong P$下是 $r \mapsto (p \mapsto rp)$。对于 $M = P$，目标是 $\operatorname{Hom}_S(S_S, P_S) \cong P$由 $\varphi \mapsto \varphi(1)$实现，且 $\alpha_P(p)$映射到 $p$；因此 $\alpha_P$是双射。然后 $\alpha$在 $P^n$上以及在 $P^n$的每个分量上都是双射，特别地，在 $R$上也是双射。映射 $r \mapsto (p \mapsto rp)$是乘法的，因此它是环同构。
:::

::: solution exr:mrt-bass1968
1. 这个映射是良定义的，因为$(p \cdot s, f)$和$(p, sf)$都映射到$f(s(p))$，且它是$(R, R)$-双模上的映射。它的像由$\tau(P) = R$根据@exr:mrt-trace得到。对于单射性，将$1 = \sum_j g_j(q_j)$写成$g_j \in Q$和$q_j \in P$。令$s_{ij} \in S$为映射$x \mapsto f_i(x)q_j$。则$f_i g_j(q_j) = s_{ij}g_j$，若$\sum_i f_i(p_i) = 0$，
$$ \sum_i p_i \otimes f_i = \sum_{i,j} p_i \otimes s_{ij}g_j = \sum_{i,j} p_i \cdot s_{ij} \otimes g_j = \sum_j \Bigl(\sum_i f_i(p_i)\Bigr)q_j \otimes g_j = 0 . $$
2. $P$是某个$R^m$的项；设$\iota$和$\pi$分别为包含映射与投影映射，$f_k$为$\iota$和$p_k = \pi(e_k)$的第$k$个坐标。则$x = \sum_k f_k(x)p_k$对所有$x \in P$成立。因此$1_P$是$\sum_k f_k \otimes p_k$的像，而该像，作为$S$的双边理想，是$S$。若对所有$x$都有$\sum_i f_i(x)p_i = 0$，则
$$ \sum_i f_i \otimes p_i = \sum_{i,k} f_i f_k(p_i) \otimes p_k = 0 , $$
因为 $\sum_i f_i(x)f_k(p_i) = f_k\bigl(\sum_i f_i(x)p_i\bigr) = 0$ 对每个 $x$ 成立。
3. 张量积满足结合律，这一点由纯张量上的平衡映射可知。因此，由1、2以及@prop:tnsm-unit，可自然地得到$Q \otimes_R (P \otimes_S N) \cong (Q \otimes_R P) \otimes_S N \cong S \otimes_S N \cong N$和$P \otimes_S (Q \otimes_R M) \cong R \otimes_R M \cong M$。
:::

::: solution exr:mrt-compute-basic
该程序输出：

| $p$ | 尺寸 | $\dim R$ | $\dim ReR$ | $\dim eRe$ |
|---|---|---|---|---|
| $2$ | $2, 2, 3$ | $17$ | $17$ | $3$ |
| $3$ | $1, 2, 2$ | $9$ | $9$ | $3$ |
| $5$ | $3, 1, 1, 2$ | $15$ | $15$ | $4$ |

这里 $\dim R = \sum_i n_i^2$。环 $eRe$是环 $E_{11}M_{n_i}(\mathbb{F}_p)E_{11} = \mathbb{F}_pE_{11}$的乘积，因此它是 $\mathbb{F}_p^r$，维数为 $r$，且 $ReR = R$如 @ex:mrt-matrix-progenerator所述。对于 $e = 1$，当某些 $n_i > 1$时，$eRe = R$不是可交换的，因为 $E_{12}E_{21} \neq E_{21}E_{12}$；于是 $R$不是基本环，且验证 $eRe$可交换的步骤失败。
:::

::: solution exr:mrt-lean
矩阵单位的乘积是 `Matrix.single_mul_single_same`，然后是 $1 \cdot 1 = 1$。

```lean
example : IsIdempotentElem (Matrix.single (0 : Fin 2) (0 : Fin 2) (1 : ℚ)) := by
  rw [IsIdempotentElem, Matrix.single_mul_single_same, mul_one]
```
:::
