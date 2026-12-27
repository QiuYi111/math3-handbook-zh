---
title: 补充阅读
---

## 历史

Ladislaus von Bortkiewicz（拉迪斯劳斯·冯·博尔特凯维奇）在其1898年的著作中，将泊松定律应用于稀有事件的计数，其中包括马踢引起的死亡人数 [@bortkiewicz1898]。Filip Lundberg（菲利普·伦德伯格）于1903年在一般过程理论出现之前，对保险公司盈余进行了建模 [@lundberg1903]。Agner Krarup Erlang（阿格纳·克拉鲁普·埃尔朗）于1909年证明，电话呼叫以泊松流的形式到达 [@erlang1909]。Paul Lévy（保罗·莱维）1937年的著作讨论了随机变量之和 [@levy1937]。R. D. Clarke（克拉克）于1946年用一页篇幅发表了飞弹计数结果 [@clarke1946]。R. G. Jarrett（贾勒特）于1979年修正并扩充了矿井事故列表 [@jarrett1979]。J. F. C. Kingman（金曼）1993年的小书讨论了一般空间上的泊松过程 [@kingman1993]。

## 它去了哪里

第六章让马尔可夫链在两次跳跃之间等待指数分布的时间，第七章把这些指数间隔换成任意分布的间隔。

## 进一步阅读

Günter Last（金特·拉斯特）与Mathew Penrose（马修·彭罗斯，2017）论述了可测空间上的理论 [@lastpenrose2017，第2、3、5、6章]。David Applebaum（大卫·阿普尔鲍姆，2009）讨论了莱维过程 [@applebaum2009]。

## 精简论述

Mathlib 把泊松分布记作 `ProbabilityTheory.poissonMeasure`。两个变量的 @lem:ppp-poisson-sum 是 `ProbabilityTheory.poissonMeasure_conv_poissonMeasure` 和 `ProbabilityTheory.IndepFun.hasLaw_add_poissonMeasure`，而 @exr:ppp-lean-sum 用的是前者。特征函数是 `ProbabilityTheory.charFun_map_cast_poissonMeasure`。二项分布到泊松分布的极限是 `tendsto_choose_mul_pow_of_tendsto_mul_atTop`。指数分布和伽马分布是 `ProbabilityTheory.expMeasure`，密度是 `ProbabilityTheory.exponentialPDF`，还有 `ProbabilityTheory.gammaMeasure`。独立增量是 `ProbabilityTheory.HasIndepIncrements`。Mathlib 没有 @def:ppp-point-process、@thm:ppp-existence、@thm:ppp-mapping、@thm:ppp-marking 或 @thm:ppp-campbell。
