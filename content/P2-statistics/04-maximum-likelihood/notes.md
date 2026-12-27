---
title: 补充阅读
---

## 历史

选择使数据最可能的参数这一想法，比该名称的出现更早。斯蒂格勒从拉格朗日、丹尼尔·伯努利、欧拉、拉普拉斯和高斯等人的工作中追溯了它的历史，他们探索这一想法的方式“并不总是我们今天所认可的”[@stigler2007]。R. A. 费舍尔于1912年首次提出了这一数值方法，并于1922年引入最大似然法[@fisher1922; @aldrich1997]。约翰·阿尔德里奇梳理了费舍尔在那十年间改变方法理由的过程、围绕该方法构建的概念（包括似然、充分性、效率和信息），以及他放弃的方法（包括逆概率）[@aldrich1997]。

费舍尔也以自己的形式给出了@sec:mle-cramer-rao的界限。斯蒂格勒说明，费舍尔对信息不等式的推导源于他对方差分析的研究。他还介绍了费舍尔1930年的一篇未发表的刻画性工作，其中费舍尔提出了保证一致性和效率的条件[@stigler2007]。以@thm:mle-cramer-rao形式表示的界限是 C. R. 拉奥于1945年用柯西-施瓦茨不等式证明的。哈拉尔德·克拉默在其1946年的著作中独立发现了它， Georges Darmois 和莫里斯·弗雷歇也得到过类似结果[@rao1945; @cramer1946; @kannan2021]。

阿布拉罕·沃尔德于1949年在一般条件下证明了 MLE 的一致性[@wald1949]。索伦·库尔贝克与理查德·莱布勒于1951年在题为《论信息与充分性》的论文中研究了@sec:mle-consistency的散度[@kullback1951]。詹姆斯·里兹于1985年证明，在柯西位置模型中，非全局的似然局部极大值的个数在极限下服从均值为$\frac1\pi$的泊松分布[@reeds1985]。阿瑟·登普斯特、南·莱尔德和唐纳德·鲁宾于1977年给出了 EM 算法的通用形式，并为其命名，还证明了它的迭代步骤不会降低似然[@dempster1977]。

## 后续去向

第5章将@sec:mle-standard-errors的标准误转化为置信区间；第6章用似然比构建检验，并解释轮廓区间中数字1.92的由来。第7章在似然中加入先验分布，得到贝叶斯估计量，这也是费舍尔放弃的道路。第10章用最小二乘法拟合回归线，当误差服从正态分布时，这就是最大似然估计。P7 用局部渐近正态性一般性地讨论本章的渐近理论。P5 将 Kullback-Leibler 散度作为信息论的一部分加以研究。

## 进一步阅读

Lehmann 和 Casella（1998）给出了本章的理论，包含完整的正则条件以及多参数下界[@lehmann1998]。Wasserman（2004）用两章篇幅简要介绍了这部分内容[@wasserman2004]。van der Vaart（1998）对一般情形（包括 M 估计量）证明了一致性和渐近正态性[@vandervaart1998]。Efron 和 Hastie（2016）把最大似然法放在现代计算背景下讨论[@efron2016]。斯蒂格勒关于该方法的文章本身就值得一读[@stigler2007]。

## 兰兰

Mathlib 将@def:mle-kl的散度对测度定义为`InformationTheory.klDiv`，取值在$[0, \infty]$中。对有限测度，它加上修正项$\nu(\text{univ}) - \mu(\text{univ})$；对概率测度，该修正项为 0。@thm:mle-gibbs的非负性是引理`InformationTheory.integral_llr_add_sub_measure_univ_nonneg`，取等条件见`InformationTheory.klDiv_eq_zero_iff`。引理@thm:mle-cramer-rao证明中的柯西-施瓦茨步骤来自`integral_mul_le_Lp_mul_Lq_of_nonneg`取$p = q = 2$的情形。Mathlib 目前还没有似然、得分或费舍尔信息。一个 Lean 模块可以定义参数族测度（具有密度）的似然@def:mle-likelihood，并在明确的正则条件下证明@thm:mle-information-identity、@thm:mle-cramer-rao、@thm:mle-consistency和@thm:mle-asymptotic-normal。
