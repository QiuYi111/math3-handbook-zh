---
title: 答案与解法
---

## 自我检测

::: answer chk:cvxs-sets
1. $(2, 1) = \frac14 (0, 0) + \frac12 (4, 0) + \frac14 (0, 4)$.
2. 第一个集合是凸集：如果$y_1 \ge x_1^2$和$y_2 \ge x_2^2$，则$(1 - t) y_1 + t y_2 \ge (1 - t) x_1^2 + t x_2^2 \ge ((1 - t) x_1 + t x_2)^2$，因为$x \mapsto x^2$是凸的。第二个不是：它包含$(-1, 1)$和$(1, 1)$，但不包含它们的中点$(0, 1)$。
3. $F(C) = \{ (u, v) : u^2/4 + v^2 \le 1 \}$，即半轴为2和1的椭圆；以及$F^{-1}(C) = \{ x : 4x_1^2 + x_2^2 \le 1 \}$，即半轴为$\frac12$和1的椭圆。由@prop:cvxs-operations可知两者都是凸集，因为$F$是线性映射。
:::

::: answer chk:cvxs-hulls
1. 凸包是顶点为$(0, 0)$、$(2, 0)$和$(0, 2)$的三角形；点$(1, 1)$在其边上。$(\frac12, \frac12) = \frac12 (0, 0) + \frac14 (2, 0) + \frac14 (0, 2)$。
2. 仿射包是平面 $x_1 + x_2 + x_3 = 1$。相对内部是所有坐标满足 $x_1 + x_2 + x_3 = 1$ 且所有 $x_i > 0$ 的点的集合。在 $\mathbb{R}^3$ 中的内部是空集。
:::

::: answer chk:cvxs-cones
1. $\{ y \ge |x| \}$是一个凸锥。$\{ xy \ge 0 \}$对$t \ge 0$的乘法封闭，但它不是凸的：它包含$(1, 0)$和$(0, -1)$，却不包含它们的中点。射线$\{ x \ge 0 , \ y = 0 \}$是一个凸锥。
2. 由@eq:cvxs-dual-finite可知，对偶是$\{ y : y_1 + 3y_2 \ge 0 , \ 3y_1 + y_2 \ge 0 \}$，由$(3, -1)$和$(-1, 3)$生成的锥。
3. $(3, 1, 3) = (1, 1, 2) + (2, 0, 1)$，且这两个向量线性无关。另一个答案是 $(1, 0, 1) + (0, 1, 1) + (2, 0, 1)$。
:::

::: answer chk:cvxs-projection
1. 盒子给出$(1, 2)$。该点的范数为$\sqrt{13}$，因此圆盘给出$\frac{2}{\sqrt{13}} (2, 3) = (4/\sqrt{13}, 6/\sqrt{13}) \approx (1.109, 1.664)$。
2. 用$a = (1, 1, 1)$，$\langle a, y \rangle = 6 > 3$，所以投影是$y - \frac{6 - 3}{3} a = (0, 1, 2)$。
3. 对于$(2, 0, -1)$：$u_1 - (S_1 - 1)/1 = 1 > 0$和$u_2 - (S_2 - 1)/2 = -\frac12$，所以$k^* = 1$，$\tau = 1$，其投影是$(1, 0, 0)$。对于$(0.4, 0.3, 0.2)$：$k^* = 3$和$\tau = (0.9 - 1)/3 = -\frac{1}{30}$，所以其投影是$(\frac{13}{30}, \frac{10}{30}, \frac{7}{30})$。
:::

::: answer chk:cvxs-separation
1. $(3, 0)$在圆盘上的投影是$(1, 0)$，且$a = (2, 0)$。过中点$(2, 0)$且法向量为$a$的直线是$x = 2$。
2. 在$(1, 1)$处，支撑线与$a_1 x + a_2 y = a_1 + a_2$垂直于$a_1, a_2 \ge 0$，并非都为0；它们包括$x = 1$、$y = 1$和$x + y = 2$。在$(1, \frac12)$处，唯一的支撑线是$x = 1$。
3. 直线$y = -\frac12$：第一个集合的每一个点具有$y \ge 0$，第二个集合的每一个点具有$y \le -1$。
:::

::: answer chk:cvxs-farkas
1. 取$A = (1 \ 2)$和$b = -1$，左边对$x \ge 0$是$\ge 0$，因此它不可能等于$-1$。证书是$y = 1$：$A^{\mathsf T} y = (1, 2) \ge 0$且$b^{\mathsf T} y = -1 < 0$。
2. $u = (1, 1)$：两个不等式的和是 $0 \le -1$。换句话说：$x$不可能最多为1且至少为2。
3. $A$的两行是$(1, -1)$和$(-1, 1)$，且$y = (1, 1)$满足$y \ge 0$、$y \ne 0$和$A^{\mathsf T} y = 0$。由@cor:cvxs-gordan可知该方程组无解：两个左端之和为0，而两个负数之和不可能是0。
:::

::: answer chk:cvxs-polyhedra
1. 在$(0, 0)$处，约束$x \ge 0$和$y \ge 0$生效，而在$(1, 0)$处，约束$y \ge 0$和$x + y \le 1$生效。两者均有两个线性无关的生效行，且均为极值点。在$(\frac12, \frac12)$处，仅有$x + y \le 1$生效，因此它不是极值点。
2. 第一个集合有极点$(1, 0)$，其中两行$(1, 1)$和$(1, -1)$都起作用；它们线性无关，所以该集合不含直线。半平面$x + y \le 1$没有极点，因为它包含沿方向$(1, -1)$的直线。
3. 立方体$[-1, 1]^4$有$2^4 = 16$个顶点和$2 \cdot 4 = 8$个面。在$\mathbb{R}^4$中的交叉多面体有8个顶点和16个面。
:::

## 练习题

::: solution exr:cvxs-hyperbola-region
1. 若$xy \ge 1$且$x > 0$，则$y \ge 1/x > 0$，反之$y \ge 1/x$与$x > 0$得出$xy \ge 1$。
2. 函数$f(t) = 1/t$在$(0, \infty)$上具有$f''(t) = 2/t^3 > 0$，因此在此区间内是凸函数。设$(x_1, y_1), (x_2, y_2) \in C$和$0 \le t \le 1$，并令$x = (1 - t) x_1 + t x_2 > 0$。则$(1 - t) y_1 + t y_2 \ge (1 - t) f(x_1) + t f(x_2) \ge f(x)$，所以该点位于$C$内。
3. 不对，它包含$(1, 1)$和$(-1, -1)$，但不包含它们的中点$(0, 0)$。
:::

::: solution exr:cvxs-project-disc
1. $(3, 4)$的范数为5，因此其投影是$(3, 4)/5 = (0.6, 0.8)$，距离是$5 - 1 = 4$。
2. 在正方形上的投影是$(1, 1)$，逐坐标投影。记$y - p = (2, 3)$和$z - p = (-2, -2)$为相对角点$z = (-1, -1)$，内积为$-4 - 6 = -10 \le 0$。
3. 不对。对于$(3, 4)$，两步得到$(1, 1)/\sqrt2 \approx (0.707, 0.707)$而非$(0.6, 0.8)$。对于$(3, 0.5)$，它们得到$(1, 0.5)/\sqrt{1.25} \approx (0.894, 0.447)$，而投影到圆盘是$(3, 0.5)/\sqrt{9.25} \approx (0.986, 0.164)$。
:::

::: solution exr:cvxs-simplex-example
1. 排序后的列表是 $1.5, 0.5, -1$，包含 $S_1 = 1.5$、$S_2 = 2$、$S_3 = 1$。现在 $u_1 = 1.5 > 0.5 = S_1 - 1$、$u_2 = 0.5$不是 $> (S_2 - 1)/2 = 0.5$，而是 $u_3 = -1 < 0 = (S_3 - 1)/3$。因此 $k^* = 1$和$\tau = 0.5$，其投影为 $(\max(0, 0), \max(1, 0), \max(-1.5, 0)) = (0, 1, 0)$。
2. 对于$y - p = (0.5, 0.5, -1)$，$z = e_1$、$z - p = (1, -1, 0)$，其内积为0。对于$z = e_2$，它也为0；对于$z = e_3$，$z - p = (0, -1, 1)$给出$-0.5 - 1 = -1.5$。函数$z \mapsto \langle y - p, z - p \rangle$是仿射的，因此在$\Delta_3 = \operatorname{conv} \{ e_1, e_2, e_3 \}$上，其值是顶点处值的凸组合，且所有值均为$\le 0$。由@thm:cvxs-projection得$p = P_{\Delta_3}(y)$。
:::

::: solution exr:cvxs-hull-five
1. 五个点都是极值点，凸包是五边形 $y \ge -1$, $x \le 1$, $x \ge -1$, $x + y \le 2$, $y - x \le 2$。测试 `TestHull2D`在这些五个点以及另外两个点上运行，并返回这五个点作为顶点。
2. $(0, 1.5) = \frac12 (0, 2) + \frac14 (1, 1) + \frac14 (-1, 1)$.
3. 仍是五个。点$(0, 2)$现在位于顶点为$(0, 3)$、$(1, 1)$和$(-1, 1)$的三角形内部，所以它不是极点。点$(1, 1)$仍是极点：从$(0, 3)$到$(1, -1)$的边经过$(\frac12, 1)$，所以$(1, 1)$在其他点的凸包之外。极点是$(0, 3)$和$(\pm 1, \pm 1)$。
:::

::: solution exr:cvxs-dual-wedge
1. 如果$|y| \le cx$，则$x \ge 0$，且$(x, y) = \alpha (1, c) + \beta (1, -c)$与$\alpha = \frac12 (x + y/c) \ge 0$和$\beta = \frac12 (x - y/c) \ge 0$。反之，每种这样的组合都有$x = \alpha + \beta$和$|y| = c |\alpha - \beta| \le cx$。
2. 由@eq:cvxs-dual-finite可知，$(a, b) \in K_c^*$当且仅当$a + cb \ge 0$和$a - cb \ge 0$，即$|b| \le a/c$。因此$K_c^* = K_{1/c}$。
3. $K_c$ 是自对偶的当且仅当 $c = 1/c$，即 $c = 1$：角度为 $90°$ 的锥体 $|y| \le x$。$K_2$ 的半角为 $\arctan 2 \approx 63.4°$，$K_2^*$ 的半角为 $\arctan \frac12 \approx 26.6°$；两者之和为 $90°$。
:::

::: solution exr:cvxs-psd-not-polyhedral
1. 矩阵的特征值之和为$a + c$，乘积为$ac - b^2$。和与积都$\ge 0$，当且仅当两个特征值都$\ge 0$。若$ac \ge b^2$，则$a$与$c$不具有相反符号，因此$a + c \ge 0$成立当且仅当$a, c \ge 0$。对每个$v$，集合$\{ M : v^{\mathsf T} M v \ge 0 \}$是$\mathbb{R}^3$中经过0的闭半空间，因为$v^{\mathsf T} M v = a v_1^2 + 2 b v_1 v_2 + c v_2^2$关于$(a, b, c)$是线性的。$\mathbb{S}^2_+$是这些半空间的交集，因此是闭凸锥。
2. 在平面上，$a = 1 + u$和$c = 1 - u$对应一个数$u$，且$ac - b^2 = 1 - u^2 - b^2$。因此条件$ac \ge b^2$是$u^2 + b^2 \le 1$，它给出$|u| \le 1$，所以$a, c \ge 0$成立。映射$(u, b) \mapsto (1 + u, b, 1 - u)$是仿射且单射的。
3. 若$\mathbb{S}^2_+ = \{ z : Gz \le 0 \}$，该切片是多面体$\{ z : Gz \le 0 , \ a + c \le 2 , \ -a - c \le -2 \}$。根据@prop:cvxs-extreme-active，它有有限多个极点。但单射仿射映射把极点映为极点，而由欧几里得范数的严格凸性，圆$u^2 + b^2 = 1$上的每一点都是该圆盘的极点。因此该切片有无穷多个极点，矛盾。
:::

::: solution exr:cvxs-caratheodory-boundary
1. 在@thm:cvxs-caratheodory的证明中，若$k$个点满足$k \ge d + 2$，则它们具有仿射相关性，因为$k - 1 \ge d + 1$个差向量$x_i - x_1$位于平行于该仿射集的$d$维子空间内。沿仿射相关性走一步可去掉一个点。因此归纳在$d + 1$个点处终止。
2. 由@thm:cvxs-supporting可知，对所有$z \in \operatorname{conv} X$存在$a \ne 0$，其具有$\langle a, z \rangle \le \langle a, x \rangle$。设$x = \sum_i \lambda_i x_i$具有$x_i \in X$和$\lambda_i > 0$。则$\langle a, x \rangle = \sum_i \lambda_i \langle a, x_i \rangle$是至多为$\langle a, x \rangle$的若干数的加权平均值。因此它们全部等于该值，且每个$x_i$位于$H = \{ z : \langle a, z \rangle = \langle a, x \rangle \}$中。故$x \in \operatorname{conv}(X \cap H)$成立，且$X \cap H$位于$H$中，其维数为$n - 1$。由第1部分可知，$n$个点足够。
3. $X = \{ (0, 0), (1, 0), (0, 1) \}$和$x = (\frac13, \frac13)$是三角形的一个内点。其中两点的凸包是一条边，而$x$不在任何边上。
:::

::: solution exr:cvxs-farkas-inequality-form
两者不能同时成立。若$x \ge 0$，$Ax \le b$，$y \ge 0$且$A^{\mathsf T} y \ge 0$，则$b^{\mathsf T} y \ge (Ax)^{\mathsf T} y = x^{\mathsf T} (A^{\mathsf T} y) \ge 0$，其中第一步用了$y \ge 0$。

设第一个系统无解。集合$K = \{ Ax + s : x \ge 0 , \ s \ge 0 \}$是由$A$的列和$I$的列生成的锥，所以由@prop:cvxs-cone-closed，它是闭的，且$b \notin K$。由@thm:cvxs-separation可知，存在$a$，使得对所有$z \in K$有$\langle a, z \rangle \le \langle a, P_K(b) \rangle < \langle a, b \rangle$。若对某个$z \in K$有$\langle a, z \rangle > 0$，则对所有$t > 0$有$tz \in K$，且$\langle a, tz \rangle$无界。所以$\langle a, z \rangle \le 0$在$K$上成立，且$\langle a, b \rangle > \langle a, P_K(b) \rangle \ge \langle a, 0 \rangle = 0$，因为$0 \in K$。令$y = -a$。则$\langle y, z \rangle \ge 0$在$K$上成立：$A$的列给出$A^{\mathsf T} y \ge 0$，$I$的列给出$y \ge 0$。并且$b^{\mathsf T} y < 0$。
:::

::: solution exr:cvxs-farkas-1902
1. 设矩阵$M$的各行是$a_i^{\mathsf T}$。Farkas形式说明：若对所有$\lambda \ge 0$都有$c \ne M^{\mathsf T} \lambda$，则存在$x$，使得$Mx \ge 0$且$c^{\mathsf T} x < 0$。这是@thm:cvxs-farkas应用于矩阵$A = M^{\mathsf T}$的情形：其列是各$a_i$，右端项为$b = c$，且$y = x$。另一半，即两者不能同时成立，由计算$c^{\mathsf T} x = \lambda^{\mathsf T} M x \ge 0$得出。
2. Farkas的证明是代数性的：它只使用线性方程及其解的符号，不涉及极限。它只需要域运算和序关系，因此适用于每个有序域，就像F4中的消元法证明一样。@sec:cvxs-farkas的证明使用最近点和锥的闭性，这些依赖于$\mathbb{R}$的完备性；它更短，并给出了@fig:cvxs-farkas的几何图景。
:::

::: solution exr:cvxs-vertices-compute
包`convex`中的测试`TestExerciseCornerCut`执行该计算。

1. 顶点是$(0, 0, 0)$、$(1, 0, 0)$、$(0, 1, 0)$、$(0, 0, 1)$、$(1, 1, 0)$、$(1, 0, 1)$和$(0, 1, 1)$。前四个顶点有3个活跃约束。后三个顶点在平面$x + y + z = 2$上，有4个活跃约束：在$(1, 1, 0)$处，行$x \le 1$、$y \le 1$、$-z \le 0$和$x + y + z \le 2$是活跃约束。
2. $\binom73 = 35$个三元组中，16个给出一个顶点。四个有3个活跃约束的顶点各来自一个三元组。三个有4个活跃约束的顶点处，4行中任意3行都线性无关，所以它来自$\binom43 = 4$个三元组：$4 + 3 \cdot 4 = 16$。这样的顶点称为退化的，第五章讲单纯形法时会再遇到它们。
3. 面$x = 1$、$y = 1$和$z = 1$都是三角形，各有3个顶点；面$x = 0$、$y = 0$和$z = 0$都是正方形，各有4个顶点。切面$x + y + z = 2$是顶点为$(1, 1, 0)$、$(1, 0, 1)$和$(0, 1, 1)$的三角形。在每个面上，顶点都不共线，所以每条不等式都给出一个面。每个面都是边数等于顶点数的多边形，且每条边属于两个面，所以$E = \frac12 (3 \cdot 3 + 3 \cdot 4 + 3) = 12$，且$V - E + F = 7 - 12 + 7 = 2$。
:::

::: solution exr:cvxs-farkas-compute
包`convex`中的测试`TestExerciseFarkasCertificate`执行该计算。

1. `NNLS`返回$x = (0, 0, \frac59, \frac19)$，所以$p = \frac59 (0, -1, 1) + \frac19 (2, 0, -1) = (\frac29, -\frac59, \frac49)$，且$b - p = -\frac29 (1, 2, 2)$的范数为$\frac23$。
2. $y = p - b = \frac29 (1, 2, 2)$。于是$A^{\mathsf T} y = \frac29 (5, 3, 0, 0) = (\frac{10}{9}, \frac23, 0, 0) \ge 0$且$b^{\mathsf T} y = -\frac49 < 0$。$(1, 2, 2)$这个倍数就是一个整数元素的证书。
3. 第3列和第4列的权重为正，而$(A^{\mathsf T} y)_j = 0$恰好对这两列成立。这就是@eq:cvxs-nnls之后的条件：取$r = b - p = -y$，$A^{\mathsf T} r \le 0$，且每列若$x_j > 0$，则$(A^{\mathsf T} r)_j = 0$。第1列和第2列有$x_j = 0$和$(A^{\mathsf T} r)_j < 0$：加上它们会使$p$远离$b$。
:::

::: solution exr:cvxs-lean-inter
```lean
import Mathlib

theorem triangle_eq :
    {p : ℝ × ℝ | 0 ≤ p.1 ∧ 0 ≤ p.2 ∧ p.1 + p.2 ≤ 1} =
      {p : ℝ × ℝ | 0 ≤ p.1} ∩ {p : ℝ × ℝ | 0 ≤ p.2} ∩ {p : ℝ × ℝ | p.1 + p.2 ≤ 1} := by
  ext p
  simp [and_assoc]

theorem convex_triangle :
    Convex ℝ {p : ℝ × ℝ | 0 ≤ p.1 ∧ 0 ≤ p.2 ∧ p.1 + p.2 ≤ 1} := by
  rw [triangle_eq]
  refine (Convex.inter (Convex.inter ?_ ?_) ?_)
  · exact convex_halfSpace_ge (LinearMap.fst ℝ ℝ ℝ).isLinear 0
  · exact convex_halfSpace_ge (LinearMap.snd ℝ ℝ ℝ).isLinear 0
  · exact convex_halfSpace_le ((LinearMap.fst ℝ ℝ ℝ) + (LinearMap.snd ℝ ℝ ℝ)).isLinear 1
```

在第一个定理中，`simp`将属于三个集合的情况转化为三个不等式。在第二个定理中，每个半平面都是一个线性映射$f$的像集$\{ p : r \le f(p) \}$或$\{ p : f(p) \le r \}$，即第一或第二坐标或它们的和，而`convex_halfSpace_ge`和`convex_halfSpace_le`说明这样的集合是凸的。
:::
