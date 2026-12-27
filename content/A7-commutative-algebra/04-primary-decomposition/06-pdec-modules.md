---
title: 模
---

在A4的@thm:noeth-lasker-noether中，诺特的证明把理想分解成不可约的部分，并说明每一部分都是准素的。其中并不要求这个理想位于$A$中。本节对诺特模$M$的子模$N$做同样的证明，并证明这些根式就是$M/N$的相伴素理想。

## 初级与不可约子模

::: definition def:pdec-primary-submodule (准素子模)
设$M$是一个$A$-模。子模$N \neq M$称为**准素子模**，如果$M/N$上的每个零因子在$M/N$上都是幂零的。也就是说，若对某个$x \in M \setminus N$有$ax \in N$，则对某个$n \ge 1$有$a^n M \subseteq N$。
:::

::: lean def:pdec-primary-submodule
:::

当$M = A$时，这就是准素理想。一般地，理想$\operatorname{Ann}(M/N)$是准素的。设$ab \in \operatorname{Ann}(M/N)$，且$b \notin \operatorname{Ann}(M/N)$。则对某个$x \in M$有$bx \notin N$，又$a(bx) \in N$，所以$a^n M \subseteq N$，且$a^n \in \operatorname{Ann}(M/N)$。因此$\mathfrak{p} = \operatorname{rad}(\operatorname{Ann}(M/N))$是素理想，我们称$N$为$\mathfrak{p}$-准素子模。素理想$\mathfrak{p}$由所有满足以下条件的$a$组成：对某个$n$有$a^n M \subseteq N$。若$N = N_1 \cap \dots \cap N_r$是$\mathfrak{p}$-准素子模的有限交，则它是$\mathfrak{p}$-准素的。理想$\operatorname{Ann}(M/N)$是各$\operatorname{Ann}(M/N_i)$的交，所以它的根式是$\mathfrak{p}$。若$ax \in N$且$x \notin N$，则对某个$j$有$x \notin N_j$，所以$a \in \mathfrak{p}$，且对某个$n$有$a^n M \subseteq N$。

::: definition def:pdec-irreducible (不可约子模)
子模$N \neq M$称为$M$的**不可约子模**，如果对子模$N_1$和$N_2$，由$N = N_1 \cap N_2$可推出$N = N_1$或$N = N_2$。当$M = A$时，它就是**不可约理想**。
:::

::: lean def:pdec-irreducible
:::

在$\mathbb{Z}$中，不可约理想是$(0)$以及$(p^n)$，其中$p$是素数，且$n \ge 1$。由@prop:pdec-irreducible-primary，不可约理想是准素的，所以它在这个表中。反过来，包含$(p^n)$的理想构成一条链，且$(0)$不是两个非零理想的交。在$k[x, y]$中，理想$(x^2, y)$和$(x, y^3)$是不可约的（@exr:pdec-staircase），但$(x, y)^2 = (x^2, y) \cap (x, y^2)$不是。

::: proposition prop:pdec-irreducible-primary (不可约子模是准素的。)
设$M$是诺特$A$-模。

1. 每一个子模$N \neq M$都是有限多个不可约子模的交集。
2. $M$的每一个不可约子模都是初级的。
:::

::: proof
对于第1部分，假设不能用这种形式表示的子模$N \neq M$组成的集合非空。由于$M$是诺特的，它有极大元$N$。那么$N$不是不可约的，所以有$N = N_1 \cap N_2$，其中$N_1 \neq N$且$N_2 \neq N$。$M$也不是不可约的，因为$N = M \cap N_2$会推出$N = N_2$。由极大性，两者都是有限多个不可约子模的交，于是$N$也是，矛盾。

对于第2部分，设$N$不可约，且$\bar M = M/N$。模$\bar M$的子模与$M$中包含$N$的子模一一对应，且交对应交，所以$0$在$\bar M$中不可约。设$a \in A$把$\bar M$中某个非零的$\bar x \neq 0$变为零。乘以$a^n$在$\bar M$上的核$K_n$构成递增链，所以对某个$n$有$K_n = K_{n + 1}$。我们断言$a^n \bar M \cap K_1 = 0$。若$y = a^n z$且$ay = 0$，则$z \in K_{n + 1} = K_n$，所以$y = 0$。又有$K_1 \neq 0$，因为$\bar x$满足它。由于$0$不可约，所以$a^n \bar M = 0$，即$a^n M \subseteq N$。
:::

::: lean prop:pdec-irreducible-primary
:::

当$M = A$时，这就是A4的@thm:noeth-lasker-noether的证明，只是用$a^n$的核代替了零化子$\operatorname{Ann}(b^n)$。准素理想不一定不可约：$(x, y)^2$是准素的，由@prop:pdec-maximal-radical可得。

## 子模的分解

::: corollary cor:pdec-modules (模的准素分解)
设$A$是诺特环，$M$是有限生成的$A$-模，$N \neq M$是一个子模。

1. 存在分解$N = N_1 \cap \dots \cap N_r$，其中$N_i$是$\mathfrak{p}_i$-准素子模，各$\mathfrak{p}_i$互不相同，且没有$N_i$包含其余各者的交。
2. 对于每一个这样的分解，$\{\mathfrak{p}_1, \dots, \mathfrak{p}_r\} = \operatorname{Ass}(M/N)$。
:::

::: proof
由A4、@prop:noeth-fg-module可知，模$M$是诺特模。@prop:pdec-irreducible-primary的第1部分把$N$写成有限个不可约子模的交，而且由第2部分可知，这些不可约子模都是准素的。像对理想那样，把这些部分在同一个根下合并，再去掉冗余的部分。

第2部分先证明$\operatorname{Ass}(M/N_i) = \{\mathfrak{p}_i\}$。设$\bar x \neq 0$属于$M/N_i$，且$a \bar x = 0$。那么对某个$n$有$a^n M \subseteq N_i$，因此$a \in \mathfrak{p}_i$。所以$\operatorname{Ann}(\bar x) \subseteq \mathfrak{p}_i$。若$\operatorname{Ann}(\bar x) = \mathfrak{p}$是素理想，则它包含$\operatorname{Ann}(M/N_i)$，所以包含根理想$\mathfrak{p}_i$，从而$\mathfrak{p} = \mathfrak{p}_i$。由@prop:pdec-ass-nonempty可知，集合$\operatorname{Ass}(M/N_i)$非空，因此它是$\{\mathfrak{p}_i\}$。

映射$M/N \to \bigoplus_i M/N_i$是单射，因为它的核是$\bigcap_i N_i / N = 0$。@prop:pdec-ass-exact的第1部分给出$\operatorname{Ass}(M/N) \subseteq \operatorname{Ass}(\bigoplus_i M/N_i)$，又对$r$归纳可知，后者包含于$\bigcup_i \operatorname{Ass}(M/N_i) = \{\mathfrak{p}_1, \dots, \mathfrak{p}_r\}$。反过来，固定$i$，令$N'_i = \bigcap_{j \neq i} N_j$。则$N'_i \cap N_i = N$，所以$N'_i / N$单射到$M/N_i$中。它不是$0$，因为分解是极小的。因此$\operatorname{Ass}(N'_i/N)$非空，且包含于$\operatorname{Ass}(M/N_i) = \{\mathfrak{p}_i\}$。由于$N'_i/N \subseteq M/N$，所以$\mathfrak{p}_i \in \operatorname{Ass}(M/N)$。
:::

::: lean cor:pdec-modules
:::

对$M = A$和$N = I$，这再次给出@prop:pdec-ass-decomposition，不过是通过另一条途径。第二个唯一性定理对模也成立。如果某个$\mathfrak{p}_i$内不含其他$\mathfrak{p}_j$，则称其为孤立的。那么$N_i$就是使$sx \in N$对某个$s \notin \mathfrak{p}_i$成立的那些$x \in M$的集合。若$sx \in N \subseteq N_i$且$s \notin \mathfrak{p}_i$，则$x \in N_i$，因为$N_i$是$\mathfrak{p}_i$-准素的。反之，对每个$j \neq i$，都有某个$s_j \in \mathfrak{p}_j \setminus \mathfrak{p}_i$，其某次幂把$M$映入$N_j$。这些幂的乘积$s$不在$\mathfrak{p}_i$中，并且对每个$x \in N_i$都有$sx \in N$。

::: example ex:pdec-module-z (含有嵌入素理想的模)
设$M = \mathbb{Z} \oplus \mathbb{Z}/2$，$N = 0$。元素$(1, 0)$的零化子为$(0)$，而$(0, 1)$的零化子为$(2)$，因此这两个素理想都属于$\operatorname{Ass} M$。由@prop:pdec-ass-exact的第1和第2部分（取$0 \to \mathbb{Z} \to M \to \mathbb{Z}/2 \to 0$）可知，没有别的素理想。所以$\operatorname{Ass} M = \{(0), (2)\}$，且$(2)$是嵌入素理想。两个分解为
$$ 0 = (0 \oplus \mathbb{Z}/2) \cap (\mathbb{Z} \oplus 0) = (0 \oplus \mathbb{Z}/2) \cap \mathbb{Z}(1, 1) . $$
模掉$0 \oplus \mathbb{Z}/2$得到的商模是$\mathbb{Z}$，因此这一部分是$(0)$-准素的。模掉$\mathbb{Z} \oplus 0$和模掉$\mathbb{Z}(1, 1)$得到的商模各有两个元素，因此这些部分是$(2)$-准素的。孤立部分$0 \oplus \mathbb{Z}/2$在两个分解中都是挠子模，而嵌入部分会变化。
:::

::: check chk:pdec-modules
1. 证明$2\mathbb{Z} \oplus 3\mathbb{Z} = (2\mathbb{Z} \oplus \mathbb{Z}) \cap (\mathbb{Z} \oplus 3\mathbb{Z})$是$\mathbb{Z}^2$中的准素分解，并求$\operatorname{Ass}(\mathbb{Z}^2 / (2\mathbb{Z} \oplus 3\mathbb{Z}))$。
2. $0$在$\mathbb{Z}/4$中是不可约的吗？在$\mathbb{Z}/6$中呢？
3. 对于哪些$a \ge 1$，$0 = (0 \oplus \mathbb{Z}/2) \cap \mathbb{Z}(a, 1)$是$\mathbb{Z} \oplus \mathbb{Z}/2$中的准素分解？
:::
