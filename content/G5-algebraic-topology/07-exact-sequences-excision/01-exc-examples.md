---
title: 同调粘贴
---

第六章根据单纯形计算了若干空间的同调。空间较大时，这种计算很繁；如果没有给定单纯形，就无法这样计算。本节说明：由简单小块拼成的空间，其同调应如何由这些小块的同调得到，并回顾所需的代数知识。

## 球面由两个帽状部分拼成

用开集$U = \{ z > -\frac{1}{2} \}$和$V = \{ z < \frac{1}{2} \}$覆盖球面$S^2$（@fig:exc-opening）。它们都是开圆盘，因此可缩，约化同调全为零（@cor:shom-contractible）。交集$U \cap V$是绕赤道的一圈开带。它形变收缩到赤道上，所以由@thm:shom-homotopy-invariance和@thm:shom-hurewicz可得$H_1(U \cap V) \cong \mathbb{Z}$。

设$z$是$S^2$的一个奇异$2$-维循环，并假设它的每个单纯形都落在$U$或$V$中。那么$z = u + v$，其中$u$是$U$中的链，$v$是$V$中的链。由$\partial z = 0$得到$\partial u = -\partial v$。这条链既在$U$中，也在$V$中，所以它是带中的一个$1$-维循环。反过来，带中的一个$1$-维循环$c$在$U$中和在$V$中都是边缘，因为这两个空间有$H_1 = 0$。如果$c = \partial u = \partial v$，那么$u - v$是$S^2$的一个$2$-维循环。这两步互逆，相差一个边缘，所以我们预期
$$ H_2(S^2) \cong H_1(U \cap V) \cong \mathbb{Z} . $$ {#eq:exc-sphere-guess}

还剩两个缺口。一个$2$-维循环不一定由小单纯形组成，第7.3节把单纯形切成小块来补上这个缺口。“互逆，相差一个边缘”这种说法需要用到正合列的代数，第7.2节会建立这部分内容。第7.4节然后证明@eq:exc-sphere-guess，并证明对一切球面都有同样的结论。

## 阿贝尔群的正合序列

阿贝尔群同态构成的一个序列
$$ \cdots \to A_{n+1} \xrightarrow{f_{n+1}} A_n \xrightarrow{f_n} A_{n-1} \to \cdots $$
若$\operatorname{im} f_{n+1} = \ker f_n$，则称其在$A_n$处*正合*。若它在每个既有入射映射又有出射映射的群处都正合，则称它是正合的。这就是 A2 中关于线性映射的定义（@def:quo-exact-sequence），同样的说法也适用于群。正合列以简短的形式容纳了大量信息：

1. $0 \to A \xrightarrow{f} B$正合，当且仅当$f$是单射。
2. $A \xrightarrow{g} B \to 0$恰好是精确的，当且仅当$g$是满射的。
3. $0 \to A \xrightarrow{f} B \to 0$正合，当且仅当$f$是同构。
4. 短正合列$0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$表示$f$是单射，$g$是满射，且$\operatorname{im} f = \ker g$。所以由第一同构定理（@thm:hom-first-isomorphism）得$C \cong B / f(A)$。

在长正合列中，夹在两个零群之间的群是零群，两个零群之间的映射是同构。如果$W \to X \xrightarrow{f} Y \to Z$正合且$W = Z = 0$成立，那么$f$由第1条是单射，由第2条是满射。本章的大部分计算都用这条规则。

阿贝尔群的短正合列不一定分裂，这与A2中向量空间的序列不同（@pit:quo-groups-do-not-split）。序列
$$ 0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0 $$ {#eq:exc-times-two}
是正合的，但$\mathbb{Z}$不等同于$\mathbb{Z} \oplus \mathbb{Z}/2$，因为$\mathbb{Z}$中没有阶为$2$的元素。阿贝尔群就是$\mathbb{Z}$-模，A4的分裂引理（@thm:modh-split）给出了判别方法。序列$0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$分裂，当且仅当$g$有右逆$g'$，这时$B \cong A \oplus C$。如果$C$是自由阿贝尔群，那么这样的$g'$存在。对$C$的基中每个元素，在$g$下取一个原像，再线性延拓。

所以，以自由阿贝尔群结尾的短正合列会分裂。例如，正合列$0 \to \mathbb{Z} \to B \to \mathbb{Z} \to 0$迫使$B \cong \mathbb{Z}^2$。

::: check chk:exc-examples
1. 设$0 \to \mathbb{Z} \xrightarrow{f} \mathbb{Z} \to B \to 0$正合，且$f(1) = m \ge 1$。$B$是什么？
2. 设$0 \to A \to \mathbb{Z}^3 \to \mathbb{Z} \to 0$正合。证明$A$是秩为$2$的自由群。
3. 在@eq:exc-sphere-guess的论证中，为什么$\partial u$是闭链？
:::
