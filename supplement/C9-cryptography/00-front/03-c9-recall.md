---
title: C9 预备知识回顾（T4 和 P1）
---

> 本节为节选，部分内容未收录。

本书不再重新定义 T4、P1 及其依赖链中其余卷已经定义的内容。本页把这些回顾内容按各章首次使用的顺序列出，每组概念用简短的一段说明。每段都标出先前各卷的编号，方便你直接翻到相应的定义或定理。本页最后是贯穿全书的几个小系统。一个简短的 Python 程序核对了本页的每一个数。

## 从第 1 章起使用

**条件概率。** P1 定义了$\mathbb{P}(A \mid B)$（@def:conditional-probability），并证明了全概率公式和贝叶斯法则（@thm:total-probability，@thm:bayes）。并集界说，一个并的概率至多是各概率之和（@thm:union-bound）。每章都用到这些规则，第 1 章用它们来写完美保密性。

**期望及其不等式。** 离散随机变量的期望等于各取值与相应概率的乘积之和（@def:expectation-discrete）。马尔可夫不等式用均值来限制非负随机变量取大值的概率（@thm:markov-inequality）。切比雪夫不等式用方差（@thm:chebyshev-inequality）。詹森不等式对凸$\varphi$比较$\varphi(\mathbb{E}[X])$与$\mathbb{E}[\varphi(X)]$（@thm:jensen）。第 2 章需要切比雪夫不等式来处理只两两独立的变量。第 8 章和第 9 章在让敌手运行两次的算法中使用詹森不等式。

**尾部界。** 设$n$个独立随机变量的取值都在长度为 1 的区间内。它们的平均值偏离均值$\varepsilon$或更多的概率至多为$2e^{-2n\varepsilon^2}$（@thm:hoeffding）。切尔诺夫界也属于这一类（@thm:chernoff-bound）。第 1 章用它把微小的优势变成近乎确定。

**两个分布的距离。** 总变差距离是两个分布对同一个事件给出的最大差值（@def:total-variation）。它是各差值之和的一半（@prop:markov-tv-formula），而耦合给出它的上界（@lem:coupling-inequality）。第 1 章把它理解为任何敌手所能获得的最佳优势，第 2、9、10 章也再次使用它。

**生日问题。** 从$N$个值中独立均匀地选取$n$个，它们各不相同的概率至多为$e^{-n(n-1)/(2N)}$（@prop:birthday）。相等数对的期望个数为$n(n-1)/(2N)$，所以出现重复的概率至多为这个数。第 2、3、4 章都用到这两个界。

**运行时间。** D1 把算法的运行时间定义为输入大小的函数（@def:running-time），并定义了记号$O(g(n))$（@def:big-o）。第 1 章基于它们构造高效的敌手。

## 从第 2 章起使用

**用于模拟的生成器。** P1 的伪随机生成器是有限状态集上的映射（@def:pseudorandom-generator）。它迟早会重复（@prop:sim-period）。RANDU 是一个很差的生成器（@alg:randu）。$\mathbb{F}_2$上的线性反馈移位寄存器在$n$个单元上周期至多为$2^n - 1$（@def:ffld-lfsr，@prop:ffld-lfsr-period）。这类生成器用于模拟。第 2 章定义了一种更强的生成器，任何高效对手都无法区分它的输出和随机比特。

**快速幂。** T1 用至多$2\log_2 e$次乘法计算$a^e \bmod n$（@alg:zn-power-mod，@prop:zn-power-cost）。第 2、5、6、8、9 章在各自的方案中使用它。

**模$n$的平方。** 欧拉判别法判定$a$是否为模一个素数的平方（@thm:qres-euler-criterion）。若素数$p \equiv 3 \pmod 4$模 4 余 3，则它的一个平方的根为$a^{(p+1)/4}$（@prop:qres-root-3-mod-4）。Tonelli 和 Shanks 的算法对每个奇素数都能找到一个根（@thm:qres-tonelli-shanks）。模两个不同奇素数的乘积，作为单位的平方有四个根（@prop:qres-mod-n-count）。雅可比符号无需因式分解即可计算（@def:rcp-jacobi，@alg:rcp-jacobi）。第 2 章在生成器中使用平方，第 5 章在 Rabin 方案中使用平方，第 6 章用平方攻破一个假设。

## 从第 3 章起使用

**有限域。** 对每个素数幂$q$，都有一个含$q$个元素的域（@def:ffld-finite-field，@thm:ffld-existence）。A5 在含 256 个元素的域中做乘法，该域的元素是字节（@alg:ffld-arith）。第 3 章在 AES 中使用这个域，第 4 章在认证码中使用更大的域。

## 从第 4 章起使用

**多项式的根。** 整环上次数为$d$的非零多项式在该环中至多有$d$个根（@prop:idom-roots）。第 4 章用它来证明一段文本的作者，第 9 章用它来构造简短的证明。



## 从第 5 章起使用

**RSA。** F1 证明了幂$d$抵消幂$e$（模$N = pq$）（@prop:pc-rsa-correct）。T1 用中国剩余定理加快了解密（@thm:zn-crt-map，@alg:zn-crt，@prop:prt-rsa-crt）。Carmichael 函数$\lambda_C(N)$是使每个单位都变成 1 的最小指数（@def:ord-carmichael）。当$N = pq$时，它是$p - 1$与$q - 1$的最小公倍数（@prop:ord-carmichael-formula）。F1 的证明只需计算模$p - 1$和模$q - 1$的$ed \equiv 1$，所以$d$可以是$e$模$\lambda_C(N)$的逆。第 5 章研究敌手能做什么。





## 从第 6 章起使用



**循环群。** 在有限群中，子群的阶整除群的阶（@thm:cos-lagrange）。阶为$n$的循环群对$n$的每个因子恰有一个子群（@thm:cos-cyclic-subgroups）。所以在素数阶群中，除单位元外的每个元素都是生成元，第 6、8、9 章使用这类群。

## 从第 7 章起使用

**曲线的群。** T4 定义了椭圆曲线上各点构成的群（@def:glaw-group，@thm:glaw-group-law），并给出了它的公式（@prop:glaw-formulas）。在$\mathbb{F}_q$上，点的个数与$q + 1$相差不超过$2\sqrt{q}$（@thm:ecff-hasse），并且该群是至多两个循环群的乘积（@thm:ecff-structure）。当$p$整除 Frobenius 迹时，称该曲线为超奇异的（@def:ecff-supersingular）。第 7 章依据这些事实选择曲线。







## 从第 9 章起使用

**图。** D1 定义了图的同构（@def:graph-isomorphism）、着色（@def:coloring）和 Petersen 图（@def:graph-petersen）。第 9 章最先介绍的零知识证明与它们有关。

## 从第 10 章起使用

**$\mathbb{Z}^n$的子群。** 整数矩阵的各行构成$\mathbb{Z}^n$的一组基，当且仅当它的行列式为$\pm 1$（@prop:fab-unimodular）。当$\det A \ne 0$时，由这些行张成的子群的指数为$|\det A|$（@prop:fab-index-det）。

**正交向量与体积。** Gram-Schmidt 过程每次使一个向量正交，从而使一组基成为正交基（@alg:gram-schmidt，@thm:gram-schmidt）。行列式的绝对值是由这些行张成的平行体的体积（@thm:det-volume）。第 10 章以两者为基础构建 LLL 算法。

**正态分布律与 θ 函数。** P1 研究了正态分布（@def:normal-law）。N5 定义了 θ 函数$\sum_n e^{-\pi n^2 t}$，并证明了它的函数方程（@def:gz-theta，@prop:gz-theta）。第 10 章在格上放置一个正态分布律，而该方程说明了它在$\mathbb{Z}$上的光滑程度。

## 从第 11 章起使用

**商环与分圆多项式。** A4 构造了环对理想的商（@def:rquo-quotient-ring），并把一个不可约多项式的根添加到域中（@thm:rquo-adjoin-root）。当$n$是 2 的幂时，$X^n + 1$是分圆多项式$\Phi_{2n}$（@def:cycl-cyclotomic-polynomial）。它在$\mathbb{Q}$上不可约（@thm:cycl-irreducible），而 A5 求出了它模一个不整除指数$2n$的素数的因子（@thm:cycl-mod-q）。第 11 章在环$\mathbb{Z}_q[X]/(X^n + 1)$中工作。

**离散傅里叶变换。** A2 定义了$\mathbb{C}$上的变换（@def:cip-dft，@prop:cip-dft-unitary）。第 11 章使用它在有限域上的对应版本。

**拒绝采样。** 采样器从一个分布律中抽取样本，并对每次抽取决定保留还是拒绝，从而使被保留的样本服从另一个分布律（@def:rejection-sampler，@thm:rejection-correct）。第 11 章的签名会拒绝那些会暴露密钥的答案。

## 贯穿全书的系统

五个小系统贯穿全书。

- **RSA 密钥**，使用$N = 1019 \cdot 1013 = 1032247$和$e = 3$。这里$\lambda_C(N) = 515108$，秘密指数为$d = 171703$。文本 2024 变为$2024^3 \bmod N = 461920$。第 5 章和第 8 章使用这个模数。
- **模$P = 2039 = 2 \cdot 1019 + 1$的 1019 阶群**，生成元为$g = 4$。秘密 123 和 456 的公开值分别为 572 和 1777，共享值为 348。第 6、8、9 章使用它。
- **$\mathbb{F}_{1019}$上的三条曲线。** 曲线$y^2 = x^3 - 3x + 41$有 1021 个点，1021 是素数。曲线$y^2 = x^3 + x$有 1020 个点，是超奇异的。曲线$y^2 = x^3 + 5x + 33$有 1019 个点，是反常的。第 7、8、10 章使用它们。
- **格**，好基为$(4, 1), (1, 3)$，坏基为$(23, 14), (37, 23)$。它的行列式为 11，最短非零向量是$(1, 3)$，长度为$\sqrt{10} = 3.162278$。第 10 章使用它。
- **Regev 方案的一个小例子**，维数为$n = 4$，模数为$q = 521$，方程数为$m = 80$，误差属于$\{-1, 0, 1\}$。80 个误差之和至多为 80，当该和低于$q/4 = 130.25$时解密是正确的。第 10 章使用它。
