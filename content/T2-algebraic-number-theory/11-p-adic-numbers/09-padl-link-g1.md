---
title: 链接：一个康托尔集
---

本节展望G1拓扑。后续章节并不依赖它。

## 二进制整数作为康托集 {#sec:padl-link-cantor link=G1}

康托集$C \subset [0, 1]$由那些在$3$进制展开中只出现数字$0$和$2$的数组成。$C$中的每个数都有且只有一个这样的展开式（N3，@prop:cpt-cantor-digits）。$\mathbb{Z}_2$的元素也可以看作由两个数字组成的序列。

::: proposition prop:padl-cantor (环 $\mathbb{Z}_2$ 与康托尔集) {lean="none: the homeomorphism of the 2-adic integers with the Cantor set needs the digit expansion, which Mathlib does not have"}
映射
$$ h \colon \mathbb{Z}_2 \to C , \qquad \sum_{i \geq 0} a_i2^i \mapsto \sum_{i \geq 0} \frac{2a_i}{3^{i + 1}} \qquad (a_i \in \{0, 1\}) $$ {#eq:padl-cantor}
是一个同胚。
:::

::: proof
由@thm:padl-expansion和@prop:cpt-cantor-digits可知，该映射是双射。设$x, y \in \mathbb{Z}_2$且$\lvert x - y \rvert_2 \leq 2^{-k}$。那么前$k$位数字相同，且$\lvert h(x) - h(y) \rvert \leq \sum_{i \geq k} 2 \cdot 3^{-i - 1} = 3^{-k}$。因此$h$是连续的。由于$\mathbb{Z}_2$是紧致的（@prop:padl-compact），它的逆映射也是连续的（@thm:mcont-compact-bijection）。
:::

第一位决定$x$是偶数还是奇数；在$C$中，它决定落在左边三分之一还是右边三分之一（@fig:padl-cantor）。

::: figure fig:padl-cantor {fig=t2-padl-cantor width=0.95}
构造$C$的三个步骤。每个区间标有$\mathbb{Z}_2$中那些被$h$映到该区间的元素所属的模$2$、$4$或$8$的剩余类。
:::

G1 把这类序列空间作为有限空间的乘积来研究。
