---
title: 答案与解法
---

## 自我检测

::: answer chk:sdp-external
1. 在$\mathbb{Z}/4$中，元素$2$的阶为2，而在$\mathbb{Z}/6$中，元素$3$的阶为2，因此$(2, 3)$的阶为$\operatorname{lcm}(2, 2) = 2$。数对$((1\ 2\ 3), (1\ 2))$的阶为$\operatorname{lcm}(3, 2) = 6$。
2. $\gcd(6, 35) = 1$，所以$\mathbb{Z}/6 \times \mathbb{Z}/35 \cong \mathbb{Z}/210$是循环群。$\gcd(6, 15) = 3$，所以$\mathbb{Z}/6 \times \mathbb{Z}/15$中的每一个元素的阶整除$\operatorname{lcm}(6, 15) = 30 < 90$，且该群不是循环群。
3. 我们需要 $k \equiv 2 \pmod 3$ 和 $k \equiv 3 \pmod 4$。数字 $3, 7, 11$ 模 4 的余数是 $3$，其中只有 $11$ 模 3 的余数是 $2$。所以 $k = 11$。
:::

::: answer chk:sdp-internal
1. $\langle 4 \rangle = \{0, 4, 8\}$和$\langle 3 \rangle = \{0, 3, 6, 9\}$都是正规子群，因为$\mathbb{Z}/12$是阿贝尔群。它们的交只有$0$，所以它们的和共有$3 \cdot 4 = 12$个元素，就是整个$\mathbb{Z}/12$。乘积同构于$\mathbb{Z}/3 \times \mathbb{Z}/4$。
2. $U(8) = \langle 3 \rangle \times \langle 5 \rangle$，因为$\langle 3 \rangle = \{1, 3\}$和$\langle 5 \rangle = \{1, 5\}$的交只有$1$，且$3 \cdot 5 = 15 \equiv 7$。数对$\langle 3 \rangle$和$\langle 7 \rangle$也可以。
3. 阶为 4 的群由@cor:act-order-p-squared可知是阿贝尔群，阶为 2 的群是循环群。所以$H \times K$是阿贝尔群，而$D_4$不是，因为$s r s^{-1} = r^{-1} \neq r$。
:::

::: answer chk:sdp-semidirect
1. $(1, 1)(3, 1) = (1 + 2 \cdot 3, 2) = (0, 2)$和$(3, 1)(1, 1) = (3 + 2 \cdot 1, 2) = (5, 2)$。两个乘积不同，所以这个群不是阿贝尔群。
2. 由$y = 2x + 1$得$x = 3(y - 1) = 3y + 2$，因为$3 \cdot 2 = 6 \equiv 1$模 5 同余于 1。所以逆映射是$x \mapsto 3x + 2$。
3. 要使$a^3 \equiv 1$模 9 成立。因为$4^3 = 64 = 63 + 1$且$7^3 = 343 = 342 + 1$，而其余的单位$2, 5, 8$的立方都模 9 同余于$8, 8, 8$，所以答案是$a \in \{1, 4, 7\}$。
:::

::: answer chk:sdp-classify
1. 模 13 有$3^3 = 27 \equiv 1$和$9^3 = 729 \equiv 1$，所以$a \in \{1, 3, 9\}$。由于$9 = 3^2$，单位$3$和$9$给出同构的半直积。单位$1$给出循环群$\mathbb{Z}/39$。
2. 对$15 = 3 \cdot 5$，$3$不整除$5 - 1 = 4$，所以只有一个群：$\mathbb{Z}/15$。对$57 = 3 \cdot 19$，$3$整除$18$，所以有两个群。
3. $(1, 1)^2 = (1 + 7 \cdot 1, 0) = (0, 0)$。因为$(0, 1)^{-1} = (0, 1)$，得$(0, 1)(1, 0)(0, 1) = (7, 1)(0, 1) = (7, 0)$。所以用$(0, 1)$做共轭会把$(1, 0)$变成它的逆元。
:::

::: answer chk:sdp-extensions
1. $\mathbb{Z}/9$中阶为 3 的子群只有一个，就是$\langle 3 \rangle$。补子群应当是阶为 3 的子群，且与$\langle 3 \rangle$的交只有$0$，而这样的子群不存在。
2. 是。$V$是$S_4$的正规子群，$H \cong S_3$的阶为 6。$V$中除$e$以外的每个元素都会移动 4，所以$V \cap H = \{e\}$，且$|VH| = 4 \cdot 6 = 24$。因此$H$是一个补，故$S_4 \cong V \rtimes S_3$。
3. 都不行。在每种情形中，$|N| = 4$和$[G : N] = 2$都有公因数 2。
:::

::: answer chk:sdp-wreath
1. $|S_3 \wr S_2| = 6^2 \cdot 2 = 72$ 和 $|\mathbb{Z}/3 \wr S_8| = 3^8 \cdot 8! = 6561 \cdot 40320 = 264\,539\,520$。
2. 四分之一周旋转把$e_1 \mapsto e_2$、把$e_2 \mapsto -e_1$，对应的矩阵是$\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$。关于$y = x$的反射交换$e_1$和$e_2$，对应的矩阵是$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$。
3. 取$\sigma = (1\ 2\ 3)$时，由@eq:sdp-shuffle得$\varphi_\sigma(1, 1, 0) = (0, 1, 1)$，因为位置$\sigma(i)$处的元素取自位置$i$。所以乘积是$\big((1, 0, 0) + (0, 1, 1), \ \sigma\big) = \big((1, 1, 1), (1\ 2\ 3)\big)$。
:::

## 练习题

::: solution exr:sdp-orders
1. 由@prop:sdp-order-lcm可知，$(1, 1)$的阶为$\operatorname{lcm}(4, 6) = 12$，$(2, 3)$的阶为$\operatorname{lcm}(2, 2) = 2$，$(3, 2)$的阶为$\operatorname{lcm}(4, 3) = 12$。最大阶是$12$，因为每一个阶都整除$\operatorname{lcm}(4, 6)$。
2. 不：$\mathbb{Z}/2 \times \mathbb{Z}/4$中每个元素的阶都不超过 4。是：因为$\gcd(4, 9) = 1$，由@thm:sdp-crt得$\mathbb{Z}/4 \times \mathbb{Z}/9 \cong \mathbb{Z}/36$。
3. $((1\ 2\ 3), 1)$的阶是$\operatorname{lcm}(3, 2) = 6$。
:::

::: solution exr:sdp-recognise
1. 是。$\langle 2 \rangle$的阶为 5，$\langle 5 \rangle$的阶为 2，两者都是正规子群，它们的交只有$0$，它们的和有 10 个元素。所以$\mathbb{Z}/10 \cong \mathbb{Z}/5 \times \mathbb{Z}/2$。
2. 不。$K = \{0, 4\} \subseteq H$，所以$H \cap K = K$，且$H + K = H \neq G$。
3. 不。$H \cap K = \{e\}$且$HK = S_3$，但$K$不是正规子群：$(1\ 3)(1\ 2)(1\ 3) = (2\ 3) \notin K$。
4. 是。$V_4$是阿贝尔群，所以两个子群都是正规的；它们的交只有$e$，且$HK$有 4 个元素。
:::

::: solution exr:sdp-small-semidirect
1. $(1, 1)(2, 1) = (1 + 2 \cdot 2, 2) = (0, 2)$ 和 $(2, 1)(1, 1) = (2 + 2 \cdot 1, 2) = (4, 2)$。
2. $(0, 1)^k = (0, k)$，所以$(0, 1)$的阶是 4。对$(1, 1)$：$(1, 1)^2 = (1 + 2, 2) = (3, 2)$，$(1, 1)^3 = (3 + 4, 3) = (2, 3)$，且$(1, 1)^4 = (2 + 8, 0) = (0, 0)$。所以$(1, 1)$的阶是 4。
3. $(1, 1)^{-1} = (1, 1)^3 = (2, 3)$。作为检验，$(1, 1)(2, 3) = (1 + 2 \cdot 2, 0) = (0, 0)$。
:::

::: solution exr:sdp-split-or-not
1. 可分裂，补为$\langle 3 \rangle = \{0, 3\}$。
2. 可分裂，补为$\langle (0, 1) \rangle$。
3. 不分裂。补的阶应当是 4。阶为 4 的循环子群由$(1, 0)$、$(3, 0)$、$(1, 1)$或$(3, 1)$生成，而它们的平方都等于$(2, 0)$。阶为 4 的另一个子群是$\{(0, 0), (2, 0), (0, 1), (2, 1)\}$。它们全都包含$(2, 0)$。
4. 不分裂。阶为4的唯一子群是$\langle 2 \rangle$，其中包含$4$。
:::

::: solution exr:sdp-units-16
1. $U(16) = \{1, 3, 5, 7, 9, 11, 13, 15\}$。5的幂是$5, 9, 13, 1$，所以$\langle 5 \rangle$的阶为4，且$-1 = 15 \notin \langle 5 \rangle$。该群是阿贝尔群，因此两个子群都是正规的，它们只交于$1$，且它们的乘积有$2 \cdot 4 = 8$个元素。
2. $U(20) \cong U(4) \times U(5) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$，因为$U(4) = \{1, 3\}$且$U(5)$是由2生成的4阶循环群。
3. 是的。$U(15) \cong U(3) \times U(5) \cong \mathbb{Z}/2 \times \mathbb{Z}/4 \cong U(16)$。
:::

::: solution exr:sdp-dihedral-product
1. $r^2$的阶为$m$，而$H = \{r^{2i}, r^{2i} s : 0 \leq i < m\}$有$2m$个元素。子群$\langle r^2 \rangle$在$H$中的指数为2，且$s r^2 s^{-1} = r^{-2}$。所以$H = \langle r^2 \rangle \rtimes \langle s \rangle$，其中$s$通过反演作用，而$H \cong D_m$由@prop:sdp-dihedral和@thm:sdp-internal-semidirect实现。
2. $H$的指数是2，因此由@prop:hom-index-two可知它是正规子群。$r^m$与$r$可交换，因为$r^{2m} = e$，所以$s r^m s^{-1} = r^{-m} = r^m$。于是$K$是中心元，因此是正规的。若$r^m = r^{2i}$，则$2m$整除奇数$m - 2i$。所以$r^m \notin H$，且$H \cap K = \{e\}$。
3. $|HK| = 2m \cdot 2 = |D_n|$，所以$D_n$是$H$与$K$的内部直积，且由@thm:sdp-internal-direct得$D_n \cong D_m \times \mathbb{Z}/2$。当$m$为偶数时，$r^m$是$r$的偶次幂，所以$K \subseteq H$。
:::

::: solution exr:sdp-compute
1. 测试`TestTwelve`发现一个阶为1的元素，一个阶为2的元素，两个阶为3的元素，六个阶为4的元素，以及两个阶为6的元素。中心是$\{(0, 0), (0, 2)\}$，阶为2。
2. $\mathbb{Z}/12$有一个阶为 12 的元素。$\mathbb{Z}/6 \times \mathbb{Z}/2$有三个阶为 2 的元素。$D_6$有七个阶为 2 的元素。$A_4$有三个阶为 2 的元素和八个阶为 3 的元素。$G$只有一个阶为 2 的元素，所以它不等于其中任何一个。
3. $(0, 1)^k = (0, k)$，所以$(0, 1)$的阶为4。对任意$(n, h)$，有$(n, h)(0, 2) = (n, h + 2)$和$(0, 2)(n, h) = ((-1)^2 n, h + 2) = (n, h + 2)$。
:::

::: solution exr:sdp-aut-v4
1. 自同构保持元素的阶，所以它把三个2阶元素映射到它们自身。自同构由这些像决定，因此$\operatorname{Aut}(V_4)$嵌入$S_3$。反过来，$\{a, b, c\}$中两个不同元素的乘积是第三个元素。满足$\pi(e) = e$的$\{a, b, c\}$的置换$\pi$保持这一规则，所以它是同态。因此$\operatorname{Aut}(V_4) \cong S_3$。
2. 由@chk:sdp-extensions，$S_4 \cong V \rtimes_\varphi H$，其中$H$是4的稳定子，通过共轭作用。若$h \in H$与$(1\ 2)(3\ 4)$可交换，则$(h(1)\ h(2))(h(3)\ 4) = (1\ 2)(3\ 4)$，所以$h(3) = 3$。同样，$h$固定2和1，所以$h = e$。因此$H \to \operatorname{Aut}(V)$是单射；又因两群的阶都是6，它也是满射。
:::

::: solution exr:sdp-wreath-action
1. 单位元$(e, e)$固定每一个点。对两个元素，
$$ (g, \sigma) \cdot \big((g', \tau) \cdot (i, x)\big) = (g, \sigma) \cdot (\tau(i), g'_{\tau(i)} x) = (\sigma\tau(i), \ g_{\sigma\tau(i)} \, g'_{\tau(i)} x) . $$
乘积$(g \, \varphi_\sigma(g'), \sigma\tau)$在位置$\sigma\tau(i)$处有元素$g_{\sigma\tau(i)} \, g'_{\sigma^{-1}\sigma\tau(i)} = g_{\sigma\tau(i)} \, g'_{\tau(i)}$，因此得到同一个点。
2. 若$(g, \sigma)$固定每一个点，则对所有$i$有$\sigma(i) = i$，所以$\sigma = e$；并且对所有$x$有$g_i x = x$，所以当$G$忠实作用时$g_i = e$。
3. $\mathbb{Z}/2 = S_2$在两点上忠实作用，所以$\mathbb{Z}/2 \wr S_n$在$2n$个点上忠实作用。在`TestHyperoctahedral`中，第$i$个副本是一对$\{e_i, -e_i\}$。
:::

::: solution exr:sdp-normal-sylow
设$Q$是阶为$q^b$的Sylow $q$-子群。由拉格朗日定理，$|P \cap Q|$整除$|P|$和$q^b$，所以$P \cap Q = \{e\}$。由于$P$正规，$PQ$是子群，由@prop:cos-product-formula知其阶为$|P||Q| = |G|$。所以$Q$是补子群。对$|G| = p^a q$，有$G \cong P \rtimes \mathbb{Z}/q$。
:::

::: solution exr:sdp-cube-rotations
1. $-I$与每一个矩阵可交换，且 $\det(-I) = (-1)^3 = -1$。
2. $R$是$\det \colon B_3 \to \{\pm 1\}$的核，所以它是指数为2的正规子群。子群$\{I, -I\}$是中心的，所以是正规的。它与$R$只交于$I$，因为$\det(-I) = -1$。所以$|R \{\pm I\}| = 24 \cdot 2 = 48 = |B_3|$，且@def:sdp-internal-direct成立。
3. 由@thm:sdp-internal-direct，$B_3 \cong R \times \mathbb{Z}/2 \cong S_4 \times \mathbb{Z}/2$。
:::

::: solution exr:sdp-rubik-positions
1. 是的：扭转量之和为$3 \equiv 0$，其他都不变。
2. 是的：翻转次数的总和模2等于$12 \equiv 0$。这个位置称为超级翻转。
3. 不对：角块的排列是奇数，边块的排列是偶数。
4. 是的：两个排列都是奇排列，扭转量和翻转量都是0。
:::

::: solution exr:sdp-coprime-split
1. $G$是阿贝尔群，所以$(gh)^m = g^m h^m$，且$H$对乘积和逆元封闭；$K$也一样。若$g \in H \cap K$，则$g$的阶整除$\gcd(m, n) = 1$，所以$g = e$。
2. $g = g^{um + vn} = g^{um} g^{vn}$。由于$(g^{um})^n = (g^{mn})^u = e$且由@prop:grp-order-divides知$(g^{vn})^m = e$，所以$g^{um} \in K$且$g^{vn} \in H$。
3. 若素数$p$整除$|H|$，则由柯西定理存在阶为$p$的$h \in H$。于是$p$整除$m$。所以$|H|$的素因子都来自$m$，$|K|$的素因子都来自$n$。由于$H \cap K = \{e\}$且$HK = G$，$|H||K| = mn$，从而$|H| = m$且$|K| = n$。
:::

::: solution exr:sdp-projection
对于$n \in N$和$h \in H$，
$$ (n, e)(e, h)(n, e)^{-1} = (n, h)(n^{-1}, e) = (n \, \varphi_h(n)^{-1}, h) . $$
这属于$\{(e, h)\}$当且仅当$\varphi_h(n) = n$。所以2蕴含1。若$\varphi$是平凡的，则乘积是逐位相乘，且$(n, k)(e, h)(n, k)^{-1} = (e, khk^{-1})$，所以1蕴含2。对投影，$(n_1, h_1)(n_2, h_2) = (n_1 \varphi_{h_1}(n_2), h_1 h_2)$，且它对所有选择都有像$n_1 \varphi_{h_1}(n_2)$等于$n_1 n_2$，当且仅当$\varphi$是平凡的。所以1与3等价。$N$的副本总是正规的，两个副本相交于$(e, e)$，它们的乘积是$G$。由@def:sdp-internal-direct，$G$是它们的内直积，当且仅当$H$的副本是正规的，即$\varphi$是平凡的。
:::

::: solution exr:sdp-eight-by-two
1. $(n, 1)(n, 1) = (n + a n, 1 + 1) = ((1 + a)n, 0)$.
2. 在$N$中，唯一的2阶元素是$(4, 0)$。元素$(n, 1)$的阶为2，当且仅当$(1 + a)n \equiv 0$模8成立。对$a = 1$和$a = 5$，这意味着$2n \equiv 0$或$6n \equiv 0$，所以$n \in \{0, 4\}$。对$a = 3$，这意味着$4n \equiv 0$，所以$n$是偶数。对$a = 7$，它对$n$的全部8个值都成立。计数为$3, 5, 3, 9$。
3. 对$a = 1$，该群是阿贝尔群，中心有16个元素。设$a \neq 1$。则$(m, 1)(1, 0) = (m + a, 1)$与$(1, 0)(m, 1) = (1 + m, 1)$不同，所以没有$(m, 1)$是中心元。元素$(m, 0)$与$N$和$(0, 1)(m, 0) = (am, 1)$可交换，而与$(m, 0)(0, 1) = (m, 1)$不可交换。所以当$(a - 1)m \equiv 0$模8时，$(m, 0)$是中心元。这样$a = 3$有2个，$a = 5$有4个，$a = 7$有2个。
4. 配对 (中心元素, 阶为2的元素) 是 $(16, 3)$、$(2, 5)$、$(4, 3)$ 和 $(2, 9)$，彼此不同。
:::

::: solution exr:sdp-many-factors
对于$i \neq j$，$H_i \cap H_j$位于$H_i \cap \prod_{l \neq i} H_l = \{e\}$中，因此$H_i$与$H_j$的元素由@lem:sdp-commute可交换。故该映射是同态，且是满射，因为$G = H_1 \cdots H_k$。若$h_1 \cdots h_k = e$，则$h_i^{-1} = \prod_{l \neq i} h_l$，在将$h_i$移到前面后成立。所以$h_i \in H_i \cap \prod_{l \neq i} H_l$，且$h_i = e$。核是平凡的。在$V_4 = \{e, a, b, c\}$中，三个子群$\langle a \rangle$、$\langle b \rangle$和$\langle c \rangle$两两交于$e$，但$\langle a \rangle \times \langle b \rangle \times \langle c \rangle$有8个元素，$V_4$有4个元素。
:::

::: solution exr:sdp-sylow-symmetric
1. 共轭重新命名这些点：$d a d^{-1} = (d(1)\ d(2)\ d(3)) = (4\ 5\ 6) = b$，同样地，$d b d^{-1} = c$和$d c d^{-1} = a$也是如此。三个循环$a$、$b$、$c$互不相交，因此$N = \langle a, b, c \rangle \cong (\mathbb{Z}/3)^3$，且$d$正规化$N$。$N$中的元素保持每个块不变，而$d$和$d^2$则移动这些块，因此$N \cap \langle d \rangle = \{e\}$。由$d$进行共轭会沿着块的3循环移动坐标，如@eq:sdp-shuffle所示。由@thm:sdp-internal-semidirect可知，$P \cong \mathbb{Z}/3 \wr \mathbb{Z}/3$。
2. $|P| = 3^3 \cdot 3 = 81$。在$9!$中，因子$3$和$6$各贡献一个 3，$9$贡献两个，所以$3^4$是整除$9!$的最大的 3 的幂。
3. 先应用$d$，再应用$a$：$1 \mapsto 4 \mapsto 7 \mapsto 2 \mapsto 5 \mapsto 8 \mapsto 3 \mapsto 6 \mapsto 9 \mapsto 1$。所以$ad = (1\ 4\ 7\ 2\ 5\ 8\ 3\ 6\ 9)$。
4. $N$中的元素$(t, e)$与$d$可交换，当且仅当洗牌固定$t$，即$t = (i, i, i)$；这些是$abc$的幂。满足$\sigma \neq e$的元素$(t, \sigma)$不是中心元：当$\varphi_\sigma(s) \neq s$时$(t, \sigma)(s, e) = (t + \varphi_\sigma(s), \sigma)$与$(s, e)(t, \sigma) = (s + t, \sigma)$不同，例如$s = (1, 0, 0)$。
:::

::: solution exr:sdp-order-eight
1. 若每个$x$都满足$x^2 = e$，则$xy = (xy)^{-1} = y^{-1} x^{-1} = yx$，所以$G$是阿贝尔群。于是$G$是$\mathbb{Z}/2$上维数为3的向量空间，所以$G \cong (\mathbb{Z}/2)^3$。
2. $N = \langle a \rangle$的指数为2，所以它是正规的，且$G = N \cup bN$。用$b$共轭把$a$映到$N$中一个4阶元素，该元素是$a$或$a^{-1}$。由于$G/N$的阶为2，$b^2 \in N$。若$b^2 = a^{\pm 1}$，则$b$的阶为8，这是已讨论过的情况。所以$b^2 \in \{e, a^2\}$。
3. 若$bab^{-1} = a$且$b^2 = e$，则$G = \langle a \rangle \times \langle b \rangle \cong \mathbb{Z}/4 \times \mathbb{Z}/2$。若$bab^{-1} = a$且$b^2 = a^2$，则$G$是阿贝尔群且$(ab)^2 = a^2 b^2 = a^4 = e$，因此$ab$是第一种情况中$b$的一种新选择。若$bab^{-1} = a^{-1}$且$b^2 = e$，则$G \cong \mathbb{Z}/4 \rtimes \mathbb{Z}/2 \cong D_4$由@prop:sdp-dihedral得出。若$bab^{-1} = a^{-1}$且$b^2 = a^2$，则$a \mapsto i$，$b \mapsto j$与$Q_8$同构，因为$j i j^{-1} = -i$且$j^2 = -1 = i^2$。
:::

::: solution exr:sdp-schur-zassenhaus-abelian
1. $s_Q t_Q^{-1}$位于$N$中，因为$s_Q$和$t_Q$位于同一个陪集。由于$N$是阿贝尔群，$\prod_Q s_Q t_Q^{-1} \cdot \prod_Q t_Q u_Q^{-1} = \prod_Q s_Q u_Q^{-1}$成立。集合$nS$包含陪集$n s_Q N = Q$中的元素$n s_Q$，因为$N$是正规子群，所以$d(nS, S) = \prod_Q n = n^k$成立。
2. 陪集$gQ$包含$g s_Q$，所以$gS$是一个横截系。则$d(gS, gT) = \prod_Q g s_Q t_Q^{-1} g^{-1} = g \, d(S, T) \, g^{-1}$，因为由$g$作共轭是$N$的自同构。由第1部分可知，该关系是等价关系，且$g$把等价的横截系映为等价的横截系。
3. 映射$n \mapsto n^k$是阿贝尔群$N$的同态。若$n^k = e$，则$n$的阶整除$\gcd(k, m) = 1$。所以它是$N$的双射。对横截面$S$和$T$，$d(nS, T) = n^k d(S, T)$，此式恰好对一个$n$取值为$e$。所以恰好有一个$n$把$S$的类映到$T$的类。
4. 由第3部分可知有$|N| = m$个类，且$G$在这些类上传递作用。由轨道-稳定子定理，某个类的稳定子$H$的阶为$|G|/m = k$，并且由于$N$作用自由，有$H \cap N = \{e\}$。因此$|HN| = km = |G|$，且$H$是$N$的补。
:::

::: solution exr:sdp-order-twelve
1. @ex:sdp-order-12的四个群互不同构。$\mathbb{Z}/12$是循环群，$\mathbb{Z}/6 \times \mathbb{Z}/2$是阿贝尔群但不是循环群。$D_6$不是阿贝尔群，也没有阶为4的元素，而$\mathbb{Z}/3 \rtimes \mathbb{Z}/4$有六个阶为4的元素。
2. 由@thm:syl-third可知，Sylow 3-子群的个数为1或4。若为4，则它们两两相交于$e$，共产生8个阶为3的元素。一个Sylow 2-子群有4个元素，其中没有阶为3的元素，因此它由剩下的4个元素组成。所以它是唯一的，且是正规子群；记为$V$。Sylow 3-子群是一个补，所以$G \cong V \rtimes \mathbb{Z}/3$。若作用平凡，则$G$是直积，其Sylow 3-子群正规，与假设矛盾。群$\operatorname{Aut}(\mathbb{Z}/4) \cong U(4)$的阶为2，所以没有阶为3的元素。因此$V \cong V_4$。
3. 由@exr:sdp-aut-v4，$\operatorname{Aut}(V_4) \cong S_3$，其中有两个阶为3的元素，互为逆元。所以非平凡的作用把生成元映到两个3-循环之一，而$\alpha(h) = -h$对$\mathbb{Z}/3$的反演交换这两个选择。由@prop:sdp-isomorphic-twists可知，它们给出同构的群。在$A_4$中，子群$V$是正规的，其补为$\langle (1\ 2\ 3) \rangle$，且$A_4$不是阿贝尔群，所以$A_4$就是这个群。
:::

::: solution exr:sdp-sylow-iterated
1. $|P_k| = |P_{k-1}|^p \cdot p$。若$|P_{k-1}| = p^{e}$且$e = 1 + \dots + p^{k-2}$，则$|P_k| = p^{pe + 1}$且$pe + 1 = 1 + p + \dots + p^{k-1}$。
2. 在$1, \dots, p^k$中，有$p^{k-i}$个$p^i$的倍数。能被恰好$p^j$整除的数计为$i = 1, \dots, j$。因此，$p$在$(p^k)!$中的指数是$p^{k-1} + \dots + p + 1$。由@exr:sdp-wreath-action可知，$P_k$忠实作用于$p^k$个点，所以它是该阶的$S_{p^k}$的一个子群。
3. 同样地，$p$在$n!$中的指数是$\sum_{i \geq 1} \lfloor n / p^i \rfloor$，且$\lfloor n / p^i \rfloor = \sum_{j \geq i} a_j p^{j - i}$。对$i$求和得到$\sum_j a_j (1 + p + \dots + p^{j-1})$。$P_j$的乘积使用$\sum_j a_j p^j = n$个点，其阶恰好为这个数。
:::
