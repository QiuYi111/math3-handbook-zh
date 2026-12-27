---
title: 加法法则
---

一家咖啡馆卖 4 种热饮和 3 种冷饮，你点一种饮料。你有 $4 + 3 = 7$ 种选择，因为每种饮料要么是热的，要么是冷的，没有一种饮料既是热的又是冷的。如果咖啡馆将冰咖啡既算作热饮又算作冷饮，那么总数 7 就会重复计算一次。规则“将各部分的数量相加”要求这些部分之间没有共同元素。

@fig:sum-rule说明了这个法则成立的原因。把热饮编号为1到4，再把冷饮编号为5到7，即在冷饮自身的编号上加4。合在一起，这两张表用1到7给整份菜单编了号，每个编号只用一次。

::: figure fig:sum-rule {fig=d1-sum-rule width=0.8}
加法法则。（a）两个不相交的集合$A$和$B$，分别有4个和3个元素。（b）用1到4给$A$编号，再用加了4的数给$B$编号，就得到用1到7给$A \cup B$编号。
:::

::: theorem thm:sum-rule (加法法则)
设$A$和$B$是不相交的有限集合。则$A \cup B$是有限集，且
$$ \lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert . $$
更一般地，如果$A_1, \dots, A_k$都是有限集合，且对所有$i \ne j$都有$A_i \cap A_j = \varnothing$，那么$\lvert A_1 \cup \dots \cup A_k \rvert = \lvert A_1 \rvert + \dots + \lvert A_k \rvert$。
:::

::: proof
设$m = \lvert A \rvert$，$n = \lvert B \rvert$，双射$f \colon [m] \to A$和$g \colon [n] \to B$。定义$h \colon [m + n] \to A \cup B$如下：当$i \le m$时$h(i) = f(i)$；当$i > m$时$h(i) = g(i - m)$。这就是@fig:sum-rule。

映射$h$是满射。$A$中的每个元素都是某个$i \le m$对应的$f(i)$，因此它是某个$h(i)$。$B$中的每个元素都是某个$j \le n$对应的$g(j)$，因此它是某个$h(m + j)$。

映射$h$是单射。设$h(i) = h(i')$。若$i$和$i'$都不超过$m$，则$f(i) = f(i')$，又因$f$是单射，得$i = i'$。若两者都大于$m$，则$g(i - m) = g(i' - m)$，再次得$i = i'$。若$i \le m < i'$，则$h(i)$在$A$中，$h(i')$在$B$中，由于$A \cap B = \varnothing$，两者不相等。这种情况不可能发生。

所以$h$是双射，且$\lvert A \cup B \rvert = m + n$。对于$k$个集合，我们对$k$使用数学归纳法。$k = 1$的情形无需证明。当$k \ge 2$时，集合$A_1 \cup \dots \cup A_{k-1}$与$A_k$不相交，因为$A_k$与每个满足$i < k$的$A_i$都不相交。两个集合的情形和$k - 1$的情形合起来，得到$\lvert A_1 \cup \dots \cup A_k \rvert = (\lvert A_1 \rvert + \dots + \lvert A_{k-1} \rvert) + \lvert A_k \rvert$。
:::

::: lean thm:sum-rule
:::

这个定理称为**加法法则**。实际使用时它是说：要数一个集合的大小，就把它分成互不重叠、又不遗漏的几部分，分别数出每部分的大小，再相加。

::: example ex:cnt-grid-squares (网格中的正方形)
在由单位正方形组成的$3 \times 3$网格中，你能找到多少个各种大小的正方形？按边长分类：边长为1的正方形有9个；边长为2的正方形，其左下角可以是4个格点中的任意一个，所以有4个；边长为3的正方形有1个。没有正方形属于两类，所以这些情况互不重叠，由加法法则，共有$9 + 4 + 1 = 14$个正方形。
:::

::: example ex:cnt-repdigits (各位数字相同的数)
有多少个小于1000的正整数，各位数字都相同？按位数分类。一位数有9个，$1, \dots, 9$。两位数时，对数字$d$从1到9，该数为$11d$，因此也有9个。三位数时是$111d$，又有9个。总数为$27$。
:::

一个集合与它的一个子集给出了规则的另一种形式。如果$B \subseteq A$，那么$A$是$B$与$A \setminus B$的不相交并。

::: corollary cor:cnt-complement (补集的法则)
设$A$为有限集，$B \subseteq A$。则$\lvert A \setminus B \rvert = \lvert A \rvert - \lvert B \rvert$。
:::

::: proof
集合$B$和集合$A \setminus B$互不相交，且它们的并集是$A$。由@thm:sum-rule可知，$\lvert A \rvert = \lvert B \rvert + \lvert A \setminus B \rvert$。
:::

::: lean cor:cnt-complement
:::

补集在想要的对象很多而其他对象很少时很有帮助。在$[100]$中的整数中，5的倍数是$5, 10, \dots, 100$，共有20个，所以$[100]$中的$100 - 20 = 80$个整数不是5的倍数。下一节将使用补集来处理包含指定数字的数。

::: pitfall pit:cnt-overlap (重叠的情况)
在一个班里，有12名学生学法语，9名学生学西班牙语。这个班不一定有21名学生学某种语言：同时学两种语言的学生被计算了两次。和法则要求各种情况互不相交。第五章给出了集合重叠时的规则，$\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$，以及多个集合情形下的形式。
:::

::: pitfall pit:cnt-missing-case (遗漏的一种情况)
“网格中的正方形”还包含顶点在网格点上的斜放正方形。在一个$3 \times 3$网格中，这样的斜放正方形有6个，所以顶点在网格点上的正方形总数是20个，不是14个。在相加之前，请用文字说明各种情况，并检查每个图形恰好属于其中一种情况。
:::

::: check chk:cnt-sum
1. 书架上放着5本小说、7本诗集和3本地图册。从中取一本书，有多少种取法？
2. 一个由单位正方形组成的$4 \times 4$网格中，边与网格线对齐的正方形有多少个？
3. $[60]$中有多少个整数不是4的倍数？
:::
