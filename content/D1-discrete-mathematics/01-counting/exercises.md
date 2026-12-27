---
title: 练习
---

::: exercise exr:cnt-plates {level=1}
一个国家制作车牌，由3个字母后接3个数字组成。由于I和O看起来像1和0，因此不使用这两个字母。

1. 有多少个车牌？
2. 如果首位不能是 0，共有多少个？
3. 有多少个车牌上三个字母相同？
:::

::: exercise exr:cnt-passwords {level=1}
密码是由字母a到z和数字0到9这36个符号组成的字符串。

1. 长度为6的密码有多少个？
2. 有多少个包含至少一位数字？
3. 长度为6、7或8的密码共有多少个？
:::

::: exercise exr:cnt-menu {level=1}
一家餐厅有4道开胃菜，6道主菜和3道甜点。

1. 一餐包含一道主菜，可以有也可以没有前菜，可以有也可以没有甜点。一共有多少种餐？
2. 有多少餐食恰好包含两道菜，其中一道是主菜？
3. 你在每一步用了哪个规则？
:::

::: exercise exr:cnt-functions-small {level=1}
1. 将$[3]$到$\{a, b\}$的所有函数表示为长度为3的词。
2. 其中有多少个函数同时取到$a$和$b$？
3. 从$[2]$到$[3]$的函数中有多少个取两个不同值？如@fig:function-arrows所示画出它们。
:::

::: exercise exr:cnt-bits {level=1}
数长度为8的二进制字串的个数，使得

1. 从1开始，到1结束；
2. 恰好有一个1；
3. 从左到右读和从右到左读相同。
:::

::: exercise exr:cnt-divisors {level=2}
设 $n = p_1^{a_1} p_2^{a_2} \cdots p_k^{a_k}$，其中 $p_i$ 为不同的质数，指数为 $a_i \ge 1$。

1. 证明$n$的正因数个数是$d(n) = (a_1 + 1)(a_2 + 1) \cdots (a_k + 1)$。你使用的双射是什么？
2. 计算 $d(360)$。
3. 求最小的 $n$，满足 $d(n) = 12$。
:::

::: exercise exr:cnt-even-subsets {level=2}
1. 再次证明@prop:cnt-even-odd，这次通过关于$n$的数学归纳法。
2. 证明：当$n \ge 1$时，$[n]$的子集中恰好有一半的元素和为偶数。（空集的元素和为0。）
:::

::: exercise exr:cnt-distinct-digits-four {level=2}
数一数四位数（从1000到9999）有多少个。

1. 有四个不同的数字；
2. 有四个不同的数字且是偶数；
3. 有四个不同的数字，其中一个为7。
:::

::: exercise exr:cnt-handshake-parity {level=2}
1. 将10人坐在一个圆桌的$0, 1, \dots, 9$处。每个人$i$与坐在$i + 1$、$i - 1$和$i + 5$处的人握手，座位位置按模10计算。证明每个人恰好握了3次手。
2. 对哪些$n \ge 1$，可以有$n$个人握手，使每人都恰好握3次手？证明你的答案。
:::

::: exercise exr:cnt-divisor-sum {level=2}
设$\sigma(k)$为$k$的所有正因数之和。用双重计数证明
$$ \sigma(1) + \sigma(2) + \dots + \sigma(n) = \sum_{j=1}^{n} j \Bigl\lfloor \frac{n}{j} \Bigr\rfloor , $$
并检验公式$n = 6$。
:::

::: exercise exr:cnt-committee-pairs {level=2}
一个由9名成员组成的俱乐部有12个委员会，每个委员会有3名成员，每两名成员恰好共处在一个委员会中。

1. 证明每位成员参加的委员会数相同，设为$r$，并求出$r$。（提示：固定一位成员，数他与另一位成员组成的配对。）
2. 从两种方法检查成员配对的数量：共有$9 \cdot 8 / 2 = 36$个配对，每个委员会包含3个配对。
:::

::: exercise exr:cnt-sum-k-subsets {level=3}
设$s(n, k)$为$[n]$的$k$-子集的个数。证明
$$ \sum_{k=0}^{n} k \, s(n, k) = n \, 2^{n-1} $$
用双重计数证明，依据（x、S）形式的配对$(x, S)$满足的条件$x \in S \subseteq [n]$。
:::

::: exercise exr:cnt-onto-two {level=3}
1. 证明：当$m \ge 1$时，从$[m]$到$\{a, b\}$的满函数有$2^m - 2$个。
2. 从$[m]$到$\{a, b, c\}$的函数中，恰好取两个值的有多少个？
3. 利用求和法则以及第1和第2部分的结果，求从$[m]$到$\{a, b, c\}$的满射函数的个数。
:::

::: exercise exr:cnt-subset-pairs {level=3}
证明满足条件$(A, B)$且$A \subseteq B \subseteq [n]$的数对个数为$3^n$。（提示：为每个元素赋予三个标签之一。）有多少对$(A, B)$的集合子集满足$[n]$中的条件$A \cap B = \varnothing$？
:::

::: exercise exr:cnt-brute-force {level=3 compute=true}
编写一个程序，用@alg:cnt-enumerate-words的方法列出从$[m]$到$[n]$的所有函数。对于每个$m, n \le 6$，统计函数的个数、恰好取$n$个不同值的函数个数，以及恰好取$m$个不同值的函数个数。将第一个计数与@thm:count-functions比较，将第二个计数与你在@exr:cnt-onto-two中的答案（$n = 2$和$n = 3$）比较。可以用包`examples/D1/enumerate`中的函数`Functions(m, n)`作为起点。
:::

::: exercise exr:cnt-product-rule-lean {level=3 lean=true}
在Lean中配合Mathlib使用时，`Fintype.card α`是有限类型`α`的元素个数，`α × β`是（有序）对的类型。定理`Fintype.card_prod`说的是`Fintype.card (α × β) = Fintype.card α * Fintype.card β`。

1. 写出`α`、`β`、`γ`这三个有限类型的乘积法则，并用`Fintype.card_prod`证明两次。
2. 定理`Fintype.card_fun`说，函数类型`α → β`有`Fintype.card β ^ Fintype.card α`个元素。用它写出`Fin m → Fin n`情形的@thm:count-functions，并用`simp`证明。
:::

::: lean exr:cnt-product-rule-lean
:::

::: exercise exr:cnt-permutation-matrices {level=4 source=anand1966}
设$a_r(n)$为0和1组成的$n \times n$表的个数，其中每行、每列都恰好有$r$个1。

1. 证明$a_1(n) = n!$，即$[n]$的双射个数。
2. 证明 $a_2(1) = 0$、$a_2(2) = 1$ 和 $a_2(3) = 6$。
3. 证明：利用$a_2(0) = 1$，
$$ a_2(n) = \frac{n(n-1)}{2} \bigl( 2 a_2(n-1) + (n-1) a_2(n-2) \bigr) \qquad (n \ge 2) . $$
（提示：去掉第一行，并将它有两个 1 的两列合并成一列。观察新列中的元素。）
4. 计算 $a_2(4)$、$a_2(5)$ 和 $a_2(6)$。
:::

## 谈谈它

- 向朋友解释，为什么$2^3 = 8$既数出了三元素集合的子集个数，又数出了长度为3的二进制串的个数。请用@fig:subsets-bits。
- 在日常生活中找一个计数的例子，比如电话号码、邮政编码或密码锁的密码，讨论它用到了哪种规则，又忽略了哪些因素。
- 问题开头询问有多少套服装。与同伴讨论，如果某些衬衫不能搭配某些裤子，情况会如何变化。
- 用双射证明比用计算证明更好吗？以@sec:double-counting为例，讨论偶数子集和奇数子集。
- 看@ex:cnt-soccer-ball，然后在一个骰子、一个金字塔和一个六边形两端的棱柱上试一试同样的计数方法。
