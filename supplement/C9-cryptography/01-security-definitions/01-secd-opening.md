---
title: 失效的密码方案
---

> 本节为节选，部分内容未收录。



::: definition def:secd-cipher (对称密码)
设$\mathcal{K}$、$\mathcal{M}$和$\mathcal{Y}$为有限集，分别表示密钥、消息和密文。**对称密码**$(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$由三个算法组成。

- $\mathrm{Gen}$按一个固定规律抽取密钥$k \in \mathcal{K}$，该规律给每个密钥一个正概率。
- $\mathrm{Enc}$接受密钥$k$和消息$m$，返回密文$\mathrm{Enc}(k, m) \in \mathcal{Y}$。它可以使用自己的随机选择。
- $\mathrm{Dec}$接受密钥和密文，返回消息，不使用随机选择。

它是正确的：对每个$k$、每个$m$和$\mathrm{Enc}$的每种随机选择结果，都有$\mathrm{Dec}(k, \mathrm{Enc}(k, m)) = m$。
:::

“对称”是指双方使用相同的密钥。第 5 章之前的所有密码都是对称的，我们简称为“密码”。我们用$k \leftarrow \mathrm{Gen}$表示由$\mathrm{Gen}$抽取的密钥，用$x \leftarrow S$表示从有限集$S$中均匀选取。














































::: definition def:secd-kerckhoffs (Kerckhoffs 原则)
一项安全性声明遵循 **Kerckhoffs 原则**，是指它对所声称类别中的每个敌手都成立，而这些敌手知道三个算法和密钥的分布规律。敌手不知道抽到的密钥，也不知道$\mathrm{Gen}$和$\mathrm{Enc}$中的随机选择。
:::

本书的每个定义都遵循这一原则。它对防御者也有帮助：公开的方法人人都能检验。本书中的程序仅供学习。实际的程序会调用经过检验的库，例如 Go 的`crypto`包。





::: check chk:secd-opening


3. 一家公司出售一种没有密钥的秘密方法。它是@def:secd-cipher意义下的密码吗？当一名顾客读出这个程序时，会发生什么？
:::
