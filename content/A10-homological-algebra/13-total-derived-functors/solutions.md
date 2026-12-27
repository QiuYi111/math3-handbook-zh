---
title: 答案与解法
---

## 自我检测

::: answer chk:tdrf-opening
1. 从$[1, 2] = P_2$出发的映射是顶点$2$处空间的一个元素。因此，$[1, 2]$、$[1, 3]$、$[2, 2]$和$[2, 3]$的维数是$1$，而$[1, 1]$和$[3, 3]$的维数是$0$。
2. 是的，因为$P_j$是投射的。同态$f$由$f(e_{jj})$确定，所以$\operatorname{Hom}_R(P_j, M) = M_j$。
3. 每个$P_i$在顶点$1$处都有一个维数为$1$的空间。因此，第一项在那里有维数$\dim M_2 + \dim M_3$，第二项有维数$\dim M_1 + \dim M_2 + \dim M_3$。两者之差为$\dim M_1$。
:::

::: answer chk:tdrf-universal
1. 由商的性质有$F = \bar{F}Q$。于是$\mathbf{R}F = \bar{F}$且$\eta = 1$，因为自然变换$F \to GQ$和$\bar{F} \to G$是同一个。
2. 该分解为$\mathbb{Q}/\mathbb{Z} \xrightarrow{4} \mathbb{Q}/\mathbb{Z}$，其中$\mathbb{Z}/4$是核。因此，$\mathbf{R}F(\mathbb{Z}/4)$在次数$0$和$1$处为$\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2$。
3. 复形$\mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2$是无环的。经$F$作用，从它得到$0 \to 0 \to \mathbb{Z}/2$，它在$\mathsf{D}(\mathbb{Z})$中不等于$0$。
:::

::: answer chk:tdrf-composites
1. 所有复形都是$G$的适配类，因此该假设对$F$的每个适配类都成立。另外$\mathbf{R}G = G$，所以$\mathbf{R}(GF) \cong G \circ \mathbf{R}F$。
2. 只有第$0$行和第$1$行不为零，所以只有$d_2\colon E_2^{a,1} \to E_2^{a+2,0}$可能与$0$不同。该谱序列为
$$ \dots \to R^nG(H^0(B)) \to H^n(\mathbf{R}G(B)) \to R^{n-1}G(H^1(B)) \xrightarrow{d_2} R^{n+1}G(H^0(B)) \to \dots $$
3. $B$是$\mathbb{Z}/2$在次数$0$处的群。因此$E_2^{a,0} = \operatorname{Ext}^a(\mathbb{Z}/2, \mathbb{Z}/2)$，当$a = 0$和$a = 1$时它等于$\mathbb{Z}/2$，其他各项都是$0$。这些也是群$H^a(\mathbf{R}G(\mathbb{Z}/2))$。
:::

::: answer chk:tdrf-hom-tensor
1. 它是在次数$0$和$1$处为$\mathbb{Z}/6 \xrightarrow{-4} \mathbb{Z}/6$的复形。核和余核的阶为$2$，因此它是$\mathbb{Z}/2 \oplus \mathbb{Z}/2[-1]$。
2. 把$P = (\mathbb{Z} \xrightarrow{n} \mathbb{Z})$放在次数$-1$和$0$处，复形$P \otimes C$就是带有微分$d(a, b) = (-da, na + db)$的$C[1] \oplus C$。它是$n\colon C \to C$的锥。
3. 于是$|m| = 0$，并且没有符号。
:::

::: answer chk:tdrf-duality
1. $(P[1])^\vee \cong P^\vee[-1]$.
2. 使用@eq:tdrf-evaluation。函子$P^\vee \otimes_R -$保持直和。
3. $R$是内射$R$-模（@thm:injf-baer），因此它的对偶在次数$0$处为$\operatorname{Hom}_R(\mathbb{Z}/2, R) \cong \mathbb{Z}/2$。映射$\operatorname{ev}$是模的同构。该复形不是完美复形。所有映射都是乘以$2$的自由分解给出$\operatorname{Tor}_n^R(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2$，对所有$n \geq 0$成立；而对完美复形，这些群在$n$很大时为$0$。
:::

::: answer chk:tdrf-sheaves
1. 函子$i_\ast$是正合的，因此$\mathbf{R}i_\ast = i_\ast$。于是@eq:tdrf-leray说明$H^n(X, i_\ast\mathcal{F}) \cong H^n(Z, \mathcal{F})$。
2. 不能。如果它能提升，$H^1(S^1, p_\ast\mathbb{Z}) = \mathbb{Z}$就会等于$\mathbb{Z} \oplus \mathbb{Z}/2$。
3. 左边是$\operatorname{Hom}(\mathbb{Z}[-n], \mathcal{F}) = H^n(X, \mathcal{F})$，因为$f^{-1}\mathbb{Z} = \mathbb{Z}$。右边是$H^n(Y, \mathbf{R}f_\ast\mathcal{F})$。这是同构@eq:tdrf-leray。
:::

::: answer chk:tdrf-tilting
1. 是的，用分解$R$和序列$0 \to R \to R \to 0$。自同态是$x \mapsto xs$，所以$S = R$。
2. 序列$0 \to P_1 \to P_2 \to [2, 2] \to 0$不分裂。因此$\operatorname{Ext}^1_R([2, 2], [1, 1]) \neq 0$，条件2不成立。
3. 它是具有维度$(1, 1, 0)$的模。由于$P_3$是$T$的直接和项，$\Phi(P_3)$是$\Phi(T) = S$的直接和项，因此它是投射模。
:::

::: answer chk:tdrf-beyond
1. 设$\varepsilon'$为复合$\mathbb{Z} \oplus \mathbb{Z}[1] \to \mathbb{Z} \xrightarrow{\varepsilon} \mathbb{Z}[1] \to \mathbb{Z} \oplus \mathbb{Z}[1]$。取$1$和$1 + \varepsilon'$。
2. 次数为$0$且满足$d(f) = 0$的态射$f$。两个这样的态射之差为$d(s)$时，它们表示同一个态射。
3. $\mathbb{Z}[1]$不是层。态射$\mathbb{Z} \to \mathbb{Z}[1]$是$H^1$中的类，而在小集合上这样的类是$0$。
:::

## 练习题

::: solution exr:tdrf-integers
复形$\mathbb{Z}$只在次数$0$有项，它是有界自由的，因此是K-投射的。由@prop:tdrf-rhom，我们可以用$\operatorname{Hom}^\bullet(\mathbb{Z}, C)$来计算。映射$f \mapsto f(1)$把它在次数$n$的项与$C^n$对应起来。它的微分为$f \mapsto d_C f$，因为$\mathbb{Z}$的微分为$0$。所以该复形是$C$。
:::

::: solution exr:tdrf-coprime
用$\mathbb{Z}/2$的分解$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$，两个复形都是$\mathbb{Z}/3 \to \mathbb{Z}/3$，其映射分别为$2$和$-2$。这些映射是同构，因此两个复形都是无环的。
:::

::: solution exr:tdrf-exact
条件1在$L = A$时成立。函子$F$是正合的，因此$H^n(F(L)) = F(H^n(L))$，且对每个无环的$L$，$F(L)$是无环的。这就是条件2。由@thm:tdrf-existence取$s = 1$得$\mathbf{R}F(A) = F(A)$，即在每个次数上$F$，并且$\eta = 1$。
:::

::: solution exr:tdrf-dual-free
$R$是K-投射的，因此它的对偶在次数$0$处为$\operatorname{Hom}_R(R^n, R)$。同态$\xi$由值$\xi(e_1), \dots, \xi(e_n)$确定，而$r$在右侧乘这些值。因此对偶是右模$R^n$。对$Re$，映射$\xi \mapsto \xi(e)$是到右模$eR$的同构，因为$\xi(e) = \xi(ee) = e\xi(e)$，且$eR$的每个元素$y$给出$\xi(x) = xy$。
:::

::: solution exr:tdrf-rational
$\mathbb{Q}$是平坦的，所以$\mathbb{Q} \otimes -$是正合的，由@exr:tdrf-exact可知它的导出函子就是$\mathbb{Q} \otimes C$。由@eq:tdrf-balance可知，这就是$\mathbb{Q} \otimes^{\mathbf{L}} C$。正合函子的上同调是$\mathbb{Q} \otimes H^i(C)$。该映射是$\mathsf{D}(\mathbb{Z})$中的同构，当且仅当所有映射$H^i(C) \to \mathbb{Q} \otimes H^i(C)$都是双射。这说明所有群$H^i(C)$都是$\mathbb{Q}$上的向量空间。
:::

::: solution exr:tdrf-profinite
使用$\mathbb{Z}$的内射分解$\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$。我们有$\operatorname{Hom}(\mathbb{Q}/\mathbb{Z}, \mathbb{Q}) = 0$，因为$\mathbb{Q}/\mathbb{Z}$的所有元素都是有限阶的。因此该复形在次数$1$处为$\operatorname{Hom}(\mathbb{Q}/\mathbb{Z}, \mathbb{Q}/\mathbb{Z})$。$\mathbb{Q}/\mathbb{Z}$是它的子群$C_n$的并，其中每个元素$x$满足$nx = 0$，而$C_n$是阶为$n$的循环群。自同态把每个$C_n$映到自身，并且在它上面是乘以某个$a_n \in \mathbb{Z}/n$。对$m \mid n$下的$C_m \subset C_n$，条件是$a_n$映到$a_m$。因此自同态就是极限$\widehat{\mathbb{Z}}$。
:::

::: solution exr:tdrf-adjoint-check
用分解$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$得到$\mathbf{L}F(\mathbb{Z}/2) = \mathbb{Z}/2 \oplus \mathbb{Z}/2[1]$和$\mathbf{R}G(\mathbb{Z}/2) = \mathbb{Z}/2 \oplus \mathbb{Z}/2[-1]$。令$E^n = \operatorname{Hom}_{\mathsf{D}(\mathbb{Z})}(\mathbb{Z}/2, \mathbb{Z}/2[n])$。当$n = 0$和$n = 1$时它是$\mathbb{Z}/2$，其他情形为$0$。对$B = \mathbb{Z}/2$，左边是$E^0 \oplus E^{-1} = \mathbb{Z}/2$，右边也是$E^0 \oplus E^{-1}$。对$B = \mathbb{Z}/2[1]$，两边都是$E^1 \oplus E^0$，阶为$4$。
:::

::: solution exr:tdrf-base-change
*第一部分.* 在@thm:tdrf-adjunction中，把$M$看作$S$，作为$(S, R)$-双模。由于$S$对自身是自由的，作为$R$-模复形，$\mathbf{R}\operatorname{Hom}_S(S, P) = \operatorname{Hom}^\bullet_S(S, P)$等于$P$。对有限生成投射模$P^i$，$S$-模$S \otimes_R P^i$也是有限生成且投射的。因此完美复形映到完美复形。

*第二部分.* 设 $Q \to A$ 是满足条件$Q$在$R$上为 K-投射的准同构。对于$S$-模的无环复形$X$，$\operatorname{Hom}^\bullet_S(S \otimes_R Q, X) = \operatorname{Hom}^\bullet_R(Q, X)$ 是无环的。因此$S \otimes_R Q$在$S$上是 K-投射的。因此左边是$M \otimes_S (S \otimes_R Q) = M \otimes_R Q$，也就是右边。

*第三部分.* 设$E \to N$是满足条件$E$在$S$上为 K-投射的准同构，设$Q \to E$是满足条件$Q$在$R$上为 K-投射的准同构。右边是$S' \otimes_S E = R' \otimes_R E$，左边是$R' \otimes_R Q$。因此存在一个$R'$-线性映射$R' \otimes_R Q \to R' \otimes_R E$，我们证明它是准同构。设$L \to R'$是$R$-模$R'$的自由分解。在下方交换图中
$$ \begin{array}{ccc} L \otimes_R Q & \to & L \otimes_R E \\ \downarrow & & \downarrow \\ R' \otimes_R Q & \to & R' \otimes_R E \end{array} $$
上方的映射和左侧的映射都是准同构，因为$L$和$Q$是 K-投射的（@lem:tdrf-flat）。右侧的映射是$(L \otimes_R S) \otimes_S E \to S' \otimes_S E$。复形$L \otimes_R S$的上同调是$\operatorname{Tor}^R_i(R', S)$，所以根据假设$L \otimes_R S \to S'$是准同构。$E$在$S$上是 K-投射的，因此右侧的映射也是准同构。所以下方的映射也是准同构。
:::

::: solution exr:tdrf-progenerator
$R^n$是有限秩自由模，因此条件1和条件2成立。第一个包含关系给出正合列$0 \to R \to R^n \to R^{n-1} \to 0$，且$R^{n-1}$是$R^n$的直和项。这就是条件3。把$R^n$的元素写成行。自同态是映射$x \mapsto xs$，它可以由$n \times n$中的矩阵$s$给出，而$S = \operatorname{End}(R^n)^{\mathrm{op}}$是矩阵环$\mathrm{M}_n(R)$。由于$R^n$是投射模，$\Phi(X) = \operatorname{Hom}^\bullet_R(R^n, X) = X^n$，其中各列的元素属于$X$。这就是在每一度上应用的 Morita 等价。
:::

::: solution exr:tdrf-k0
等价保持直和，因此它把紧对象映为紧对象。由@thm:dcat-perfect可知，这些紧对象就是完美复形。所以它限制为完美复形的三角范畴之间的等价，并且这些范畴具有同构的群$K_0$。

设$R$是一个有限维代数，它有$n$个单模。它有$n$个不可分解投射模$P_1, \dots, P_n$，每个有限生成投射模都是它们的直和，且重数唯一。对于由这些模构成的有界复形$X$，令$\chi(X) \in \mathbb{Z}^n$为各项$X^i$的重数的交错和。可缩复形是复形$P \xrightarrow{1} P$的直和，所以$\chi$在它上面等于$0$。若$f\colon X \to Y$是同伦等价，其锥是可缩的，因此$\chi(X) = \chi(Y)$。同样地，$\chi$在锥的三角中是可加的。所以$\chi$是从$K_0$到$\mathbb{Z}^n$的同态，并且把$[P_i]$映到基向量$i$。类$[P_i]$生成$K_0$，因为有界复形可由其各项通过锥构造出来。所以$\chi$是同构。
:::

::: solution exr:tdrf-center
设$E = \operatorname{End}_R(T)$，于是一个左$E$-模就是右$S$-模。对于$\operatorname{add} T$中的$T'$，$E$-模$\operatorname{Hom}_R(T', T)$是有限生成投射的，因为这对$T' = T$成立。自然映射
$$ T' \to \operatorname{Hom}_E(\operatorname{Hom}_R(T', T), T), \qquad x \mapsto (f \mapsto f(x)) $$
当$T' = T$时是同构，因此对所有$\operatorname{add} T$中的$T'$都是同构。

条件3的序列中的所有模，以及它们的核$Z$，都满足$i > 0$时有$\operatorname{Ext}^i_R(Z, T) = 0$。这从右到左推出。所以$\operatorname{Hom}_R(-, T)$保持序列正合。特别地，$\operatorname{Hom}_R(T^1, T) \to \operatorname{Hom}_R(T^0, T) \to T \to 0$正合，其中$T = \operatorname{Hom}_R(R, T)$。现在应用$\operatorname{Hom}_E(-, T)$。这给出正合列$0 \to \operatorname{Hom}_E(T, T) \to T^0 \to T^1$。$T^0 \to T^1$的核是$R$。所以$T$的每个$E$-线性自同态都恰好对唯一的$r \in R$是$x \mapsto rx$。

$T$的关于$R$和$S$都是线性的自同态构成环$C$。它们是满足$R$的映射$x \mapsto rx$，所以$C$是$R$的中心。它们也是$E$中与$E$交换的元素，所以$C$是$E$的中心，而这也是$S$的中心。
:::

::: solution exr:tdrf-five
序列$0 \to P_{i-1} \to P_j \to [i, j] \to 0$给出$\operatorname{Ext}^1_R([i, j], X) = \operatorname{coker}(X_j \to X_{i-1})$。对于$X = [i', j']$，它不等于$0$当且仅当$i' \leq i - 1 \leq j'$且$X_j = 0$。第二个条件说明$j' < j$，因为$i' \leq j$成立。

所以仅对以下数对$(M, N)$有$\operatorname{Ext}^1_R(M, N) \neq 0$：

- $M = [2, 2]$ 和 $N = [1, 1]$；
- $M = [2, 3]$ 和 $N = [1, 1]$ 或 $[1, 2]$；
- $M = [3, 3]$ 和 $N = [1, 2]$ 或 $[2, 2]$。

模$[1, 3]$不在任何数对中。对于其余五个模，十个数对中还剩五个，它们构成一个五边形：$[1, 1]$、$[1, 2]$、$[2, 2]$、$[2, 3]$、$[3, 3]$，再回到$[1, 1]$。所以，满足条件2的不同模的直和至多有三个直和项。由@exr:tdrf-k0可知，倾斜模需要三个直和项，因为$S$的单模个数等于$T$的不同直和项的个数。所以$T$是$[1, 3]$与五边形中两个邻项组成的。所有五个直和都满足条件3，这由下面针对$R$中不在$T$里的直和项给出的序列可知。$\operatorname{Hom}_R([i, j], [i', j'])$的维数是：当$i \leq i' \leq j \leq j'$时为$1$，否则为$0$。

| 邻项 | 序列 | $\operatorname{End}_R(T)$ |
|---|---|---|
| $[1,1]$, $[1,2]$ | 无 | 维数$6$，有一行含非零复合 |
| $[1,2]$, $[2,2]$ | $[1,1] \to [1,2] \to [2,2]$ | 维数$5$，有两条从$[1,2]$出发的箭头 |
| $[2,2]$, $[2,3]$ | $[1,1] \to [1,3] \to [2,3]$ 和 $[1,2] \to [1,3] \oplus [2,2] \to [2,3]$ | 维数$5$，有两条指向$[2,3]$的箭头 |
| $[2,3]$, $[3,3]$ | $[1,1] \to [1,3] \to [2,3]$ 和 $[1,2] \to [1,3] \to [3,3]$ | 维数$6$，有一行含非零复合 |
| $[3,3]$, $[1,1]$ | $[1,2] \to [1,3] \to [3,3]$ | 维数$5$，有一行含复合$0$ |

最后一行是@ex:tdrf-tilting对应的模。
:::

::: solution exr:tdrf-duality-groups
有限生成群可由两个有限秩自由群给出分解，所以它是一个完美复形。由@thm:dcat-hereditary可知，$C$是复形$H^i(C)[-i]$的直和。其中只有有限多个不同于$0$，所以$C$是完美的，并且由@thm:tdrf-perfect-dual得$C \cong C^{\vee\vee}$。

$H[-i]$的对偶是$\mathbf{R}\operatorname{Hom}(H, \mathbb{Z})[i]$。它的上同调在度$-i$处为$\operatorname{Hom}(H, \mathbb{Z})$，在度$1 - i$处为$\operatorname{Ext}^1(H, \mathbb{Z})$。所以在度$n$处，第一个群来自$i = -n$，第二个群来自$i = 1 - n$。
:::

::: solution exr:tdrf-global-dimension
设$\mathcal{F}(R)$是提示中对象$X$的类。对于$P = R$，条件说的是$X$的上同调总维数有限。若这一点成立，则该条件对所有完美$P$都成立，因为$P$可以由$R$经过有限次移位、锥和直和项构造出来。导出等价保持完美复形（@thm:dcat-perfect），所以它把$\mathcal{F}(R)$映到$\mathcal{F}(S)$。

我们断言，$\operatorname{gl.dim} R$有限，当且仅当对所有$\mathcal{F}(R)$中的$X$和$Y$，空间$\operatorname{Hom}_{\mathsf{D}(R)}(X, Y[n])$对所有充分大的$n$都是$0$。第二个条件在等价下不变，所以该断言给出结论。

若$\operatorname{gl.dim} R = d$有限，设$X$和$Y$属于$\mathcal{F}(R)$。通过截断，它们可以由有限个锥从移位后的模构造出来。对于模，当$n > d$时有$\operatorname{Hom}(M, N[n]) = \operatorname{Ext}^n_R(M, N) = 0$。所以该条件成立。反过来，设$X = Y$是单模的直和。则当$n > d$时有$\operatorname{Ext}^n_R(X, X) = 0$，其中存在$d$。每个有限维模$N$都有有限滤过，其各层是单模。所以对所有有限维的$M$和$N$都有$\operatorname{Ext}^{d+1}_R(M, N) = 0$。设$P_\bullet \to M$是由有限生成投射模给出的分解，设$0 \to N \to P_d \to K \to 0$是它在度$d$的部分，其中$K$是$P_{d-1}$中的像（当$d = 0$时在$M$中）。则$\operatorname{Ext}^1_R(K, N) \cong \operatorname{Ext}^{d+1}_R(M, N) = 0$。所以该序列分裂，$K$是投射模，且$\operatorname{pd} M \leq d$。由@thm:exto-cyclic-test可知，整体维数至多为$d$。
:::

::: solution exr:tdrf-broue
设$k$是特征为$2$的代数闭域。群代数在$k$上的单模个数等于奇数阶元素的共轭类个数。

群 $A_4$ 有一个阶为 $4$ 的正规子群 $V$。一个正规的 $2$ 子群在特征为 $2$ 的每个不可约模上作用为 $1$。因此，不可约模就是 $A_4/V$ 的那些，即阶为 $3$ 的循环群的模。共有三个，维数为 $1$。$V$ 在 $A_4$ 中的中心化子是 $V$。在特征为 $2$ 的群代数中，当一个正规的 $2$ 子群包含其中心化子时，只有一个块。

群$A_5$有四个奇数阶元素的共轭类：单位元、阶为$3$的元素，以及两个阶为$5$的共轭类。因此有四个单模。$A_5$同构于$\mathrm{SL}_2(\mathbb{F}_4)$，它们的维数分别为$1$、$2$、$2$和$4$。维数为$4$的那个模是投射的，因为$4$是群阶$60$中$2$的完整幂。所以它单独构成一个块。次数为$3$的普通特征限制到$1 + 2$，所以两个维数为$2$的模都在主块中。这个块有三个单模。

两个块都具有群 $K_0 = \mathbb{Z}^3$，正如 @exr:tdrf-k0 所要求的。对于 $p = 2$ 和这个群，该猜想是一个已知定理。所引用的论文中包含这个猜想以及更多例子。
:::

::: solution exr:tdrf-two-enhancements
$F$ 中每个不同于 $0$ 的齐次元素都是 $at^m$ 与 $a \in K^\times$ 的乘积，因此是可逆的。如同在域上一样，没有线性关系的齐次元素的极大集合构成一组基，因此每个分次模都是自由模。乘以 $t$ 得到 $F[n] \cong F$，因此 $\mathcal{T}$ 是 $K$-向量空间在 $n$ 的周期次数上的分次范畴，且具有有限秩。它是一个阿贝尔范畴，所有短正合序列都分裂。

在三角结构中，设$f\colon X \to Y$。写出$X = \ker f \oplus X'$和$Y = f(X) \oplus Y'$。三角形$f$是三角形$\ker f \to 0$、同构$X' \to f(X)$和$0 \to Y'$之和。由 TR1 和 TR2 可知，这三个部分在移位下都不变。因此，区分三角形的类在每一个三角结构中都是相同的。

在两个增强中，$F$ 的自同态复形是一个微分分次代数，其上同调是分次代数 $F$，因为 $\operatorname{Hom}_{\mathcal{T}}(F, F[m])$ 在次数 $m$ 处是 $F$。两者的区别在于，微分分次代数在其上同调上留下了高阶乘积。在论文的例子中，一个代数没有这样的乘积，另一个代数则有一个由 $n + 2$ 个因子构成的乘积，且无论如何改变选择都无法消除它。为此，$K$ 必须足够大。该论文选取了有理函数域 $K = k(x_1, \dots, x_{n+1})$。
:::

::: solution exr:tdrf-dimensions
程序位于`examples/A10/tdrf`中。在$R$上，所有满足$i \geq 2$的群$\operatorname{Ext}^i$都为$0$。$\operatorname{Hom}$与$\operatorname{Ext}^1$的维数与@exr:tdrf-five相同，因此有$15$对群，其中$\operatorname{Hom} \neq 0$和$5$分别对应$\operatorname{Ext}^1 \neq 0$。对于$T$的直和项$[1, 1]$、$[1, 3]$、$[3, 3]$，所有群$\operatorname{Ext}^1$都是$0$。在$R/ke_{13}$上，程序额外找到$\operatorname{Ext}^2(S_3, S_1) = k$，且在次数$2$中没有其他群。
:::

::: solution exr:tdrf-lean
```lean
import Mathlib

open CategoryTheory

variable {C D H : Type*} [Category C] [Category D] [Category H]

theorem right_derived_unique {F : C ⥤ H} {L : C ⥤ D} (W : MorphismProperty C)
    [L.IsLocalization W] (RF RF' : D ⥤ H) (α : F ⟶ L ⋙ RF) (β : F ⟶ L ⋙ RF')
    [RF.IsRightDerivedFunctor α W] [RF'.IsRightDerivedFunctor β W] :
    Nonempty (RF ≅ RF') :=
  ⟨Functor.rightDerivedUnique RF RF' α β W⟩
```
该类说明：$\alpha$使`RF`成为$F$沿局部化函子`L`的左 Kan 扩张。这个同构由泛性质给出。
:::
