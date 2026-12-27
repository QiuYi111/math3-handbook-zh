---
title: 补充阅读
---

## 历史

亚历山德罗夫在1951年将度量空间中的三角形与平面上的三角形作了比较 [@alexandrov1951]。布鲁哈特和蒂茨在1972年利用不等式@eq:catz-cn来求作用在建筑上的群的不动点 [@bruhattits1972]。格罗莫尔和沃尔夫 [@gromollwolf1971]以及劳森和丘 [@lawsonyau1972]对流形证明了平坦环面定理。1987年，格罗莫夫提出了 CAT(0) 这个名称和边链条件 [@gromov1987]。亚历山大和毕晓普在1990年证明了测地空间上的@thm:catz-cartan-hadamard [@alexanderbishop1990]。

一个无挠群几何地作用在$E^3$上，这在2021年带来了一个意外发现。加达姆在下面这个群的群环中，找到了一个非平凡的单位：
$$ P = \langle a, b \mid b^{-1}a^2b = a^{-2}, \ a^{-1}b^2a = b^{-2} \rangle $$
它的系数在两个元素的域上 [@gardam2021]。这是卡普兰斯基关于单位的一个猜想的第一个反例。

## 后续内容

第11章讨论立方复形，其链接条件是组合性的。G8 包含具有 $K \leq 0$ 的流形，G30 包含对称空间，G25 包含建筑。

## 其他书籍

布里登森与海费尔格的著作是标准教材，我们的证明常常参照它 [@bridsonhaefliger1999，第 II.1 至 II.7 章]。另一种观点见 [@drutukapovich2018，第3章]。

Mathlib 包含平行四边形法则 `parallelogram_law_with_norm` 以及内积空间中凸集的最近点 `exists_norm_eq_iInf_of_complete_convex` [@mathlib2026]。我们在其中未找到 CAT(0) 空间。
