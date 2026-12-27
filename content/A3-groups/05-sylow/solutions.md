---
title: 答案与解法
---

## 自我检测

::: answer chk:syl-question
1. $40 = 8 \cdot 5$，所以 Sylow 2-子群的阶为 8，Sylow 5-子群的阶为 5。
2. 在$\mathbb{Z}/12$中，它是$\{0, 4, 8\}$，阶为3。在$\mathbb{Z}/9$中，它是整个群，因为$9 = 3^2$。
3. $n_2 = 5$，每个反射对应一个子群 $\{e, sr^i\}$，以及 $n_5 = 1$，它们都是旋转。
4. 阶为 12 时，$n_3$ 整除 4，且模 3 余 1，所以 $n_3 \in \{1, 4\}$。阶为 15 时，$n_3$ 整除 5，且模 3 余 1，所以 $n_3 = 1$。
:::

::: answer chk:syl-existence
1. $20 = 4 \cdot 5$，所以 $\binom{20}{4} \equiv 5 \equiv 1 \pmod 2$。而且 $10 = 5 \cdot 2$，所以 $\binom{10}{5} \equiv 2 \pmod 5$。确实 $\binom{20}{4} = 4845$ 和 $\binom{10}{5} = 252$。
2. $X$ 有 $\binom{6}{3} = 20$ 个元素，且 $20 \equiv 2 \pmod 3$。$A_3$ 的稳定子是 $A_3$，因为 $gA_3 = A_3$ 当且仅当 $g \in A_3$。
3. 它是 $G$ 作用在 $X$ 上时 $X$ 中点 $A$ 的稳定子，而由 @prop:act-stabilizer-subgroup，稳定子是子群。
:::

::: answer chk:syl-conjugacy
1. 一个阶为 7 的子群的共轭仍是阶为 7 的子群，所以该子群等于它的所有共轭。这也可以由 @cor:syl-normal-iff-unique 得到，因为 7 是能整除 21 的 7 的最高幂。
2. $48 = 16 \cdot 3$。所以 $n_2$ 整除 3 且为奇数：$n_2 \in \{1, 3\}$。而 $n_3$ 整除 16 且模 3 余 1：$n_3 \in \{1, 4, 16\}$。
3. $n_3 = [G : N_G(P)]$，所以 $|N_G(P)| = 24/4 = 6$。
4. 它们的交集是每个子群的子群，因此其阶整除5。它不是5，因为这两个子群互不相同。所以它是1。
:::

::: answer chk:syl-matrix
1. $(49 - 1)(49 - 7) = 48 \cdot 42 = 2016 = 7 \cdot 288$。Sylow 7-子群的阶为 7，而 $U_2(\mathbb{F}_7)$ 是其中之一。
2. 映射$b \mapsto \begin{bmatrix} 1 & b \\ 0 & 1 \end{bmatrix}$是从$\mathbb{Z}/p$到$U_2(\mathbb{F}_p)$的双射，且矩阵$b$与矩阵$b'$的乘积是矩阵$b + b'$。因此，它是一个同构。
3. $2^{4 \cdot 3/2} = 2^6 = 64$。确实 $|\mathrm{GL}_4(\mathbb{F}_2)| = 15 \cdot 14 \cdot 12 \cdot 8 = 20160 = 64 \cdot 315$。
:::

::: answer chk:syl-not-simple
1. $77 = 7 \cdot 11$和$7 \nmid 10$成立，因此@prop:syl-order-pq-cyclic适用。
2. 不对。阶为7的子群由@cor:syl-normal-iff-unique可知是正规子群，且它既不是$\{e\}$，也不是整个群。
3. 元素的阶是一个数。阶为 3 的元素属于一个阶为 3 的子群，阶为 5 的元素属于一个阶为 5 的子群。
4. 105，108，112，120，132，144 和 150。
:::

::: answer chk:syl-frattini
1. 取 $x = (1\ 2)$，它固定 4。那么 $h = (1\ 4)(1\ 2) = (1\ 2\ 4)$ 是偶置换，且 $(1\ 2\ 4)(1\ 2) = (1\ 4)$。
2. $P$ 是 $H$ 的唯一 Sylow $p$-子群，由 @cor:syl-normal-iff-unique 可知。对 $g \in G$，共轭 $gPg^{-1}$ 落在 $H$ 中，因为 $H$ 是正规子群，而且它是 $H$ 的 Sylow $p$-子群。所以 $gPg^{-1} = P$。
3. 它说的是 $G = G \, N_G(P)$，这对任何子群都成立。只有当 $H$ 严格小于 $G$ 时，这个论证才有实质内容。
:::

## 练习题

::: solution exr:syl-small-groups
1. 如同 @ex:syl-examples：$n_2 = 3$，其子群为 $\{e, (1\ 2)\}$、$\{e, (1\ 3)\}$、$\{e, (2\ 3)\}$，还有 $n_3 = 1$，具有 $A_3$。这里 3 整除 3 且为奇数，1 整除 2。
2. $|D_5| = 10$。Sylow 2-子群是 $\{e, sr^i\}$（$i = 0, \dots, 4$），所以 $n_2 = 5$ 整除 5 且为奇数。Sylow 5-子群是 $\langle r \rangle$，所以 $n_5 = 1$。
3. $\mathbb{Z}/12$是循环群，因此它含有每个阶的一个子群。Sylow 2-子群是$\{0, 3, 6, 9\}$，Sylow 3-子群是$\{0, 4, 8\}$。
:::

::: solution exr:syl-admissible-orders
1. $20 = 4 \cdot 5$：$n_2 \in \{1, 5\}$和$n_5 = 1$。Sylow 5-子群是正规的。
2. $42 = 2 \cdot 3 \cdot 7$：$n_2 \in \{1, 3, 7, 21\}$、$n_3 \in \{1, 7\}$和$n_7 = 1$。Sylow 7-子群是正规的。
3. $63 = 9 \cdot 7$：$n_3 \in \{1, 7\}$和$n_7 = 1$。7阶Sylow子群是正规的。
4. $100 = 4 \cdot 25$：$n_2 \in \{1, 5, 25\}$和$n_5 = 1$。5阶Sylow子群是正规的。
:::

::: solution exr:syl-gl2-f2
写出$A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$、$B = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}$、$C = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$和$D = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$。每个$A$、$B$、$C$的平方都是$I$，所以Sylow 2-子群是$\{I, A\}$、$\{I, B\}$和$\{I, C\}$，且$n_2 = 3$。矩阵$D$满足$D^2 = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$和$D^3 = I$，所以Sylow 3-子群是$\{I, D, D^2\}$。子群$U_2(\mathbb{F}_2)$是$\{I, A\}$。
:::

::: solution exr:syl-order-45
$45 = 9 \cdot 5$。数$n_3$整除5，且模3余1；由于$5 \equiv 2$，所以$n_3 = 1$。数$n_5$整除9，且模5余1；由于$3 \equiv 3$和$9 \equiv 4$，所以$n_5 = 1$。由@cor:syl-normal-iff-unique，两个Sylow子群都是正规的。
:::

::: solution exr:syl-pq-examples
1. $3 \nmid 4$、$3 \nmid 10$和$5 \nmid 6$，所以@prop:syl-order-pq-cyclic适用于$15$、$33$和$35$。
2. 对于$21 = 3 \cdot 7$，$n_7 = 1$的计数仍然成立。但$n_3$整除7且$7 \equiv 1 \pmod 3$，所以$n_3 = 7$是允许的，因此无法得出阶为3的子群是正规的。
3. 对于素数$q > 3$，条件是$3 \nmid q - 1$，即$q \equiv 2 \pmod 3$：$q = 5, 11, 17, 23, \dots$。对于$q = 2$，阶为6的群$S_3$不是循环群；对于$q = 3$，阶为9的群$\mathbb{Z}/3 \times \mathbb{Z}/3$也不是循环群。
:::

::: solution exr:syl-not-simple-orders
1. $20 = 4 \cdot 5$：$n_5$整除4且模5余1，所以$n_5 = 1$，Sylow 5-子群是正规的。
2. $80 = 16 \cdot 5$：$n_5 \in \{1, 16\}$。如果$n_5 = 16$，则有$16 \cdot 4 = 64$个阶为5的元素。Sylow 2-子群有16个元素，都不构成阶为5的元素，所以它由其余16个元素组成，且$n_2 = 1$。无论哪种情况，都有某个Sylow子群是正规的。
3. $105 = 3 \cdot 5 \cdot 7$：$n_5 \in \{1, 21\}$和$n_7 \in \{1, 15\}$。若两者都大于1，则有$21 \cdot 4 = 84$个阶为5的元素和$15 \cdot 6 = 90$个阶为7的元素，而$84 + 90 > 105$。
:::

::: solution exr:syl-units
$U(13)$是模13的12个非零剩余类组成的集合。它的Sylow 2-子群是$\{1, 5, 8, 12\}$：$5^2 = 25 \equiv 12$、$5^3 \equiv 60 \equiv 8$和$5^4 \equiv 1$，所以它是循环群，由5生成。它的Sylow 3-子群是$\{1, 3, 9\}$。

$U(28) = \{1, 3, 5, 9, 11, 13, 15, 17, 19, 23, 25, 27\}$。满足$x^2 \equiv 1 \pmod{28}$的元素是$1, 13, 15, 27$：例如$13^2 = 169 = 6 \cdot 28 + 1$。它们构成Sylow 2-子群，它不是循环群，因为它没有阶为4的元素。Sylow 3-子群是$\{1, 9, 25\}$，因为$9^2 = 81 \equiv 25$和$9^3 \equiv 225 \equiv 1$。
:::

::: solution exr:syl-gl2-f3
1. $U_2(\mathbb{F}_3)$由$\begin{bmatrix} 1 & b \\ 0 & 1 \end{bmatrix}$组成，其中$b = 0, 1, 2$。用交换矩阵$W$作共轭，该矩阵的逆就是它自身，它交换行和列，所以共轭由$\begin{bmatrix} 1 & 0 \\ b & 1 \end{bmatrix}$组成，其中$b = 0, 1, 2$。
2. 4个Sylow 3-子群各有2个阶为3的元素，其中两个只在$I$处相交。所以$G$有8个阶为3的元素。
3. $48 = 16 \cdot 3$，所以$n_2$整除3且是奇数：$n_2 \in \{1, 3\}$。值3是允许的。
:::

::: solution exr:syl-dihedral
1. $|D_n| = 2n$，其中$n$是奇数。每个阶为$p$的幂的元素都是旋转，因为反射的阶为2。所以Sylow $p$-子群包含在循环群$\langle r \rangle$中，而它每个阶只有一个子群。所以$n_p = 1$。整除$2n$的2的最大幂是2，每个$n$个反射给出一个阶为2的子群$\{e, sr^i\}$。
2. $|D_6| = 12 = 4 \cdot 3$。旋转$r^3$与每个元素交换，因为$sr^3 = r^{-3}s = r^3 s$。所以$\{e, r^3, sr^i, sr^{i+3}\}$是$i = 0, 1, 2$的一个阶为4的子群，这样的子群有三个，且互不相同。由@thm:syl-third有$n_2 \in \{1, 3\}$，所以$n_2 = 3$；且每个子群都是它自身的正规化子，因为$[D_6 : N] = 3$给出$|N| = 4$。
:::

::: solution exr:syl-compute
1. 对`Primes(n)`中的每个$n$和每个$p$，调用`Admissible(n, p)`。当$p = 2$时，出现次数最多的值是12，出现于$n = 630 = 2 \cdot 315$和$n = 990 = 2 \cdot 495$：奇数部分315和495各有12个因数，且它们全是奇数，所以全部都是允许的。
2. `Open(999)`返回92个阶，从12到992。其中包含阶60、168、360、504和660。
:::

::: solution exr:syl-binomial-proof
1. $\binom{n}{p^k} = \frac{n (n - 1) \cdots (n - p^k + 1)}{p^k (p^k - 1) \cdots 1}$。因式$n / p^k = m$来自首项，其余项配对为$(n - i)/(p^k - i)$，其中$1 \leq i < p^k$。
2. 因为$i < p^k$，所以$v < k$。记$n - i = p^v (n/p^v - i/p^v)$。这里$n/p^v$是$p$的倍数，因为$p^k$整除$n$和$v < k$，而$i/p^v$不是。所以$n/p^v - i/p^v$不是$p$的倍数。$p^k - i$也一样。
3. 设$a_i = (n - i)/p^v$和$b_i = (p^k - i)/p^v$。两者都模$p$同余于$-i/p^v$，所以$a_i \equiv b_i \not\equiv 0$。
4. 设$A$和$B$分别是$a_i$和$b_i$的乘积。第1部分给出$\binom{n}{p^k} B = m A$，由第3部分和欧几里得引理得到$A \equiv B \not\equiv 0 \pmod p$。所以$\binom{n}{p^k} B \equiv m B$，且可以约去$B$，因为$p \nmid B$：$\binom{n}{p^k} \equiv m \pmod p$。
:::

::: solution exr:syl-normalizer-overgroup
设$M = N_G(H)$，所以$H$在$M$中正规。$P$是$H$的Sylow $p$-子群，因为$P \subseteq N_G(P) \subseteq H$。由群$M$中的@prop:syl-frattini，有$M = H \, N_M(P)$。但$N_M(P) \subseteq N_G(P) \subseteq H$，所以$M \subseteq H$。因为$H \subseteq M$，所以$M = H$。当$H = N_G(P)$时，这就是@prop:syl-normalizer-self。
:::

::: solution exr:syl-p-subgroup-normalizer
1. 对于$q \in Q$，有$qP = Pq$，因为$q$使$P$正规化。所以$QP = PQ$，于是$(QP)(QP) = Q(PQ)P = Q(QP)P = QP$，且$(QP)^{-1} = P^{-1}Q^{-1} = PQ = QP$。因此$QP$是子群。由@prop:cos-product-formula，得$|QP| = |Q| \, |P| / |Q \cap P|$，它是$p$的幂。
2. $QP$是包含$P$的$p$-子群。它的阶是整除$|G|$的$p$的幂，所以至多为$p^k = |P|$。因此$QP = P$，且$Q \subseteq P$。
3. 作用在$P$上的不动点$Q$满足$P \subseteq N_G(Q)$。由第2部分，交换$P$与$Q$的角色，得$P \subseteq Q$。两者阶都是$p^k$，所以$P = Q$。因此$P$是唯一的不动点，由@prop:act-fixed-points-mod-p得$n_p \equiv 1 \pmod p$。
:::

::: solution exr:syl-p2q
1. $n_p$整除$q$和$n_p \equiv 1 \pmod p$。因为$1 < q < p$，数$q$模$p$不等于1。所以$n_p = 1$，且Sylow $p$-子群是正规的。
2. $n_q$整除$p^2$，所以$n_q \in \{1, p, p^2\}$。因为$1 < p < q$，所以$p \not\equiv 1 \pmod q$。因此由$n_q > 1$得$n_q = p^2$，且$q$整除$p^2 - 1 = (p - 1)(p + 1)$。因为$0 < p - 1 < q$，欧几里得引理给出$q \mid p + 1$。因为$q > p$，所以$q = p + 1$。相差1的两个素数只能是2和3。
3. 这时阶为$2^2 \cdot 3 = 12$，而@prop:syl-not-simple的证明中的情形1表明$n_3 = 1$或$n_2 = 1$。
:::

::: solution exr:syl-a5-counts
1. $n_5 \in \{1, 6\}$，而$n_5 = 1$会给出一个阶为5的正规子群。所以$n_5 = 6$，其中有$6 \cdot 4 = 24$个阶为5的元素。
2. $n_3 \in \{1, 4, 10\}$，且$n_3 \neq 1$。如果$n_3 = 4$，对四个Sylow 3-子群的共轭作用给出同态$G \to S_4$。它的核是正规子群；因为作用是传递的，它不等于$G$，又因为$60 > 24$，它也不等于$\{e\}$。这与单群性矛盾，所以$n_3 = 10$。
3. $n_2 \in \{1, 3, 5, 15\}$。如果$n_2 = 3$，则该作用给出$G \to S_3$，其核既不是$G$也不是$\{e\}$，因为$60 > 6$。在$A_5$中，@ex:syl-counts找到了$n_5 = 6$和$n_3 = 10$。
:::

::: solution exr:syl-order-132
假设$G$是阶为132的单群。则$n_{11} \in \{1, 12\}$给出$n_{11} = 12$，所以有$12 \cdot 10 = 120$个阶为11的元素。接着$n_3 \in \{1, 4, 22\}$给出$n_3 \geq 4$，所以至少有$8$个阶为3的元素。如果$n_3 = 22$，则有44个这样的元素，且$120 + 44 > 132$。所以$n_3 = 4$，其中有8个阶为3的元素，剩下4个元素。Sylow 2-子群有4个元素，而其余元素中没有一个阶为3或11，所以它由这4个元素组成，且$n_2 = 1$。这与单群性矛盾。
:::

::: solution exr:syl-sylow-1872
1. 有限群$G$同构于一个置换群$G'$，由@thm:act-cayley可知。同构把子群映成同阶的子群，把共轭映成共轭。所以$G'$的每个命题都对应地给出$G$的同一命题。
2. $S_p$的Sylow $p$-子群的阶为$p$，因为$p$是整除$p!$的$p$的最大幂。$S_p$中阶为$p$的元素是$p$-轮换，共有$(p - 1)!$个。每个阶为$p$的子群含$p - 1$个这样的元素，且两个这样的子群只在$e$处相交。所以$n_p = (p - 1)!/(p - 1) = (p - 2)!$。由@thm:syl-third得$(p - 2)! \equiv 1 \pmod p$。两边乘以$p - 1 \equiv -1$：$(p - 1)! \equiv -1 \pmod p$。
3. $\{1, \dots, p^2\}$中$p$的倍数是$p, 2p, \dots, p \cdot p$。每个贡献一个因子$p$，最后一个$p^2$再多贡献一个。由欧几里得引理，其余的数与$p$互素。所以幂是$p^{p + 1}$。
4. $c_i$使互不相交的块移动，因此这些块可交换；而满足$0 \leq a_i < p$的乘积$c_1^{a_1} \cdots c_p^{a_p}$彼此不同。它们构成一个阶为$p^p$的子群$C$，并且让每个块保持不动。排列$t$把块$i$循环地送到块$i + 1$，并且$t c_i t^{-1} = c_{i+1}$成立，所以$tCt^{-1} = C$。满足$0 < j < p$的幂$t^j$会移动每个块，因此不在$C$中。所以陪集$C, tC, \dots, t^{p-1}C$互不相同，且$C \langle t \rangle = \bigcup_j t^j C$是子群，因为$t$使$C$正规化，并且$t^p = e$。其阶为$p \cdot p^p = p^{p+1}$；由第3部分可知，这就是一个 Sylow $p$-子群的阶。
:::

::: solution exr:syl-wielandt-general
1. $\binom{n}{p^j} = \frac{n}{p^j} \binom{n - 1}{p^j - 1}$，以及$n/p^j = p^{k-j} m$。在$\binom{n - 1}{p^j - 1} = \prod_{i=1}^{p^j - 1} \frac{n - i}{i}$中，由@exr:syl-binomial-proof的第2部分并根据$i < p^j \leq p^k$可知，$n - i$与$i$中$p$的幂次相同。所以分子的乘积与分母的乘积中$p$的幂次也相同，因此$p$不能整除它们的商。
2. 根据第1部分，$p^{k-j}$整除$|X|$，但$p^{k-j+1}$不能整除。如果$p^{k-j+1}$整除每一个轨道的大小，那么它也整除$|X|$。
3. 设$A$位于这样的轨道中，设$H$为其稳定子。则$|G| = |G \cdot A| \, |H|$，且$p$在$|G \cdot A|$中的幂次至多为$p^{k-j}$，所以$p^j$整除$|H|$。如同证明@thm:syl-first一样，$|H| \leq |A| = p^j$。因此$|H| = p^j$。
4. 对$k$作归纳；当$k = 0$时无需证明。设$|P| = p^k$满足$k \geq 1$。其中心不是$\{e\}$（@prop:act-p-group-center），因此由柯西定理，它有一个阶为$p$的元素$z$，且$Z = \langle z \rangle$在$P$中是正规子群。对于$1 \leq j \leq k$，阶为$p^{k-1}$的群$P/Z$由归纳法有一个阶为$p^{j-1}$的子群；它在$P \to P/Z$下的原像是由@thm:hom-correspondence给出的、阶为$p^j$的子群。
:::
