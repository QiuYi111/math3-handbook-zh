---
title: 埃伦费斯特-弗拉伊赛游戏
---

初等等价问的是：两个结构是否满足相同的句子。句子有无穷多个，所以不能逐个检查。本节用两名玩家之间的游戏来代替这些句子，并用游戏的回合数来计量句子中的量词。在本节中，语言$\mathcal{L}$只含关系符号，因此它的项都是变量。

## 量词秩

::: definition def:dfn-quantifier-rank (量词秩)
公式$\varphi$的**量词秩**就是第5章中的量词深度$\operatorname{qd}(\varphi)$：嵌套量词的最大数目。当$\mathfrak{A}$和$\mathfrak{B}$满足所有量词秩至多为$n$的句子时，我们写$\mathfrak{A} \equiv_n \mathfrak{B}$。
:::

所以$\mathfrak{A} \equiv \mathfrak{B}$当且仅当$\mathfrak{A} \equiv_n \mathfrak{B}$对每个$n$成立。句子$\forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y))$的秩为$3$。句子$(\exists x \, P(x) \wedge \exists y \, \neg P(y))$的秩为$1$，因为它的量词并列，而非嵌套。

::: lemma lem:dfn-finitely-many (每个秩只有有限个公式)
设$\mathcal{L}$有限且只含关系符号，且设$k, n \geq 0$。在逻辑等价的意义下，秩不超过$n$且自由变量取自$x_1, \dots, x_k$的公式只有有限多个。
:::

::: proof
对$n$归纳。当$n = 0$时，$x_1, \dots, x_k$中只有有限多个原子公式，因为$\mathcal{L}$有限，且每个项都是变量。设这样的原子公式有$m$个。不含量词的公式是它们的命题组合，其真值只取决于这$m$个原子公式的真值。因此，由@thm:bool-normal-form的论证，在等价意义下这样的公式至多有$2^{2^m}$个。

当$n + 1$时，秩不超过$n + 1$的公式是原子公式以及$\exists y \, \psi$、$\forall y \, \psi$形式的公式的命题组合，其中$\psi$的秩不超过$n$。由@prop:fol-renaming，可以取$y = x_{k + 1}$。由归纳法，$x_1, \dots, x_{k + 1}$中这样的$\psi$在等价意义下只有有限多个，因此形如$\exists x_{k + 1} \, \psi$和$\forall x_{k + 1} \, \psi$的公式也只有有限多个。它们的命题组合在等价意义下同样只有有限多个。
:::

## 游戏

设$\mathfrak{A}$和$\mathfrak{B}$是$\mathcal{L}$-结构，且$n \geq 0$。$n$轮游戏有两名玩家：*Spoiler* 和 *Duplicator*。每轮中，Spoiler 选一个结构及其中的一个元素，Duplicator 用另一个结构中的一个元素作答。经过$n$轮后，得到元素$a_1, \dots, a_n \in A$和$b_1, \dots, b_n \in B$，其中$a_i$和$b_i$是在第$i$轮选出的。Spoiler 试图揭示两个结构之间的差异，Duplicator 则试图掩盖它。

从有限集 $\{a_1, \dots, a_k\} \subseteq A$ 到 $B$ 的映射 $p$ 在满足 $p(a_i) = b_i$ 时称为*部分同构*，它需要满足两个条件。第一，$a_i = a_j$ 成立当且仅当 $b_i = b_j$ 成立。第二，对于每个元数为 $r$ 的关系符号 $R$ 以及所有下标，$\mathfrak{A} \models R[a_{i_1}, \dots, a_{i_r}]$ 成立当且仅当 $\mathfrak{B} \models R[b_{i_1}, \dots, b_{i_r}]$ 成立。换句话说，$a_1, \dots, a_k$ 和 $b_1, \dots, b_k$ 在 $x_1, \dots, x_k$ 中满足相同的原子公式。

::: definition def:dfn-ef-game (埃伦费希特—弗赖塞游戏)
在$\mathfrak{A}$与$\mathfrak{B}$之间进行的$n$轮**埃伦费希特—弗赖塞游戏**中，如果游戏结束时$a_i \mapsto b_i$是一个部分同构，那么复制者赢得这一局。对于 $a \in A^k$ 和 $b \in B^k$，如果下列条件成立，就说复制者*从* $(a, b)$ *出发，在还剩* $n$ *轮时获胜*：

1. 映射$a_i \mapsto b_i$是一个部分同构；且
2. 如果 $n > 0$，那么对每个 $a' \in A$，存在 $b' \in B$；并且对每个 $b' \in B$，存在 $a' \in A$；使得复制者从 $(a a', b b')$ 出发、还剩 $n - 1$ 轮时获胜。

这里，$a a'$ 是在 $a$ 末尾接上 $a'$ 得到的元组。如果复制者从空位置出发、还剩 $n$ 轮时获胜，就说复制者*赢得*这场 $n$ 轮*游戏*，记作 $\mathfrak{A} \sim_n \mathfrak{B}$。
:::

第二条说明了复制者的获胜策略是什么：对对抗者的每一步，他都要给出一个应对，并保持局面是获胜局面。部分同构的限制仍然是部分同构，所以每轮检验第一条，并不比最后检验多出什么。

::: theorem thm:dfn-ef (埃伦费希特—弗赖塞定理)
设$\mathfrak{A}$和$\mathfrak{B}$是关系语言的结构，$a \in A^k$、$b \in B^k$和$n \geq 0$。

1. 如果复制者从 $(a, b)$ 出发、还剩 $n$ 轮时获胜，那么对每个秩至多为 $n$ 的公式 $\varphi(x_1, \dots, x_k)$，$\mathfrak{A} \models \varphi[a]$ 当且仅当 $\mathfrak{B} \models \varphi[b]$。
2. 如果 $\mathcal{L}$ 是有限语言，则逆命题成立。

特别地，$\mathfrak{A} \sim_n \mathfrak{B}$蕴含$\mathfrak{A} \equiv_n \mathfrak{B}$，且对于有限关系语言，二者等价。
:::

::: proof
两部分均对 $n$ 进行归纳。对于 $n = 0$，秩为 $0$ 的公式是原子公式的命题组合，部分同构的条件说明 $a$ 和 $b$ 满足相同的原子公式。

第一部分，从 $n + 1$ 的情形递推。设复制者从 $(a, b)$ 出发、还剩 $n + 1$ 轮时获胜。$a$ 和 $b$ 的取值一致的公式 $\varphi$ 对联结词封闭。因此只需考虑原子公式（由第一条处理），以及形如 $\exists y \, \psi$ 和 $\forall y \, \psi$ 的公式，其中 $\psi$ 的秩至多为 $n$。由 @prop:fol-renaming，不妨取 $y = x_{k + 1}$。设 $\mathfrak{A} \models \exists x_{k + 1} \, \psi [a]$，其见证为 $a'$。让对抗者走 $a'$，并设 $b'$ 是复制者的获胜应对。由归纳假设，$\mathfrak{B} \models \psi[b b']$，所以 $\mathfrak{B} \models \exists x_{k + 1} \, \psi [b]$。从 $\mathfrak{B}$ 到 $\mathfrak{A}$ 的方向同理，只需交换两个结构；而 $\forall x_{k + 1} \, \psi$ 等价于 $\neg \exists x_{k + 1} \, \neg \psi$。

第二部分，进行到$n + 1$。设$a$和$b$满足至多为$n + 1$阶的相同公式。根据阶数为$0$的情况，子句1成立。让 Spoiler 操作$a' \in A$。由@lem:dfn-finitely-many，选取至多为$n$阶的有限个公式$\varphi_1, \dots, \varphi_r$，这些公式均在$x_1, \dots, x_{k + 1}$中，且每个公式等价于其中之一。令$\theta$为$\varphi_i$与$\mathfrak{A} \models \varphi_i[a a']$的合取以及$\neg \varphi_i$与$\mathfrak{A} \not\models \varphi_i[a a']$的合取。则$\theta$的阶数至多为$n$和$\mathfrak{A} \models \exists x_{k + 1} \, \theta [a]$。该公式阶数至多为$n + 1$，因此$\mathfrak{B} \models \exists x_{k + 1} \, \theta [b]$成立，并有见证$b'$。于是$a a'$和$b b'$满足相同的$\varphi_i$，因而也满足至多为$n$阶的相同公式。由归纳法，Duplicator 从$(a a', b b')$处以剩余$n$轮获胜。对$\mathfrak{B}$中的 Spoiler 的操作，处理方式相同。
:::

第一部分不需要有限性，因此适用于无限语言和无限结构。要证明两个结构初等等价，只需为每个 $n$ 给出复制者的一个获胜策略。

## 有限线性序

对于 $m \geq 1$，设 $L_m$ 为线性序 $(\{1, \dots, m\}, <)$。下一个结果表明，大的有限线性序无法用秩小的句子来区分。

::: proposition prop:dfn-linear-orders-rank (大的有限阶看起来相似)
设$n \geq 0$，且设$m, k \geq 2^n - 1$。则$L_m \equiv_n L_k$。
:::

::: proof
由@thm:dfn-ef可知，只需为复制方提供$n$轮的获胜策略。在$L_m$中增加两个额外点$0$和$m + 1$，在$L_k$中加入点$0$和$k + 1$，并将它们视为游戏开始前已选定，其中$0$与$0$配对，$m + 1$与$k + 1$配对。设$d(u, v) = |u - v|$。复制方在第$i$轮后保持以下性质：对于$L_m$中任意两个选定的点$u, v$及其伙伴$u', v'$：
$$
u < v \iff u' < v' , \qquad \text{and} \qquad d(u, v) = d(u', v') \ \text{ or both are at least } 2^{n - i} .
$$
在第$1$轮之前成立，因为$d(0, m + 1) = m + 1 \geq 2^n$和$d(0, k + 1) \geq 2^n$成立。

设第$i$轮后该性质成立，且在$i + 1$轮中，Spoiler 在$L_m$中选择$x$。$L_k$的情形对称。设$e = 2^{n - i - 1}$。若$x$此前已被选，Duplicator 用它的对应点作答。否则设$u < x < v$为$x$两侧已选点中最近的点，对应点分别为$u' < v'$。

- 若$d(u, v) = d(u', v')$，则答案为$x' = u' + (x - u)$。
- 否则两者均至少为 $2e$。若 $d(u, x) < e$，回答 $x' = u' + d(u, x)$。若 $d(x, v) < e$，回答 $x' = v' - d(x, v)$。若两者均至少为 $e$，回答 $x' = u' + e$。

每种情形都有$u' < x' < v'$，并且从$x'$到$u'$、$v'$的距离，与从$x$到$u$、$v$的距离相等，或都至少为$e$。例如，第二种情形下$d(x', v') = d(u', v') - d(u, x) \geq 2e - e$。点$x'$位于$x$最近邻点的对应点之间，所以它相对于所有已选点的位置与$x$相同。对已选点$w > v$及其对应点$w'$，有$d(x, w) = d(x, v) + d(v, w)$和$d(x', w') = d(x', v') + d(v', w')$。每对加数中，两个加数相等或都至少为$e$，所以和相等或都至少为$e$。小于$u$的点同样处理。因此第$i + 1$轮后该性质成立。第$n$轮后，上界是$2^0 = 1$。距离至少为$1$的两点不同，所以已选点相等当且仅当其对应点相等，且顺序保持不变。因此这个映射是部分同构。
:::

界$2^n - 1$是紧的。若$m < 2^n - 1$且$m \neq k$，Spoiler 通过反复将间隙减半（@exr:dfn-linear-orders-sharp），在$L_m$和$L_k$上赢得$n$轮游戏。@fig:dfn-ef-game展示了$L_8$和$L_9$上的三轮游戏。

::: figure fig:dfn-ef-game {fig=f2-dfn-ef-game width=0.95}
$L_8$（上方）和$L_9$（下方）上的三轮游戏，兰兰采用@prop:dfn-linear-orders-rank的策略。端点$0$和$m + 1$画成空心。第 1 轮：Spoiler 在$L_8$中选$4$，兰兰回应$4$。第 2 轮：Spoiler 在$L_9$中选$7$，它与两个邻点的距离都至少为$2$，兰兰回应$4 + 2 = 6$。第 3 轮：Spoiler 在$L_8$中选$5$，兰兰回应$5$。配对保持相同的顺序，因此兰兰获胜。
:::

::: proposition prop:dfn-even-not-definable (偶性不是一阶的)
不存在$\{<\}$的句子$\sigma$，使得对每个$m \geq 1$，$L_m \models \sigma$当且仅当$m$是偶数。
:::

::: proof
设$\sigma$的秩为$n$。由@prop:dfn-linear-orders-rank知，$L_{2^n}$和$L_{2^n + 1}$满足相同的至多秩为$n$的句子，所以$\sigma$在两者中都成立或都不成立。两个大小一个为偶数，另一个为奇数。
:::

紧致性无法证明这一点，因为它本身对有限结构的类没有任何说明。游戏给出了每一对序关系所需的具体轮数。

## 用搜索判定游戏

对于有限结构，获胜位置的定义是一个递归，程序可以遵循它。位置的数量随着$n$快速增长，但许多位置会被多次遇到，因此程序将每个答案存入一张表中。

::: algorithm alg:dfn-ef-game (游戏的获胜者)
输入：有限关系语言中的有限结构$\mathfrak{A}$和$\mathfrak{B}$，元组$a \in A^k$和$b \in B^k$，以及$n \geq 0$。输出：从$(a, b)$开始、还剩$n$轮时，Duplicator 是否获胜。

1. 如果$a_i \mapsto b_i$不是部分同构，返回否
2. 如果 $n = 0$，返回 yes
3. 如果表格中对$(a, b, n)$有答案，则返回该答案。
4. 对于每一个$a' \in A$：如果没有任何$b' \in B$对$(a a', b b', n - 1)$回答是，就存储并返回否
5. 对于每一个$b' \in B$：如果没有任何$a' \in A$对$(a a', b b', n - 1)$回答是，就存储并返回否
6. 存入并返回是
:::

例子/F2/efgame 中的方法`Duplicator`实现了该算法：

```go file=examples/F2/efgame/efgame.go region=search
if !Partial(g.Lang, g.A, g.B, a, b) {
    return false
}
if n == 0 {
    return true
}
key := fmt.Sprint(a, b, n)
if w, ok := g.memo[key]; ok {
    return w
}
win := true
// Spoiler chooses x in A, and Duplicator needs an answer y in B; then the same with the sides exchanged.
for x := 0; x < g.A.N && win; x++ {
    win = slices.ContainsFunc(seq(g.B.N), func(y int) bool {
        return g.Duplicator(append(slices.Clone(a), x), append(slices.Clone(b), y), n-1)
    })
}
for y := 0; y < g.B.N && win; y++ {
    win = slices.ContainsFunc(seq(g.A.N), func(x int) bool {
        return g.Duplicator(append(slices.Clone(a), x), append(slices.Clone(b), y), n-1)
    })
}
g.memo[key] = win
return win
```

测试对$n \leq 3$和$1 \leq m, k \leq 9$在$L_m$和$L_k$上运行程序。测试验证了@prop:dfn-linear-orders-rank，并确认每种情形下 Spoiler 都能用$m \neq k$和$\min(m, k) < 2^n - 1$获胜，因此在该范围内界是紧的。

::: check chk:dfn-ef-games
1. $\forall x \, (\exists y \, (x < y) \wedge \exists y \, \exists z \, (y < z \wedge z < x))$的量词阶是什么？
2. 在$L_2$和$L_3$上进行$2$轮游戏，谁获胜？描述一种获胜策略。
3. 证明在任意两个线性序上，复制者都赢得$1$轮游戏。
:::
