---
title: 在T1中两个平方数的和
---

## 在T1中的两个平方和 {#sec:ufd-t1-link link=T1}

本节将本章与数论卷联系起来，其余部分并不依赖于此。T1第6章两次证明两平方定理。第一次证明（@thm:sqs-two-squares-prime）使用杜特引理和盒子原理，且始终停留在$\mathbb{Z}$。第二次证明则以高斯整数作为数进行运算：进行除法取余、执行欧几里得算法，并手动证明高斯素数的欧几里得引理。然后列出高斯素数（@thm:sqs-gaussian-primes）。

在T1中，高斯素数是指非零非常数，其除数仅有单位和相伴元，因此在元素语言中它是不可约元素@def:ufd-irreducible。T1必须先证明这些数满足欧几里得引理，才能实现唯一分解。在这里，同样的步骤是一个一般定理：在主理想整环（PID）中，每一个不可约元素都是素元（@prop:ufd-pid-irreducible-maximal），而只需用欧几里得算法来证明$\mathbb{Z}[i]$是主理想整环。

两个关于高斯素数的证明在一点上有所不同。T1 表明，素数 $q \equiv 3 \pmod 4$ 保持素性，因为 $q$ 不是两个平方数之和。本章用理想来说明这一点：$\mathbb{Z}[i]/(q) \cong \mathbb{F}_q[x]/(x^2 + 1)$ 是一个域，因为 $x^2 + 1$ 模 $q$（@prop:ufd-gaussian-mod-p）无根。商环有 $q^2$ 个元素，即域 $\mathbb{F}_{q^2}$。对于素数 $p \equiv 1 \pmod 4$，根据第7章的中国剩余定理，商环是 $\mathbb{F}_p \times \mathbb{F}_p$；而对于 $p = 2$，商环含有幂零元，如 @ex:rquo-f2-not-field 所示。这三种商环对应于 @fig:ufd-split-inert 中的三种素数类型。同样的模式在每一个代数整数环中都成立，T2 延伸了这一结论。
