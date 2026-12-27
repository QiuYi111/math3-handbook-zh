---
title: 练习
---

::: exercise exr:inx-codes {level=1}
一个密码由5位数字组成，从00000到99999。这样的密码：(a) 至少含一个0的有多少个？(b) 至少含一个偶数数字的有多少个？(c) 五位数字不全相同的有多少个？
:::

::: exercise exr:inx-committee {level=1}
一个社团有8位女性和6位男性。从中选出5人组成委员会。(a) 至少有1位女性的选法有多少种？(b) 至少有1位女性且至少有1位男性的选法有多少种？
:::

::: exercise exr:inx-venn-fill {level=1}
100位学生中，45人学生物，38人学物理，15人两门都学。画出维恩图，标出每个区域的学生人数。两门都不学的有多少人？学物理但不学生物的有多少人？
:::

::: exercise exr:inx-divisible {level=1}
在1到500中，能被3或7整除的数有多少个？两者都不能整除的有多少个？
:::

::: exercise exr:inx-three-sets {level=1}
集合$A$、$B$和$C$分别有$|A| = 20$、$|B| = 15$和$|C| = 12$个元素。另外，$|A \cap B| = 6$、$|A \cap C| = 5$、$|B \cap C| = 4$和$|A \cap B \cap C| = 2$。求$|A \cup B \cup C|$。
:::

::: exercise exr:inx-d7 {level=1}
用@thm:inx-derange求$D_7$。7个物体的排列中，错排所占的比例是多少？与$\frac{1}{e}$比较。
:::

::: exercise exr:inx-lan {level=2}
在@pit:inx-double中，兰兰数出了999 600种组合，而正确结果是886 656。证明：兰兰的方法会把恰好含$k$张A的组合数成$k$次。用@sec:inx-complement的表格解释差值112 944。
:::

::: exercise exr:inx-dice {level=2}
掷红、白、蓝三颗骰子。在$6^3 = 216$种结果中，有多少种(a)至少出现一个6，(b)至少出现一个6且至少出现一个1？
:::

::: exercise exr:inx-row {level=2}
六个人坐成一排，坐在6把椅子上，其中有安和鲍。有多少种坐法满足以下条件：(a)安和鲍不相邻；(b)安不在第一把椅子上，且鲍不在最后一把椅子上？
:::

::: exercise exr:inx-bits {level=2}
8位字符串是由8个数字组成的字符串，每个数字是0或1。有多少个8位字符串至少包含两个数字1？
:::

::: exercise exr:inx-coprime {level=2}
数210是$2 \cdot 3 \cdot 5 \cdot 7$。从1到210中，有多少个数不能被2、3、5和7中的任何一个整除？用四个集合的容斥原理。
:::

::: exercise exr:inx-toys {level=2}
六件不同的玩具分给3个孩子，每个孩子可以得到任意数量的玩具。有多少种分法使每个孩子至少得到一件玩具？
:::

::: exercise exr:inx-six-friends {level=2}
六位朋友玩秘密圣诞礼物游戏。有多少种抽签方式恰好有2位朋友抽到自己的名字？有多少种抽签方式至少有1位朋友抽到自己的名字？
:::

::: exercise exr:inx-recurrence {level=3}
用计数法证明$D_n = (n - 1)(D_{n-1} + D_{n-2})$对$n \ge 3$成立。用@sec:inx-derange的表格检验该规则。
:::

::: exercise exr:inx-exactly-one {level=3}
证明：在集合$A$、$B$和$C$中，恰好属于其中一个集合的元素个数是
$$ |A| + |B| + |C| - 2\left(|A \cap B| + |A \cap C| + |B \cap C|\right) + 3|A \cap B \cap C|. $$
:::

::: exercise exr:inx-squares-cubes {level=3}
从1到1000中，有多少个数既不是完全平方数，也不是完全立方数？
:::

::: exercise exr:inx-couples {level=4}
四对已婚夫妇坐成一排，坐在8把椅子上。有多少种坐法使任何一位丈夫都不坐在妻子旁边？
:::

::: exercise exr:inx-parity {level=4}
（a）用@thm:inx-derange证明$D_n = n D_{n-1} + (-1)^n$对$n \ge 2$成立。

(b) 证明$D_n$为偶数，当$n$为奇数时；而$n$为偶数时，其为奇数。
:::

## 讨论

1. 兰兰在@pit:inx-double中的方法看起来自然，许多人也会犯同样的错误。为什么“先选一张A”会让人觉得没问题？在你信任一种计数方法之前，该如何检验它？
2. 什么时候用补集计数比直接计数更容易？找一个补集计数并不更容易的问题。
3. 在@thm:inx-three的证明中，我们数每个元素被计数的次数。用1到30的数，以及2、3和5的倍数集合，向朋友解释这个想法。
4. 项目。用5张卡片多次玩秘密圣诞礼物游戏，或者让一个30人班级中的每个人混合5张编号卡片，再把它们排成一排。记录是否有某张卡片落在它原来的位置。把没有卡片在原来位置的发牌比例与$\frac{44}{120} \approx 0.37$比较。然后用10张卡片做同样的事。这个比例会改变吗？
