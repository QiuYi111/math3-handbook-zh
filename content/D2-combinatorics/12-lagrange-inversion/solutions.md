---
title: 答案与解法
---

## 自我检测

::: answer chk:lgi-equations
1. $t_1 = 1$、$t_2 = 2$、$t_3 = 5$和$t_4 = 14$是卡塔兰数$C_1, \dots, C_4$。
2. $G(x) = x/(1 - x)$。于是$G(F(x)) = \frac{x/(1 + x)}{1 - x/(1 + x)} = \frac{x/(1 + x)}{1/(1 + x)} = x$。
3. 级数$w + w^2$和$e^w - 1$的常数项为0，且$w$的系数非零，所以它们有逆级数。级数$w^2 + w^3$没有$w$项，所以它没有逆级数。
:::

::: answer chk:lgi-formula
1. $[x^n] \, T = \frac{1}{n} [w^{n-1}] \, (1 + w)^{2n} = \frac{1}{n} \binom{2n}{n - 1} = C_n$。这给出$1, 2, 5, 14$，如@chk:lgi-equations所示。
2. $\frac{2}{5} \binom{7}{4} = 14$。在平方中，$x^5$的项来自次数对$(1, 4), (2, 3), (3, 2), (4, 1)$，以及$5 + 2 + 2 + 5 = 14$。
3. 第一个是$[w^2] \, (1 + w)^5 = 10$。由@prop:lgi-residue，第二个是0，因为导数没有$w^{-1}$项。
:::

::: answer chk:lgi-plane-trees
1. $2\,0\,3\,0\,0\,0$.
2. $3\,0\,1\,0\,0$。各字母减1后的部分和为$2, 1, 1, 0, -1$。
3. 有 4 片叶子，@eq:lgi-degrees给出$\frac{1}{7} \cdot \frac{7!}{1! \, 1! \, 1! \, 4!} = 30$。
:::

::: answer chk:lgi-cayley
1. $5^4 = 625$棵有根有标号树和$5^3 = 125$棵树。
2. 有$2 \cdot 5^2 = 50$个以1和2为根的森林，有$\binom{5}{2} \cdot 50 = 500$个森林含两棵树。
3. $\frac{4!}{2! \, 2!} = 6$.
:::

::: answer chk:lgi-burmann
1. 由@cor:lgi-mappings取$b = 2$，得$[x^3] \, e^{2T} = 2 \cdot 5^2/3! = 25/3$。由该级数得$e^{2T} = 1 + 2T + 2T^2 + \frac43 T^3 + \dots$，而$x^3$的项为$2 \cdot \frac32 + 2 \cdot 2 + \frac43 = \frac{25}{3}$。
2. $k = 0$项是$b + 1$，$k = 1$项是$a$，和为$a + b + 1$。
3. 逆函数$T$满足$T = x \, e^{-2T}$，所以$[x^n] \, T = \frac{1}{n} \cdot \frac{(-2n)^{n-1}}{(n - 1)!}$。它的前几项为$x - 2x^2 + 6x^3$。
:::

::: answer chk:lgi-random-trees-link
1. $S_n$是参数为$n$和$\frac12$的二项随机变量的两倍，因此$S_n = n - 1$要求$n = 2m + 1$为奇数，此时$\mathbb{P}(N = 2m + 1) = \frac{1}{2m + 1} \binom{2m + 1}{m} 2^{-2m-1} = C_m \, 2^{-2m-1}$。每个节点有0个或2个子节点，所以边数为偶数，节点数为奇数。
2. $\mathbb{P}(N = 3) = 3^2 e^{-3}/3! = 1.5 \, e^{-3} \approx 0.0747$，而$3^{-3/2}/\sqrt{2\pi} \approx 0.0768$。
3. $\mathbb{E}[N] = \sum_n \mathbb{E}[Z_n] = \sum_n \mu^n = 1/(1 - \mu)$，因为由 P1，有$\mathbb{E}[Z_n] = \mu^n$。等价地，对$T = x \, \phi(T)$在$x = 1$处求导，其中$T(1) = 1$：$T'(1) = 1/(1 - \phi'(1))$。
:::

## 练习题

::: solution exr:lgi-motzkin-iteration
1. 迭代给出$T_1 = x$、$T_2 = x + x^3$、$T_3 = x + x^3 + 2x^5 + x^7$和$T_4 = x + x^3 + 2x^5 + 5x^7 + \dots$。后续步骤只改变$x^7$之后的项，因此$T = x + x^3 + 2x^5 + 5x^7 + \dots$。
2. $[x^n] \, T = \frac{1}{n} [w^{n-1}] \, (1 + w^2)^n$。当$n$为偶数时它为0；当$n = 2m + 1$时，它为$\frac{1}{2m + 1} \binom{2m + 1}{m} = C_m$。
3. 每个节点有0个或2个子节点的平面树，按全部节点数计数。这样的树若有$2m + 1$个节点，就有$m$个内部节点。
:::

::: solution exr:lgi-fuss-small
1. 当$n = 0, \dots, 5$时，$C^{(3)}_n = 1, 1, 3, 12, 55, 273$；当$n = 0, \dots, 4$时，$C^{(4)}_n = 1, 1, 4, 22, 140$。
2. 两种情况下根都有$m$个子节点，且其中恰有一个是内部节点。这给出$m$棵树。
3. $C^{(2)}_n = \frac{1}{n + 1} \binom{2n}{n} = C_n$，且$C^{(1)}_n = \binom{n}{n} = 1$。当$m = 1$时，每个内部节点只有一个子节点，所以树是一条有$n + 1$个节点的路径。
:::

::: solution exr:lgi-rooted-small
1. $\{1, 2, 3\}$上的3棵树都是路径，每棵有3种选根方式。
2. 标签的一个置换把根为1的树一一对应到根为$i$的树，因此有$64/4 = 16$棵的根为1。根有三个子节点的树是星形，中心就是根，所以这样的树有4棵。
3. $T = x + x^2 + \frac32 x^3 + \frac83 x^4 + \dots$，而$n^{n-1}/n!$对$n = 1, 2, 3, 4$为$1, 1, \frac32, \frac83$。
:::

::: solution exr:lgi-inverses
1. 逆级数是$\arcsin x = x + \frac16 x^3 + \frac{3}{40} x^5 + \frac{5}{112} x^7 + \dots$。例如$\phi(w) = w/\sin w = 1 + \frac16 w^2 + \dots$和$[x^3] \, T = \frac13 [w^2] \, \phi^3 = \frac16$。
2. $\phi(w) = w/\log(1 + w)$，其逆为$x + \frac12 x^2 + \frac16 x^3 + \frac{1}{24} x^4 + \dots = e^x - 1$。
3. $\phi(w) = e^{w^2}$，所以$[x^{2m+1}] \, T = \frac{1}{2m + 1} \cdot \frac{(2m + 1)^m}{m!}$。逆级数为$x + x^3 + \frac52 x^5 + \frac{49}{6} x^7 + \dots$。
:::

::: solution exr:lgi-powers
1. $[x^n] \, P^k = \frac{k}{n} \binom{2n - k - 1}{n - 1}$。当$k = 2$且$n = 2, \dots, 5$时，这为$1, 2, 5, 14$，且$P^2 = x^2 + 2x^3 + 5x^4 + 14x^5 + \dots$。
2. $P(1 - P) = x$是方程乘以$1 - P$所得。满足$P(0) = 0$的根是$(1 - \sqrt{1 - 4x})/2$。所以当$n \ge 2$时$[x^n] \, P^2 = [x^n] \, P = C_{n-1}$，且确实$\frac{2}{n}\binom{2n - 3}{n - 1} = C_{n-1}$。
3. 一条有$k$个返回的路径，是$k$条素Dyck路径组成的序列。每条素Dyck路径的形式为$U p D$，其中$p$是一个Dyck路径。长度为$2m$的素路径，是第1章中具有$m$个节点的平面树的轮廓。因此，其数量为$[x^n] \, P^k = \frac{k}{n} \binom{2n - k - 1}{n - 1} = \frac{k}{2n - k} \binom{2n - k}{n}$。
:::

::: solution exr:lgi-leaves
1. 根节点要么没有子节点，权值为$u$；要么有$c \ge 1$个子节点。因此，级数$T(x, u)$满足$T = x \, \phi(T)$，其中$\phi$为此式中的函数，并且$[x^n u^j] \, T = \frac{1}{n} [u^j w^{n-1}] \, \bigl(u + w/(1 - w)\bigr)^n$。
2. 选择$j$的因数$u$，使得系数为$\frac{1}{n} \binom{n}{j} [w^{n-1}] \, w^{n-j}(1 - w)^{-(n-j)} = \frac{1}{n} \binom{n}{j} \binom{n - 2}{j - 1}$。两边用阶乘表示后，可知其等于$\frac{1}{n - 1} \binom{n - 1}{j} \binom{n - 1}{j - 1} = N(n - 1, j)$。
3. 对于$n = 5$，当$j = 1, 2, 3, 4$时，计数为$1, 6, 6, 1$。例如，对于$j = 2$，度序列满足$n_0 = 2$，且为$(n_1, n_2) = (2, 1)$，共有$\frac15 \cdot \frac{5!}{2! \, 2! \, 1!} = 6$棵树，这也是唯一的选择。
:::

::: solution exr:lgi-forests-count
1. 顶点3是1或2的子节点，因此共有$2 = 2 \cdot 3^0$片森林。
2. 将新顶点$0$连接到各根节点。这样就在这些森林与$\{0, 1, \dots, n\}$上的树之间建立了一一对应关系，这样的树共有$(n + 1)^{n-1}$棵。
3. 有根森林是一组有根树，因此其级数为 $e^T$。由@eq:lgi-burmann与$H = \phi = e^w$，得到 $[x^n] \, e^T = \frac{1}{n} [w^{n-1}] \, e^{(n + 1) w} = \frac{(n + 1)^{n-1}}{n!}$。
:::

::: solution exr:lgi-abel-small
1. 对于$n = 1$，参见@chk:lgi-burmann。对于$n = 2$，左边是$(b + 2)^2 + 2a(b + 1) + a(a + 2) = a^2 + 2ab + b^2 + 4a + 4b + 4$。
2. 对于$n = 3$，左边是$27 + 3 \cdot 4 + 3 \cdot 3 + 16 = 64 = 4^3$。项$k$统计从$[3]$到$[4]$的映射中，恰好有$k$个点映射到4的映射个数。
3. $e^{aT}$和$e^{bT}$的系数分别为$a(a + k)^{k-1}$和$b(b + m)^{m-1}$，而$e^{(a+b)T}$的系数为$(a + b)(a + b + n)^{n-1}$。二项式卷积给出该恒等式，其中最后还除以$ab$。
:::

::: solution exr:lgi-degree-counts
1. $\frac{1}{10} \cdot \frac{10!}{4! \, 3! \, 3!} = 420$.
2. $\frac{6!}{2! \, 2! \, 1! \, 1!} = 180$.
3. 一条路径有两个度为1的端点，其余顶点的度都是2。对每一对端点，@eq:lgi-labelled-degrees给出$(n - 2)!$，因此当$n \ge 2$时，共有$\binom{n}{2}(n - 2)! = n!/2$条路径。
:::

::: solution exr:lgi-schroeder
1. Łukasiewicz词中有$j$个0和$i$个字母$c \ge 2$，字母之和为$i + j - 1$。在$\binom{i + j}{i}$种方式中选择$i$个字母的位置。数$c - 2$的和为$j - 1 - i$，由此得到$\binom{j - 2}{i - 1}$种选择。一个词的旋转仍是同类词；由@prop:lgi-lukasiewicz可知，$i + j$次旋转中恰有一次得到树词，正如@thm:lgi-plane-trees-degrees的证明中所说。
2. 对于$j = 5$，$i = 1, 2, 3, 4$对应的项为$1, 9, 21, 14$，和为45。对于$j = 6$，这些项为$1, 14, 56, 84, 42$，和为197。
:::

::: hint exr:lgi-cycle-lemma-proof
一个词的权重是$\phi_{c_i}$的乘积，旋转不改变权重。对于总和为$n - k$的词，每个旋转类中的$k$个森林词都是对该类$n$次旋转按重数计数的结果。所有词的总权重是$[w^{n-k}] \, \phi(w)^n$。
:::

::: hint exr:lgi-residue-powers
1. 取$H'(w) \, \psi(w)^{-n}$的留数，并将$H'(T(\psi(w)))$按$\psi$展开为级数。
2. 这是@sec:lgi-burmann中的证明；请检查每一步。
3. 利用$\phi = (1 + w)^2$和$H = 1$，左边变为$1/(1 - 2x(1 + T))$，且为$1 + T = (1 - \sqrt{1 - 4x})/(2x)$。
:::

::: hint exr:lgi-labelled-proof
若顶点$n$是叶节点，其邻接点为$j$，则去掉$n$后的树中，各节点的度数为$d_i$，只是$j$的度数为$d_j - 1$。由归纳法可知，其数量是多元组合数，只需把$d_j - 2$替换为$d_j - 1$。再对$j$求和，并使用$\binom{m}{a_1, \dots, a_r} = \sum_j \binom{m - 1}{a_1, \dots, a_j - 1, \dots, a_r}$。
:::

::: hint exr:lgi-dwass-proof
1. 具有$n$个节点的家庭树由其子女数量的序列唯一确定。其概率是各个$p_{c_i}$的乘积，且旋转具有相同的概率。
2. $\mathbb{P}(N = 2m + 1) = C_m \, p^m (1 - p)^{m+1}$。与卡塔兰级数相加，并利用$\sqrt{1 - 4p(1 - p)} = \lvert 1 - 2p \rvert$。
3. 对$e^{-n\lambda}(n\lambda)^{n-1}/n!$使用斯特林公式。
:::

::: hint exr:lgi-lagrange-paper
他的级数是 $\psi(x) = \psi(\alpha) + \varphi(\alpha)\psi'(\alpha) + \frac{1}{2} \frac{d}{d\alpha}\bigl(\varphi(\alpha)^2 \psi'(\alpha)\bigr) + \dots$。代入 $x = \alpha + T$，并与 @eq:lgi-burmann 比较。对于开普勒方程，$u = M + e \sin M + \frac{e^2}{2} \sin 2M + \dots$。
:::

::: hint exr:lgi-raney
$B_m^r$中$x^n$的系数等于$r$棵树的排列数。使用@eq:lgi-burmann与$H(w) = (1 + w)^r$，如@ex:lgi-raney-numbers所示。
:::

::: hint exr:lgi-gessel
设$R$和$B$分别为根为红色和根为蓝色的树的级数。则$R = x_r/(1 - B)$和$B = x_b/(1 - R - B)$。再将含有两个变量的公式应用于此方程组。
:::

::: hint exr:lgi-lambert-branches
该级数的项为 $(-n)^{n-1} x^n/n!$，斯特林公式给出收敛半径。在分支点附近，将 $w = -1 + v$ 代入 $w e^w = x$，展开成 $-1/e + \frac{1}{2e}v^2 + \dots$，再取逆。结果为 $W = -1 + p - \frac13 p^2 + \frac{11}{72} p^3 + \dots$。
:::

::: hint exr:lgi-progeny
对于第二部分，写出$\phi(qw)/q$，并验证它是一个概率生成函数，其均值为$\phi'(q) < 1$。在条件过程中，有限树$t$的概率为$\prod_v p_{c(v)} / q$，并且$q^{\lvert t \rvert - 1} = \prod_v q^{c(v)}$。
:::
