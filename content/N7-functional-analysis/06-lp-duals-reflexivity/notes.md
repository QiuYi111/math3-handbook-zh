---
title: 补充阅读
---

## 历史

弗里格耶斯·里斯在1910年引入了$L^p[a, b]$空间，并为$1 < p < \infty$找到了其对偶空间[@riesz1910]。他在研究$[a, b]$时使用了勒贝格积分，早于抽象测度和雷东-尼科迪姆定理的建立。他通过函数$F(x) = \varphi(\mathbf{1}_{[a, x]})$构造了一个泛函，并对其差值进行了有界性估计，如@exr:refl-riesz1910所示。第6.2节中关于雷东-尼科迪姆定理的证明是后来才出现的。对于$1 < p < \infty$，该结论适用于每一种测度，无论是$\sigma$有限还是非有限。

兰兰于1912年解决了关于$C[a, b]$的矩问题：寻找一个函数，使其在给定函数处取给定值，并且其范数有上界[@helly1912]。他的条件形式为@lem:refl-helly中的条件2，只是将空间与其对偶空间的角色互换。本在1927年就同一问题在赋范空间中进行了研究[@hahn1927]。在同一篇论文中，他将一个空间称为正则的，当其标准嵌入是满射，这正是当今所称的反射空间。巴拿赫1932年的著作给出了经典空间的对偶空间[@banach1932]。

詹姆斯·A·克兰斯顿于1936年引入了均匀凸空间，并证明了$L^p$在$1 < p < \infty$条件下是均匀凸的[@clarkson1936]。戴维·米兰在1938年证明了每一个均匀凸的巴拿赫空间都是正则的[@milman1938]。B. J. 蒲蒂斯于1939年独立给出了另一个证明[@pettis1939]。第6.5节的证明通过海利引理，将二重共轭空间中的一个向量与若干个函数泛函上的$X$向量进行比较。

兰兰于1951年构建了他的空间[@james1951]。该空间回答了“一个与它的二共轭空间等距的空间是否是反射空间”这一问题。1964年，兰兰证明：当每个有界泛函都达到其范数时，Banach空间是反射的[@james1964]。Theophil H. Hildebrandt[@hildebrandt1934]以及Grigorii Fichtenholz和Leonid Kantorovich[@fichtenholzkantorovich1934]于1934年用有限可加集函数描述了有界函数空间的对偶空间。Kôsaku Yosida和Edwin Hewitt在1952年研究了这些集函数在一般测度下的性质[@yosidahewitt1952]。单位向量情形下凸模的公式见[@goebelkirk1990]。

## 它去了哪里

第7章研究弱拓扑。@eq:refl-helly-bidual 表明，$X$ 的单位球在更弱的拓扑下稠密于 $X^{**}$ 的单位球，这就是Goldstine定理。一个Banach空间恰好是反射的，当且仅当它的闭单位球在弱拓扑下是紧的。因此，在反射空间中，每个有界序列都有一个子列在弱意义下收敛。这为凸泛函的极小值提供了存在性，也给出了@prop:refl-attain的第二个证明。例如，一个积分如$\int_0^1 \big( |f'|^p + |f|^p \big)$，加上边界条件，在@ex:refl-sobolev的$W^{1,p}$空间中当$1 < p < \infty$时存在极小值。但对于$p = 1$，同样的问题在绝对连续函数类中可能无解。

## 其他书籍

[@folland1999, 第6.2节] 通过Radon-Nikodym定理求出$L^p$的对偶空间，如第6.2节所述。[@brezis2011, 第3章] 研究了自反空间，并利用弱拓扑证明了Milman-Pettis定理。[@brezis2011, 第4章] 通过一致凸性证明$L^p$是自反的，然后求出其对偶空间，顺序与本章相反。[@albiackalton2016] 详细讨论了James空间及其二重空间。

在 Mathlib 中，标准嵌入是 @mathlib2026，而 `NormedSpace.inclusionInDoubleDual`与 `NormedSpace.inclusionInDoubleDualLi`是同一个线性等距映射，如 @exr:refl-lean所示。$L^p$与$L^q$的有界双线性配对是 `ContinuousLinearMap.lpPairing`，它给出上界 $\lVert \varphi_g \rVert \le \lVert g \rVert_q$。一致凸空间属于类别 `UniformConvexSpace`，每个内积空间都是此类。Mathlib 中没有说明该配对映射到对偶空间，也没有关于反射范数空间或 Milman-Pettis 定理的陈述。
