---
title: 答案与解法
---

## 自我检测

::: answer chk:shom-examples
1. $12 - 30 + 20 = 2$的值与立方体和四面体的相同。
2. 次数为$1$的边界就是$a + b - c$的整数倍。链$a + b$不是这样的倍数，所以它不是边界。链$a + b - c$等于$\partial \sigma$，所以它是边界。
3. 秩是 $E - V + 1 = 14 - 10 + 1 = 5$。
:::

::: answer chk:shom-chain-complex
1. $\partial_2$是单射，所以$H_2 = 0$。$C_1$中的元素都是闭链，边界为$3 \mathbb{Z} \oplus 0$，因此$H_1 \cong \mathbb{Z}/3 \oplus \mathbb{Z}$。由于$\partial_1 = 0$，所以$H_0 = \mathbb{Z}$。
2. 对每个闭链$z$，有$f_*[z] = [f(z)] = [0] = 0$。这里$f = f' = 0$，并且对$s = 0$有$\partial s + s \partial = 0 = f' - f$。
3. $b_0 = 4 - 3 = 1$、$b_1 = 6 - 3 - 3 = 0$和$b_2 = 4 - 3 = 1$，无扭量。所以$H_0 \cong \mathbb{Z}$、$H_1 = 0$和$H_2 \cong \mathbb{Z}$。这些是四面体边界的计数，如@ex:shom-tetrahedron所示。
:::

::: answer chk:shom-simplicial
1. $\partial [v_0, v_1, v_2, v_3] = [v_1, v_2, v_3] - [v_0, v_2, v_3] + [v_0, v_1, v_3] - [v_0, v_1, v_2]$。这个和的边界有十二项。边$[v_i, v_j]$出现在包含它的两个三角形中，符号各出现一次。例如，$[v_2, v_3]$在$\partial [v_1, v_2, v_3]$中以$+$出现，在$-\partial [v_0, v_2, v_3]$中以$-$出现。所以该和为$0$。
2. 取两个具有相同三个面的三角形$[v_0, v_1, v_2]$，沿边界粘合。这需要$3$个顶点和$3$条边。任何由两个三角形组成的结构都不需要更少：每条边落在两个三角形的侧边上，所以$2E = 3F = 6$，再由$\chi(S^2) = 2$得到$V = 3$。
3. 边界是$m \, \partial \sigma + n \, \partial \tau = (n - m)(a - b) + (m + n) c$。要使$c$成立，需要$n = m$和$m + n = 1$，但这两个方程没有整数解。要得到$2 c$，取$m = n = 1$：$\partial (\sigma + \tau) = 2c$。
:::

::: answer chk:shom-singular
1. 每个面$\sigma \circ \delta_i$都是$x$处的常值$1$-单形$c_x$，所以$\partial \sigma = c_x - c_x + c_x = c_x$。
2. 路径连通分支是$[1, 2]$、$\{ 0 \}$以及每个单独的点$1/n$（$n \ge 2$）。空间中的路径无法离开形如$1/n$的点，因为这些点是孤立的。从$0$出发的路径是常值路径：其像是连通的且包含$0$，而任何包含$0$和另一点的连通集都包含一个完整的区间。所以由@thm:shom-h0，$H_0$是秩为$\aleph_0$的自由阿贝尔群。
3. $H_0(X) \cong \mathbb{Z}^2$，所以 $\tilde{H}_0(X) \cong \mathbb{Z}$。
:::

::: answer chk:shom-invariance
1. 点$x$是取值$x$的奇异$0$-单形$\Delta^0 \to X$。于是$P x$是从$f(x)$到$g(x)$的路径$t \mapsto F(x, t)$，且$\partial P x = g(x) - f(x)$。
2. 取$G = F \circ (\sigma \times \mathrm{id})$，由@eq:shom-prism得$P \sigma = G \circ [v_0, w_0, w_1] - G \circ [v_0, v_1, w_1]$。这两个三角形沿从$v_0$到$w_1$的对角线剖分正方形$\Delta^1 \times I$。
3. 以圆为底的锥是可缩的，所以它的同调与一点相同：$H_0 \cong \mathbb{Z}$，且对$n \ge 1$有$H_n = 0$。
:::

::: answer chk:shom-hurewicz
1. 第三部分给出了$(f \cdot g) \cdot k \sim (f \cdot g) + k$和$f \cdot g \sim f + g$，所以得到$(f \cdot g) \cdot k \sim f + g + k$。
2. $h(a b a^{-1} b^{-1}) = [a] + [b] - [a] - [b] = 0$，并且$h(a^2 b^{-1}) = 2 [a] - [b]$。
3. 透镜空间$L(7, r)$，其中任意$r$都与$7$互素。
:::

::: answer chk:shom-comparison
1. 由@eq:shom-euler，欧拉示性数为$V - E = b_0 - b_1$；由@thm:shom-h0，欧拉示性数为$b_0 = k$。所以$b_1 = E - V + k$，且对$n \ge 2$有$b_n = 0$。
2. 这个复形有一个顶点，因此它是连通的且$b_0 = 1$。然后$1 - 3 + 2 = 0 = 1 - 1 + b_2$，所以$b_2 = 0$。
3. 表格给出：$S^2$的$(b_0, b_1, b_2) = (1, 0, 1)$，$T^2$的$(1, 2, 1)$，$\mathbb{R}P^2$的$(1, 0, 0)$带挠$\mathbb{Z}/2$，以及$K$的$(1, 1, 0)$带挠$\mathbb{Z}/2$。它们两两不同。
:::

## 练习题

::: solution exr:shom-dd-triangle
1. $\partial [0, 1, 2] = [1, 2] - [0, 2] + [0, 1]$。于是$\partial \partial [0, 1, 2] = (2 - 1) - (2 - 0) + (1 - 0)$。顶点$0$以$+0$和$-0$出现，顶点$1$以$-1$和$+1$出现，顶点$2$以$+2$和$-2$出现。所以和为$0$。
2. $D_1$是@ex:shom-triangle的矩阵，$D_2$是在基$[0, 1]$、$[0, 2]$、$[1, 2]$下的列向量$(1, -1, 1)$。$D_1$的三行分别给出$-1 + 1 + 0 = 0$、$1 + 0 - 1 = 0$和$0 - 1 + 1 = 0$，因此$D_1 D_2 = 0$。
3. $c = (3, 3, 1)$、$r_1 = 2$和$r_2 = 1$，且所有不变因子都是$1$。因此$b_0 = 3 - 2 = 1$、$b_1 = 3 - 2 - 1 = 0$和$b_2 = 1 - 1 = 0$。同调是$\mathbb{Z}$、$0$、$0$。该空间是一个三角形，它是凸的，因此是可收缩的。由@thm:shom-simplicial-singular和@cor:shom-contractible可知，它的同调相当于一个点的同调。
:::

::: solution exr:shom-three-points
1. $\Delta^n$是路径连通的，因此其在映射到$X$下的像是一个点。所以恰好有三个奇异$n$-单纯形，即取值为$p$、$q$和$r$的常值映射。每个常值单纯形的每个面都是取相同值的常值映射。所以$C(X) = C(\{ p \}) \oplus C(\{ q \}) \oplus C(\{ r \})$作为链复形。
2. 由@thm:shom-point及第1部分，$H_0(X) \cong \mathbb{Z}^3$，且对$n \ge 1$有$H_n(X) = 0$。于是$\tilde{H}_0(X) \cong \mathbb{Z}^2$，且对$n \ge 1$有$\tilde{H}_n(X) = 0$。
3. $\mathbb{Q}$中的路径具有连通的像。$\mathbb{Q}$中包含两个点$x < y$的连通子集必含它们之间的一个无理数。因此每条路径都是常值路径，路径连通分支就是各个点。由@thm:shom-h0可知，$H_0(\mathbb{Q})$是可数集$\mathbb{Q}$上的自由阿贝尔群。
:::

::: solution exr:shom-triangle-boundary
1. $c = (3, 3)$和$D_1$是@ex:shom-triangle的矩阵，具有$r_1 = 2$和不变因子$1$、$1$。因此$H_0 \cong \mathbb{Z}$和$H_1 \cong \mathbb{Z}^{3 - 2} = \mathbb{Z}$由$[0, 1] + [1, 2] - [0, 2]$生成。
2. 一个顶点$v$和一条边$e$，且$\partial e = v - v = 0$。所以$H_0 = \mathbb{Z} v$和$H_1 = \mathbb{Z} e$。
3. 对两条边$e$和$f$，有$\partial e = \partial f = w - u$。则$r_1 = 1$，所以$H_0 \cong \mathbb{Z}$，循环是$e - f$的倍数。所以$H_1 = \mathbb{Z} (e - f)$。三种情形下结果都是$H_0 \cong H_1 \cong \mathbb{Z}$，正如@thm:shom-simplicial-singular所预言的。
:::

::: solution exr:shom-euler-count
二十面体给出$12 - 30 + 20 = 2$。它是$S^2$的三角剖分，具有$b_0 = b_2 = 1$和$b_1 = 0$，因此@eq:shom-euler给出$1 - 0 + 1 = 2$。

对圆柱面，把顶点$0$、$1$、$2$放在下圆周上，把$3$、$4$、$5$放在上圆周上。取三角形$\{0, 1, 3\}$、$\{1, 3, 4\}$、$\{1, 2, 4\}$、$\{2, 4, 5\}$、$\{0, 2, 5\}$和$\{0, 3, 5\}$。边是两个圆周的$6$条边和$6$条斜边，所以$E = 12$。则$V - E + F = 6 - 12 + 6 = 0$。圆柱面同伦等价于$S^1$，且$b_0 = b_1 = 1$，及$1 - 1 = 0$。
:::

::: solution exr:shom-lean-triangle
乘积是一个整数构成的$3 \times 1$矩阵，因此可以计算每个元素。策略`decide`计算三个元素，并验证每个元素都是$0$。

```lean
import Mathlib.LinearAlgebra.Matrix.Notation

def d1 : Matrix (Fin 3) (Fin 3) ℤ := !![-1, -1, 0; 1, 0, -1; 0, 1, 1]

def d2 : Matrix (Fin 3) (Fin 1) ℤ := !![1; -1; 1]

example : d1 * d2 = 0 := by
  decide
```

不使用`decide`的证明逐项处理各个元素：`ext i j; fin_cases i <;> fin_cases j <;> rfl`。
:::

::: solution exr:shom-wedge
1. $\partial a = \partial b = v - v = 0$，所以$H_0 = \mathbb{Z} v$和$H_1 = \mathbb{Z} a \oplus \mathbb{Z} b \cong \mathbb{Z}^2$。所有高阶群都是$0$。
2. 一个单纯复形中的圆至少需要$3$个顶点。取两个三角形边界$\{0, 1, 2\}$和$\{0, 3, 4\}$，它们共享顶点$0$。则$c = (5, 6)$且图是连通的，所以$r_1 = 4$。因此$H_0 \cong \mathbb{Z}$和$H_1 \cong \mathbb{Z}^{6 - 4} = \mathbb{Z}^2$。
3. 由@prop:svk-wedge，$\pi_1$在$a$和$b$上是自由的，其阿贝尔化为$\mathbb{Z}^2$，如前所述。$h$的核就是换位子子群。它由这样的词组成：$a$的指数之和为$0$，且$b$的指数之和为$0$，例如$a b a^{-1} b^{-1}$和$a^2 b a^{-2} b^{-1}$。
:::

::: solution exr:shom-klein-again
1. 记四个角点为$P_0 = (0, 0)$、$P_1 = (1, 0)$、$P_2 = (1, 1)$和$P_3 = (0, 1)$。逆时针读单词$a a b b$，它使$a$从$P_0$到$P_1$，并从$P_1$到$P_2$，也使$b$从$P_2$到$P_3$，并从$P_3$到$P_0$。沿$P_0 P_2$剪开。三角形$P_0 P_2 P_3$的箭头为$P_2 \to P_3 \to P_0$。若对角线从$P_0$指向$P_2$，则三个箭头首尾相接，形成<-循环。若对角线从$P_2$指向$P_0$，则三角形$P_0 P_1 P_2$上的循环是$P_0 \to P_1 \to P_2 \to P_0$。另一条对角线同样不行。以中心$O$为顶点，取四个三角形$T_0 = [P_0, P_1, O]$、$T_1 = [P_1, P_2, O]$、$T_2 = [P_2, P_3, O]$和$T_3 = [P_3, P_0, O]$。四个角点合并为一个顶点$v$，辐条是四条边$e_0, \ldots, e_3$，都从$v$到$O$。每个三角形的定向与其边上的箭头一致，所以这是一个 Delta 复形。
2. 各个面给出$\partial T_0 = e_1 - e_0 + a$、$\partial T_1 = e_2 - e_1 + a$、$\partial T_2 = e_3 - e_2 + b$和$\partial T_3 = e_0 - e_3 + b$。也给出$\partial e_i = O - v$和$\partial a = \partial b = 0$。因此得到$r_1 = 1$和$H_0 \cong \mathbb{Z}$。如果$\sum m_i T_i$是一个循环，则$a$和$e_1$的系数给出$m_0 + m_1 = 0$和$m_0 = m_1$，所以得到$m_0 = m_1 = 0$，然后得到$m_2 = m_3 = 0$。因此得到$H_2 = 0$和$r_2 = 4$，以及$b_1 = 6 - 1 - 4 = 1$。循环具有基底$a$、$b$、$e_1 - e_0$、$e_2 - e_1$、$e_3 - e_2$。前三个边界将最后三个基向量表示为$-a$、$-a$和$-b$。第四个则变为$2a + 2b = 0$。所以得到$H_1 \cong \langle a, b \mid 2(a + b) \rangle \cong \mathbb{Z} \oplus \mathbb{Z}/2$，如@prop:shom-klein所示。
3. 循环$a + b$的阶为$2$：它先沿底边、再沿顶边，是$v$处的两个环路。它的二倍是$\partial (T_0 + T_1 + T_2 + T_3)$。
:::

::: solution exr:shom-chain-homotopic
1. $f \simeq f$由$s = 0$得出。若$s$推出$f \simeq f'$，则$-s$推出$f' \simeq f$。若$s$推出$f \simeq f'$且$s'$推出$f' \simeq f''$，则$\partial (s + s') + (s + s') \partial = (f' - f) + (f'' - f') = f'' - f$。
2. 由于$g \partial = \partial g$，我们得到$\partial (g s) + (g s) \partial = g (\partial s + s \partial) = g f' - g f$。
3. 从$0$到恒等映射的同伦是一个映射$s_0 \colon C_0 \to C_1$，$s_0(1) = k$。在度$0$时，它会给出$\partial_1 s_0 (1) = 2k = 1$，这没有整数解。因此不存在这样的同伦。由于$\partial_1$是单射，故$H_1(C) = 0$，且两个映射在其上诱导出$0$。但$H_0(C) = \mathbb{Z}/2$，其中恒等映射诱导出恒等映射，而$0$诱导出$0$。这与@prop:shom-chain-homotopy一致。
:::

::: solution exr:shom-reduced-point
1. 每一个$C_n$都是$\mathbb{Z}$，以常数单纯形为生成元，适用于$n \ge -1$。映射$\partial_n$是$\sum_{i=0}^{n} (-1)^i$，当$n$为奇数时是$0$，当$n \ge 2$为偶数时是$1$，而$\partial_0 = \varepsilon$是恒等映射。因此，复形是$\cdots \xrightarrow{1} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{1} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{1} \mathbb{Z} \to 0$。在每个位置上，两个映射中有一个是同构，另一个是$0$。所以核等于像处处成立，复形是精确的。
2. 对$n \ge 1$，两个复形在次数$n - 1$、$n$和$n + 1$上一致，所以$\tilde{H}_n(X) = H_n(X)$。又有$H_0(X) \cong \tilde{H}_0(X) \oplus \mathbb{Z}$，且$\tilde{H}_{-1}(X) = 0$，因为对$X \ne \emptyset$，$\varepsilon$是满射。所以所有约化群为零，当且仅当$H_0(X) \cong \mathbb{Z}$，且对$n \ge 1$有$H_n(X) = 0$。由@thm:shom-h0，$H_0(X) \cong \mathbb{Z}$意味着$X$有一个路径连通分支。
3. 设$i$是$\{ x_0 \}$的包含映射，$r$是常值映射，因此$r \circ i$是恒等映射。则$C(X) = \operatorname{im} i_\sharp \oplus \ker r_\sharp$作为链复形，且$C(X) / C(\{ x_0 \}) \cong \ker r_\sharp$。其上同调是$r_* \colon H_n(X) \to H_n(\{ x_0 \})$的核。对于$n \ge 1$，目标是$0$，其核为$H_n(X) = \tilde{H}_n(X)$。对于$n = 0$，映射$r_*$将每个类$[x]$映射到$1$，因此它是$\varepsilon$在$H_0(X)$上诱导的映射。其核为$\ker \varepsilon / B_0(X) = \tilde{H}_0(X)$。
:::

::: solution exr:shom-mobius
1. 角点合并成两个顶点：$v = (0, 0) = (1, 1)$和$w = (1, 0) = (0, 1)$。设$b$是从$v$到$w$的左边，它与从$(1, 1)$到$(1, 0)$的右边粘合。设$e$是从$v$到$w$的底边，$f$是从$w$到$v$的顶边，$c$是从$(0, 0)$到$(1, 1)$的对角线，它是$v$处的环。三角形$\sigma = [(0, 0), (1, 1), (1, 0)]$和$\tau = [(0, 0), (0, 1), (1, 1)]$的边与这些箭头一致，所以这是一个 Delta 复形。
2. $\partial b = \partial e = w - v$、$\partial f = v - w$和$\partial c = 0$，所以$H_0 \cong \mathbb{Z}$和$r_1 = 1$。面给出$\partial \sigma = b - e + c$和$\partial \tau = f - c + b$。循环具有基$b - e$、$b + f$、$c$，在此基下有$\partial \sigma = (b - e) + c$和$\partial \tau = (b + f) - c$。这两个向量与$c$构成一个基，所以$H_1 \cong \mathbb{Z}$，由$c$生成。两个边界相互独立，所以$H_2 = 0$。
3. 由@ex:htpy-mobius，带状区域形变收缩到它的中间圆周。所以由@thm:shom-homotopy-invariance和@cor:shom-h1-examples给出$H_1 \cong \mathbb{Z}$，如前所述。带状区域的边界是循环$e + f$，而模去边界后它等于$e + f = (b + c) + (c - b) = 2c$。所以边界同调等价于生成元的两倍。
:::

::: solution exr:shom-dunce-hat
1. 把三角形的顶点命名为$P_0$、$P_1$、$P_2$。单词把$a$从$P_0$指向$P_1$，从$P_1$指向$P_2$，从$P_0$指向$P_2$，因为最后一个字母$a^{-1}$从$P_2$回到$P_0$。三个箭头与顺序$P_0 < P_1 < P_2$一致。因此三角形$T = [P_0, P_1, P_2]$不需要切割，我们得到一个三角复形，包含一个顶点、一条边和一个三角形，且$d_0 T = d_1 T = d_2 T = a$。
2. $\partial a = 0$和$\partial T = a - a + a = a$。所以$H_0 \cong \mathbb{Z}$、$H_1 = \mathbb{Z} a / \mathbb{Z} a = 0$和$H_2 = 0$，因为$\partial (m T) = m a$。
3. @prop:cw-presentation给出$\pi_1 = \langle a \mid a a a^{-1} \rangle = \langle a \mid a \rangle = 1$，所以由@thm:shom-hurewicz得$H_1 = 0$。可缩空间的同调与一个点的同调相同，这与第2部分一致。
:::

::: solution exr:shom-compute-snf
1. 程序输出环面的$\mathbb{Z}$、$\mathbb{Z}^2$、$\mathbb{Z}$，射影平面的$\mathbb{Z}$、$\mathbb{Z}/2$、$0$，以及$4$-单纯形边界的$\mathbb{Z}$、$0$、$0$、$\mathbb{Z}$。测试`TestTriangulations`在`homology_test.go`中检查这些值。
2. 对环面，$D_1$有六个不变因子$1$，$D_2$有十三个。对射影平面，$D_1$有五个因子$1$，$D_2$有九个因子$1$和一个因子$2$。对$4$-单纯形的边界，$c = (5, 10, 10, 5)$，且秩为$4$、$6$、$4$，所有因子都是$1$。环面的欧拉示性数是$7 - 21 + 14 = 0 = 1 - 2 + 1$。射影平面的欧拉示性数是$6 - 15 + 10 = 1 = 1 - 0 + 0$。$4$-单纯形边界的欧拉示性数是$5 - 10 + 10 - 5 = 0 = 1 - 0 + 0 - 1$。
3. 计数变为$c = (7, 21, 13)$，因为每条边还属于另一个三角形。环面上唯一的$2$-圈是所有$14$个三角形带符号之和的倍数，没有非零的圈避开被去掉的三角形。所以$Z_2 = 0$、$b_2 = 0$和$r_2 = 13$。秩$r_1 = 6$保持不变，所以$b_1 = 21 - 6 - 13 = 2$保持不变。环面去掉一个开三角形后同伦等价于两个圆的楔积，并且$\chi = 7 - 21 + 13 = -1 = 1 - 2$。
:::

::: solution exr:shom-prism-proof
1. 设$G = F \circ (\sigma \times \mathrm{id})$，记$[\ldots]$表示$G \circ [\ldots]$。那么$P \sigma = [v_0, w_0, w_1] - [v_0, v_1, w_1]$。它的边界是
$$ \big( [w_0, w_1] - [v_0, w_1] + [v_0, w_0] \big) - \big( [v_1, w_1] - [v_0, w_1] + [v_0, v_1] \big) . $$
对角线$[v_0, w_1]$抵消了。这里$[w_0, w_1] = g \circ \sigma$，且$[v_0, v_1] = f \circ \sigma$。各边为$[v_0, w_0] = P(\sigma(e_0))$和$[v_1, w_1] = P(\sigma(e_1))$，且$P \partial \sigma = [v_1, w_1] - [v_0, w_0]$。总和是$\partial P \sigma + P \partial \sigma = g \circ \sigma - f \circ \sigma$。
2. 现在令$P \sigma = Q_0 - Q_1 + Q_2$，其中$Q_0 = [v_0, w_0, w_1, w_2]$，$Q_1 = [v_0, v_1, w_1, w_2]$，$Q_2 = [v_0, v_1, v_2, w_2]$。$\partial P \sigma$中带有符号的十二个面是
$$ \begin{aligned} & [w_0, w_1, w_2] - [v_0, w_1, w_2] + [v_0, w_0, w_2] - [v_0, w_0, w_1] \\ & - [v_1, w_1, w_2] + [v_0, w_1, w_2] - [v_0, v_1, w_2] + [v_0, v_1, w_1] \\ & + [v_1, v_2, w_2] - [v_0, v_2, w_2] + [v_0, v_1, w_2] - [v_0, v_1, v_2] . \end{aligned} $$
两个内面$[v_0, w_1, w_2]$和$[v_0, v_1, w_2]$相互抵消。对$\sigma$的三条边应用第1部分，
$$ P \partial \sigma = [v_1, w_1, w_2] - [v_1, v_2, w_2] - [v_0, w_0, w_2] + [v_0, v_2, w_2] + [v_0, w_0, w_1] - [v_0, v_1, w_1] . $$
这抵消了棱柱侧面的六个面。剩下的是$[w_0, w_1, w_2] - [v_0, v_1, v_2] = g \circ \sigma - f \circ \sigma$。
3. 设$z$是一个$1$-圈。第1部分线性延拓给出$g_\sharp z - f_\sharp z = \partial P z + P \partial z = \partial P z$。所以$g_*[z] = f_*[z]$在$H_1$中成立。第2部分对$H_2$给出相同的结果。
:::

::: solution exr:shom-hurewicz-proof
1. @thm:shom-hurewicz的证明表明$\Phi$在$B_1(X)$上为零。所以$\Phi$限制在$Z_1(X)$上时通过$Z_1(X) / B_1(X) = H_1(X)$分解。
2. 取$\gamma_{x_0}$为常值。对$x_0$处的圈$f$，有$\bar{\Phi} \bar{h} (q[f]) = \Phi(f) = q[\langle f \rangle] = q[f]$，因为$\langle f \rangle \simeq_p f$。
3. 设$z = \sum_k m_k \sigma_k$是一个圈。那么$\bar{\Phi}[z] = \sum_k m_k \, q[\langle \sigma_k \rangle]$，并且证明$h$是满射时的计算给出$\bar{h} \bar{\Phi} [z] = h \big( \prod_k [\langle \sigma_k \rangle]^{m_k} \big) = [z]$。
4. 设$\gamma'_x$是另外的路径，令$\lambda(x) = q[\gamma'_x \cdot \bar{\gamma}_x]$，这是$x_0$处的圈类。对从$x$到$y$的$\sigma$，有$\gamma'_x \cdot \sigma \cdot \bar{\gamma}'_y \simeq_p (\gamma'_x \cdot \bar{\gamma}_x) \cdot (\gamma_x \cdot \sigma \cdot \bar{\gamma}_y) \cdot (\gamma_y \cdot \bar{\gamma}'_y)$。所以$\Phi'(\sigma) = \Phi(\sigma) + \lambda(x) - \lambda(y)$。把$\lambda$线性延拓到$C_0(X)$。那么$\Phi' = \Phi - \lambda \circ \partial$，并且二者在圈上一致。
:::

::: solution exr:shom-torus-ranks
1. 任意两个$7$个顶点都连成一条边，因为$21 = \binom{7}{2}$。所以$1$-骨架是完全图，它是连通的。于是$b_0 = 1 = 7 - r_1$，因此$r_1 = 6$。
2. 每条边恰好属于两个三角形。在$\partial z$中，一条边的系数是$\pm m \pm m'$，其中$m$和$m'$是它所属两个三角形的系数。所以圈有$m' = \pm m$。顶点$0$处的六个三角形是$\{0, 1, 3\}$、$\{0, 2, 3\}$、$\{0, 2, 6\}$、$\{0, 4, 6\}$、$\{0, 4, 5\}$和$\{0, 1, 5\}$。按这个循环顺序，每个三角形都与下一个共享一条边。映射$i \mapsto i + 1$对每个顶点给出相同的结论。一条边在两个端点处各属于一个三角形，且$1$-骨架由第1部分知是连通的。所以任意两个三角形都由一条共享边的三角形链相连。所以一个圈由一个系数决定，且$Z_2$的秩至多为$1$。秩为$1$，因为由@thm:shom-simplicial-singular和@prop:shom-torus得$H^\Delta_2 \cong H_2(T^2) \cong \mathbb{Z}$。所以$r_2 = 14 - 1 = 13$。
3. $b_1 = 21 - 6 - 13 = 2$。由@thm:shom-simplicial-singular和@cor:shom-h1-examples得$H^\Delta_1 \cong H_1(T^2) \cong \mathbb{Z}^2$，它没有扭元。所以$D_2$的所有不变因子都是$1$。
:::

::: solution exr:shom-genus-two
1. 把顶点命名为$P_0, \ldots, P_7$。所有顶点都是同一个顶点。对$i = 2, \ldots, 6$，沿从$P_0$到$P_i$的对角线$u_i$剪开，并让每条对角线背离$P_0$。顶点$P_0$处的两边是$a_1$，从$P_0$到$P_1$，和$b_2$，从$P_0$到$P_7$，它们也背离$P_0$。所以在每个三角形$P_0 P_i P_{i+1}$中，顶点$P_0$排在最前。对着的那条边决定另外两个顶点的顺序。这给出一个三角复形，有$1$个顶点、$4 + 5 = 9$条边和$6$个三角形。
2. 令$u_1 = a_1$，并令$u_7 = b_2$。对$i = 1, \ldots, 6$，设$\ell_i$是边$P_i P_{i+1}$上的字母，$\eta_i = \pm 1$是它的指数。设$T_i$是$P_0 P_i P_{i+1}$上的三角形，令$y_i = \eta_i T_i$。那么$\partial y_i = \eta_i \ell_i + u_i - u_{i+1}$，所以
$$ \partial y_1 = a_1 + b_1 - u_2 , \quad \partial y_2 = u_2 - a_1 - u_3 , \quad \partial y_3 = u_3 - b_1 - u_4 , $$
$$ \partial y_4 = u_4 + a_2 - u_5 , \quad \partial y_5 = u_5 + b_2 - u_6 , \quad \partial y_6 = u_6 - a_2 - b_2 . $$
所有边都是圈。前五个关系把$u_2, \ldots, u_6$用$a_1$、$b_1$、$a_2$、$b_2$表示出来，于是第六个关系已经成立。因此$H_1 \cong \mathbb{Z}^4$，基为$a_1, b_1, a_2, b_2$，且$r_2 = 5$。和$y_1 + \cdots + y_6$的边界是$0$，所以$H_2 \cong \mathbb{Z}^{6 - 5} = \mathbb{Z}$。另外，$H_0 \cong \mathbb{Z}$。
3. $\chi = 1 - 9 + 6 = -2 = 1 - 4 + 1$，对$g = 2$来说就是$2 - 2g$，如表所示。
:::

::: solution exr:shom-poincare1900
1. 把$D_n = U \operatorname{diag}(d_1, \ldots, d_{r_n}, 0, \ldots) V$写成$D_n$的不变因子$d_i$的形式，其中$U$和$V$是幺模矩阵。它们的行列式是$\pm 1$，所以在模$p$下仍可逆。所以$D_n$在$\mathbb{Z}/p$上的秩是不被$p$整除的$d_i$的个数。由@thm:shom-snf-homology，$D_n$中满足$d_i > 1$的因子是$H_{n-1}$的挠系数。所以这个秩是$r_n - t_{n-1}(p)$。于是$b_n^{(p)} = c_n - (r_n - t_{n-1}(p)) - (r_{n+1} - t_n(p)) = b_n + t_n(p) + t_{n-1}(p)$。
2. $\mathbb{R}P^2$有$b = (1, 0, 0)$，以及在$H_1$中的挠元$\mathbb{Z}/2$。所以$b^{(2)} = (1, 1, 1)$和$b^{(3)} = (1, 0, 0)$。克莱因瓶有$b = (1, 1, 0)$，以及在$H_1$中的挠元$\mathbb{Z}/2$。所以$b^{(2)} = (1, 2, 1)$和$b^{(3)} = (1, 1, 0)$。
3. $\sum_n (-1)^n (t_n(p) + t_{n-1}(p)) = 0$，因为每个$t_n(p)$都以相反的符号出现两次。
4. 对素数$2$：$b_1^{(2)}(\mathbb{R}P^2) = 1$，而一个点是$b_1^{(2)} = 0$。
:::

::: solution exr:shom-noether1925
1. 设$f(z) = z^2$。绕一圈的圈$\omega_1$映到$\omega_2$，而由@lem:shom-paths（第3部分）得$\omega_2 \sim \omega_1 + \omega_1$。所以$f_*[\omega_1] = 2 [\omega_1]$，并且$f_*$是乘以$2$。两边的贝蒂数都是$b_1 = 1$。恒等映射和$f$的贝蒂数相同，所以它们看不出$f$。
2. $i_*$把$H_1(S^1)$的生成元映到$[a]$，所以在基$[a]$、$[b]$下$i_*(m) = (m, 0)$。映射$q$把绕一圈的$a$映到某点，把$b$映到一个点，所以$q_*(m, n) = m$。另外，$q_* \circ i_*$是恒等映射，因为$q \circ i$是恒等映射。
3. 若$2x = 0$，则在$\mathbb{Z}$中$2 f_*(x) = 0$，所以$f_*(x) = 0$。利用@prop:shom-klein中的粘合，映射$(s, t) \mapsto e^{2 \pi i s}$是良定义的，因为$(0, t)$和$(1, 1 - t)$映到同一点。它的纤维是圆$s = \mathrm{const}$。它把$a$绕一圈，所以$f_*[a]$是生成元，并且$f_*$是满射。
4. 同构是两个群之间的映射，该定理给出了一个具体的同构，它在$X$中具有自然性。这些数字只记录两个群的同构类型。它们无法说明哪些类相对应、映射如何作用，或当群不是阿贝尔群时$\pi_1$是什么。
:::
