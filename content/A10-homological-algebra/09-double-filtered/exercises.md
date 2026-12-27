---
title: 练习
---

::: exercise exr:dbcx-subcomplex {level=1}
设$B$是$C$的子复形，且$F^0C = C$、$F^1C = B$、$F^2C = 0$。写出$E_1$、$d_1$和$E_2$。得到哪个长正合序列？
:::

::: exercise exr:dbcx-square {level=1}
设$C$在$(0, 0)$、$(1, 0)$、$(0, 1)$和$(1, 1)$处各有项$k$。第$0$行上的映射$d_I$是同构，其余映射都是$0$。求两个第二页。
:::

::: exercise exr:dbcx-one-row {level=1}
设$C$为一个双复流形，且满足$C^{p,q} = 0$对于$q \neq 0$。从第几页开始，其两个序列分别等于其极限？
:::

::: exercise exr:dbcx-brutal {level=1}
设对$n \geq p$有$F^pC^n = C^n$，对$n < p$有$F^pC^n = 0$。求$E_1$和$E_2$。
:::

::: exercise exr:dbcx-snake {level=2}
用有两列的双复形的两个序列证明蛇引理（@thm:chcx-snake）。哪个微分是连接态射的逆？
:::

::: exercise exr:dbcx-truncation {level=2}
设$F^pC = \tau^{\leq -p}C$，并取@def:chcx-truncation的截断。证明这是一个滤子，求出$E_1$，并证明对所有满足$r \geq 1$的$d_r$，都有$0$。
:::

::: exercise exr:dbcx-first-differential {level=2}
证明 @prop:dbcx-first-differential。
:::

::: exercise exr:dbcx-resolution-each {level=2}
(a) 证明@prop:dbcx-resolution-each。(b) 设对所有$p$和所有$q \leq 0$都有$C^{p,q} = \mathbb{Z}/4$，其中$d_I = d_{II} = 2$。证明对于这个$C$，第2部分不成立。
:::

::: exercise exr:dbcx-tor-z4 {level=2}
对所有$n$，计算由@eq:dbcx-quotient-tor给出的$\operatorname{Tor}_n^{\mathbb{Z}/4}(\mathbb{Z}/2, \mathbb{Z}/2)$，即在$\mathbb{Z}$上的群；并计算$\operatorname{Tor}_1^{\mathbb{Z}/4}(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2$。
:::

::: exercise exr:dbcx-page-one {level=2}
设$f\colon C \to C'$是带有有界滤层的复形之间的态射，且在$E_1$上为同构。证明对所有$p$，$F^pC \to F^pC'$是准同构。用一个有两层的例子说明：仅在$E_2$上为同构并不够。
:::

::: exercise exr:dbcx-couple-agrees {level=3}
利用@prop:spsq-explicit中的导数对公式，证明@prop:dbcx-couple-agrees。
:::

::: exercise exr:dbcx-ext-second {level=3}
设$R \to S$是环同态，$A$是左$R$-模，$B$是左$S$-模。证明
$$ E_2^{p,q} = \operatorname{Ext}_S^p\big(\operatorname{Tor}_q^R(S, A), B\big) \Rightarrow \operatorname{Ext}_R^{p+q}(A, B) . $$
如果$S$作为右$R$-模是平坦的，这说明了什么？与@thm:dbcx-change-rings比较。
:::

::: exercise exr:dbcx-power-series {level=3}
设$C$在度数$0$和$1$上是$k[x] \xrightarrow{1 - x} k[x]$，其中对所有$p \geq 0$有$F^pC = x^pC$，对所有$p < 0$有$F^pC = C$。比较$E_1$与$H(C)$。对于$k[[x]]$，会发生什么？
:::

::: exercise exr:dbcx-tensor {level=3}
设$C$和$C'$是域上的带有有界滤过的复形。给$C \otimes C'$赋予由$\sum_{i+j=p} F^iC \otimes F^jC'$定义的滤过，并假设它是有界的。证明对所有$r \geq 0$，其$E_r$页是$C$和$C'$的页的张量积。
:::

::: exercise exr:dbcx-triple {level=4}
*项目。*三重复形有三个可交换的微分。定义其总复形和三个滤过。用双复形的序列表示每个$E_2$。可以按什么顺序取三个上同调？在$\mathbb{F}_2$上的小例子中，你会找到多少种不同的页？
:::

::: exercise exr:dbcx-formal {level=4 source=delignegriffithsmorgansullivan1975}
设$A$是域上的微分分次代数。设$a$、$b$、$c$是上循环，满足$ab = dx$和$bc = dy$。它们所在类的*马西积*是$xc - (-1)^{|a|}ay$所在的类，模去$[a]H(A) + H(A)[c]$。证明它定义良好；并且当$A$与$H(A)$之间有微分分次代数的准同构时，它包含$0$。此时称$A$为*形式*的。证明海森堡李代数的复形$C(\mathfrak{h}, k)$不是形式的。所引论文证明了：紧凯勒流形的实微分形式是形式的。
:::

::: exercise exr:dbcx-random {level=2 compute=true}
在$\mathbb{F}_3$上构造$100$个具有交换方块结构的随机双复形。使用@alg:dbcx-two计算两个序列，并比较极限。一个不是$0$的$d_2$出现得有多频繁？
:::

::: exercise exr:dbcx-lean {level=2 lean=true}
在Lean中证明两行精确的情形：设$f\colon A \to B$是同态，满足$fd = df$，其中$A$和$B$是阿贝尔群，带有自同态$d$和$\ker d = \operatorname{im} d$。则$D(a, b) = (-da, fa + db)$在$A \times B$上具有同样的性质。
:::

::: lean exr:dbcx-lean
:::
