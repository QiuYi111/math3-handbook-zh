---
title: D4 中的塔拉格兰不等式
---

## 有限积与图 {#sec:tcd-d4-link link=D4}

D4 第7章证明了有限乘积情形下的 Talagrand 不等式 (@thm:expo-talagrand)。那里凸距离定义为$0$到模式凸包的距离，在这里即@eq:tcd-hull。归纳法相同。在有限乘积中所有函数都可测，所以不需要@lem:tcd-measurable。

那里的应用针对的是可验证函数（@def:expo-certifiable），例如随机图的边数或最长递增子序列的长度。对于后者，@thm:expo-lis与@cor:tcd-increasing给出相同的界。可验证函数取整数值，并且$f(x) \ge s$至多由$s$个坐标来验证。如果它随每个坐标的变化至多为$1$，那么当$\alpha_i(x) = 1$时，在值为$f(x)$的证书上@eq:tcd-weights成立。因此$\lvert \alpha(x) \rvert^2 \le f(x)$，并且@prop:tcd-self包含@thm:expo-certifiable。
