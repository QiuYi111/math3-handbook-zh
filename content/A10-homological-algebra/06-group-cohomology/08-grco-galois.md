---
title: 伽罗瓦上同调
---

## 来自域的模 {#sec:grco-link-galois link=A5}

*回顾 A5。* 有限伽罗瓦扩张$L/k$有$[L : k]$个自同构组成的群$G = \operatorname{Gal}(L/k)$，且$L^G = k$（@thm:ftgt-galois-equiv）。由戴德金定理（@thm:ftgt-dedekind），$G$中不同元素作为$L^\times$上的函数在$L$上线性无关。$x \in L$的范数和迹分别是所有$\sigma(x)$的乘积与和（@prop:kumm-norm-product）。无限伽罗瓦扩张的伽罗瓦群是投射有限的（@thm:igal-galois-limit）。

*同调代数补充的内容。*$L$和$L^\times$是$G$-模，不变量分别为$k$和$k^\times$。因此，这类模的每个正合序列都有一个关于$k$的长正合序列。伽罗瓦群取值于离散模的上同调称为**伽罗瓦上同调**。它有两个消失定理，这两个定理是它的基础。

::: theorem thm:grco-hilbert-90 (希尔伯特定理90（诺特形式）)
设$L/k$为有限伽罗瓦扩张，群为$G$。则$H^1(G, L^\times) = 0$。
:::

::: proof
把$L^\times$用乘法写出，设$f$为交叉同态，即$f(\sigma\tau) = f(\sigma) \, \sigma(f(\tau))$。根据戴德金定理，函数$\sum_{\tau} f(\tau)\tau$在$L^\times$上不为$0$。所以存在$c \in L^\times$，使$b = \sum_{\tau \in G} f(\tau) \, \tau(c) \neq 0$。于是
$$ \sigma(b) = \sum_{\tau} \sigma(f(\tau)) \, \sigma\tau(c) = f(\sigma)^{-1} \sum_{\tau} f(\sigma\tau) \, \sigma\tau(c) = f(\sigma)^{-1} b . $$
所以$f(\sigma) = b/\sigma(b) = \sigma(b^{-1})/b^{-1}$，而$f$是主元素。
:::

::: lean thm:grco-hilbert-90
:::

若$G$是循环群，以$\sigma$为生成元，则@thm:grco-cyclic把定理化为如下陈述：范数为$1$的元素形如$\sigma(c)/c$。这是希尔伯特的形式（@thm:kumm-hilbert90）。证明是前几节中“平均值”方法的推广，权重取$\tau(c)$。$k$的特征可能整除$\lvert G \rvert$，所以等权重不行。

::: theorem thm:grco-additive (一个域的加法群) {lean="none: the proof is long and is left to a later pass"}
设$L/k$为有限的伽罗瓦扩张，其群为$G$。则$H^n(G, L) = 0$对所有$n \geq 1$成立。
:::

::: proof
根据戴德金定理，迹$\sum_\sigma \sigma$在$L$上不是零函数。它的值属于$k$，且是$k$-线性的，所以存在$\theta \in L$，其迹为$1$。设$f$是次数为$n \geq 1$的上闭链，并令
$$ b(g_1, \dots, g_{n-1}) = \sum_{h \in G} f(g_1, \dots, g_{n-1}, h) \cdot (g_1 \cdots g_{n-1}h)(\theta) . $$
我们重复证明@lem:grco-average。将$(df)(g_1, \dots, g_n, h) = 0$乘以$w_h = (g_1 \cdots g_nh)(\theta)$，并对$h$求和。第一项得到$g_1b(g_2, \dots, g_n)$，因为$w_h = g_1((g_2 \cdots g_nh)(\theta))$。在中间各项中，$w_h$是属于$b(\dots, g_ig_{i+1}, \dots)$的权重。在包含$g_nh$的项中，它是$b(g_1, \dots, g_{n-1})$中$g_nh$这一项的权重。最后一项是$(-1)^{n+1}f(g_1, \dots, g_n) \sum_h w_h$，这个和就是$\theta$的迹，即$1$。因此$db = (-1)^nf$。
:::

## 两条经典理论，两行讲完

设$k_s$为$k$的可分闭包，即$k$的有限伽罗瓦扩张在某个代数闭包中的并。令$G_k = \operatorname{Gal}(k_s/k)$。对开正规子群$U$，域$L = k_s^U$是有限伽罗瓦扩张，其群为$G_k/U$。$k_s$的每个元素都在这样的域中，所以$k_s$和$k_s^\times$是离散模。因此由@thm:grco-profinite，
$$ H^1(G_k, k_s^\times) = 0 , \qquad H^n(G_k, k_s) = 0 \quad (n \geq 1) . $$ {#eq:grco-separable}

::: corollary cor:grco-kummer (库默尔与阿廷-施雷尔) {lean="none: the proof is long and is left to a later pass"}
1. 设$n$为一个正整数，且不是$0$在$k$中的元素，设$\mu_n \subset k_s^\times$为$n$次单位根的群。则$H^1(G_k, \mu_n) \cong k^\times/(k^\times)^n$。若$\mu_n \subset k$，这是同构$k^\times/(k^\times)^n \cong \operatorname{Hom}_c(G_k, \mu_n)$，将$a$映射到$\sigma \mapsto \sigma(\sqrt[n]{a})/\sqrt[n]{a}$。
2. 设$k$具有特征$p > 0$，且设$\wp(x) = x^p - x$。则$k/\wp(k) \cong \operatorname{Hom}_c(G_k, \mathbb{F}_p)$，且$H^n(G_k, \mathbb{F}_p) = 0$对$n \geq 2$成立。
:::

::: proof
第一部分中，$x^n - a$对$a \neq 0$可分，所以$1 \to \mu_n \to k_s^\times \xrightarrow{n} k_s^\times \to 1$正合。其长正合序列从$k^\times \xrightarrow{n} k^\times \to H^1(G_k, \mu_n) \to H^1(G_k, k_s^\times) = 0$开始。连接映射把$a$提升为$\sqrt[n]{a}$，并对其取$d$。

第二部分中，$x^p - x - a$的导数为$-1$，所以它可分，且$0 \to \mathbb{F}_p \to k_s \xrightarrow{\wp} k_s \to 0$正合。群$H^n(G_k, k_s)$对$n \geq 1$是$0$。因此该序列给出$k \xrightarrow{\wp} k \to H^1(G_k, \mathbb{F}_p) \to 0$，且在度数$1$以上有$0$。
:::

从$G_k$到阶为$n$的循环群的连续满同态，其核是开子群，核的不动域是次数为$n$的循环扩张。因此，第1部分列出了当$k$包含单位根时$k$的循环扩张，第2部分列出了特征为$p$、次数为$p$的循环扩张。A5对特征$0$（@thm:kumm-cyclic）证明了第一个结果，并逐个域证明了第二个结果（@prop:kumm-artin-schreier）。这里两个消失定理承担了全部工作。

::: example ex:grco-quadratic (二次扩张)
对于$n = 2$且特征不为$2$的域，有$\mu_2 = \{1, -1\} \subset k$。因此，$k$的二次扩张对应于$k^\times/(k^\times)^2$中的元素$\neq 1$，如下：$a \mapsto k(\sqrt a)$。对于$k = \mathbb{F}_q$且$q$为奇数的情况，有一个二次扩张。对于$k = \mathbb{Q}$，该群以$-1$为基，并包含$\mathbb{F}_2$上所有素元的类。对于$k = \mathbb{F}_2$，第2部分适用：$\wp = 0$在$\mathbb{F}_2$上，因此$k/\wp(k)$有两个元素，存在一个二次扩张。
:::

::: check chk:grco-galois
1. 设 $L = \mathbb{Q}(i)$。求 $c \in L$，其中 $\sigma(c)/c = (3 + 4i)/5$，而 $\sigma$为复共轭。
2. 设$\mu \subset L^\times$为$L$中所有单位根组成的群。在将$L^\times$替换为$\mu$时，@thm:grco-hilbert-90的证明过程中的哪一步失效了？
3. 为何当$k$是可分闭域时，$H^n(G_k, \mathbb{F}_p) = 0$等于$n \geq 1$，以及当$k = \mathbb{R}$和$p$为奇数时也成立？
:::
