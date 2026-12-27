---
title: 答案与解法
---

## 自我检查

::: answer chk:stmt-statements
1. (a) 是命题，为假。(b) 不是命题：真假取决于$x$。(c) 不是命题：是命令。(d) 是命题，为假：质数有无穷多个。(e) 是命题，为真：10是5的倍数。
2. 对于$x = 3$：$9 - 15 + 6 = 0$，是一个真命题。对于$x = 4$：$16 - 20 + 6 = 2$，所以该命题为假。
3. 例如：“每个大于 2 的偶数都是两个质数之和”，或“存在无穷多个质数 $p$，使得 $p + 2$ 也是质数”。
:::

::: answer chk:stmt-not-and-or
1. $p$是F，$q$是T。所以$\neg p$是T，$p \wedge q$是F，$p \vee q$是T，$\neg p \wedge \neg q$是F。
2. $2^4 = 16$行。前三行分别是 T T T T、T T T F、T T F T，最后一行是 F F F F（按顺序$p, q, r, s$）。
3. 在 T T、T F、F T、F F 这几行中，对应的值分别为 T、F、T、T。
4. “$1 \le x \le 2$”是$\neg(x < 1) \wedge \neg(x > 2)$。根据@sec:equivalence中的德摩根定律，或者根据$\wedge$的真值表，它的否定是$(x < 1) \vee (x > 2)$。
:::

::: answer chk:stmt-if-then
1. “如果$3 < 2$，那么$3 = 5$”为真，因为它的假设为假。“$3 < 2$当且仅当$3 = 5$”为真，因为两部分都为假。
2. “如果一个三角形是等边三角形，那么它是等腰三角形。”这是真的。它的逆命题“如果一个三角形是等腰三角形，那么它是等边三角形”是假的：边长为2、2、3的三角形是等腰三角形，不是等边三角形。
3. $p$假且$q$真。
4. 不。承诺是“如果你吃完了盘里的饭，就能吃甜点”。它的前提“你能吃甜点”为假，所以承诺得到了遵守。
:::

::: answer chk:stmt-equivalence
1. $x \le 0$ 或 $y \le 0$。
2. 逆否命题：“如果整数不能被5整除，那么它的末位不是5。”它和原命题一样，是真的。逆命题：“如果整数能被5整除，那么它的末位是5。”这是假的：10能被5整除，末位是0。
3. $\neg(p \vee \neg q) \equiv \neg p \wedge \neg\neg q \equiv \neg p \wedge q$，由德摩根定律及双重否定得出。
4. 不对。在$p$为假、$q$为真的那一行中，$p \Rightarrow q$为真，$\neg p \Rightarrow \neg q$为假。
:::

::: answer chk:stmt-tautologies
1. 这是一个重言式。第一部分$p \Rightarrow q$仅在$p$为真且$q$为假时为假，而在该行中，第二部分$q \Rightarrow p$为真。
2. 有效。前提$\neg p$只在$p$为假时为真，这时$p \vee q$只在$q$为真时为真。
3. 否定后件式。
4. 要检查喝啤酒的人的年龄，还要检查16岁的人喝的是什么。喝果汁的人和25岁的人不可能违反规则。
:::

::: answer chk:stmt-lean
1. 名称是`mp_example`。假设有`p q : Prop`（两个命题）、`hp : p`和`hpq : p → q`。命题是`q`，证明是`hpq hp`。
2. 对于命题$p$和$q$：如果$p \wedge q$，那么$p$。用符号表示为$(p \wedge q) \Rightarrow p$。
3. Lean 接受第一行，因为 $3 + 4$ 计算结果为 7。它拒绝第二行。
:::

## 练习题

::: solution exr:stmt-which-statements
1. 是命题，为真：$2^{10} = 1024$。
2. 不是命题：是疑问句。
3. 是命题，为假：$91 = 7 \cdot 13$。
4. 是命题，为真：$x^2 \ge 0$，所以$x^2 + 1 \ge 1$。
5. 不是命题：含字母$x$的开放句子。
6. 不是命题：是命令。
7. 是命题。这是哥德巴赫猜想，没人知道它是真还是假。
:::

::: solution exr:stmt-truth-tables
我们按照@sec:not-and-or中行的顺序给出最后一列。

1. F, T, F, F。两者都不是。
2. T, T, F, T。两者都不是。
3. T、T、T、T。这是重言式：当$p$为T时，内层蕴含式$q \Rightarrow p$为T。
4. F、F、F、F。这是矛盾式：第二部分只在T F这一行为真，而这一行的第一部分为假。
5. 有三个字母时，从T T T到F F F依次为：T、F、F、F、T、F、T、T。既不是重言式，也不是矛盾式。
:::

::: solution exr:stmt-translate
1. $p \wedge q$.
2. $\neg p \vee \neg q$，等价于 $\neg(p \wedge q)$。
3. $(p \wedge q) \Rightarrow r$.
4. $r \Rightarrow p$.
5. “$A$除非$B$”的意思是“如果不是$B$，那么$A$”。这里$B$是$\neg r$，所以公式是$\neg\neg r \Rightarrow p$，也就是$r \Rightarrow p$。它的意思与第4题相同。
6. $(p \vee q) \wedge \neg(p \wedge q)$.
:::

::: solution exr:stmt-to-english
1. 火车没有晚点，我坐公交车。
2. 如果火车晚点，我就坐公交车。
3. 如果我不坐公交车，那么火车没有晚点。
4. 如果我坐公交车，那么火车晚点。（只有火车晚点时，我才坐公交车。）
5. 火车没有晚点，我也不坐公交车。（火车既不晚点，我也不坐公交车。）
6. 我坐公交车当且仅当火车晚点。

第2项和第3项说的是同一件事：一个是蕴含式，另一个是它的逆否命题。
:::

::: solution exr:stmt-negate
1. 12不能被3整除，或者12不能被5整除。（这句话是对的。）
2. $x > 0$并且$x < 1$，也就是说，$0 < x < 1$。
3. 下雨了，比赛没有取消。
4. 这个数不是质数，或者它是偶数。
5. $n$是偶数，$n^2$是奇数。
:::

::: solution exr:stmt-converse-contrapositive
1. 逆命题：如果$n > 3$，那么$n > 5$。逆否命题：如果$n \le 3$，那么$n \le 5$。原蕴含式和逆否命题都成立。当$n = 4$时，逆命题不成立。
2. 逆命题：如果$n$能被5整除，那么$n$能被10整除。逆否命题：如果$n$不能被5整除，那么$n$不能被10整除。原蕴含式和逆否命题都成立。当$n = 5$时，逆命题不成立。
3. 逆命题：如果$n = 2$，那么$n^2 = 4$。逆否命题：如果$n \ne 2$，那么$n^2 \ne 4$。逆命题成立。当$n = -2$时，原蕴含式和逆否命题都不成立，正如@prop:contrapositive所预言的。
:::

::: solution exr:stmt-lean-read
1. 对于`t1`，前提是命题`p`和`q`，证明是`hp : p`和`hq : q`。结论是$p \wedge q$：由$p$和$q$得到$p \wedge q$。对于`t2`，前提是命题`p`、`q`、`r`和`h : p ∧ q ∧ r`。结论是$r$：用符号写就是$(p \wedge (q \wedge r)) \Rightarrow r$。
2. `h`证明了`p ∧ (q ∧ r)`，所以`h.2`证明了它的第二部分`q ∧ r`，而`h.2.2`证明了它的第二部分`r`。
3. Lean 拒绝最后一行。机器`hpq`把`p`的证明变成`q`的证明，但这里它得到的是`q`的证明，而这一行却声称`p`。论证“$p \Rightarrow q$和$q$，所以$p$”犯了@pit:stmt-affirm-consequent的错误，它不成立，所以不可能有正确的证明。第`10 - 3 = 7`行被接受，因为$10 - 3$算出来是7。
:::

::: solution exr:stmt-laws-proof
1. $p \vee (p \wedge q)$的真值表是 T、T、F、F，与$p$那一列相同。在这个推导链中，$q \vee \neg q$在每一行都是 T，所以$p \wedge (q \vee \neg q)$在每一行的值都等于$p$，因此$p \equiv p \wedge (q \vee \neg q)$。接下来
$$ \begin{aligned} p \vee (p \wedge q) &\equiv (p \wedge (q \vee \neg q)) \vee (p \wedge q) \\ &\equiv ((p \wedge q) \vee (p \wedge \neg q)) \vee (p \wedge q) && \text{first distributive law} \\ &\equiv (p \wedge q) \vee (p \wedge \neg q) && \text{commutative, associative, idempotent laws} \\ &\equiv p \wedge (q \vee \neg q) \equiv p && \text{first distributive law.} \end{aligned} $$
2. 两边在四行中的值都是 T、T、T、F。由@ex:stmt-negate-implication和第二分配律得$\neg(p \Rightarrow q) \vee q \equiv (p \wedge \neg q) \vee q \equiv (p \vee q) \wedge (\neg q \vee q)$。像第1项那样，$\neg q \vee q$在每一行都是 T，所以这等价于$p \vee q$。
3. 两边只在 T T F、T F F 和 F T F 这三行中为假。在这三行里，$r$为假，而$p$或$q$为真。推导链：$(p \Rightarrow r) \wedge (q \Rightarrow r) \equiv (\neg p \vee r) \wedge (\neg q \vee r) \equiv (\neg p \wedge \neg q) \vee r \equiv \neg(p \vee q) \vee r \equiv (p \vee q) \Rightarrow r$，依次用到@prop:implication-as-or、第二分配律和交换律、德摩根定律，以及再次使用@prop:implication-as-or。
4. 两边只在 T T 和 F F 这两行中为真。推导链：$\neg p \Leftrightarrow \neg q \equiv (\neg p \Rightarrow \neg q) \wedge (\neg q \Rightarrow \neg p) \equiv (q \Rightarrow p) \wedge (p \Rightarrow q) \equiv p \Leftrightarrow q$，依次用到@prop:stmt-iff-two-implications、@prop:contrapositive两次，以及交换律。
:::

::: solution exr:stmt-second-distributive
1. 在从 T T T 到 F F F 的各行中，$q \wedge r$依次是 T、F、F、F、T、F、F、F。所以$p \vee (q \wedge r)$依次是 T、T、T、T、T、F、F、F。列$p \vee q$和$p \vee r$依次是 T、T、T、T、T、T、F、F 和 T、T、T、T、T、F、T、F，它们的合取依次是 T、T、T、T、T、F、F、F。两列相同。
2. 由德摩根定律得$\neg(p \vee (q \wedge r)) \equiv \neg p \wedge (\neg q \vee \neg r)$和$\neg((p \vee q) \wedge (p \vee r)) \equiv (\neg p \wedge \neg q) \vee (\neg p \wedge \neg r)$。把$\neg p$、$\neg q$、$\neg r$分别换成$p$、$q$、$r$，由第一分配律可知这两个式子是等价的。两个公式的否定在每一行都相同，那么这两个公式在每一行也都相同，所以第二分配律成立。
3. 对于$a = b = c = 1$：$a + bc = 2$，且$(a + b)(a + c) = 4$。一般地，$(a + b)(a + c) = a^2 + ab + ac + bc$，所以等式两边相等当且仅当$a^2 + ab + ac = a$，也就是$a(a + b + c - 1) = 0$：即当$a = 0$或$a + b + c = 1$时。
:::

::: solution exr:stmt-xor
1. $p \oplus q$依次是 F、T、T、F，$p \Leftrightarrow q$依次是 T、F、F、T。每列的值都是另一列值的否定。
2. 命题$p \oplus q$为真，当且仅当$p$、$q$中恰有一个为真；而$\oplus\, r$改变真值，当且仅当$r$为真。所以$(p \oplus q) \oplus r$为真，当且仅当三个字母中恰有奇数个为真。对$p \oplus (q \oplus r)$也可以用同样的方法。在从 T T T 到 F F F 的各行中，两列依次都是 T、F、F、T、F、T、T、F。
3. $p \oplus p$把$p$和它自己比较，所以在两行中都是 F。接下来，当前面为$p \oplus$时，若它是 F，则整个式子的值等于$p$；若$p \oplus$为 T，则整个式子的值等于$\neg p$。如果$q$是 F，那么$(p \oplus q) \oplus q$就是$p$。如果$q$是 T，那么它就是$\neg\neg p$，也就是$p$。
4. 如果$p$是 F，两边都是 F。如果$p$是 T，两边的值都等于$q \oplus r$。所以$\wedge$对$\oplus$满足分配律。但运算$\vee$不满足：在 T T T 这一行，$p \vee (q \oplus r)$是 T，$(p \vee q) \oplus (p \vee r)$也是 T，而它是 T $\oplus$ T，结果是 F。
:::

::: solution exr:stmt-implication-brackets
1. 在 F T F 这一行，$(p \Rightarrow q) \Rightarrow r$是 T $\Rightarrow$ F，即 F；而$p \Rightarrow (q \Rightarrow r)$是 T，因为$p$是 F。
2. $p \Rightarrow (q \Rightarrow r) \equiv \neg p \vee (\neg q \vee r) \equiv (\neg p \vee \neg q) \vee r \equiv \neg(p \wedge q) \vee r \equiv (p \wedge q) \Rightarrow r$，依次用到@prop:implication-as-or两次、结合律、德摩根定律和@prop:implication-as-or。
3. $p \Rightarrow (q \wedge r) \equiv \neg p \vee (q \wedge r) \equiv (\neg p \vee q) \wedge (\neg p \vee r) \equiv (p \Rightarrow q) \wedge (p \Rightarrow r)$，由第二分配律得到。
4. 不对。在 T F F 这一行，$(p \vee q) \Rightarrow r$是 F，而$(p \Rightarrow r) \vee (q \Rightarrow r)$是 F $\vee$ T，即 T。事实上，$(p \Rightarrow r) \vee (q \Rightarrow r) \equiv \neg p \vee \neg q \vee r \equiv (p \wedge q) \Rightarrow r$。
:::

::: solution exr:stmt-valid-or-not
1. 成立。前提$\neg q$只在$q$为假时成立，这时$p \vee q$只在$p$为真时成立。
2. 成立。由前两个前提用假言三段论得到$p \Rightarrow r$，再由$\neg r$用否定后件式得到$\neg p$。
3. 成立。假设某一行使$q$为假。那么$p \Rightarrow q$为真只在$p$为假时成立，而$\neg p \Rightarrow q$为真只在$\neg p$为假时成立，也就是$p$为真。两者不能同时成立，所以在每一行中，只要两个前提都为真，$q$就为真。
4. 不成立。在$p$为 F、$q$为 T、$r$为 F 的那一行，两个前提都为真，因为$p$为假，而$q \Rightarrow r$为假。
5. 不成立。它犯了否定前提的错误（@pit:stmt-deny-antecedent）。数字3不能被9整除，但能被3整除。
:::

::: solution exr:stmt-count-tables
1. 每一行都可以取 T 或 F，所以共有$2^4 = 16$列。
2. 本表之后的表给出了对应每一列的公式。该列列出的是 T T、T F、F T、F F 这几行的值。
3. 一个含$n$个字母的表有$2^n$行，每行取 T 或 F，所以共有$2^{2^n}$列。当$n = 3$时，共有$2^8 = 256$列；当$n = 5$时，共有$2^{32} = 4\,294\,967\,296$列。

| 列 | 公式 | 列 | 公式 |
| --- | --- | --- | --- |
| T T T T | $p \vee \neg p$ | F T T T | $\neg(p \wedge q)$ |
| T T T F | $p \vee q$ | F T T F | $p \oplus q$ |
| T T F T | $q \Rightarrow p$ | F T F T | $\neg q$ |
| T T F F | $p$ | F T F F | $p \wedge \neg q$ |
| T F T T | $p \Rightarrow q$ | F F T T | $\neg p$ |
| T F T F | $q$ | F F T F | $\neg p \wedge q$ |
| T F F T | $p \Leftrightarrow q$ | F F F T | $\neg p \wedge \neg q$ |
| T F F F | $p \wedge q$ | F F F F | $p \wedge \neg p$ |
:::

::: solution exr:stmt-go-laws
1. 每次调用诸如`Equivalent("~(p & q)", "~p | ~q")`这样的函数，都会返回`true`。测试包对@prop:stmt-laws中的定律也做同样的验证。
2. 一个循环遍历九组配对，生成两个字符串，例如`"p -> (q | r)"`和`"(p -> q) | r"`，并调用`Equivalent`。有三组配对通过：$(\wedge, \wedge)$和$(\vee, \vee)$，它们是结合律，以及$(\Rightarrow, \vee)$。最后一组成立，因为$p \Rightarrow (q \vee r) \equiv \neg p \vee (q \vee r) \equiv (\neg p \vee q) \vee r \equiv (p \Rightarrow q) \vee r$。
:::

::: solution exr:stmt-lean-change
```lean
example (p q : Prop) (h : p ∧ q) : p := h.1

example (p q r : Prop) (hpq : p → q) (hqr : q → r) (hp : p) : r := hqr (hpq hp)

example (p q r : Prop) (hpq : p → q) (hpr : p → r) : p → q ∧ r :=
  fun hp => ⟨hpq hp, hpr hp⟩
```

在第一行，`h.1`是配对`h`的第一部分，是`p`的证明。在第二行，`hpq hp`是`q`的证明，机器`hqr`把它变成`r`的证明。在第三行，命题是一个蕴含式，所以它的证明是一台机器。给定`p`的证明`hp`，它返回一对：`q`的证明`hpq hp`，以及`r`的证明`hpr hp`。
:::

::: hint exr:stmt-dnf
对真值表中每个含 T 的行，把这一行里取 T 的字母，以及取 F 的字母的否定，用“且”连起来。这个项只在这一行为真。再把这些项用“或”连起来，就得到这个真值表对应的公式。如果表中没有 T，就用$p \wedge \neg p$。第2部分中，公式$(p \wedge q) \vee (p \wedge r) \vee (q \wedge r)$比这种方法得到的公式更短。
:::

::: hint exr:stmt-complete-sets
把析取范式中的每个$\vee$换成$A \vee B \equiv \neg(\neg A \wedge \neg B)$，把每个$\wedge$换成$A \wedge B \equiv \neg(\neg A \vee \neg B)$。对于$\{\neg, \Rightarrow\}$，用$A \vee B \equiv \neg A \Rightarrow B$。在第3部分，可以逐步构造公式：单个字母在全为 T 的行中为 T；如果两个部分的值为 T，那么它们的$\wedge$和$\vee$也为 T。所以只含$\wedge$和$\vee$的公式都不可能有$\neg p$的真值表。同样的论证可以解决第4部分，因为 T $\Rightarrow$ T 是 T。
:::

::: hint exr:stmt-nand
$\neg p \equiv p \uparrow p$、$p \wedge q \equiv (p \uparrow q) \uparrow (p \uparrow q)$和$p \vee q \equiv (p \uparrow p) \uparrow (q \uparrow q)$。对于第3部分，一个完整的联结词$c$必须在T T行给出F；否则，就像@exr:stmt-complete-sets那样，每条公式在全为T的那一行都是T。同样，它也必须在F F行给出T。这样就剩下四个真值表：其中两个是$\uparrow$和$\downarrow$，另外两个是$\neg p$和$\neg q$，它们只构造含单个字母的公式。
:::

::: hint exr:stmt-knights-knaves
每个谜题中，尝试让$a$为真、让$a$为假，找出使$a \Leftrightarrow S$为真的$b$的值。答案是：（1）A是骑士，B是无赖；（2）A是无赖，B是骑士；（3）两人都是骑士。对于第4部分，设$k$为“你是骑士”，$\ell$为“左边的路通向村庄”，并提问：“$k \Leftrightarrow \ell$是否为真？”问题为真时，骑士回答“是”；问题为假时，无赖回答“是”。因此，当且仅当$k \Leftrightarrow (k \Leftrightarrow \ell)$为真时，回答是“是”，而这个公式等价于$\ell$。
:::
