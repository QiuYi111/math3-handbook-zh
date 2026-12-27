---
title: 练习
---

::: exercise exr:gchl-order-v3 {level=1}
按$<_{\mathbf{L}}$给$V_3 = L_3$的四个元素$0, 1, \{1\}, 2$排序。前两个很容易。对于$\{1\}$和$2$，你需要最初的编码。使用@sec:absm-recursion的编码：$(0, i, j)$对应$x_i \in x_j$，$(1, i, j)$对应$x_i = x_j$，其中$(a, b, c) = ((a, b), c)$。计算$\#(1, 1, 0)$和$\#(1, 1, 1)$，并查看所有编号更小的编码。
:::

::: exercise exr:gchl-contains-omega-one {level=1}
假设$\mathbf{V} = \mathbf{L}$。设$X \preccurlyeq L_{\omega_2}$，且$\omega_1 \subseteq X$、$|X| = \aleph_1$。$X$的坍缩是什么？它对$\omega_1$做什么？对$\omega_1$的子集$A \in X$又做什么？证明$X$是传递的。
:::

::: exercise exr:gchl-subsets-omega-one {level=1}
证明在$\mathbf{L}$中，$\omega_1$恰好有$\omega_2$个子集。在$\mathbf{L}$中，从$\omega_1$到$\omega_1$的函数有多少个？这里$\omega_1$和$\omega_2$的含义见$\mathbf{L}$。
:::

::: exercise exr:gchl-konig {level=1}
设$T$是一棵树，高度为$\omega$，每一层都有限且非空。证明$T$有共终分支。对一棵高度为$\omega_1$、每一层可数的树，你的证明在何处失效？
:::

::: exercise exr:gchl-l-omega-one {level=2}
假设$\mathbf{V} = \mathbf{L}$。证明在$L_{\omega_1}$中，除幂集公理外，ZFC的所有公理都成立；而幂集公理在那里不成立。在$L_{\omega_1}$中，“每个集合都是可数的”成立吗？
:::

::: exercise exr:gchl-reals-order-type {level=2}
假设$\mathbf{V} = \mathbf{L}$。证明$<_{\mathbf{L}}$在$\mathcal{P}(\omega)$上的序型是$\omega_1$。$<_{\mathbf{L}}$在$L_{\omega_1}$上的序型是什么？在$\mathcal{P}(\omega_1)$上呢？
:::

::: exercise exr:gchl-diamond-functions {level=2}
假设$\Diamond$。证明对每个$\alpha < \omega_1$，存在函数$f_\alpha : \alpha \to \alpha$，使得对每个函数$f : \omega_1 \to \omega_1$，集合$\{\alpha : f \restriction \alpha = f_\alpha\}$都是平稳的。利用从$\omega_1 \times \omega_1$到$\omega_1$的双射，以及它的闭包点组成的闭无界集。
:::

::: exercise exr:gchl-diamond-injection {level=2}
设$(A_\alpha : \alpha < \omega_1)$为菱形序列。用一个公式定义一个从$\mathcal{P}(\omega)$到$\omega_1$的单射，公式只使用这个序列。然后证明：对每个$x \subseteq \omega$，满足$A_\alpha = x$的$\alpha$组成的集合是平稳的。因此，一个菱形序列给出$\aleph_1$个两两不相交的平稳集。
:::

::: exercise exr:gchl-suslin-is-aronszajn {level=2}
证明每个苏斯林树都是阿隆佐恩树。然后证明：高度为$\omega_1$且每一层可数的树，存在不可数链当且仅当它有共终分支。
:::

::: exercise exr:gchl-dense-orders {level=2}
设$K$是一个非空、稠密、没有端点的线性序，并且有可数的稠密子集。

1. 证明：若$K$可数，则$K$与$\mathbb{Q}$同构。
2. 证明：若$K$完备，即每个有上界的非空子集都有最小上界，则$K$与$\mathbb{R}$同构。
3. 举一个这样的序$K$的例子，它与这两个中的任何一个都不同构。
:::

::: exercise exr:gchl-special {level=2}
设$T$是@thm:gchl-aronszajn的证明中的阿隆佐恩树。证明$T$是可数多个反链的并。考察数$\sup s$。
:::

::: exercise exr:gchl-union-antichains {level=2}
设$T$是高度为$\omega_1$的树，且是可数多个反链的并。证明$T$没有不可数链，并且$T$不是苏斯林树。
:::

::: exercise exr:gchl-first-sixteen {level=2 compute=true}
按@alg:gchl-order中短名单的顺序，计算前16个集合。前八个用手算，全部用程序包`examples/F9/diamond`算。然后把公式$x_1 \in x_0$放进短名单的开头。现在在$L_3$中，第一个新集合是哪个？在$L_4$中呢？
:::

::: exercise exr:gchl-guesses-lean {level=2 lean=true}
在Lean中证明：如果一个列表有$\aleph_1$个元素，并包含每个自然数集合，那么连续统的基数是$\aleph_1$。这是@prop:gchl-diamond-ch的最后一步。用索引类型`I`来陈述它，其中`#I = ℵ₁`，并有一个函数`A : I → Set ℕ`，使得每个`x : Set ℕ`都是某个`A i`。
:::

::: exercise exr:gchl-omega-one-inaccessible {level=3}
假设对某个实数$a$，$\omega_1$在$\mathbf{L}[a]$中不是不可达基数。证明存在实数$b$，满足$\omega_1^{\mathbf{L}[b]} = \omega_1$。先在$\mathbf{L}[a]$中使用广义连续统假设（GCH），证明$\omega_1$是$\mathbf{L}[a]$中某个基数$\mu$在$\mathbf{L}[a]$中的后继。然后把一个从$\omega$到$\mu$的满射编码到$b$中。
:::

::: exercise exr:gchl-diamond-stationary {level=3}
设$S \subseteq \omega_1$是平稳的。原理$\Diamond_S$是说：存在$A_\alpha \subseteq \alpha$，其中$\alpha \in S$，使得对每个$A \subseteq \omega_1$，$\{\alpha \in S : A \cap \alpha = A_\alpha\}$都是平稳的。证明：在$\mathbf{V} = \mathbf{L}$中，$\Diamond_S$成立。一个可数子模型$X$不够，因为我们需要$X \cap \omega_1 \in S$。
:::

::: exercise exr:gchl-rigid-suslin {level=3}
如果恒等映射是唯一的自同构，则称树是*刚性的*。修改@thm:gchl-suslin-tree的证明，从$\Diamond$构造一棵刚性苏斯林树。让序列既猜测函数又猜测反链。在极限步，猜测可能是$T \restriction \alpha$的一个非恒等自同构$f$。然后选择分支，使得某个分支$b$得到一个节点，而它的像$f[b]$得不到节点。
:::

::: exercise exr:gchl-kurepa {level=4 source=jech2003}
一棵*库雷帕树*是高度为$\omega_1$、每一层可数、且至少有一条……不对，至少要有$\aleph_2$个共终分支的树。假设$\mathbf{V} = \mathbf{L}$。本题证明索洛韦的定理：库雷帕树存在。

1. 对于$\alpha < \omega_1$，设$f(\alpha)$为最小的$\gamma > \alpha$满足$L_\gamma \preccurlyeq L_{\omega_1}$。证明$f(\alpha)$存在。
2. 设$\mathcal{F}$是所有$B \subseteq \omega_1$组成的集合，其中对每个$\alpha < \omega_1$都有$B \cap \alpha \in L_{f(\alpha)}$。设$T$是所有形如$(\alpha, B \cap \alpha)$的对组成的集合，其中$B \in \mathcal{F}$且$\alpha < \omega_1$，排序如下：当$\alpha \le \alpha'$且$y = y' \cap \alpha$时，$(\alpha, y) \le (\alpha', y')$。证明$T$是高度为$\omega_1$、每一层可数的树，并且不同的$B \in \mathcal{F}$给出不同的共终分支。
3. 假设$|\mathcal{F}| \le \aleph_1$。设$(B_\xi : \xi < \omega_1)$是按$<_{\mathbf{L}}$排列的$\mathcal{F}$中所有元素的第一个列表。证明这个列表属于每个$X \preccurlyeq L_{\omega_2}$。
4. 设$X_0$是$L_{\omega_2}$的最小初等子模型，并设$\alpha_\nu = X_\nu \cap \omega_1$。设$X_{\nu + 1}$是包含$X_\nu \cup \{\alpha_\nu\} \subseteq X_{\nu + 1}$的最小初等子模型，在极限处取并。设$B = \{\alpha_\nu : \nu < \omega_1, \ \alpha_\nu \notin B_\nu\}$。证明$B$不在这个列表中。
5. 设$L_\beta$为$X_\nu$的坍缩。证明$\beta < f(\alpha_\nu)$：比较$L_\beta$与$L_{f(\alpha_\nu)}$对$\alpha_\nu$大小的描述。然后证明$B \cap \alpha_\nu \in L_{f(\alpha_\nu)}$。
6. 证明 $B \in \mathcal{F}$，并完成证明。
:::

## 谈谈它

- *向朋友解释。* 可以借助$\omega_5$定义一个实数。用@fig:gchl-real解释为什么它仍处在$\mathbf{L}$的一个可数阶段。不要用“初等”这个词。
- 语句$\mathbf{V} = \mathbf{L}$是真、是假，还是两者都不是？什么样的理由才算数？
- *教一教。* 两位同学用$n = 4$玩第3.9节的猜谜游戏。一人写四个猜测，另一人找出一个逃掉的集合。然后问：如果游戏一直进行到位置$\omega$，会有什么变化？
- 项目：编写一个程序，绘制分母不超过6的有理数递增序列的前四层树状结构。它如何选择下一层的节点？
