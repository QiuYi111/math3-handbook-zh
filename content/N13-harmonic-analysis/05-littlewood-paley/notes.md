---
title: 补充阅读
---

## 历史

Rademacher 在一篇关于正交级数的论文中引入了他的函数@rademacher1922。Khinchin 于 1923 年在研究数的二进制数字时，证明了以他命名的那个不等式@khinchin1923。Szarek 找到了$p = 1$的最佳常数@szarek1976，Haagerup 找到了所有指数的最佳常数@haagerup1981。练习@exr:hlp-best-constant的解答中，对$p = 1$的证明来自 Latała 和 Oleszkiewicz 的工作@latalaoleszkiewicz1994。

Littlewood 和 Paley 于 1931 年公布了关于傅里叶级数二进块的定理 [@littlewoodpaley1931]。证明则在另外两篇论文中给出，分别在 1937 年和 1938 年 [@littlewoodpaley1937; @littlewoodpaley1938]。1932 年，Paley 证明了关于 Rademacher 函数乘积级数的二进块定理 [@paley1932]。Marcinkiewicz 和 Zygmund 将线性算子的界推广到函数组 [@marcinkiewiczzygmund1939]。最初的证明用了解析函数，所以只限于一元情形。1958 年，Stein 将该理论推广到$\mathbb{R}^n$ [@stein1958; @stein1961]。极大函数组的界由 Fefferman 和 Stein 得到 [@feffermanstein1971]。1985 年，Rubio de Francia 证明了任意互不相交区间构成的平方函数在$p \ge 2$上有界 [@rubiodefrancia1985]。

## 后续内容

第六章利用这些工具证明，当一个函数在每个八度上光滑且在八度间一致时，该函数$m$是$L^p$上的乘子。第七章中$t \, \partial_t u$的平方给出半空间上的测度，用于描述有界平均振荡函数。第八章中面积积分描述了Hardy空间，它在@thm:hlp-g-function中替代了$L^1$。Haar函数（@prop:hilb-haar-complete）也按尺度对函数进行分解，但它们存在跳跃；C6构建了光滑的小波。N22利用此类估计处理随时间变化的方程。

## 其他参考书

[@stein1970，第 IV 章]以函数$g(f)$和$Af$开头，[@duoandikoetxea2001，第 8 章]和[@grafakos2014，第 6 章]则以这些部分开头。

Mathlib 有施瓦茨函数的傅里叶变换和普朗歇尔定理 [@mathlib2026]，但没有 Littlewood-Paley 分解。
