---
title: 答案与解法
---

## 自我检测

::: answer chk:lcod-opening
1. 是的，其任意两个词的和仍在该集合中。它是一个$[4, 2, 2]$码。
2. 它有$3^4 = 81$个码字，速率是$4/10 = 0.4$。
3. $d$是最小的非零权重，因此$d \ge 4$和$d \le 5$。所以$d$是4或5。
:::

::: answer chk:lcod-generator
1. 第$1001$、$0101$和$0011$行。
2. $\{1, 3\}$、$\{1, 4\}$、$\{2, 3\}$和$\{2, 4\}$。在$\{1, 2\}$上，码字$0011$为零，在$\{3, 4\}$上，码字$1100$。
3. 前两个是等价的：交换位置 1 和 3。后两个不等价，因为它们非零词的权重分别为 2 和 3。
:::

::: answer chk:lcod-parity
1. 例如第$1100$、$1010$和$1001$行。它们是线性无关的，并且说明了$x_1 = x_2 = x_3 = x_4$。
2. $n = 5$和$k = 5 - 3 = 2$。列向量非零且互不相同，且$100 + 010 = 110$，因此$d = 3$。
3. $C$的排列会改变$H$的列顺序。一个新的奇偶校验选择将$H$替换为$BH$，其中$B$是可逆的，即通过行运算实现。
:::

::: answer chk:lcod-dual
1. 一个词$x$在对偶中当且仅当$x_1 = x_2$和$x_3 = x_4$成立。因此，该码就是其自身的对偶。
2. 都不行。自正交码具有$k \le n/2 = 4.5$，自对偶码具有$k = n/2$，因此其长度为偶数。
3. 各行权值为4且共享两个位置，因此所有乘积均为0，该码是自正交的。码字为$000000$、$111100$、$001111$和$110011$，权值分别为0、4、4和4。
:::

::: answer chk:lcod-syndrome
1. $H$的列是$110$、$011$、$100$、$010$、$001$。$11110$的伴随式是$110 + 011 + 100 + 010 = 011$，对应的陪集首是$01000$，所以结果是$10110$。$00111$的伴随式是$100 + 010 + 001 = 111$，对应的陪集首是$01100$，所以结果是$01011$。这里$10110$也同样接近。
2. 它有$2^{11} = 2048$个陪集。由于$7 \ge 2 \cdot 3 + 1$，重量至多为3的$V_2(23, 3) = 2048$个词是仅有的、互属不同陪集的陪集首。因此它们代表所有陪集。
3. 伴随式$s$变为$Bs$。陪集不变，所以用同样的陪集首时，译码器不变。
:::

::: answer chk:lcod-counting
1. $(27 - 1)/(3 - 1) = 13$。每个二元$[3, 2]$码只有一个校验，即一个非零行：$100$、$010$、$001$、$110$、$101$、$011$或$111$。所以共有7个。
2. $(2^5 - 1)/(2^{10} - 1) = 31/1023 = 1/33$.
3. 仅限于$k = n$。
:::

::: answer chk:lcod-hard
1. 该界为$\binom{6}{4}/\binom{7}{4} = 15/35 = 3/7$。在七个不是信息集的集合中，每个都是一个重量为3的码字的零集。位置1在其中三个码字的支撑中，所以有七个中的三个集合不含位置1。因此$P = (15 - 3)/35 = 12/35$。
2. 它从$k$个字母构建码字，并通过码字与$y$之间的距离进行检验。无需命名任何陪集。
3. 该命题是关于一个对所有矩阵都有效的算法。某一类的解码器利用了该类的结构。
:::

## 练习题

::: solution exr:lcod-min-distance
非零词是$1110100$、$0111010$、$0011101$、$1001110$、$0100111$、$1101001$和$1010011$。它们的重量都是4，且三个生成元线性无关，因为7个和都不为零。所以该码是$[7, 3, 4]$码。它能检测3个错误，纠正1个错误。一组三个位置不是信息集，恰好当某个非零码字在这三个位置上为零。每个码字有三个零，所以按上面码字的顺序，这七个集合是$\{4, 6, 7\}$、$\{1, 5, 7\}$、$\{1, 2, 6\}$、$\{2, 3, 7\}$、$\{1, 3, 4\}$、$\{3, 5, 6\}$和$\{2, 4, 5\}$。
:::

::: solution exr:lcod-repetition-dual
重复码$C$由$11 \dots 1$生成，且$x \cdot 11 \dots 1 = x_1 + \dots + x_n$。所以$x \in C^{\perp}$当且仅当$x$中1的个数为偶数。行$[\, 1 \cdots 1 \,]$生成$C$并校验$C^{\perp}$。在第$i$和第$n$个位置为1的$n - 1$个码字，其中$i < n$，生成$C^{\perp}$并校验$C$。在$\mathbb{F}_q$上，同样的论证给出所有满足$x_1 + \dots + x_n = 0$的$\mathbb{F}_q$中的词。
:::

::: solution exr:lcod-count-four-two
计数为$(15 \cdot 14)/(3 \cdot 2) = 35$。由@prop:lcod-random-contains，每个非零词属于$35 \cdot 3/15 = 7$个码，所以$1111$属于7个码。4个重量为1的词给出$4 \cdot 7 = 28$个“词—码”对。两个重量为1的词恰好同属一个码，即它们生成的码，并且没有$[4, 2]$码含有三个重量为1的词。这样的词对有6个，所以有$28 - 6 = 22$个码含有一个重量为1的词。其余$35 - 22 = 13$个码满足$d \ge 2$。若$d \ge 3$，则两个不同的非零词各自至多有一个0，它们的和重量至多为2。所以$d = 2$。
:::

::: solution exr:lcod-tetracode-syndrome
$H$的列是$(2, 2)$、$(2, 1)$、$(1, 0)$和$(0, 1)$，相互不成倍数。所以满足$a \in \{1, 2\}$的词$a e_j$有8个不同的非零伴随式。它们属于8个不同的陪集，而重量为1的词在其中重量最小，因为$0 \in C$。共有$3^2 = 9$个陪集，所以它们就是全部陪集。

词$(2, 0, 1, 2)$的伴随式是$(4 + 1, 4 + 2) = (2, 0)$，是第3列的2倍。所以$e = (0, 0, 2, 0)$，结果是$(2, 0, 2, 2)$。词$(1, 2, 1, 0)$的伴随式是$(2 + 4 + 1, 2 + 2) = (1, 1)$，是第1列的2倍。所以$e = (2, 0, 0, 0)$，结果是$(2, 2, 1, 0)$。
:::

::: solution exr:lcod-min-weight
映射$c' \mapsto c' - c$是$C$到$C$的双射，其逆映射是$c'' \mapsto c'' + c$。由于$d(c, c') = \operatorname{wt}(c' - c)$，它把与$c$距离为$w$的码字映到重量为$w$的码字。所以对每个$c$，$c$到其他码字的距离就是非零码字的重量，两个最小值相等。码$\{000, 110, 111\}$包含$0$，不是线性的。它的最小非零重量是2，但$d(110, 111) = 1$。
:::

::: solution exr:lcod-columns
由定理，$d \ge 3$当且仅当没有一列或两列线性相关。一列线性相关当且仅当它是零列。两个非零列线性相关当且仅当其中一个是另一个的倍数。现在设$d \ge 3$。$\mathbb{F}_q^r$的$q^r - 1$个非零向量分成若干类，每类有$q - 1$个向量，即某个向量的非零倍数。各列属于不同的类，共有$(q^r - 1)/(q - 1)$类。
:::

::: solution exr:lcod-double-dual
一个词与所有形如$c + d$的和正交，其中$c \in C$、$d \in D$，当且仅当它与$C$中所有词和$D$中所有词都正交。一个方向取$d = 0$或$c = 0$；另一个方向相加即可。这就是第一个公式。把它用于$C^{\perp}$和$D^{\perp}$。由@prop:lcod-double-dual，得$(C^{\perp} + D^{\perp})^{\perp} = C \cap D$。对两边取对偶，再用该命题：$C^{\perp} + D^{\perp} = (C \cap D)^{\perp}$。
:::

::: solution exr:lcod-even-weights
在$\mathbb{F}_3$中，有$1^2 = 2^2 = 1$。所以$c \cdot c$是$c$的非零项的个数模3，即$\operatorname{wt}(c)$模3。对自正交码，$c \cdot c = 0$，所以3整除重量。四元码的重量是0和3。在$\mathbb{F}_5$上证明不成立，因为$2^2 = 4 \ne 1$。词$(1, 2)$满足$1 + 4 = 0$，所以它生成一个含重量为2的码字的自正交码。
:::

::: solution exr:lcod-half-weights
模2的映射$c \mapsto \operatorname{wt}(c)$是从$C$到$\mathbb{F}_2$的线性映射$c \mapsto c_1 + \dots + c_n$。它的像是$\{0\}$；否则它是$\mathbb{F}_2$，核有$2^{k-1}$个元素。对线性映射$c \mapsto c_i$用同样的论证，得到第二个结论。所以每个位置在所有码字中至多有$2^{k-1}$个1，所有重量之和至多为$n 2^{k-1}$。$2^k - 1$个非零词各自的重量至少为$d$，所以$(2^k - 1) d \le n 2^{k-1}$。$[7, 3, 4]$码@exr:lcod-min-distance满足$7 \cdot 4 = 28 = 7 \cdot 2^2$。
:::

::: solution exr:lcod-information-sets
设$S$有$n - d + 1$个位置。在$S$上全为零的码字，权重至多为$d - 1$，所以它必为零。因此$m \mapsto m G_S$是一一的，且$G_S$的秩为$k$。于是$k$列线性无关，它们的位置构成一个信息集。对于第二部分，取一个权重为$d$的码字$c$，令$S$为其零位置的集合（共$n - d$个）。若$S$内有一个信息集，就能由这些零值确定$c$，从而$c$必为零。
:::

::: solution exr:lcod-standard-array
由行$011100$、$101010$、$110001$构成的校验矩阵给出下表。

| 校验子 | 000 | 011 | 101 | 110 | 100 | 010 | 001 | 111 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 陪集首 | 000000 | 100000 | 010000 | 001000 | 000100 | 000010 | 000001 | 100100 |

对全部64个词，表都返回一个距离最近的码字。该码的$d = 3$，因此在前七个陪集中陪集首唯一，这$7 \cdot 8 = 56$个词只有一个最近码字。最后一个陪集中有三个权为2的词，即$100100$、$010010$和$001001$。所以该陪集中的8个词各有三个最近码字，表从中任选一个。搜索也可以选另一个，但距离相同。
:::

::: solution exr:lcod-lean-difference
```lean
import Mathlib.InformationTheory.Hamming
import Mathlib.FieldTheory.Finiteness

variable {F : Type*} [Field F] [DecidableEq F] {n : ℕ}

/-- The distance of two words is the weight of their difference. -/
theorem dist_eq_weight (x y : Fin n → F) : hammingDist x y = hammingNorm (x - y) := by
  rw [hammingDist_comm, hammingDist_eq_hammingNorm, neg_add_eq_sub]

/-- The distance of two codewords is the weight of a nonzero codeword. -/
example (C : Submodule F (Fin n → F)) {x y : Fin n → F} (hx : x ∈ C) (hy : y ∈ C)
    (h : x ≠ y) : ∃ c ∈ C, c ≠ 0 ∧ hammingDist x y = hammingNorm c :=
  ⟨x - y, C.sub_mem hx hy, sub_ne_zero.mpr h, dist_eq_weight x y⟩

/-- Conversely, each weight is a distance from zero. -/
example (c : Fin n → F) : hammingNorm c = hammingDist c 0 :=
  (hammingDist_zero_right c).symm

/-- A linear code of dimension k has q ^ k words. -/
example [Fintype F] (C : Submodule F (Fin n → F)) [Fintype C] :
    Fintype.card C = Fintype.card F ^ Module.finrank F C :=
  Module.card_eq_pow_finrank
```
Mathlib 把差写成$-x + y$，因此第一个证明交换了这两个词。第二条和第三条命题合起来得到@thm:lcod-min-weight。
:::

::: solution exr:lcod-syndrome-decoding
由@thm:lcod-syndrome-decoding，$D(c + e) = c$当且仅当$e$是选定的陪集首。对每个$c$，信道以概率$p^{\operatorname{wt}(e)} (1 - p)^{n - \operatorname{wt}(e)}$产生错误$e$。对所有陪集首求和即得第一个结论。

设$D'$为任意解码器。其在$2^k$个码字上的成功概率的平均值是
$$ 2^{-k} \sum_{c \in C} \ \sum_{y : D'(y) = c} \mathbb{P}(y \mid c) = 2^{-k} \sum_y \mathbb{P}(y \mid D'(y)) \le 2^{-k} \sum_y \max_{c \in C} \mathbb{P}(y \mid c) , $$
其中词$y$在$D'(y) \notin C$时不起作用（乘积为零）。对$0 < p < 1/2$，最大值在离$y$最近的码字处取得（@prop:chan-ml-nearest），且由定理第1部分知$D(y)$为一。因此$D$取等号。
:::

::: solution exr:lcod-random-contains
设$\pi : \mathbb{F}_q^n \to V = \mathbb{F}_q^n / \langle v \rangle$为商映射。映射$C \mapsto \pi(C)$把包含$v$的$k$维子空间映为$k - 1$维子空间，$U \mapsto \pi^{-1}(U)$是它的逆映射。由于$\dim V = n - 1$，这样的码共有$\binom{n-1}{k-1}_q$个。将两个高斯二项式之商中的公因式约去，得
$$ \binom{n-1}{k-1}_q \Big/ \binom{n}{k}_q = \frac{q^k - 1}{q^n - 1} . $$

一个码包含$u$和$v$，当且仅当它包含它们所张成的平面。同样，这样的码共有$\binom{n-2}{k-2}_q$个，并且
$$ \mathbb{P}(u, v \in C) = \frac{q^k - 1}{q^n - 1} \cdot \frac{q^{k-1} - 1}{q^{n-1} - 1} . $$
第二个因子小于第一个：$(q^{k-1} - 1)(q^n - 1) < (q^k - 1)(q^{n-1} - 1)$等价于$q^k - q^{k-1} < q^n - q^{n-1}$，而$k < n$成立时后者成立。
:::

::: solution exr:lcod-self-dual-ones
自对偶码由@thm:lcod-dual-dimension得$k = n/2$，所以$n$是偶数。令$u = 11 \dots 1$。对$c \in C$，$u \cdot c$模2等于$\operatorname{wt}(c)$，由@prop:lcod-even-weights知它为0。所以$u \in C^{\perp} = C$。若4整除所有权重，则4也整除$\operatorname{wt}(u) = n$。
:::

::: hint exr:lcod-hardness
设$H$的每一行对应$3m$个元素中的一个，每一列对应一个三元组，并在三元组的位置上填三个1。对$s$取$3m$个1组成的那一列，并取$w = m$。一个匹配给出一个权为$m$的词$e$，满足$H e^{\mathsf T} = s$。反之，设$\operatorname{wt}(e) \le m$且$H e^{\mathsf T} = s$。所选列中1的总数至多为$3m$，而$3m$个行各需要奇数个1。所以每行恰好有一个1，即$\operatorname{wt}(e) = m$，这些三元组构成一个匹配。该矩阵可在多项式时间内算出，因此，若@prop:lcod-hard问题有快速算法，匹配问题也就有快速算法，从而 NP 中的每个问题都有。
:::
