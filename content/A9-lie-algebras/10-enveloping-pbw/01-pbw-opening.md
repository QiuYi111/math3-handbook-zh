---
title: 兰兰背后的结合代数
---

## 所有模块的通用规则

一个模 $V$ 关于李代数 $L$ 给出一个线性映射 $\rho \colon L \to \operatorname{End}(V)$，它满足一条规则：
$$ \rho([x, y]) = \rho(x)\rho(y) - \rho(y)\rho(x) \qquad (x, y \in L) . $$ {#eq:pbw-rule}
左边使用了$L$的括号。右边使用了$\operatorname{End}(V)$的乘积，而该乘积在$L$中不存在。

在第二章中，我们一直在用这样的乘积进行计算。规则$ef = fe + h$在$\mathfrak{sl}_2$的每个模上都成立。规则$[e, f^k] = kf^{k-1}(h - k + 1)$（@lem:sltw-commutation）也成立，并且$c = ef + fe + \tfrac12 h^2$在每个模上都与$e$、$h$、$f$可交换（@prop:sltw-c-central）。这些证明都没有考察模本身，只用了括号和结合律。因此，这些都是在同一个代数里做的计算：其中$e$、$h$、$f$只是符号，唯一的规则是括号所强加的那些规则。

## 具有那条规则的代数

我们来构造这个代数。从张量代数$T(L)$（@def:talg-tensor-algebra）开始。在其中，$L$的元素可以自由相乘，它们之间没有规则。由@thm:talg-universal，线性映射$\rho$延拓为代数同态$T(L) \to \operatorname{End}(V)$。由@eq:pbw-rule，这个同态把每个元素
$$ x \otimes y - y \otimes x - [x, y] \qquad (x, y \in L) $$ {#eq:pbw-relators}
送到$0$。因此，它把由这些元素生成的整个理想$J$送到$0$。商代数$U(L) = T(L)/J$作用在$V$上，对每个模$V$都成立。

如果所有括号都是$0$，那么@eq:pbw-relators中的元素就是$x \otimes y - y \otimes x$。此时商代数是对称代数$S(L)$（@def:talg-symmetric-algebra）。对$L$的一个基$x_1, \dots, x_n$，它是$n$元多项式代数。一般地，$U(L)$是多项式的变形版本：交换两个字母要付出一个括号的代价。

::: example ex:pbw-affine (带有$[x, y] = y$的代数)
设$L$有基$x, y$，且$[x, y] = y$。在$U(L)$中有$xy = yx + y = y(x + 1)$。所以$x$经过$y$变成$x + 1$：
$$ x\, y^b = y^b (x + b), \qquad g(x)\, y^b = y^b g(x + b) $$ {#eq:pbw-affine}
对每个多项式$g$都成立。例如，$x^2y = y(x + 1)^2 = yx^2 + 2yx + y$。由@eq:pbw-affine，由字母$x$和$y$组成的任何乘积都是单项式$y^b x^a$的组合。
:::

## 它有多大？

这个例子留下一个问题：单项式$y^bx^a$在$U(L)$中是否线性无关？理想$J$很大：对一切$u, v \in T(L)$，它都包含$u(x \otimes y - y \otimes x - [x, y])v$。它的元素可能组合出一个没人预料到的低次关系。若出现一个$1$次关系，就是最坏的情况：因为那样$L$中会有某个$x \neq 0$在$U(L)$中为$0$，并且它在每个模上都起$0$的作用。

这种情况发生在括号不是李括号时。

::: example ex:pbw-no-jacobi (需要满足雅可比恒等式)
设$M$有基$x, y, z$，其双线性反对称括号由$[x, y] = x$、$[y, z] = 0$和$[z, x] = y$给出。雅可比和为
$$ [x, [y, z]] + [y, [z, x]] + [z, [x, y]] = 0 + [y, y] + [z, x] = y , $$
所以$M$不是李代数。设$A$是$T(M)$对元素@eq:pbw-relators的商代数。在结合代数中，交换子满足雅可比恒等式。因此$y$在$A$中的像为$0$。那么$x = [x, y]$的像也是$0$。三维空间$M$收缩为$z$的直线，且$A = k[z]$。
:::

所以商代数的大小取决于雅可比恒等式。本章剩下的部分提出两个问题： $L$是否包含在$U(L)$中？$U(L)$的一个基是什么？第10.4节对这两个问题都作了回答：对李代数来说，从不会出现意外关系。

::: check chk:pbw-opening
1. 设$L$如@ex:pbw-affine中那样。把$xyx$和$x^2y^2$写成单项式$y^bx^a$的组合。
2. 哪一个代数是维度为$1$的李代数$L = k$的$U(L)$？
3. 在@ex:pbw-no-jacobi中，找出一个非零的线性映射$\rho \colon M \to k$，使其满足@eq:pbw-rule。
:::
