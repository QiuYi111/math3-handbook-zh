---
title: 答案与解法
---

## 自我检测

::: answer chk:gchl-opening
1. 不对。这样的$L_\alpha$是可数的，而在$\mathbf{V} = \mathbf{L}$下所有实数都在$\mathbf{L}$中，所以实数有不可数多个。
2. 至多$\aleph_1$，因为$|L_{\omega_1}| = \aleph_1$。由@sec:gchl-gch可知，若$\mathbf{V} = \mathbf{L}$，则它恰好包含$\aleph_1$个实数。
3. 参数也必须计入。它们是可数集$L_\omega$的元素，因此由它们组成的有限序列只有可数多个。合起来，公式与序列组成的对也只有可数多个。
:::

::: answer chk:gchl-order
1. 第一个元素是$0$，$L_1$的唯一元素。第二个是$1 = \{0\}$，$L_2$的唯一新元素。第三个是$\{1\}$，如@exr:gchl-order-v3所示。
2. 在情况4中，以及在选取$a_x$时。参数是$L_\alpha$的元素，它们的序列与$<_\alpha$比较。
3. 它是子集，因为所有$z <_{\mathbf{L}} x$都在$L_{\alpha + 1}$中。但它不一定是元素。如果$x$不是它所在阶段的第一个新集合，那么$\{z : z <_{\mathbf{L}} x\}$中包含一个不在$L_\alpha$中的集合。$L_{\alpha + 1}$的元素是$L_\alpha$的子集。
4. 不对。编码的编号随着其各组成部分的编号以复杂的方式增长。为了证明，我们只需要：编码的序是良序，而且是绝对的。
:::

::: answer chk:gchl-condensation
1. $X$中在$\omega_1 + 5$以下的序数，就是$\alpha$以下的序数，再加上$\omega_1, \dots, \omega_1 + 4$。所以$\pi(\omega_1 + 5) = \alpha + 5$。$X$中在$\omega_1$和$\omega_1 \cdot 2$之间的序数，是满足$\gamma \in X \cap \omega_1$的$\omega_1 + \gamma$。所以$\pi(\omega_1 \cdot 2) = \alpha + \alpha = \alpha \cdot 2$。
2. 不，因为$\omega_1 \not\subseteq \{\omega_1\}$。第二部分并未提及$\omega_1$。事实上，$\pi$将其移动了。
3. $L_{\omega_1}$的每个元素都是可数的，所以只要它在$X$中，它就是$X$的子集。因此$X$是传递的，坍缩是恒等映射，并且对可数的$\beta$，有$X = L_\beta$。
4. 不对。坍缩是可数的，而对每个$\beta > \omega$，$V_\beta$都是不可数的。坍缩包含$\omega + 1$，因此它也不是满足$\beta \le \omega$的$V_\beta$。
:::

::: answer chk:gchl-gch
1. 最后：$|\beta| = \kappa$对基数$\kappa$给出$\beta < \kappa^+$。对$\omega + \omega$，该论证适用于大小为$\aleph_0$的$X$，并得到阶段$\omega_1 = |\omega + \omega|^+$。
2. 这样一来$\pi(A)$就没有定义，我们对$A$也一无所知。坍缩仍然是一个阶段，但$A$不一定在它里面。
3. 从$\omega$到$\omega$的函数是$\omega \times \omega$的子集；补上有序对的各个部分后，它是一个可数的传递集。根据@ex:gchl-powers之后的论证，所有这些函数都在$L_{\omega_1}$中。
4. 我们只知道$\sigma$在$L_\delta$中成立。序数$\delta$来自反射，它可以是任意大小。我们需要一个满足$A \in L_\delta$的阶段，而在证明之前，我们对它没有上界。
:::

::: answer chk:gchl-consistency
1. 那ZFC就是不一致的，由@thm:gchl-consistency即知。该定理的证明甚至把矛盾转化成了ZFC中的矛盾。
2. 它靠的是证明，而不是模型。它用到了：ZF证明每个公理在类$\mathbf{L}$中的相对化。
3. 不对。$\mathbf{L}$中的基数在$\mathbf{V}$中可能是可数的。如果我们用迫力把$\kappa$坍缩掉，它在$\mathbf{L}$中仍然不可达，因为$\mathbf{L}$不变。
4. 是“极限”那部分。基数$\omega$小于$\omega_1$，二者之间没有别的基数。在$\mathbf{L}$中，$\mathbf{V}$的基数$\omega_1$可以是极限基数，但不一定是。
:::

::: answer chk:gchl-diamond
1. 是。从驻留集中去掉有限多个点后，它仍然驻留，因为它与由所有更大的序数构成的闭无界集相交。后继序数也可以去掉：极限序数构成闭无界集，所以$A$被抓住的那些极限位置仍然驻留。
2. 这个可数模型讨论的是第一个*对*$(A, C)$。猜测$A_\alpha$必须是$A$的像，而$A$是连同闭无界集一起选定的。$C_\alpha$不是猜测，最后我们把它们忘掉。
3. 是的，@prop:gchl-diamond-ch的证明对每个实数仅使用一处$\alpha \ge \omega$。
4. 在序列的定义中，只在极限序数处取第一对。在$\alpha$中，闭无界集也只对极限序数定义。序数$X \cap \omega_1$总是极限序数。
:::

::: answer chk:gchl-suslin
1. 高度是$\omega$，因为长度都是自然数。序列$1, 01, 001, 0001, \dots$构成一个无限反链。$000\dots$的初始段构成一条共尾分支。
2. 这一层将是一个不可数的反链。
3. 只有当$A \cap \alpha$是$\alpha$以下、且满足$T \restriction \alpha = \alpha$的最大反链时，$\alpha$处的猜测才有效。对闭无界集$C$中的$\alpha$，这是成立的。一个驻留的位置集合与$C$相交，但单独一个位置未必相交。
4. 如果$I_\alpha$包含$I_\gamma$的端点，两个区间就可能重叠，而其中一个并不包含在另一个里。这样一来，按包含关系排列就不再是一棵树。由于避开了端点，后一个区间要么落在前一个区间里，要么与之不相交。
:::

::: answer chk:gchl-relative
1. 集合$X \cap \omega_1 = \alpha$是序数，所以$\pi(A) = A \cap \alpha$只取决于$A$和$\alpha$。对$A \subseteq \omega_2$，像$\pi(A)$取决于$X \cap \omega_2$的全部，而这样的集合可能太多。
2. 对于$\alpha \ge \omega$，我们有$a \cap \alpha = a$。所以当$\gamma = \omega_1^{\mathbf{L}[a]}$时，$\mathbf{L}[a]$中的实数都在$\bigcup_\beta L_\beta[a] = L_\gamma[a]$中。
3. 不对，它是$\mathbf{L}[a]$的第一个不可数序数。如果它小于$\omega_1$，那么它在$\mathbf{V}$中就是可数的，因而不是基数。
4. $\mathbf{L}[b] \subseteq \mathbf{L}[a]$，所以每个在$\mathbf{L}[b]$中可数的序数也在$\mathbf{L}[a]$中可数。因此$\omega_1^{\mathbf{L}[b]} \le \omega_1^{\mathbf{L}[a]}$。
:::

::: answer chk:gchl-computing
1. 第一个新集合是包含一个元素的$L_5$。集合$L_4 \setminus L_3$的元素以代码4开头，因此它是唯一元素代码为4的集合。它的代码是$2^4 = 16$。
2. 它定义了$\{1\}$，一个含一个元素的集合。公式$E_1$已用参数$1$对其进行定义，因此该序列没有提供新内容。
3. 对每个$k$都有$k - 1 \in A_k$。所以$A = \emptyset$。
4. 对每个$n \ge 1$。在位置$k = 1$处，只有两个子集：$\emptyset$和$\{0\}$。如果把这两个都猜出来，每个集合都会在那里被捕获。
:::

## 练习题

::: solution exr:gchl-order-v3
$L_1 = \{0\}$和$L_2 = \{0, 1\}$，所以$0$在前，$1$在后。集合$\{1\}$和$2$在$L_3$中是新的，因此我们需要以$L_2$为底的第一批码。

$0$、$1$、$2$的编号分别是$0$、$1$、$3$。我们有$(1, 1) = \{\{1\}\}$。$\{1\}$的编号是$2^1 = 2$，所以$\#(1, 1) = 2^2 = 4$。于是$(1, 1, 0) = \{\{(1,1)\}, \{(1,1), 0\}\}$的编号是$2^{16} + 2^{17}$，因为$\#\{(1,1)\} = 2^4 = 16$和$\#\{(1,1), 0\} = 16 + 1 = 17$。用同样的方法，$\#(1, 1, 1) = 2^{16} + 2^{18}$。

*较小的码。* 码是一对$(u, v)$，其编号为$2^{2^{\#u}} + 2^{2^{\#u} + 2^{\#v}}$，其中$u \ne v$。对于码$(0, 0, j)$，我们有$u = (0, 0) = \{\{0\}\}$和$\#u = 2$。其他满足$k \le 1$的对$(k, i)$，其编号为$\#(0, 1) = 10$、$\#(1, 0) = 12$、$\#(1, 1) = 4$，而对于$i \ge 2$则更大。码$(2, \varphi)$、$(3, \varphi, \psi)$和$(4, i, \varphi)$在一个元组中包含$\varphi$。由于每个码都满足$\#\varphi \ge 48$，它们的编号至少为$2^{2^{48}}$。所以编号小于$\#(1, 1, 0)$的码是码$(0, 0, j)$中的一些。它们表示$x_0 \in x_j$。对于$j = 0$，它们定义$\emptyset$。对于$j \ge 1$，它们定义$L_2$的一个子集，而这个子集本身就是$x_j$的值。这些集合都不是新的。

*两个集合。* 代码$(1, 1, 0)$表示$x_1 = x_0$。借助$a_1 = 1$它定义了$\{1\}$。它只定义单元素集合，因此未定义$2$。$\{1\}$的代码是$(1, 1, 0)$，而$2$的第一个代码更大。（它是$(1, 1, 1)$，表示$x_1 = x_1$。）所以顺序是$0, 1, \{1\}, 2$。
:::

::: solution exr:gchl-contains-omega-one
设$y \in X$非空。在$L_{\omega_2} = H(\omega_2)$中存在从$\omega_1$到$y$的满射，因为$|y| \le \aleph_1$。所以这样的函数$f$属于$X$，因为$\omega_1$可以定义。对每个$\gamma < \omega_1$都有$\gamma \in X$，所以$f(\gamma) \in X$。因此$y \subseteq X$，且$X$是传递的。

传递集的坍缩是恒等映射。由@thm:gchl-condensation，得$X = L_\beta$。这里$\beta$是极限序数，满足$\omega_1 < \beta < \omega_2$，因为$|X| = \aleph_1$。坍缩既不移动$\omega_1$，也不移动$\omega_1$的子集$A \in X$。
:::

::: solution exr:gchl-subsets-omega-one
在$\mathbf{L}$中成立 GCH（@thm:gchl-gch）。所以$2^{\aleph_1} = \aleph_2$，并且在$\mathbf{L}$中存在从$\omega_2$到$\omega_1$的子集全体上的双射。函数的个数是$\aleph_1^{\aleph_1} = 2^{\aleph_1} = \aleph_2$：每个函数都是$\omega_1 \times \omega_1$的一个子集，而$\omega_1$的每个子集都有一个特征函数。
:::

::: solution exr:gchl-konig
如果节点在上面有无穷多个层次上都有节点，就称它是*好的*。$T_0$是有限的，且每个节点都等于或高于$T_0$中的某个节点。所以有一个节点$x_0 \in T_0$是好的。如果$x_n \in T_n$是好的，那么它在第$n + 1$层上有有限多个后继，并且$x_n$之上的每个节点都等于或高于其中一个后继。所以其中有一个是好的。设$x_{n + 1}$为这个节点。集合$\{x_0, x_1, \dots\}$是一个链，与每个层次相交。

对于高度$\omega_1$，从$x_n$到$x_{n+1}$的一步仍然成立：可数多个节点中有一个节点，在它之上有不可数多个节点。但在第$\omega$层，我们得到一个链$x_0 <_T x_1 <_T \dots$，而这些节点之上未必有节点。这个证明在极限步失效。
:::

::: solution exr:gchl-l-omega-one
$\omega_1$是正则的且不可数的，所以 ZF 去掉幂集公理后的所有公理以及$\mathbf{V} = \mathbf{L}$都在$L_{\omega_1}$中成立（@prop:cstr-l-kappa）。选择公理：对于非空集合组成的集合$F \in L_{\omega_1}$，对每个$<_{\mathbf{L}}$取第一个元素的函数可在$L_{\omega_1}$中定义，因为$\vartheta$在那里定义了序。由$L_{\omega_1}$中的替换公理，它是$L_{\omega_1}$的元素。

幂集公理是错误的。由@lem:gchl-subsets可知，$\omega$的所有子集都在$L_{\omega_1}$中。一个包含所有这些元素的集合$p \in L_{\omega_1}$将是不可数的。但$p$是某个可数阶段的子集。

每一个$x \in L_{\omega_1}$都是可数的。从$\omega$到$x \ne \emptyset$的满射属于$H(\omega_1) = L_{\omega_1}$。因此，“每个集合都是可数的”在$L_{\omega_1}$中成立。
:::

::: solution exr:gchl-reals-order-type
设$x$是一个实数。对某个可数的$\alpha$，它属于$L_\alpha$（@lem:gchl-subsets）。所有$z <_{\mathbf{L}} x$都在$L_\alpha$中，所以它们只有可数多个。因此$(\mathcal{P}(\omega), <_{\mathbf{L}})$的每个真初始段都是可数的，其类型至多为$\omega_1$。由于$\mathcal{P}(\omega)$是不可数的，类型就是$\omega_1$。同样的论证给出$L_{\omega_1}$的类型为$\omega_1$。对于$\mathcal{P}(\omega_1) \subseteq L_{\omega_2}$，每个真初始段至多有$\aleph_1$个元素，而整个集合有$\aleph_2$个。所以类型是$\omega_2$。
:::

::: solution exr:gchl-diamond-functions
设$h$是从$\omega_1 \times \omega_1$到$\omega_1$的双射，设$(A_\alpha)$是菱形序列。设$E$为满足$h[\alpha \times \alpha] = \alpha$的极限序数$\alpha < \omega_1$的集合。它是一个闭集：它是闭的，并且在每个$\gamma_0$之上，都能找到一个这样的元素，它是序列$\gamma_0 < \gamma_1 < \dots$的上确界，其中$h[\gamma_n \times \gamma_n] \subseteq \gamma_{n+1}$且$h^{-1}[\gamma_n] \subseteq \gamma_{n+1} \times \gamma_{n+1}$。

若$h^{-1}[A_\alpha]$是从$\alpha$到$\alpha$的函数，就令$f_\alpha$为这个函数。否则令$f_\alpha$为常值函数$0$（当$\alpha = 0$时为空函数）。

设$f : \omega_1 \to \omega_1$，设$A = h[f]$，其中$f$是一对对的集合。所有满足$f[\alpha] \subseteq \alpha$的$\alpha \in E$组成的集合$E'$是一个闭集，方法相同。对于$\alpha \in E'$，有$f \cap (\alpha \times \alpha) = f \restriction \alpha$和$A \cap \alpha = h[f \restriction \alpha]$。满足$A \cap \alpha = A_\alpha$的$\alpha \in E'$组成的集合是平稳集，因为它是平稳集与闭集的交。对于这些$\alpha$，有$h^{-1}[A_\alpha] = f \restriction \alpha$，所以$f_\alpha = f \restriction \alpha$。
:::

::: solution exr:gchl-diamond-injection
设$i(x)$是最小的满足$A_\alpha = x$的$\alpha \ge \omega$。由@prop:gchl-diamond-ch的证明可知它存在。若$i(x) = i(y) = \alpha$，则$x = A_\alpha = y$。所以$i$是单射。

设$x \subseteq \omega$。集合$\{\alpha : x \cap \alpha = A_\alpha\}$是平稳的，它与闭集$\{\alpha : \alpha \ge \omega\}$的交也是平稳的。对$\alpha \ge \omega$有$x \cap \alpha = x$。所以$S_x = \{\alpha \ge \omega : A_\alpha = x\}$是平稳的。对$x \ne y$，集合$S_x$和$S_y$不相交。这样的集合有$2^{\aleph_0} = \aleph_1$个。
:::

::: solution exr:gchl-suslin-is-aronszajn
一个层次是反链：若$x <_T y$，则$x$之下的节点是$y$之下节点的真初始段，所以高度不同。在苏斯林树中，每个反链都是可数的，所以层次是可数的。阿龙扎扬树的其他条件是苏斯林树定义的一部分。

设$T$的高度为$\omega_1$，且有可数层次。一个共终分支在每个$\aleph_1$层上有一个节点，因此是不可数的。反之，设$B$是一个不可数链。添加所有位于$B$节点之下的节点。所得结果$B'$是一个链：设$u \le_T x$和$v \le_T y$，其中$x, y \in B$和$x \le_T y$。则$u$和$v$均在或低于$y$，因此它们是可比较的。每个层次至多包含$B$的一个节点，所以$B$中节点的高度在$\omega_1$中是无界的。因此$B'$与每个层次相交。包含$B'$的链没有进一步的节点，因为每层至多只有一个链的节点。所以$B'$是一个共终分支。
:::

::: solution exr:gchl-dense-orders
1. 这是康托尔定理（@thm:dfn-cantor，或@exr:wo-embed-in-q）。
2. 设$D$为可数稠密子集。我们首先证明$D$带有其序关系是稠密的，且无端点。若$d < d'$在$D$中，则$(d, d')$是$K$的一个非空开区间，因此包含$D$中的一个点。若$d \in D$，则存在$x < d$在$K$中，以及$w < x$在$K$中，且$(w, d)$包含$D$中的一个点。在$d$之上同样成立。因此由第1部分可知存在同构$f : D \to \mathbb{Q}$。对于$x \in K$，令$F(x) = \sup \{f(d) : d \in D, \ d < x\}$。这是一个实数，因为$D$包含低于$x$和高于$x$的点。若$x < y$，则存在$d < d'$在$D \cap (x, y)$中，且$F(x) \le f(d) < f(d') \le F(y)$。所以$F$是递增的。令$r \in \mathbb{R}$。集合$\{d \in D : f(d) < r\}$是非空且在$K$中有界的。由于$K$是完备的，它有最小上界$x$，且$F(x) = r$。因此$F$是同构。
3. $\mathbb{R} \setminus \{0\}$是稠密的，且没有端点，而不同于$0$的有理数构成一个可数的稠密子集。它本身不可数，因此不与$\mathbb{Q}$同构。负数有上界但没有最小元，因此也不与$\mathbb{R}$同构。
:::

::: solution exr:gchl-special
设$s \subset t$为节点，满足$s \in T_\alpha$和$\alpha > 0$。则$t$的值为$t(\alpha)$。下面证明$\sup s < \sup t$。由条件（b），函数$s$和函数$s^\frown t(\alpha) = t \restriction (\alpha + 1)$都属于$T$。由后继步骤的定义，得$t(\alpha) > \sup s$。因此$\sup s < t(\alpha) \le \sup t$。

对于每个有理数$q$，令$A_q = \{s \in T : s \ne \emptyset, \ \sup s = q\}$。两个不同的可比节点具有不同的上确界，因此$A_q$是一个反链。根据条件（a），每个节点$s \ne \emptyset$都属于某个$A_q$。所以$T$是集合$A_q$与反链$\{\emptyset\}$的并集。
:::

::: solution exr:gchl-union-antichains
设$T = \bigcup_n A_n$，各$A_n$都是反链。一条链在每一$A_n$中至多含一个节点，因此是可数的。树$T$是不可数的，因为$\omega_1$以下的$\aleph_1$层都非空。所以可数个集合$A_n$中有一个是不可数的。这是一个不可数反链，因此$T$不是Suslin树。
:::

::: solution exr:gchl-first-sixteen
码为$0, 1, 2, 3, 4, 8, 5, 9, 6, 10, 12, 7, 11, 13, 14, 15$。手工计算：$L_2$的序为$0, 1$。在$L_2$上，公式$E_1$给出$\{0\} = 1$（旧集合）和码为2的$\{1\}$，公式$E_2$给出码为3的$\{0, 1\}$。在$L_3 = \{0, 1, \{1\}, 2\}$上，公式$E_1$给出码为$2^2 = 4$和$2^3 = 8$的新集合。然后，公式$E_2$以参数$(0, 1)$给出旧集合，取$(0, \{1\})$时码为$1 + 4 = 5$，取$(0, 2)$时码为$1 + 8 = 9$。

现在设$x_1 \in x_0$为第一个公式。在$L_2$上，参数$0$给出$\{b \in L_2 : 0 \in b\} = \{1\}$。因此$\{1\}$是第一个新的$L_3$集合，且$L_3$的顺序不变。在$L_3$上，参数$0$给出$\{b \in L_3 : 0 \in b\} = \{1, 2\}$，其编码为$2 + 8 = 10$。因此编码为10的集合是第一个新的$L_4$集合。
:::

::: solution exr:gchl-guesses-lean
```lean
import Mathlib

open Cardinal

example (I : Type) (hI : #I = ℵ₁) (A : I → Set ℕ) (h : ∀ x : Set ℕ, ∃ i, A i = x) :
    (𝔠 : Cardinal.{0}) = ℵ₁ := by
  apply le_antisymm
  · have h1 : #(Set ℕ) ≤ #I := mk_le_of_surjective h
    rwa [mk_set, mk_nat, two_power_aleph0, hI] at h1
  · rw [← succ_aleph0]
    exact Order.succ_le_of_lt aleph0_lt_continuum
```
前半部分利用从`I`到$2^{\aleph_0} \le |I|$的满射函数。后半部分是康托尔定理：$\aleph_0 < \mathfrak{c}$，因此$\aleph_0$的后继至多为$\mathfrak{c}$。
:::

::: solution exr:gchl-omega-one-inaccessible
我们在模型$\mathbf{L}[a]$中工作。由于$\omega_1$在$\mathbf{V}$中是正则且不可数的，由@prop:gchl-inaccessible的证明可知，它在$\mathbf{L}[a]$中也是正则不可数基数。

*在那里它是后继基数。* 假设$\omega_1$是$\mathbf{L}[a]$中的极限基数。集合$a$是$\omega_1$的子集，所以$\mathbf{L}[a]$中GCH成立（@thm:gchl-l-of-a）。于是对$\mathbf{L}[a]$中每个无限基数$\mu < \omega_1$，该模型断言$2^\mu = \mu^+ < \omega_1$。所以$\omega_1$在$\mathbf{L}[a]$中是强极限，且是不可达的。这与假设矛盾。因此，对$\mathbf{L}[a]$中某个无限基数$\mu$，有$\omega_1 = (\mu^+)^{\mathbf{L}[a]}$。

*实数$b$。* 序数$\mu$小于$\omega_1$，所以在$\mathbf{V}$中可数。如@ex:gchl-omega-one-la中那样，存在实数$c$，使得$\mu$在每个包含$c$的内模型中都可数。设$b = \{2n : n \in a\} \cup \{2n + 1 : n \in c\}$。则$a, c \in \mathbf{L}[b]$，由@thm:cstr-l-of-a得$\mathbf{L}[a] \subseteq \mathbf{L}[b]$。

*结尾。* 设$\gamma < \omega_1$为一个无限序数。在$\mathbf{L}[a]$中，存在从$\mu$到$\gamma$的满射函数，因为$\omega_1$是$\mu$之后的下一个基数。该函数也在$\mathbf{L}[b]$中。且$\mathbf{L}[b]$中存在从$\omega$到$\mu$的函数。复合函数表明$\gamma$在$\mathbf{L}[b]$中是可数的。所以$\omega_1^{\mathbf{L}[b]} \ge \omega_1$。另一个不等式恒成立。
:::

::: solution exr:gchl-diamond-stationary
用@thm:gchl-diamond的递推定义$s(\alpha) = (A_\alpha, C_\alpha)$，只改性质$P$的一处：若对每个$\gamma \in C \cap S$都有$A \cap \gamma \ne A_\gamma$，则称集合$A$在$C$上逃逸。我们对所有$\alpha < \omega_1$使用该递推，并保留对$\alpha \in S$的猜测。性质$P$和该递推现在带有参数$S$。在可数$\alpha$处，只用到$S \cap \alpha$。

假设某个$A \subseteq \omega_1$只在一组非平稳的$\alpha \in S$上被捕获。那么存在对$(A, C)$，以及一个闭无界集$C$，使得对每个$\gamma \in C \cap S$都有$A \cap \gamma \ne A_\gamma$。取第一个这样的对。如前，$s$、$A$和$C$可在$L_{\omega_2}$中由$S$定义。

*在$S$的某个位置上的子模型。* 如$\mathbf{V} = \mathbf{L}$那样，我们有$L_{\omega_2} = H(\omega_2)$。由@prop:absm-submodels的第3部分，满足$S \in X$的可数$X \preccurlyeq L_{\omega_2}$所对应的序数$X \cap \omega_1$构成一个闭无界集。集合$S$是平稳的，因此存在这样的$X$，使$\alpha = X \cap \omega_1 \in S$成立。

*结尾。* 设$\pi : X \to L_\beta$为坍缩映射。则$\pi(S) = S \cap \alpha$、$\pi(A) = A \cap \alpha$、$\pi(C) = C \cap \alpha$和$\pi(s) = s \restriction \alpha$。如@thm:gchl-diamond的证明中那样，对性质$P$（取$S \cap \alpha$），$(A \cap \alpha, C \cap \alpha)$是在$\alpha$之下逃逸的第一对。所以$A_\alpha = A \cap \alpha$。又因$C$在$\alpha$中闭无界，故$\alpha \in C$。所以$\alpha \in C \cap S$，且$A \cap \alpha \ne A_\alpha$。矛盾。
:::

::: solution exr:gchl-rigid-suslin
设$(A_\alpha)$为一个菱形序列，设$(f_\alpha)$为@exr:gchl-diamond-functions的函数序列。我们重复@thm:gchl-suslin-tree的构造过程，在极限$\alpha$处进行修改，其中$\omega \cdot \alpha = \alpha$满足$f_\alpha$是$T \restriction \alpha$的自同构且不是恒等映射。对于其他的$\alpha$，情况不变。

*改动后的极限步骤。* 设节点$x$满足$f_\alpha(x) \ne x$。如旧证明那样，选$T \restriction \alpha$中一条穿过$x$的共终分支$b$。在封口情形下，这条分支含有$A_\alpha$的一个元素。集合$b' = f_\alpha[b]$也是共终分支。自同构保持高度，所以$x$和$f_\alpha(x)$是同一高度的不同节点。因此$b' \ne b$。

对每个节点$y$，现在选一条穿过$y$的共终分支$b_y$，在封口情形下含$A_\alpha$的一个元素，并且满足$b_y \ne b'$。这是可行的。在旧证明中，我们从位于或高于$y$的节点$y_0$出发。这个节点有两个不同的直接后继，其中至多一个属于$b'$。我们从另一个后继继续。设$T_\alpha$的节点位于分支$b_y$和$b$上。则某个节点在$b$之上，而没有节点在$b'$之上。条件（E）和封口的作用与从前相同。因此$T$是Suslin树。

*$T$是刚性的。* 设$F$是$T$的自同构，且对某个$x$有$F(x) \ne x$。节点是可数序数，所以$F$是从$\omega_1$到$\omega_1$的函数。满足$\omega \cdot \alpha = \alpha$的$\alpha > x$构成一个闭无界集。因此存在这样的$\alpha$，使$f_\alpha = F \restriction \alpha$成立。由于$T \restriction \alpha = \alpha$且$F$保持高度，$f_\alpha$是$T \restriction \alpha$的自同构，并且不是恒等映射。在这一步，节点$z \in T_\alpha$被放在分支$b$之上。$F(z)$以下的节点是$F[b] = b'$的元素，并且$F(z)$的高度为$\alpha$。但$b'$之上没有高度为$\alpha$的节点。矛盾。
:::

::: solution exr:gchl-kurepa
1. 如@exr:gchl-l-omega-one的解答那样，$L_{\omega_1}$中所有元素都可数。取可数$X \preccurlyeq L_{\omega_1}$，满足$\alpha + 1 \subseteq X$。由3.3节自测第3题，有$X = L_\gamma$（其中$\gamma$可数），且$\gamma > \alpha$。因此存在这样的$\gamma$，并且存在最小的。我们注意到，对$\alpha \le \alpha'$有$f(\alpha) \le f(\alpha')$。

2. 设$(\alpha, y) \in T$，且$y = B \cap \alpha$。位于或低于$(\alpha, y)$的元素是满足$\xi \le \alpha$的对$(\xi, B \cap \xi)$。按序数$\xi$排序，它们是良序的。所以$T$是树，且$(\alpha, y)$的高度为$\alpha$。因为$\emptyset \in \mathcal{F}$，$\omega_1$以下没有空层。$\alpha$这一层包含在$\{\alpha\} \times L_{f(\alpha)}$中，所以可数。对$B \in \mathcal{F}$，集合$\{(\alpha, B \cap \alpha) : \alpha < \omega_1\}$是链，且与每一层都相交。若$B \ne B'$，则对某个$\alpha$有$B \cap \alpha \ne B' \cap \alpha$，所以分支不同。

3. $L_{\omega_1}$是$L_{\omega_2}$中可定义的元素，函数$f$也是。$\omega_1$的所有子集都在$L_{\omega_2}$中。所以$\mathcal{F}$在$L_{\omega_2}$中可定义。$\omega_1$的子集的列表$(B_\xi : \xi < \omega_1)$是一个集合，其传递闭包至多有$\aleph_1$个元素。所以它属于$H(\omega_2) = L_{\omega_2}$。$\mathcal{F}$所有元素的第一个列表在$L_{\omega_2}$中不带参数即可定义，因为序在其中有定义。所以它属于每个$X \preccurlyeq L_{\omega_2}$。

4. 包含集合$Y$作为子集的最小初等子模型，是所有在$L_{\omega_2}$中以$Y$中的参数为参数而可定义的元素构成的集合。根据塔斯基与瓦夫特的检验，这是一个初等子模型：一个真命题$\exists y\, \varphi$有第一个实例，且这个实例是可定义的。如果$Y$是可数的，则它也是可数的。因此，$X_\nu$存在且是可数的，序列$(\alpha_\nu)$严格递增且连续。我们有$\alpha_\nu \in B$当且仅当$\alpha_\nu \notin B_\nu$。所以，对每个$\nu < \omega_1$，都有$B \ne B_\nu$。

5. 设$\alpha = \alpha_\nu$和$\gamma = f(\alpha)$。设$\pi : X_\nu \to L_\beta$为坍缩。由@ex:gchl-collapse-omega-two、$\pi(\omega_1) = \alpha$和$L_\beta$可知，“$\alpha$是不可数的”。在$L_{\omega_1}$中，每个集合都是可数的，且$L_\gamma \preccurlyeq L_{\omega_1}$与$\alpha \in L_\gamma$相关。因此，$L_\gamma$包含从$\omega$到$\alpha$的函数。若$\gamma \le \beta$，则该函数将在$L_\beta$中。所以$\beta < \gamma$，且$L_\beta \in L_\gamma$。

   对于$\eta < \nu$我们有$X_\eta \preccurlyeq X_\nu$。因此$X_\eta$可以被描述在$X_\nu$内部：$X_0$是$X_\nu$的最小初等子模型，$X_{\eta + 1}$是包含$X_\eta \cup \{\alpha_\eta\}$的最小初等子模型，极限情况下取并集。由于$\pi$是同构映射，集合$\pi[X_\eta]$在$L_\beta$中以相同方式被描述。对于小于$\alpha$的序数，映射$\pi$是恒等映射，所以$\pi[X_\eta] \cap \alpha = \alpha_\eta$。因此序列$(\alpha_\eta : \eta < \nu)$由集合$L_\beta$和序数$\nu$通过在$L_\beta$中的满足关系递归给出。该递归可以在$L_{\omega_1}$中完成，其中ZF公理体系去掉幂集公理成立。因此序列在$L_{\omega_1}$中由$L_\beta$和$\nu$定义。由于$L_\beta, \nu \in L_\gamma$和$L_\gamma \preccurlyeq L_{\omega_1}$，该序列属于$L_\gamma$。（此处$\nu \le \alpha_\nu = \alpha$。）

   由第3条可知，该列表为$X_\nu$。如同@eq:gchl-restrict所示，其像为$(B_\xi \cap \alpha : \xi < \alpha)$，且属于$L_\beta \subseteq L_\gamma$。对于$\eta < \nu$，我们有$\eta \le \alpha_\eta < \alpha$。因此，$B \cap \alpha = \{\alpha_\eta : \eta < \nu, \ \alpha_\eta \notin B_\eta \cap \alpha\}$可由$L_\gamma$中的两个元素定义。由于$L_\gamma$中分离公理成立，我们得到$B \cap \alpha \in L_\gamma$。

6. 设 $\alpha < \omega_1$。若 $\alpha \le \alpha_0$，则 $B \cap \alpha = \emptyset$。若对某个 $\nu$有 $\alpha = \alpha_\nu$，我们使用第5部分。在所有其他情况下，存在 $\nu$满足 $\alpha_\nu < \alpha < \alpha_{\nu + 1}$，因为序列是连续且无界的。于是 $B \cap \alpha$是 $B \cap \alpha_\nu$或 $(B \cap \alpha_\nu) \cup \{\alpha_\nu\}$。由第5部分可知，这两个集合均属于 $L_{f(\alpha_\nu)} \subseteq L_{f(\alpha)}$。因此 $B \in \mathcal{F}$。但由第4部分可知，$B$不在 $\mathcal{F}$的所有元素列表中。这是一矛盾。所以 $\mathcal{F}$至少有 $\aleph_2$个元素，且 $T$是一棵Kurepa树。
:::
