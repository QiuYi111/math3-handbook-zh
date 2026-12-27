---
title: 霍夫曼码
---

## 前缀码和树

计算机以比特串的形式存储文本。固定长度编码为$n$个字母中的每一个分配一个$\lceil \log_2 n \rceil$位的码字。单词“abracadabra”只由五个字母$a, b, c, d, r$组成，因此固定长度编码每个字母需要 3 位，共 33 位。但$a$出现 5 次，$c$只出现 1 次。常用字母用短码字、罕见字母用长码字的编码可以更省。码字仍然必须在不加分隔符的情况下读回来，前缀码可以做到这一点。

::: definition def:grd-prefix-code (前缀码)
二进制码为字母表中的每个字母分配一个由$\{0, 1\}$构成的非空串，称为它的码字。如果没有一个码字是另一个码字的前缀，它就是**前缀码**。若字母的频率为$f_1, \dots, f_n > 0$，码字长度为$\ell_1, \dots, \ell_n$，则该码的代价为$\sum_i f_i \ell_i$。
:::

::: lean def:grd-prefix-code
:::

前缀码是一棵二叉树。从根出发，遇到 0 走左孩子，遇到 1 走右孩子。每个码字到达一个节点，前缀条件说明没有一个码字到达另一个码字的祖先节点。因此可以把码字看作叶子，长度$\ell_i$就是叶子$i$的深度。要读取一个串，从根往下走，每到一个叶子就输出一个字母，然后回到根。代价是这样的文本所占的比特数：其中字母$i$出现$f_i$次。

最优树是满的：每个内部节点都有两个孩子。事实上，如果一个节点只有一个孩子，那么这个孩子连同它的子树可以上移一层。这样，它下面的每个码字都变短了，而且这个码仍然是前缀码。

## Kraft不等式

短码字数量有限。长度为 1 的码字只有$0$和$1$，如果这两个都是码字，就再没有位置放别的码字了。**Kraft 不等式**精确地说明了这一点。

::: proposition prop:grd-kraft (Kraft不等式)
长度为$\ell_1, \dots, \ell_n$的前缀码满足$\sum_i 2^{-\ell_i} \le 1$。反过来，对任意满足$\sum_i 2^{-\ell_i} \le 1$的正整数$\ell_1, \dots, \ell_n$，都存在具有这些长度的前缀码。
:::

::: proof
设$\ell = \max_i \ell_i$。一个长度为$\ell_i$的码字恰好是$2^{\ell - \ell_i}$个长度为$\ell$的词的前缀。对前缀码来说，这些词的集合两两不相交：一个长度为$\ell$的词如果以两个码字为前缀，那么较短的码字就会是较长码字的前缀。所以$\sum_i 2^{\ell - \ell_i} \le 2^\ell$，不等式得证。

反过来，把长度排序，使$\ell_1 \le \dots \le \ell_n$，并令$c_i = \sum_{k < i} 2^{-\ell_k}$。那么$c_i < 1$，且$c_i$是$2^{-\ell_i}$的倍数，因为当$k < i$时$\ell_k \le \ell_i$。令码字$i$为$c_i$的小数点后$\ell_i$个二进制位。以这个码字开头的二进制小数构成区间$[c_i, c_i + 2^{-\ell_i})$。这些区间两两不相交，因为$c_{i+1} = c_i + 2^{-\ell_i}$。如果码字$i$是码字$j$的前缀，那么$c_j$就落在$i$的区间内。所以这个码是前缀码。
:::

::: lean prop:grd-kraft
:::

对于“abracadabra”，编码$a = 0$、$b = 110$、$c = 100$、$d = 101$、$r = 111$的 Kraft 和为$\frac12 + 4 \cdot \frac18 = 1$，代价为$5 \cdot 1 + 6 \cdot 3 = 23$位。对每棵满树，这个和都是 1，因为每个内部节点都把自己的权重传给它的两个孩子。

## 哈夫曼算法

哪棵树的代价最小？霍夫曼算法自底向上构建它。算法把频率最小的两个字母合并成一个新字母，新字母的频率是它们之和，然后重复。由该算法得到的码称为**霍夫曼码**。用一个最小堆保存森林中的树，以树的总频率为键。

::: algorithm alg:grd-huffman (哈夫曼算法)
输入：字母$1, \dots, n$，频率$f_1, \dots, f_n > 0$，其中$n \ge 2$。

1. 把每个字母作为只有 1 个节点的树放入最小堆$Q$，以它的频率为键
2. 当$Q$中仍有不止一棵树时：
3. $\quad$从$Q$中取出键最小的两棵树$x$和$y$
4. $\quad$构造新树$z$，其子树为$x$和$y$，以键$f_x + f_y$将它插入
5. 返回$Q$中的树；左边标 0，右边标 1
:::

```go file=examples/D12/greedy/huffman.go region=huffman
h := &forest{}
for i, fi := range f {
    heap.Push(h, &node{freq: fi, letter: i})
}
for h.Len() > 1 { // merge the two trees of least frequency
    x := heap.Pop(h).(*node)
    y := heap.Pop(h).(*node)
    heap.Push(h, &node{freq: x.freq + y.freq, letter: -1, left: x, right: y})
}
```

循环执行$n - 1$次，每轮做三次堆操作。所以该算法需要$O(n \log n)$步（@prop:dst-heap-ops）。@fig:grd-huffman展示了“abracadabra”的树。算法先把$c$和$d$合并成权为 2 的树，再把$b$和$r$合并成权为 4 的树。然后把这两棵树合并成权为 6 的树，最后把$a$与这棵树合并。

::: figure fig:grd-huffman {fig=d12-grd-huffman width=0.8}
“abracadabra”的霍夫曼树，其频率分别为$a = 5$、$b = 2$、$r = 2$、$c = 1$和$d = 1$。每个节点显示其权重，内部节点显示合并顺序，叶节点显示其编码。该树的代价为23位，而固定长度编码的代价为33位。
:::

遇到并列时可以任意选择。不同的选择会得到不同的树，但它们的代价都相同，而且都是最小的。在例子中，第二次合并也可以把$b$与由$c$和$d$构成的树合并。这样得到$a = 0$、$r = 10$、$b = 110$、$c = 1110$和$d = 1111$，代价仍然是$5 + 4 + 6 + 4 + 4 = 23$。

## 霍夫曼码是最优的

证明分为两部分，见@sec:grd-greedy。交换论证说明第一次合并是安全的。剩下的部分是一个规模更小、类型相同的问题。

::: lemma lem:grd-siblings (两个罕见字母是兄弟) {lean="none: the statement uses optimal prefix codes as binary trees, which this library has not stated yet"}
设$x$和$y$是两个频率最低的字母。存在某个最优前缀码，其中$x$和$y$的码字是同一父节点下的两个叶子，且位于树的最深层。
:::

::: proof
取一棵最优树$T$。如前所述，它是满树。设$a$是深度最大的叶子。它的父节点还有另一个孩子$b$，而$b$是叶子，因为$b$如果有孩子就会比$a$更深。交换名称$a$和$b$后，可以假设$y \ne a$。把$x$与$a$交换。代价的变化为$(f_a - f_x)(\ell_x - \ell_a)$，其中$\ell$是在$T$中的深度。第一个因子至少为 0，因为$f_x$最小；第二个因子至多为 0，因为$a$最深。所以代价不会增加。用同样的方法把$y$与$b$交换。新树仍然最优，并且$x$和$y$是在最大深度处的兄弟。
:::

::: theorem thm:grd-huffman (霍夫曼码是最优的) {lean="none: the proof needs the two rare letters of an optimal code, which this library has not stated yet"}
对于$n \ge 2$个字母，@alg:grd-huffman给出了一种最省成本的前缀码。
:::

::: proof
我们对$n$进行归纳。当$n = 2$时，该算法得到码字 0 和 1，代价为 $f_1 + f_2$，而任何码的代价都至少是这个数。设$n \ge 3$，并设$x$和$y$是算法最先合并的两个字母。用一个新字母$z$替代它们，令$f_z = f_x + f_y$。之后的算法就是在这个有$n - 1$个字母的字母表上运行，所以由归纳法，它给出一个最优树$H'$。算法得到的树$H$为$H'$，其中叶节点$z$被替换为一个内部节点，其子节点为$x$和$y$。

对于任意一棵树$T$，若$x$和$y$是兄弟节点，设$T'$为$T$，并把它们的父节点变为叶节点$z$。则$\mathrm{cost}(T) = \mathrm{cost}(T') + f_x + f_y$，因为$x$和$y$位于$z$下一层。由@lem:grd-siblings可知，某棵最优树$T$中$x$和$y$是兄弟节点。所以
$$\mathrm{cost}(H) = \mathrm{cost}(H') + f_x + f_y \le \mathrm{cost}(T') + f_x + f_y = \mathrm{cost}(T),$$
且$H$是最优的。
:::

压缩能进行到什么程度？设$p_i = f_i / N$，其中$N = \sum_i f_i$，并设$L = \sum_i p_i \ell_i$为码字的平均长度。香农熵为$H = -\sum_i p_i \log_2 p_i$。每个前缀码都满足$L \ge H$，而长度$\ell_i = \lceil -\log_2 p_i \rceil$满足 Kraft 不等式，并给出$L < H + 1$。霍夫曼码至少和它一样好，所以满足$H \le L < H + 1$。我们不加证明地给出这些界 [@shannon1948]。对于“abracadabra”，每字母分别需要 $H \approx 2.040$ 比特和 $L = 23/11 \approx 2.091$ 比特。

::: check chk:grd-huffman
1. $\{0, 10, 110, 111\}$是前缀码吗？$\{0, 01, 11\}$是前缀码吗？给出每者的Kraft和。
2. 为频率$1, 1, 1, 1$构建霍夫曼码。它的代价是多少？
3. 长度 $1, 2, 2, 3$：是否存在一个前缀码，使得这些长度成立？
:::
