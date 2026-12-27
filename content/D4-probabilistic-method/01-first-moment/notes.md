---
title: 补充阅读
---

## 历史

T. Szele 在 1943 年使用随机锦标赛，证明了某个锦标赛至少有$n!/2^{n-1}$条哈密顿路径[@szele1943]。这常被称为概率法的第一个证明，尽管 Szele 是用计数的方式表述的。P. Erdős 在 1947 年用他对拉姆齐数的下界使这个方法广为人知[@erdos1947]。那篇论文做的是计数，从未提到“概率”，概率形式的表述是 Erdős 后来才给出的。

关于锦标赛的问题来自 K. 许特，他问 Erdős：是否对每个$k$都存在具有性质$S_k$的锦标赛。Erdős 在 1963 年给出了肯定的回答@thm:fmm-erdos-tournament[@erdos1963]。R. L. Graham 和 J. H. Spencer 在 1971 年证明，二次剩余锦标赛就是显式的例子[@grahamspencer1971]。E. Szekeres 和 G. Szekeres 证明了$S_k$至少需要$c k 2^k$名选手，因此指数$2^k$是正确的。

E. W. Miller 于 1937 年以 F. Bernstein 的名字命名了性质 B。Erdős 于 1963 年证明了$m(k) \ge 2^{k-1}$[@erdos1963b]，并于 1964 年证明了$m(k) = O(k^2 2^k)$[@erdos1964]。Erdős 和 L. Lovász 于 1975 年研究了 3 染色超图[@erdoslovasz1975]；同一篇论文引入了第五章的局部引理。B. Bollobás 于 1965 年证明了他关于集合对的定理[@bollobas1965]。Erdős、A. L. Rubin 和 H. Taylor 在他们的可选性论文中证明了@thm:fmm-list-knn[@erdos1979]。Erdős 于 1965 年证明了@thm:fmm-sum-free[@erdos1965]；关于$1/3$能否被提高的问题，直到 S. Eberhard、B. Green 和 F. Manners 的工作[@eberhard2014]才得到解决。

## 与后文的联系

第 2 章剔除不利情形，把@prop:fmm-ramsey-sharper提高$\sqrt 2$倍。第 3 章引入方差。第 5 章证明：只要每条边只与少数其他边相交，超图就具有性质 B。第 11 章用条件期望消除随机性。

## 其他书籍

@alon2016章的权威来源是本章内容，包括锦标赛、性质B、无和集以及博尔拉布斯定理。@aigner2018书中有一章涉及计数中的概率，包含拉姆齐数的下界和性质B。Mathlib 提供了并集界限和马尔科夫不等式，但没有关于锦标赛的内容@mathlib2026。
