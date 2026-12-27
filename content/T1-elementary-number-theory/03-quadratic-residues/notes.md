---
title: 补充阅读
---

## 历史

费马知道哪些小素数整除形如$x^2 + 1$和$x^2 - 2$的数，欧拉则花了多年时间研究哪些素数整除$x^2 - a$。他在1740年代找到了@thm:qres-euler-criterion的判别准则，并于1755年撰写、1761年发表了一篇论文[@euler1761]。在同一篇论文中，他还研究了高次幂的剩余，即@thm:ord-power-residue的课题。

Adrien-Marie Legendre 在 1798 年的《数论随笔》中引入了符号 $\left(\frac{a}{p}\right)$[@legendre1798]。他用这个符号把二次互反律表述成第4章所证明的形式，但他的证明有漏洞。高斯在 1801 年《算术研究》第4节中研究二次剩余 [@gauss1801]。他逐一得到了情形 $-1$、$\pm 2$、$\pm 3$、$\pm 5$ 和 $\pm 7$，然后给出了互反律的第一个完整证明。@thm:qres-gauss-lemma 中的引理来自他 1808 年发表的第三个证明。

Alberto Tonelli 在 1891 年发表了他的平方根算法 [@tonelli1891]，Michele Cipolla 在 1903 年提出了他的方法。Daniel Shanks 重新发现了 @alg:qres-sqrt 中的方法，并在 1973 年描述了它 [@shanks1973]。从那以后，它一直是模素数的标准方法。

关于最小非二次剩余，也有很长一段历史。Ivan Vinogradov 在 1919 年证明了对每个 $c > 1/(2\sqrt{e})$ 和足够大的 $p$，有 $n_p < p^{c}$。David Burgess 在 1957 年把指数改进为 $1/(4\sqrt{e})$[@burgess1957]，给出了勒让德符号在短区间上的和的新界。Eric Bach 在 1990 年证明了广义黎曼假设下的界 $n_p < 2 (\ln p)^2$[@bach1990]。有了它，Tonelli–Shanks 算法在该假设下就变成了确定性算法。

## 后续内容

第四章证明了二次互反律，它由$\left(\frac{q}{p}\right)$计算出$\left(\frac{p}{q}\right)$，并将符号推广到奇模数，成为雅可比符号。第六章从一个模素数$p \equiv 1 \pmod 4$的$-1$的平方根出发，该平方根如@sec:qres-minus-one-two所示，将$p$表示为两个平方的和。第十一章将欧拉准则转化为Solovay-Strassen素性测试。本卷之外，@sec:qres-sums的计数是有限域上曲线上的点计数的最初实例，属于T2的研究内容。

## 参考书

[@irelandrosen1990，第5章] 用几页篇幅讲了二次剩余、高斯引理和二次互反律，代数内容更多。[@nivenzuckerman1991，第3.1节] 包含了本章的内容和大量习题，包括模 $2^k$ 的同余式。
