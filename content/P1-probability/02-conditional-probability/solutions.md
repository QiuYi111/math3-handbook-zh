---
title: 答案与解法
---

## 自我检测

::: answer chk:cp-conditioning
1. 和为8共有五种结果：$(2,6), (3,5), (4,4), (5,3), (6,2)$。只有$(4,4)$两次出现相同的数字，所以答案是$1/5$。
2. 条件是$\{\mathrm{GB}, \mathrm{GG}\}$，其概率为$1/2$，在这个条件下，事件“都是女孩”是$\{\mathrm{GG}\}$。答案是$(1/4)/(1/2) = 1/2$。
3. 由@thm:conditional-is-probability可知，$\mathbb{P}(\cdot \mid B)$是一个概率测度，每个概率测度都使每个事件的取值最多为$\mathbb{P}(\Omega) = 1$。直接证明：$A \cap B \subseteq B$，所以$\mathbb{P}(A \cap B) \le \mathbb{P}(B)$。
:::

::: answer chk:cp-total-bayes
1. 设$U_1$和$U_2$为两个坛子，$R$表示“球是红色的”，则$\mathbb{P}(R) = \frac{2}{5} \cdot \frac{1}{2} + \frac{4}{5} \cdot \frac{1}{2} = \frac{3}{5}$。
2. $\mathbb{P}(U_2 \mid R) = \frac{(4/5)(1/2)}{3/5} = \frac{2}{3}$.
3. $\mathbb{P}(D \mid T) = \frac{0.95 \cdot 0.5}{0.95 \cdot 0.5 + 0.05 \cdot 0.5} = 0.95$。现在同样的检测会给出可靠得多的答案，因为先验概率是$0.5$，而不是$0.02$。检测结果只能更新先验概率，不能取代它。
:::

::: answer chk:cp-independence
1. $\mathbb{P}(A \cap B) = 0.4 + 0.5 - 0.7 = 0.2 = 0.4 \cdot 0.5$，所以它们是独立的。
2. $A$在$\mathbb{P}(A \cap A) = \mathbb{P}(A)^2$时独立于自身，即$\mathbb{P}(A) = \mathbb{P}(A)^2$。方程$x = x^2$的解为$0$和$1$。
3. 不是。$B \cap C = \{\mathrm{HH}\}$的概率是$1/4$，$A \cap (B \cap C) = \{\mathrm{HH}\}$的概率也是$1/4$，但$\mathbb{P}(A) \, \mathbb{P}(B \cap C) = 1/8$。如果相互独立，$A$就会与$B \cap C$独立。
:::

::: answer chk:cp-trials
1. 前三次抛掷正面朝下，第四次正面朝上：$(1/2)^4 = 1/16$。
2. 需要超过6次掷骰子当且仅当前6次掷骰子都没有出现点数6：$(5/6)^6 \approx 0.335$。
3. 将$p = 1/6$代入$1/(2 - p)$：第一位玩家获胜的概率为$6/11 \approx 0.545$。
:::

::: answer chk:cp-borel-cantelli
1. 不。级数$\sum n^{-3/2}$收敛（即N1的p级数@prop:p-series），因此由第一则引理，只有有限多个事件发生，概率为1。这里不需要独立性。
2. 是的，前提是这些事件相互独立：$\sum 1/\sqrt{n} = \infty$由@prop:p-series可得，因此第二则引理适用。如果没有独立性，答案可能是否定的。取$U$在$[0, 1]$上均匀分布，令$A_n = \{U < 1/\sqrt{n}\}$。那么$\mathbb{P}(A_n) = 1/\sqrt{n}$，但点$U > 0$只有在$n < 1/U^2$时才属于$A_n$，所以只有有限多个$A_n$发生。
3. $\bigcup_{m=1}^{\infty} \bigcap_{n=m}^{\infty} A_n$：从某个指标$m$开始，每一个$A_n$都发生。
:::

::: answer chk:cp-puzzles
1. $2/3$. 情况与 @ex:cp-monty-hall 相同，只是门被重新命名了：你所选择的门后面藏有汽车的概率为 $1/3$，而主持人永远不会改变这一情况。
2. $1/3$. 这是@ex:cp-two-children的第一则故事，只是将男孩替换为女孩。
3. 现在 $N = 100000$，且 $Nq = 1$，所以 $\mathbb{P}(\text{guilty} \mid \text{match}) = 1/(1 + 1) = 1/2$。
:::

## 习题

::: solution exr:cp-urn-draws
设$R_1$和$R_2$分别为“第一个球是红的”和“第二个球是红的”。

1. 第一次摸到红球后，罐子里有3个红球和6个蓝球，所以$\mathbb{P}(R_2 \mid R_1) = 3/9 = 1/3$。
2. 由乘法法则，$\mathbb{P}(R_1 \cap R_2) = \frac{4}{10} \cdot \frac{3}{9} = \frac{2}{15}$。
3. $\mathbb{P}(R_2) = \mathbb{P}(R_2 \mid R_1) \, \mathbb{P}(R_1) + \mathbb{P}(R_2 \mid R_1^c) \, \mathbb{P}(R_1^c) = \frac{3}{9} \cdot \frac{4}{10} + \frac{4}{9} \cdot \frac{6}{10} = \frac{36}{90} = \frac{2}{5}$. 这与$\mathbb{P}(R_1)$相同：在看之前，第二个球是红球的可能性和第一个球一样大。
4. $\mathbb{P}(R_1 \mid R_2) = \frac{2/15}{2/5} = \frac{1}{3}$，与第一部分相同。两次抽取的作用是对称的。
:::

::: solution exr:cp-cards-given
共有$\binom{52}{2} = 1326$对等可能的组合。其中，$\binom{48}{2} = 1128$对没有A，$\binom{4}{2} = 6$对有2张A。

1. 至少有一张A的组合有$1326 - 1128 = 198$对。答案是$6/198 = 1/33$。
2. 已知第一张牌是黑桃A，第二张牌就是其余51张牌中的任意一张，每张的可能性相同，其中有3张A。答案是$3/51 = 1/17$。

这两个条件是不同的事件。“至少有一张A”适用于包含一张A和其他一张牌的许多组合，这些组合稀释了包含两张A的组合。“第一张牌是黑桃A”则固定了一张牌，另一张牌则自由变化。这是@ex:cp-two-children中前两个故事的区别。
:::

::: solution exr:cp-dice-sum
和为8的情况有五种：$(2,6), (3,5), (4,4), (5,3), (6,2)$，其中两种含有一个6。所以第一个答案是$2/5$。至少有一个6的情况有$36 - 25 = 11$种，其中两种的和为8。所以第二个答案是$2/11$。
:::

::: solution exr:cp-independent-check
$\mathbb{P}(A \cap B) = 0.3 + 0.5 - 0.65 = 0.15 = 0.3 \cdot 0.5$，所以$A$和$B$相互独立。由@prop:cp-independent-complements可知，$A$和$B^c$也相互独立，因此$\mathbb{P}(A \mid B^c) = \mathbb{P}(A) = 0.3$。直接计算可得：$\mathbb{P}(A \cap B^c) = 0.3 - 0.15 = 0.15$，且$\mathbb{P}(B^c) = 0.5$。
:::

::: solution exr:cp-disjoint-not-independent
1. $\mathbb{P}(A \cap B) = \mathbb{P}(\emptyset) = 0$，但$\mathbb{P}(A) \, \mathbb{P}(B) > 0$。概率大于零的互斥事件不可能同时发生，所以一旦知道$A$发生了，就知道$B$没有发生。
2. 若$\mathbb{P}(A) = 0$，则由$A \cap B \subseteq A$得$0 \le \mathbb{P}(A \cap B) \le 0$，所以$\mathbb{P}(A \cap B) = 0 = \mathbb{P}(A) \, \mathbb{P}(B)$。若$\mathbb{P}(A) = 1$，则$\mathbb{P}(A^c) = 0$，所以由第一种情况知$A^c$与$B$相互独立，再由@prop:cp-independent-complements知$A$与$B$相互独立。
:::

::: solution exr:cp-test-bayes
设$D$为“此人患病”，$T_1$、$T_2$为两个阳性结果。

1. $\mathbb{P}(D \mid T_1) = \frac{0.98 \cdot 0.005}{0.98 \cdot 0.005 + 0.03 \cdot 0.995} = \frac{0.0049}{0.0049 + 0.02985} = \frac{0.0049}{0.03475} \approx 0.141$.
2. 给定$D$，两个结果相互独立，所以$\mathbb{P}(T_1 \cap T_2 \mid D) = 0.98^2$，同样地$\mathbb{P}(T_1 \cap T_2 \mid D^c) = 0.03^2$。然后
$$\mathbb{P}(D \mid T_1 \cap T_2) = \frac{0.98^2 \cdot 0.005}{0.98^2 \cdot 0.005 + 0.03^2 \cdot 0.995} = \frac{0.004802}{0.004802 + 0.0008955} \approx 0.843.$$
3. 以$\mathbb{P}(\cdot \mid T_1)$作为新的概率（@thm:conditional-is-probability）。在这个新概率下，$D$的概率为$0.141$。在给定$D$或$D^c$的条件下，第二次检测的结果与之前相同。用先验$0.0049/0.03475$作贝叶斯公式，得到$\frac{0.98 \cdot 0.0049}{0.98 \cdot 0.0049 + 0.03 \cdot 0.02985}$，与$0.843$相同。
:::

::: solution exr:cp-gambler
1. 设$H_n$为“抛掷$n$出现正面”，且$C = H_1 \cap \dots \cap H_4$。由@prop:cp-independent-complements知事件$H_1, \dots, H_4, H_5^c$相互独立，因此$\mathbb{P}(C \cap H_5^c) = \mathbb{P}(C) \, \mathbb{P}(H_5^c)$。除以$\mathbb{P}(C)$：答案是$\mathbb{P}(H_5^c) = 1/2$。
2. 它的对立事件是“五次都出现正面”，概率为$1/32$，所以答案是$31/32$。
3. 他算的是：从第一次抛硬币之前看，五次抛掷中出现正面的概率。他问的是：前四次都是正面之后，第五次出现反面的概率。前四次都是正面已经发生了，并没有改变这枚硬币。
:::

::: solution exr:cp-alternate
1. 每轮先是兰兰掷，然后是Ben掷。兰兰在第一轮获胜的概率是$1/6$，游戏进入下一轮的概率是$\frac{5}{6} \cdot \frac{2}{3} = \frac{5}{9}$。各轮相互独立，所以
$$\mathbb{P}(\text{Ann wins}) = \sum_{j=0}^{\infty} \left(\frac{5}{9}\right)^j \frac{1}{6} = \frac{1/6}{1 - 5/9} = \frac{3}{8}.$$
2. Ben第一次必须没中，概率为$2/3$，之后游戏就变成第1部分的情形。所以兰兰获胜的概率为$\frac{2}{3} \cdot \frac{3}{8} = \frac{1}{4}$。
3. 游戏持续超过$j$轮的概率为$(5/9)^j$。“游戏永不结束”这一事件包含在每一个这样的事件里，所以对于每个$j$，它的概率至多为$(5/9)^j$，因此它等于$0$。
:::

::: solution exr:cp-three-cards
有六个面，每个面以概率$1/6$被看到。六个面中有三个是红色的：红色卡片上有两个，混合卡片上有一个。已知看到的是红色面，则这三个红色面的可能性相等，其中有两个面的另一面也是红色。因此答案是$2/3$。答案$1/2$来自“卡片是红色卡片或混合卡片，所以每种情况的概率都是$1/2$”这一论点。该论点忽略了红色卡片以概率1显示红色，而混合卡片仅以概率$1/2$显示红色。在贝叶斯法则中，$\mathbb{P}(\text{red card} \mid \text{red side}) = \frac{1 \cdot \frac{1}{3}}{1 \cdot \frac{1}{3} + \frac{1}{2} \cdot \frac{1}{3} + 0 \cdot \frac{1}{3}} = \frac{2}{3}$。
:::

::: solution exr:cp-birthdays
1. 设$A_k$为“第$k$个人的生日与第$1, \dots, k - 1$个人的生日不同”。已知$A_1 \cap \dots \cap A_k$，前$k$个生日落在$k$个不同的日子里，第$k + 1$个人避开这些日子的概率为$1 - k/365$。乘法法则给出其乘积。
2. 当$n = 22$时，乘积约为$0.524$；当$n = 23$时，乘积约为$0.493$。因此，$n = 23$是使至少两人生日相同的概率超过$1/2$的最小人数。
3. 每个因数最多为 $e^{-k/365}$，所以积最多为 $e^{-(1 + 2 + \dots + (n-1))/365} = e^{-n(n-1)/730}$。
:::

::: solution exr:cp-bayes-lean
在 Mathlib 中，`cond_eq_inv_mul_cond_mul hms hmt μ`证明了`μ[t | s] = (μ s)⁻¹ * μ[s | t] * μ t`。这里$t$是$A$，而$s$是$B$，因此$B$的可测性证明首先进行：

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) [IsFiniteMeasure μ]
    (A B : Set Ω) (hA : MeasurableSet A) (hB : MeasurableSet B) :
    μ[A | B] = (μ B)⁻¹ * μ[B | A] * μ A := by
  exact cond_eq_inv_mul_cond_mul hB hA μ
```

该陈述保持$\mu(B)$在分母中。@thm:bayes进一步将$\mathbb{P}(B)$用全概率公式表示为$\mathbb{P}(B \mid A) \, \mathbb{P}(A) + \mathbb{P}(B \mid A^c) \, \mathbb{P}(A^c)$。Lean 的陈述也不需要假设$\mu(B) > 0$：当$\mu(B) = 0$时，条件测度是零测度，两边均为$0$。
:::

::: solution exr:cp-secretary-sim
下面的程序使用 Go 包`math/rand/v2`生成随机排序，并执行该规则。排名$n - 1$代表最优候选人。该函数返回规则接受最优候选人的排序所占的比例。

```go file=examples/P1/secretary/secretary.go region=simulate
wins := 0
perm := make([]int, n)
for t := 0; t < trials; t++ {
    for i := range perm {
        perm[i] = i // the ranks 0, ..., n-1; n-1 is the best candidate
    }
    rng.Shuffle(n, func(i, j int) { perm[i], perm[j] = perm[j], perm[i] })
    best := -1 // the best rank among the first r candidates
    for i := 0; i < r; i++ {
        best = max(best, perm[i])
    }
    for i := r; i < n; i++ {
        if perm[i] > best { // the first candidate better than each earlier one
            if perm[i] == n-1 {
                wins++
            }
            break
        }
    }
}
return float64(wins) / float64(trials)
```

对每个$r$，分别用$n = 100$和$10^6$次排序得到的$r = 10, 20, \dots, 90$的估计约为$0.23$、$0.33$、$0.36$、$0.37$、$0.35$、$0.31$、$0.25$、$0.18$和$0.10$。其中最好的是$r = 40$，接近$r = 37$。@exr:cp-secretary的精确公式给出$P_{100}(37) \approx 0.3710$，它是所有$r$中的最大值，且为$P_{100}(40) \approx 0.3695$。使用$10^6$次排序时，估计的误差约为$0.0005$，因此模拟无法区分$r = 36$、$37$和$38$：它们的精确值相差不到$0.0003$。
:::

::: hint exr:cp-blocks
1. 取有限多个下标 $k_1 < \dots < k_m$。交集$F_{k_1} \cap \dots \cap F_{k_m}$就是$E_i$在$i$属于集合$I_{k_j}$的并集时的交集。这个并集是不相交的，因此$E_i$的乘法法则分解为每个$k_j$各自的一个乘积，且每个乘积都等于$\mathbb{P}(F_{k_j})$。
2. 不同按键操作对应的事件$\{\text{keystroke } i = c\}$在模型中相互独立。每个$A_k$对块$I_k = \{4k - 3, \dots, 4k\}$而言都等于$F_k$。
3. 抛掷两枚公平硬币，设$E_i$为“硬币$i$出现正面”，并取$I_1 = \{1\}$和$I_2 = \{1, 2\}$。则$F_2 \subseteq F_1$，且$\mathbb{P}(F_1 \cap F_2) = 1/4 \ne 1/8$。
:::

::: hint exr:cp-runs
1. 将抛掷结果分成互不相交的10个一组的块。事件“第$k$组全为正面”由@exr:cp-blocks可知相互独立，每个事件的概率为$2^{-10}$，且它们的总和为无穷大。
2. $\mathbb{P}(B_n) = 2^{-n}$，这是一个收敛的几何级数。使用第一个引理。不需要用独立性。
3. 是的。这些块互不相交，因为$n^2 + \log_2 n < (n + 1)^2$。又因为$\mathbb{P}(C_n) = 2^{-\lfloor \log_2 n \rfloor} \ge 1/n$，所以将其与调和级数比较可知，其和发散。
:::

::: hint exr:cp-triple-product
1. 试一试$A = \{1, 2, 3, 4\}$、$B = \{1, 2, 3, 5\}$和$C = \{1, 6, 7, 8\}$。
2. 对于“若”，固定一个子族，对子族外的每个索引分别取$A_i$或$A_i^c$，把乘法法则对这些取法求和。每个这样的乘积和都可以分解成因式，且每个因子$\mathbb{P}(A_i) + \mathbb{P}(A_i^c)$都等于1。对于“仅当”，使用@prop:cp-independent-complements。
:::

::: hint exr:cp-conditional-independence
1. 由全概率公式，$\mathbb{P}(H_1) = \mathbb{P}(H_2) = (p + q)/2$，且$\mathbb{P}(H_1 \cap H_2) = (p^2 + q^2)/2$。
2. $\frac{p^2 + q^2}{2} - \left(\frac{p + q}{2}\right)^2 = \left(\frac{p - q}{2}\right)^2$.
3. $\mathbb{P}(H_2 \mid H_1) = 0.53/0.7 \approx 0.757$，大于$0.7$。出现正面是支持那枚更容易出现正面的硬币的证据。
:::

::: hint exr:cp-limsup-bounds
1. $\omega$属于$\bigcap_{k \ge n} A_k$当且仅当它属于每一个从$n$开始的$A_k$。对于补集，两次使用德摩根定律。
2. $\bigcap_{k \ge n} A_k \subseteq A_n$，而且集合$\bigcap_{k \ge n} A_k$递增到$\liminf A_n$。第一个不等式使用下连续性，最后一个不等式使用补集。
3. 设$U$在$[0, 1]$上均匀分布，令$A_n = \{U \le 1/2\}$在$n$为偶数时成立，$A_n = \{U \ge 1/4\}$在$n$为奇数时成立。这四个数是$1/4$、$1/2$、$3/4$和$1$。
:::

::: hint exr:cp-secretary
1. 该规则接受位置在$r$之后、比此前所有候选人都更好的第一个候选人。如果最优候选人位于位置$i > r$，则该规则只有在位置$r + 1$到$i - 1$没有候选人比此前所有候选人都好时，才会检查到位置$i$。这恰好等于前$i - 1$个候选人中的最优者位于前$r$个之中。
2. 最优候选人位于位置$i$的概率是$1/n$。在此条件下，前$i - 1$个候选人中的最优者位于这些$i - 1$个位置中每一个的概率相同，因此它位于前$r$个中的概率是$r/(i-1)$。
3. $P_4(1) = \frac{1}{4}(1 + \frac{1}{2} + \frac{1}{3}) = \frac{11}{24}$，$P_4(2) = \frac{10}{24}$，$P_4(3) = \frac{6}{24}$，且$r = 0$的规则获胜的概率是$\frac{6}{24}$。
4. 和 $\sum_{i=r+1}^{n} \frac{1}{i-1}$ 是 $\int_{x}^{1} \frac{dt}{t} = -\ln x$ 的黎曼和。$-x \ln x$ 的导数是 $-\ln x - 1$，在 $x = 1/e$ 处为零，该处的值是 $1/e$。
5. Ferguson 的调查[@ferguson1989]给出了用逆向归纳法得到的论证。
:::
