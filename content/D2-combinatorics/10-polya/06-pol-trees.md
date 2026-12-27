---
title: 树与分子
---

波利亚写出他的定理是为了计算化学化合物，其中主要例子是树。本节说明，第7章中的多重集构造实际上就是对称群的循环指数的另一种表达。然后它计算烷烃和醇类，这些需要固定大小的多重集。

## 波利亚写下这条定理，是为了计算化合物，他的主要例子是树。本节说明，第7章的多重集构造，其实就是对称群的循环指数换了一种写法。接着用它计算烷烃和醇类，这需要计算固定大小的多重集。

设 $Z(S_0) = 1$。

::: theorem thm:pol-symmetric-cycle-index (对称群合在一起) {lean="none: needs `exp` of power series over polynomials and the cycle type count"}
在系数属于$p_1, p_2, \dots$的多项式的幂级数$t$中，
$$ \sum_{n \ge 0} Z(S_n) \, t^n = \exp \Bigl( \sum_{k \ge 1} \frac{p_k \, t^k}{k} \Bigr) . $$ {#eq:pol-symmetric-gf}
:::

::: proof
和的指数等于指数的乘积，所以右边是
$$ \prod_{k \ge 1} \exp \Bigl( \frac{p_k t^k}{k} \Bigr) = \prod_{k \ge 1} \sum_{m_k \ge 0} \frac{p_k^{m_k} t^{k m_k}}{k^{m_k} \, m_k!} . $$
展开后的乘积中，每一项为每个$k$选一个$m_k$，且只有有限个$m_k \ne 0$不为零。该项中$t$的幂是$\sum_k k \, m_k$，系数是$p_1^{m_1} p_2^{m_2} \cdots / z_m$。系数$\sum_k k \, m_k = n$对应的项加起来，由@eq:pol-symmetric得到$Z(S_n)$。
:::

第八章的指数公式从另一个角度给出同一个恒等式。一个排列$[n]$由一组循环组成。给长度为$k$的循环赋权$p_k$。$k$个标号上共有$(k - 1)!$个这样的循环，所以循环的指数生成函数是$\sum_k (k - 1)! \, p_k t^k / k! = \sum_k p_k t^k / k$。由@thm:lbl-exponential-formula可知，它的指数是$\sum_n \bigl( \sum_{\sigma \in S_n} p^{m(\sigma)} \bigr) t^n / n!$，其中内层的和除以$n!$就是$Z(S_n)$。

## 循环指数中的多重集

设$\mathcal{B}$是第7章的一个类，大小为$n$的对象有$b_n$个，对应的级数为$B(x)$。由$j$个$\mathcal{B}$中的对象构成的多重集，相当于给位置$1, \dots, j$涂色，颜色取自$\mathcal{B}$中的对象，并且位置的所有排列都视为相同。给颜色$\beta$赋权$x^{\lvert \beta \rvert}$。颜色有无穷多种，但每种大小只有有限种。所以生成函数$x^N$以内的项只涉及大小不超过$N$的有限种颜色，@thm:pol-polya对它们适用。于是幂和@eq:pol-power-sum变成
$$ p_k = \sum_{\beta \in \mathcal{B}} x^{k \lvert \beta \rvert} = B(x^k) . $$
所以，恰好由$j$个$\mathcal{B}$中的对象构成的多重集，按大小计数的生成函数为
$$ \operatorname{MSET}_j(\mathcal{B})(x) = Z(S_j) \bigl( B(x), B(x^2), \dots, B(x^j) \bigr) . $$ {#eq:pol-mset-j}
对$j$求和，取$t = 1$处@eq:pol-symmetric-gf的值。结果是$\exp \bigl( \sum_k B(x^k)/k \bigr)$，即@thm:smb-multiset的生成函数。同样，取$p_k = B(x^k)$处$Z(C_j)$的值，就得到$j$个对象的循环，对$j$求和得到@eq:smb-cycle。第7章的构造就是波利亚定理的$G = S_j$和$G = C_j$两种情形。

当$j = 2$时，由@eq:pol-mset-j得到$\frac{1}{2} \bigl( B(x)^2 + B(x^2) \bigr)$。其中项$B(x)^2$计算有序对，而$B(x^2)$把两个相等对象组成的对加回来，因为$B(x)^2$只把这些对算一次而不是两次。对于有根树，一个根带有一个子树的多重集，子树的数量任意，于是
$$ H(x) = x \sum_{j \ge 0} Z(S_j) \bigl( H(x), H(x^2), \dots \bigr) $$
再次得到@eq:smb-rooted-trees。

## 烷烃和醇类

烷烃$\mathrm{C}_n \mathrm{H}_{2n+2}$是一棵由$n$个碳原子构成的树，每个碳原子至多有4个相邻原子，如第7章所述。从烷烃中取下一个氢原子，就得到[烷基自由基]{.idx}$\mathrm{C}_n \mathrm{H}_{2n+1}$，这时碳原子上有一个自由键。在自由键上接一个基团$\mathrm{OH}$，就得到[醇]{.idx}$\mathrm{C}_n \mathrm{H}_{2n+1} \mathrm{OH}$。所以，含$n$个碳原子的醇，就是含$n$个碳原子的烷基自由基。

自由基是一棵有根树：树根是带自由键的那个碳原子。树根另外还有三个键，每个键接一个氢原子或更小的自由基。设$\mathcal{R}$为自由基组成的类，再加上一个大小为0的对象，即氢原子。那么，大小为$n \ge 1$的自由基，就是一个树根和恰好3个$\mathcal{R}$中的对象构成的多重集，这三个对象的总大小为$n - 1$。由@eq:pol-mset-j，取$j = 3$和@eq:pol-s3-s4，得
$$ R(x) = 1 + \frac{x}{6} \bigl( R(x)^3 + 3 R(x) R(x^2) + 2 R(x^3) \bigr) . $$ {#eq:pol-radicals}
右边的$x^n$的系数只依赖$r_0, \dots, r_{n-1}$，所以用这个方程可以逐个求出$r_n$：
$$ r_n = 1, 1, 1, 2, 4, 8, 17, 39, 89, 211, 507 \qquad (n = 0, \dots, 10) . $$
有2种丙醇，4种丁醇，以及8种戊醇。

带一个标记碳原子的烷烃，是一个树根和恰好4个$\mathcal{R}$中的对象构成的多重集，其生成函数为$x \, Z(S_4) \bigl( R(x), \dots, R(x^4) \bigr)$。要去掉标记，可以用奥特公式@eq:smb-otter的思想。两个碳原子之间的每条键都把树切成两个自由基，一对无序的自由基有生成函数$\frac{1}{2} \bigl( (R(x) - 1)^2 + (R(x^2) - 1) \bigr)$。两侧是同一个自由基的键有生成函数$R(x^2) - 1$。和奥特公式中一样，每棵树里碳原子的种数恰好比两侧不同的键的种数多1。所以烷烃的生成函数为
$$ A(x) = x \, Z(S_4) \bigl( R(x), \dots, R(x^4) \bigr) - \frac{1}{2} \Bigl( \bigl( R(x) - 1 \bigr)^2 - \bigl( R(x^2) - 1 \bigr) \Bigr) . $$ {#eq:pol-alkanes}
它的系数是
$$ a_n = 1, 1, 1, 2, 3, 5, 9, 18, 35, 75, 159, 355, 802 \qquad (n = 1, \dots, 13) . $$
@fig:pol-alkanes画出了含至多6个碳原子的烷烃。

::: figure fig:pol-alkanes {fig=d2-pol-alkanes width=1.0}
含1到6个碳原子的烷烃的碳骨架图，图中省略了氢原子。各行分别有1、1、1、2、3和5棵树。每个有4个碳邻居的碳原子都上了色：第一个出现在新戊烷$\mathrm{C}_5 \mathrm{H}_{12}$中，第二个出现在2,2-二甲基丁烷$\mathrm{C}_6 \mathrm{H}_{14}$中。
:::

在`examples/D2/polya`中，`Alkyl`和`Alkanes`用@eq:pol-radicals和@eq:pol-alkanes计算这些级数，测试把它们和OEIS中的序列A000598、A000602比较。A. 凯莱在1875年用另一种方法统计了碳原子数不超过$n = 13$的烷烃，借助了树的中心@cayley1875。他得到的含$n = 12$个和含$n = 13$个碳原子的烷烃数目分别是357和799，正确的数目355和802是后来才求出的@rains1999。G. 波利亚在1937年推导出类似@eq:pol-radicals和@eq:pol-alkanes的方程，作为他定理的主要应用@polya1937。

::: check chk:pol-trees
1. 把@eq:pol-symmetric-gf展开到$t^3$，并与$Z(S_3)$比较。
2. 用@eq:pol-radicals求出$r_4 = 4$，并画出4个丁基自由基。
3. 由@eq:pol-alkanes求出$a_4$。
:::
