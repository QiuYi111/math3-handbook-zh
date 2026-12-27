---
title: 补充阅读
---

## 历史背景

柯西在1830年代用留数演算和索引演算统计了方程在闭合曲线内的根。通过积分$f'/f$进行的计数，正是以形式@thm:argp-argument-principle表达的同一思想。

欧仁·鲁歇研究了同一个问题，但对象是拉格朗日级数，这种级数把$z = a + t \varphi(z)$的一个根写成$t$的幂级数。1862年，他在论文中证明：若在闭合曲线上$|g| < |f|$，则$f$和$f + g$在该曲线内部有相同个数的零点[@rouche1862]。他需要用它判断这个级数给出方程的哪个根。

阿道夫·许尔维茨于1889年在一篇关于贝塞尔函数零点的论文中证明了他的定理[@hurwitz1889]。他把贝塞尔函数的零点看作收敛到它们的多项式零点序列的极限。1895年，工程师奥雷尔·斯托多拉问他：实系数多项式的全部根都具有负实部时，该多项式应满足什么条件？这个问题来自涡轮机的控制。许尔维茨通过@thm:argp-routh-hurwitz的行列式给出了答案[@hurwitz1895]。爱德华·劳斯已在1877年用斯图姆序列计数，得到了等价的判据。

哈里·奈奎斯特在贝尔电话实验室研究带反馈的放大器。1932年，他给出了@thm:argp-nyquist[@nyquist1932]。由于他采用的环路符号约定不同，他将规则中的点$1$改成了$-1$。加博尔·塞戈于1924年证明，$e^z$的部分和的经缩放零点趋向于@eq:argp-szego曲线[@szego1924]。德弗斯和林尼斯于1967年把@thm:argp-power-sums的幂和转化为一个程序[@delveslyness1967]。他们把一个大圆盘不断分割成较小的圆盘，直到每部分只含少数几个零点，如图@exr:argp-delves-lyness所示。

## 后续内容

第9章用@prop:argp-univalent-derivative证明单叶映射在每一点都是共形的。第10章用@cor:argp-univalent-limits证明在黎曼映射定理的证明中所作映射的极限仍然单叶。第11章用詹森公式计算整函数在大圆盘内的零点数，詹森公式是$\log |f|$的一个积分，与辐角原理相近。第13章把@thm:argp-argument-principle用于周期平行四边形，并证明椭圆函数取每个值的次数等于其极点的个数。

## 其他书籍

[@ahlfors1979, 第4章]证明积分链（cycles）情形的辐角原理、鲁歇定理和@thm:argp-local-form的局部形式。[@steinshakarchi2003, 第3章]用“玩具围道”（toy contours）给出辐角原理、鲁歇定理和开映射定理。

在 Mathlib [@mathlib2026] 中，对数导数为 `logDeriv`，并有 `logDeriv_mul` 和 `logDeriv_comp`。开映射定理在一点的版本是 `AnalyticAt.eventually_constant_or_nhds_le_map_nhds`，在区域上的版本是 `AnalyticOnNhd.is_constant_or_isOpen`，见 @exr:argp-lean。定理 `AnalyticOnNhd.eq_const_of_re_eq_const` 指出：区域上实部为常数的函数是常数。在 `Polynomial.card_roots'` 中，多项式的根的个数不超过它的次数。辐角原理、鲁歇定理和Hurwitz定理目前还没有收入 Mathlib。
