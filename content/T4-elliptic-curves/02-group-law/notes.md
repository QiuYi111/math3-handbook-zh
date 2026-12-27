---
title: 补充阅读
---

## 历史

丢番图与费马通过连接已知点的直线，从已有的有理点在三次曲线上造出新的有理点。欧拉用同样的方法处理两个立方数之和。安德烈·韦伊追随这些从丢番图到勒让德的步骤 [@weil1984]。他们中没有人提到群。

亨利·庞加莱于1901年提出这个问题 [@poincare1901]。他用弦和切线把亏格为1的三次曲线上的点相加，并问至少需要多少个点，才能生成所有有理点。这个数后来被称为秩。第四章证明了莫德尔的答案：它是有限的。

阿瑟·凯莱于1843年陈述了定理@sec:glaw-associativity的一个版本，伊萨克·巴哈拉赫于1886年对其做了修正。两个三次曲线的情形常归功于米歇尔·查斯莱。

特格夫·纳格尔于1928年给出了显式方法，把带一个有理点的亏格 1 三次曲线化为魏尔斯特拉斯方程[@nagell1928]。他的约化步骤是@thm:glaw-cubic-to-weierstrass；当该点不是拐点时，还需多做一步@exr:glaw-nagell。

建立一般魏尔斯特拉斯方程，是为了让这套理论在任意特征下都成立，包括模 2 和模 3 的情形。J. W. S. 卡塞尔开了一门简明课程，从三次曲线的群律讲起@cassels1991；戴尔·胡塞莫勒则完整写出了长形式及其标准形式@husemoller2004。

## 接下来讲什么

第3章求出$E(\mathbb{Q})$的有限阶点，并把曲线模素数约化，其中$\Delta$用来找出坏素数。第4章证明莫德尔定理，第5章用下降法计算秩。

第6章用哈塞定理估计$\#E(\mathbb{F}_p)$的范围，第7章基于`examples/T4/ellcurve`把这些群用于密码学和因式分解。第8章回到$E(\mathbb{C})$，第9章研究保持群律和 j 不变量的映射。

## 其他参考书

@silvermantate2015第1章用本章的深度讲群律，并用八点定理解释结合律。@cassels1991补充了$p$进数；@husemoller2004完整给出了长魏尔斯特拉斯方程及其标准形式。

在 Mathlib@mathlib2026中，魏尔斯特拉斯方程是一个`WeierstrassCurve`，带有`WeierstrassCurve.Δ`和`WeierstrassCurve.j`。实例`WeierstrassCurve.Affine.Point.instAddCommGroup`的类型是@thm:glaw-group-law。@thm:glaw-j-classifies的证明见`WeierstrassCurve.exists_variableChange_of_j_eq`。Mathlib 通过坐标环的类群来证明结合律。

## 链接

N5 第13章用格点$\mathbb{C}$构造椭圆曲线，其加法定理（@thm:ell-addition）就是本章在$\mathbb{C}$上的群律。A3 第8章给出有限阿贝尔群的结构（@thm:fab-structure），用来描述@sec:glaw-fields中群$E(\mathbb{F}_p)$的构成。A5 第10章定义多项式的判别式（@def:cgal-discriminant），而@def:glaw-discriminant是三次多项式判别式的16倍。
