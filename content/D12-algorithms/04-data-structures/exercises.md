---
title: 练习
---

::: exercise exr:dst-bst-hand {level=1}
将$41, 20, 65, 11, 29, 50, 91, 32, 72, 99$按顺序插入一棵空的二叉搜索树。画出该树，并给出其高度。然后删除 20，再删除 41（使用@alg:dst-bst-delete），并画出每次删除后的树。
:::

::: exercise exr:dst-rotations {level=1}
将$1, 2, 3, 4, 5$按顺序插入一棵普通搜索树。用尽可能少的旋转，把它变成一棵高度为 2 的树。证明一次旋转最多使树的高度降低 1，所以你的旋转次数是最少的。
:::

::: exercise exr:dst-hash-hand {level=1}
将$12, 44, 13, 88, 23, 94, 11, 39, 20$按顺序插入一个有$m = 11$个槽的表，散列函数为$h(k) = k \bmod 11$，一次用链地址法，一次用线性探测法。画出两个表，并统计线性探测法中每次插入的探测次数。
:::

::: exercise exr:dst-successor {level=2}
设搜索树的每个节点都存有指向父节点的链接。编写 Successor($x$)，并证明它返回键值下一个更大的节点，耗时 $O(h)$ 步。然后说明：从最小节点出发，调用 $n - 1$ 次 Successor 的遍历总共只需 $O(n)$ 步。
:::

::: exercise exr:dst-catalan {level=2}
证明：键为$1, \dots, n$的二叉搜索树与具有$n$个节点的二叉树之间存在一一对应关系。由@prop:tree-binary-count可推得，这样的树共有$C_n = \frac{1}{n+1}\binom{2n}{n}$棵。对于$n = 3$，列出五棵这样的树，并统计产生每棵树的插入顺序数量。
:::

::: exercise exr:dst-d-ary {level=2}
在一个$d$叉最小堆中，位置$i$的子节点是$di + 1, \dots, di + d$。

1. 给出$i$的父节点，并证明树的高度小于$\log_d((d - 1)n + 1)$。
2. 证明 DecreaseKey 进行 $O(\log_d n)$ 次比较，ExtractMin 进行 $O(d \log_d n)$ 次比较。
3. 证明：采用$d = \max(2, \lceil m/n \rceil)$的 Dijkstra 算法在 $O(m \log_d n)$ 步内运行；当 $m \ge n^{1 + \varepsilon}$ 时，若$\varepsilon > 0$固定，则在 $O(m)$ 步内运行。
:::

::: exercise exr:dst-avl-sorted {level=2}
将$1, 2, \dots, 7$按此顺序插入一棵空的AVL树中，并进行@alg:dst-avl-insert。每次旋转后画出树的结构。最终得到的树是什么？共进行了多少次旋转？
:::

::: exercise exr:dst-empty-slots {level=2}
将$n$个键插入有$m$个槽的表中，每个键独立地放入一个均匀随机的槽中。证明空槽的期望个数为$m(1 - 1/m)^n$，它接近$m e^{-\alpha}$。求恰好有一个键的槽的期望个数。在@fig:dst-chaining中，这预测有多少个空槽？
:::

::: exercise exr:dst-avl-height {level=3}
不用比奈公式证明@thm:dst-avl-height，方法如@sec:dst-lean。利用$\phi^2 = \phi + 1$，用归纳法证明：对$k \ge 0$有$\phi^k \le F_{k+2}$。由此推出，有$n$个节点的 AVL 树满足$h \le \log_\phi(n + 1) - 1$。把这个界与定理中关于$n = 10^6$的界作比较。
:::

::: exercise exr:dst-red-black-height {level=3}
证明红黑树中每个节点$x$的子树至少有$2^{\mathrm{bh}(x)} - 1$个内部节点，对$x$的高度进行归纳。这就完成了@thm:dst-red-black-height的证明。然后证明：根的黑色高度为$b$的红黑树至多有$4^b - 1$个内部节点。
:::

::: exercise exr:dst-ax-mod-p {level=3}
从@thm:dst-universal中的函数族里去掉$b$：令$h_a(x) = (ax \bmod p) \bmod m$（$a \in \{1, \dots, p - 1\}$）。证明这个函数族不总是通用的：找出一个素数$p$、一个表大小$m$和满足$\Pr[h_a(x) = h_a(y)] > 1/m$的键$x \ne y$。然后证明：对所有的$x \ne y$，该概率至多为$2/m$。
:::

::: exercise exr:dst-longest-chain {level=3}
将$n$个键插入有$n$个槽的表中，采用链地址法，每个键独立地放入一个均匀随机的槽中。证明某个固定槽得到至少$k$个键的概率至多为$1/k!$。由此推出：最长链的长度至少为$O(\log n / \log \log n)$的概率至少为$1 - 1/n$，且最长链的期望长度为$O(\log n / \log \log n)$。
:::

::: exercise exr:dst-treap {level=3}
一个[treap]{.idx}给每个键一个独立的随机优先级，在$[0, 1]$上均匀分布。它按键是二叉搜索树，按优先级是堆：每个节点的优先级都小于其子节点的优先级。

1. 证明：当优先级互不相同时，恰好存在一个 treap，即按键的优先级递增顺序插入所得到的搜索树。
2. 由此推出：$1, \dots, n$中的键$i$的期望深度为$H_i + H_{n-i+1} - 2$。
3. 说明如何用旋转向 treap 中插入，以及为什么树的形状仍然随机。
:::

::: exercise exr:dst-avl-paper {level=4 source=adelson1962}
Adelson-Velsky 和 Landis 于 1962 年提出了他们的树 [@adelson1962]。阅读他们的论文，并把他们的插入方法与@alg:dst-avl-insert作比较。然后设$T_h$为按@fig:dst-avl-fibonacci的方式构造的高度为$h$的最小 AVL 树，其中较高的子树在左边。证明删除它的最大键需要进行$\lfloor h/2 \rfloor$次旋转，因此一次删除可能需要$\Theta(\log n)$次旋转。
:::

::: exercise exr:dst-carter-wegman {level=4 source=carter1979}
兰兰和韦格曼[@carter1979]也使用一个随机的$\ell \times b$矩阵$M$，将$b$位的密钥哈希到$\ell$位，其中$h_M(x) = Mx$是密钥比特向量$x$。

1. 证明这个族对 $m = 2^\ell$是通用的。（对于 $x \ne y$，事件 $h_M(x) = h_M(y)$是 $M(x - y) = 0$。）
2. 证明$h_M(x)$是矩阵$M$中对应$x$的各个为 1 的比特的那些列的异或，并把其代价与@thm:dst-universal中的函数族作比较。
3. 阅读论文是如何用任意通用函数族来界定一系列操作期望代价的。
:::

::: exercise exr:dst-b-tree {level=4 source=bayer1972}
Bayer 和 McCreight [@bayer1972] 分析了用于磁盘索引的 B 树。

1. 将键$1, 2, \dots, 10$按此顺序插入空的 B 树$t = 2$中，在向下查找时分裂满节点，并画出每次分裂后的树。
2. 证明：一棵 B 树满足$t \ge 2$且有$n$个键，则它的根节点之下至少有$\log_{2t}(n + 1) - 1$层。
3. 一个块可存 4096 字节，一个键连同其指针占 16 字节。选择$t$，并界定在$10^{10}$个键中查找时读取的块数的界。
:::

::: exercise exr:dst-splay {level=4 source=sleator1985}
一棵[伸展树]{.idx} [@sleator1985] 通过成对的旋转将它所遇到的每个节点移动到根节点。设 $s(x)$ 为 $x$ 子树中的节点数，设 $r(x) = \log_2 s(x)$，取 @def:amz-potential 的势 $\Phi = \sum_x r(x)$。

1. 阅读 splay 步骤的三种情况：zig、zig-zig 和 zig-zag。证明在$x$处进行的 zig-zig 步骤，其父节点为$y$、祖父节点为$z$，摊销代价至多为$3(r'(x) - r(x))$，其中$r'$是步骤后的秩。（使用$\log_2 a + \log_2 b \le 2 \log_2(a + b) - 2$。）
2. 推出：在$x$处进行一次 splay 的摊销代价至多为$3(r(\text{root}) - r(x)) + 1 = O(\log n)$。
3. 与@exr:amz-splay-path作比较，在那里单次旋转会失败。
:::

::: exercise exr:dst-random-depth-compute {level=2 compute=true}
把$1, \dots, n$的随机排列插入一棵普通搜索树$n = 10, 10^2, \dots, 10^5$，计算各节点的平均深度，并对大量排列取平均。把它与@prop:dst-random-bst-depth（$2(1 + 1/n)H_n - 4$）以及$2 \ln n$作比较。证明它与$2 \ln n$之差趋于$2\gamma - 4$，其中$H_n = \ln n + \gamma + o(1)$。
:::
