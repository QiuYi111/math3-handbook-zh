---
title: 巴尔准则
---

## 从理想延拓

环$\mathbb{Z}/4$是否是它自身的单射模？定义要求对每个单射映射$A \to B$都进行检验，而这样的映射太多，无法逐一检查。巴尔证明了，只需取$B = R$和$A$为理想即可。环$\mathbb{Z}/4$的理想有$0$、$(2) = \{0, 2\}$和$\mathbb{Z}/4$。线性映射$f: (2) \to \mathbb{Z}/4$由$y = f(2)$确定，而$2y = f(4) = f(0) = 0$，所以$y = 0$或$y = 2$。若$y = 0$，则$f$是$0$的限制。若$y = 2$，则$f$是恒等映射的限制。因此，每个从理想出发的线性映射都能延拓到$\mathbb{Z}/4$，下面的定理表明$\mathbb{Z}/4$是单射模。

$\mathbb{Z}/4$-模$\mathbb{Z}/2$不满足检验条件。映射$f: (2) \to \mathbb{Z}/2$，其中$f(2) = 1$，是线性的，因为$r \cdot 2 = 0$在$\mathbb{Z}/4$中仅对偶数$r$成立。若存在延拓$g$，则将有$g(2) = 2g(1) = 0 \neq 1$。

::: theorem thm:injf-baer (Baer准则)
设$R$是一个环，$E$是左$R$-模。则$E$是单射模，当且仅当对$R$的每个左理想$I$，每个$R$-线性映射$f: I \to E$都能延拓为一个$R$-线性映射$R \to E$。等价地，对每个这样的$f$，存在$e \in E$，使得对所有$a \in I$都有$f(a) = ae$。
:::

::: lean thm:injf-baer
:::

两种形式的条件是一致的：因为$R$-线性映射$g: R \to E$形如$r \mapsto r\,g(1)$。所以，$g$是$f$的延拓，当且仅当$e = g(1)$的$f(a) = ae$在$I$上成立。

::: proof
该条件正是定义中$A = I$、$B = R$的情形，因此每个单射模都满足该条件。反之，假设该条件成立。设$i: A \to B$是单射的，且$f: A \to E$。我们把$A$替换为$i(A)$，使$A \subseteq B$，且$i$是包含映射。

部分扩张是一对$(C, h)$，其中$C$是子模，满足$A \subseteq C \subseteq B$，$h: C \to E$是线性映射，且它在$A$上与$f$一致。当$C \subseteq C'$且$h'$在$C$上与$h$一致时，记$(C, h) \leq (C', h')$。这一对$(A, f)$是部分扩张。设$(C_k, h_k)$是部分扩张的链。$C_k$的并$C$是子模，因为$C$中任意两个元素都属于某个$C_k$。对$c \in C_k$记$h(c) = h_k(c)$。这与$k$的选取无关，因为$h_k$在重叠处一致。所以$(C, h)$是该链的一个上界。由 Zorn 引理（@thm:fld-zorn），存在极大的部分扩张$(C, h)$。

假设$C \neq B$，选取$b \in B$满足$b \notin C$。集合$I = \{r \in R : rb \in C\}$是一个左理想，且$\varphi(r) = h(rb)$是一个线性映射$I \to E$。由条件，存在$e \in E$，使得对所有$r \in I$都有$h(rb) = re$。令$C' = C + Rb$和$h'(c + rb) = h(c) + re$。这一定义是合理的：若$c + rb = c' + r'b$，则$(r - r')b = c' - c \in C$，所以$r - r' \in I$且$h(c') - h(c) = h((r - r')b) = (r - r')e$。映射$h'$是线性的，且在$C$上与$h$一致，所以$(C', h')$是比$(C, h)$更大的部分扩张。这是不可能的，因此$C = B$，而$g = h$延拓了$f$。
:::

@fig:injf-zorn展示了这一证明。佐恩引理并没有给出寻找$g$的方法。若$B$是有限生成的，则对每个生成元各做一次从$C$到$C + Rb$的步骤，就能在有限步内得到$g$。

::: figure fig:injf-zorn {fig=a6-injf-zorn width=0.9}
Baer准则的证明。$f: A \to E$的部分扩张$(C, h)$在$B$中不断增大，而一条部分扩张链的并仍是部分扩张。在极大的$(C, h)$处，取元素$b \notin C$可得到理想$I = \{r : rb \in C\}$。若元素$e$满足在$I$上$h(rb) = re$，则通过$h(c + rb) = h(c) + re$把$h$延拓为$C + Rb$。
:::

## 可除模

在$\mathbb{Z}$上，Baer 条件很容易看出。非零理想$n\mathbb{Z}$与$n \geq 1$相伴，而映射$f: n\mathbb{Z} \to E$被$d = f(n)$固定，该元素可以是$E$中的任意元素。当某个$e$满足$ne = d$时它可延拓。因此，当$E$的每个元素都能被每个$n \geq 1$整除时，$E$是单射。

::: definition def:injf-divisible (可除模)
设$R$是一个整环。如果对每个$d \in D$和每个非零的$r \in R$，都存在$x \in D$使得$rx = d$，也就是说，如果对每个$r \neq 0$都有$rD = D$，那么$R$-模$D$称为**可除模**。可除的$\mathbb{Z}$-模也称为可除群。
:::

::: lean def:injf-divisible
:::

::: theorem thm:injf-pid-divisible (单射意味着可除)
设$R$是一个整环，$E$是一个$R$-模。

1. 若$E$是单射模，则$E$是可除模。
2. 若$R$是主理想整环，且$E$是可除模，则$E$是单射模。
:::

::: proof
1. 设$d \in E$，且$r \neq 0$。由于$R$是一个整环，只有当$s = 0$时才有$sr = 0$，所以$f: Rr \to E$、$f(sr) = sd$是一个定义合理的线性映射。由@thm:injf-baer可知，存在$e$，使得在$Rr$上$f(a) = ae$成立。取$a = r$，便得到$re = d$。

2. 设$I$是理想，$f: I \to E$是线性映射。则对某个$a$，有$I = (a)$。若$a = 0$，则映射$0$是$f$的延拓。若$a \neq 0$，选取$e$满足$ae = f(a)$。于是对每个$sa \in I$，都有$f(sa) = s f(a) = (sa)e$。由@thm:injf-baer可知，$E$是单射模。
:::

::: lean thm:injf-pid-divisible
:::

::: example ex:injf-divisible-groups (可除群)
1. $\mathbb{Q}$是可除群，因为$d = n(d/n)$。$\mathbb{R}$、$\mathbb{C}$以及$\mathbb{Q}$上的每个向量空间也都是可除的。
2. $\mathbb{Q}/\mathbb{Z}$是可除群，因为$a/b + \mathbb{Z} = n\bigl(a/(bn) + \mathbb{Z}\bigr)$。因此，$\mathbb{Q}$和$\mathbb{Q}/\mathbb{Z}$都是单射的$\mathbb{Z}$-模。
3. $\mathbb{Z}$不是可除群，因为$1 \notin 2\mathbb{Z}$。有限群$A \neq 0$不是可除群，因为乘以$\lvert A \rvert$在$A$上是$0$映射。
4. 若$k$是一个域，则有理函数域$k(x)$是可除的$k[x]$-模，因此它是单射模。
:::

定理的第二部分需要的不只是一个整环。例如，在$k[x, y]$上，存在可除但不是单射的模[@lam1999，第3节]。

::: check chk:injf-baer
1. 利用@thm:injf-baer证明$\mathbb{Z}/9$是单射的$\mathbb{Z}/9$-模。
2. $\mathbb{Z} \oplus \mathbb{Q}$、$\mathbb{Q}/\mathbb{Z} \oplus \mathbb{Q}$和$\mathbb{Z}[1/2]$中，哪些是单射的$\mathbb{Z}$-模？
3. 求$n \geq 1$和$d \in \mathbb{Z}/6$，使得$nx = d$在$\mathbb{Z}/6$中无解。
:::
