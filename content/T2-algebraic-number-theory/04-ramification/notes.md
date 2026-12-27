---
title: 补充阅读
---

## 历史

库默尔在理想出现之前，就在$\mathbb{Q}(\zeta_p)$中分解了素数。他发现，$q \neq p$的因子由$q$模$p$的阶决定，并把这些因子称为“理想素数”[@kummer1847]。戴德金把这一思想推广到每个数域。1878年，他证明了@thm:ramk-kummer-dedekind和@thm:ramk-criterion，并给出了@prop:ramk-no-power-basis的三次域[@dedekind1878]。1882年，他引入了微分（different），并证明了它与判别式之间的关系[@dedekind1882]。

希尔伯特在1894年通过其群的子群研究了伽罗瓦扩张中的素数[@hilbert1894a]。分解群和惯性群的名称译自他的 *Zerlegungsgruppe* 和 *Trägheitsgruppe*，他在1897年的报告中再次使用了这些名称[@hilbert1897]。弗罗贝尼乌斯于1896年发表了关于循环类型密度的定理[@frobenius1896]。切博塔廖夫证明了共轭类情形的形式[@chebotarev1926]。

## 它去了哪里

第五章表明，除了$\mathbb{Q}$之外的域都存在分歧素数。第八章用一个关于$p$的函数来表述@prop:ramk-quadratic的规则，这个函数称为域的特征。第九章使用@thm:ramk-cyclotomic来处理分圆域的算术，第十章将所有素数的形态表示为一个乘积，即$K$的ζ函数。在任意数域的任意阿贝尔扩张中，哪些素数完全分裂，这是类域论的研究主题。

在 Mathlib [@mathlib2026] 中，@thm:ramk-fundamental是`Ideal.sum_ramification_inertia_eq_finrank`。库默尔–戴德金定理是`KummerDedekind.normalizedFactorsMapEquivNormalizedFactorsMinPolyMk`，对于数域有`NumberField.Ideal.primesOverSpanEquivMonicFactorsMod`。@thm:ramk-discriminant是`NumberField.not_dvd_discr_iff_isUnramifiedIn`，@thm:ramk-different-norm是`NumberField.absNorm_differentIdeal`。等式$efg = [L : K]$是`Ideal.ncard_primesOver_mul_ramificationIdxIn_mul_inertiaDegIn`，性质@eq:ramk-frobenius是`IsArithFrobAt`。

## 其他书籍

@marcus2018的第3章和第4章以相同顺序讲同一主题，伽罗瓦理论单独成章，并配有许多练习题。@neukirch1999的第I章较短，讲的是戴德金环的扩张，其第III章讨论微分与判别式。@cox2013从形如$x^2 + ny^2$的素数开始，进而引出类域论。
