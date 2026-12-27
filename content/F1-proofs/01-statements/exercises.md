---
title: 练习
---

::: exercise exr:stmt-which-statements {level=1}
哪些句子是命题？给出每个命题的真值。

1. $2^{10} > 1000$.
2. 91 是一个质数吗？
3. 91 是一个质数。
4. 对每个实数$x$，都有$x^2 + 1 > 0$。
5. $x^2 + 1 = 0$.
6. 两边都加上5。
7. 每个大于2的偶数都是两个质数的和。
:::

::: exercise exr:stmt-truth-tables {level=1}
写出每个公式的真值表。指出哪些公式是永真式，哪些是矛盾式。

1. $p \wedge \neg q$.
2. $\neg(p \vee q) \vee p$.
3. $p \Rightarrow (q \Rightarrow p)$.
4. $(p \Rightarrow q) \wedge (p \wedge \neg q)$.
5. $(p \Rightarrow q) \wedge (q \Rightarrow r)$.
:::

::: exercise exr:stmt-translate {level=1}
对实数$x$和$y$，设$p$为“$x > 0$”，$q$为“$y > 0$”，$r$为“$xy > 0$”。把每个句子写成公式。

1. $x$和$y$都为正数。
2. $x$和$y$中至少有一个不为正。
3. 如果$x$和$y$为正，则$xy$为正。
4. $xy$为正仅当$x$为正。
5. $x$为正，除非$xy$不为正。
6. $x$为正或$y$为正，但并非两者都为正。
:::

::: exercise exr:stmt-to-english {level=1}
设$p$为“火车晚点了”，$q$为“我坐公交车”。把每个公式写成通俗的英语句子。

1. $\neg p \wedge q$.
2. $p \Rightarrow q$.
3. $\neg q \Rightarrow \neg p$.
4. $q \Rightarrow p$.
5. $\neg(p \vee q)$.
6. $p \Leftrightarrow q$.

哪些公式表达的是同一个意思？
:::

::: exercise exr:stmt-negate {level=1}
写出每个命题的否定，不要用“并非”这样的说法。使用德摩根定律和@ex:stmt-negate-implication。

1. 12 能被 3 整除，也能被 5 整除。
2. $x \le 0$ 或 $x \ge 1$。
3. 如果下雨，比赛会被取消。
4. 这个数是质数且是奇数。
5. 如果$n$是偶数，那么$n^2$也是偶数。
:::

::: exercise exr:stmt-converse-contrapositive {level=1}
对于每个关于整数$n$的蕴含式，写出它的逆命题和逆否命题。判断这三个命题中哪些对每个整数$n$都成立，并给出一个值$n$，说明不成立的命题为什么不成立。

1. 如果 $n > 5$，那么 $n > 3$。
2. 如果$n$能被10整除，那么$n$能被5整除。
3. 如果 $n^2 = 4$，那么 $n = 2$。
:::

::: exercise exr:stmt-lean-read {level=1 lean=true}
这里有四行 Lean。

```lean
theorem t1 (p q : Prop) (hp : p) (hq : q) : p ∧ q := ⟨hp, hq⟩
theorem t2 (p q r : Prop) (h : p ∧ q ∧ r) : r := h.2.2
example : 10 - 3 = 7 := rfl
example (p q : Prop) (hq : q) (hpq : p → q) : p := hpq hq
```

1. 对于`t1`和`t2`，说出假设，并用本书的符号写出命题。
2. Lean 把`p ∧ q ∧ r`读作`p ∧ (q ∧ r)`。解释为什么`h.2.2`是`r`的证明。
3. Lean 拒绝了四行中的一行。是哪一行？为什么？它犯了@sec:tautologies中的哪种错误？
:::

::: exercise exr:stmt-laws-proof {level=2}
把每个等价式证明两次：一次用真值表，一次用从@sec:equivalence出发的定律链。

1. $p \vee (p \wedge q) \equiv p$。（证明定律链时，先证明$p \equiv p \wedge (q \vee \neg q)$。）
2. $\neg(p \Rightarrow q) \vee q \equiv p \vee q$.
3. $(p \Rightarrow r) \wedge (q \Rightarrow r) \equiv (p \vee q) \Rightarrow r$.
4. $p \Leftrightarrow q \equiv \neg p \Leftrightarrow \neg q$.
:::

::: exercise exr:stmt-second-distributive {level=2}
1. 写出包含八行的真值表，以证明第二分配律 $p \vee (q \wedge r) \equiv (p \vee q) \wedge (p \vee r)$。
2. 由德摩根定律，从第一定律推出第二定律：把两边都取否定，并把每个字母换成它的否定。
3. 找出满足$a + bc \ne (a + b)(a + c)$的实数$a$、$b$、$c$，并求出$a$、$b$、$c$满足什么条件时等号成立。
:::

::: exercise exr:stmt-xor {level=2}
用$p \oplus q$表示@ex:stmt-xor-table的异或，它在$p$和$q$中恰有一个为真时为真。

1. 证明 $p \oplus q \equiv \neg(p \Leftrightarrow q)$。
2. 证明 $(p \oplus q) \oplus r \equiv p \oplus (q \oplus r)$。这个公式在什么情况下成立？
3. 证明$p \oplus p$是矛盾式，并证明$(p \oplus q) \oplus q \equiv p$。
4. 证明$\wedge$对$\oplus$有分配律：$p \wedge (q \oplus r) \equiv (p \wedge q) \oplus (p \wedge r)$。$\vee$对$\oplus$有分配律吗？
:::

::: exercise exr:stmt-implication-brackets {level=2}
1. 证明$(p \Rightarrow q) \Rightarrow r$和$p \Rightarrow (q \Rightarrow r)$在逻辑上不等价。所以，箭头链中的括号很重要。
2. 证明 $p \Rightarrow (q \Rightarrow r) \equiv (p \wedge q) \Rightarrow r$。
3. 证明 $p \Rightarrow (q \wedge r) \equiv (p \Rightarrow q) \wedge (p \Rightarrow r)$。
4. $(p \vee q) \Rightarrow r$是否等价于$(p \Rightarrow r) \vee (q \Rightarrow r)$？
:::

::: exercise exr:stmt-valid-or-not {level=2}
判断每个论证是否有效。对于有效的论证，说出它用了@prop:stmt-argument-forms中的哪种形式，或给出一个真值表。对于无效的论证，给出真值表中的一行来说明它无效。

1. $p \vee q$ 和 $\neg q$，所以 $p$。
2. $p \Rightarrow q$、$q \Rightarrow r$和$\neg r$，所以$\neg p$。
3. $p \Rightarrow q$ 和 $\neg p \Rightarrow q$，所以 $q$。
4. $p \Rightarrow q$ 和 $p \Rightarrow r$，所以 $q \Rightarrow r$。
5. 如果一个数能被9整除，那么它也能被3整除。这个数不能被9整除。所以它也不能被3整除。
:::

::: exercise exr:stmt-count-tables {level=2}
1. 含字母$p$和$q$的真值表，最后一列是四个值组成的列表，每个值是 T 或 F。共有多少种不同的最后一列？
2. 对于每一个可能的末列，给出一个具有该表格的公式。（其中几个在本章中出现过。）
3. 含$n$个字母的真值表有多少种不同的最后一列？计算$n = 3$和$n = 5$时的情况。
:::

::: exercise exr:stmt-go-laws {level=2 compute=true}
使用@sec:not-and-or的`truthtable`包。其函数`Equivalent`用于检验两个用`~ & | -> <->`书写的公式是否在逻辑上等价。

1. 用它来检验@prop:stmt-laws和@exr:stmt-laws-proof的定律。
2. 设$c_1$和$c_2$是$\wedge$、$\vee$、$\Rightarrow$中的联结词。编写一个程序，对九种组合中的每一种，检验是否满足$p \mathbin{c_1} (q \mathbin{c_2} r) \equiv (p \mathbin{c_1} q) \mathbin{c_2} r$。对每种满足的组合，用本章的定律加以解释。
:::

::: exercise exr:stmt-lean-change {level=2 lean=true}
仿照@sec:lean的写法，为每个命题写一行 Lean。使用`h.1`、`h.2`、尖括号，以及以证明为输入的“机器”。

1. 对于命题$p$和$q$：若$p \wedge q$，则$p$。
2. 链式法则：由`hpq : p → q`、`hqr : q → r`和`hp : p`可得`r`的证明。
3. 由`hpq : p → q`和`hpr : p → r`可得`p → q ∧ r`的证明。（使用`fun hp => ...`。）
4. 用文字解释为什么你写的每一行都是正确的证明。
:::

::: exercise exr:stmt-dnf {level=3}
一个公式是析取范式，当它是若干项的“或”，而每一项是字母和否定字母的“与”，例如$(p \wedge \neg q) \vee (\neg p \wedge q \wedge r)$。

1. 写出$p \Leftrightarrow q$和$p \oplus q$的析取范式。
2. 找出一个含三个字母的析取范式公式，使它恰好在至少两个字母为 T 的行中为 T。
3. 证明：任意字母数的每个真值表，都是某个析取范式公式的真值表。如果真值表的最后一列没有 T，该怎么办？
:::

::: exercise exr:stmt-complete-sets {level=3}
如果每个真值表都是某个只使用这些联结词的公式的真值表，那么这组联结词就是完备的。

1. 使用@exr:stmt-dnf和德摩根定律证明$\{\neg, \wedge\}$是完备的，且$\{\neg, \vee\}$是完备的。
2. 证明$\{\neg, \Rightarrow\}$是完备的。
3. 证明$\{\wedge, \vee\}$不完备。证明只含$\wedge$和$\vee$的每个公式，在所有字母都为 T 的那一行都为真。
4. $\{\wedge, \vee, \Rightarrow\}$完备吗？
:::

::: exercise exr:stmt-nand {level=3}
用$p \uparrow q$表示$\neg(p \wedge q)$“并非两者都”，用$p \downarrow q$表示$\neg(p \vee q)$“既不……也不”。

1. 只用$\uparrow$表示$\neg p$、$p \wedge q$和$p \vee q$。
2. 由@exr:stmt-complete-sets推出$\{\uparrow\}$完备。证明$\{\downarrow\}$同样完备。
3. 证明没有别的含两个字母的联结词能单独构成完备集。（看所有字母都为 T 的行和所有字母都为 F 的行。）
:::

::: exercise exr:stmt-knights-knaves {level=4 source=smullyan1978}
在岛上，每个人要么是骑士，总是说真话，要么是说谎者，总是说假话。设$a$为陈述“A是骑士”。A说出的一句话$S$给出了等价关系$a \Leftrightarrow S$，该等价关系必须成立。

1. A 说：“我们两人中至少有一人是说谎者。”A 和 B 各是什么？
2. A 说：“我们俩都是说谎者。”A 和 B 各是什么？
3. A 说：“我是说谎者，或者 B 是骑士。”A 和 B 各是什么？
4. 你站在一个岔路口，身边有一位岛民，但不知道他是骑士还是说谎者。一条路通向村庄。提出一个能用“是”或“否”回答的问题，帮你确定该走哪条路。用真值表证明你的问题有效。

斯穆里安以这个岛屿为背景，写了一整本谜题集[@smullyan1978，第 3 章]。
:::

## 说一说

- 向朋友解释为什么“如果猪会飞，那么$1 = 2$”是一个真命题。用@fig:stmt-promise-cases中的“承诺”。
- 在报纸、法律条文或广告中找出三个使用“如果”“只有如果”或“除非”的句子。把每个句子写成公式，并讨论作者是否也指其逆命题。
- 与同伴讨论“逻辑等价”与“相等”的区别。$p \wedge q$的公式与$q \wedge p$的公式相同吗？
- 试着把开头的卡片谜题给一个尚未阅读本章的朋友做，然后再做带有饮酒年龄版本的谜题。哪一个对他们来说更容易，为什么？
- 将@sec:lean中的行输入到 Lean 网页编辑器中，每行更改一个符号，然后查看 Lean 提供的消息。
