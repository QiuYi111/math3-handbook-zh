---
title: 酸与pH值
---

柠檬汁尝起来是酸的，因为它含有许多氢离子；正是这种粒子$\mathrm{H}^+$使液体呈酸性。化学家用每升多少摩尔（mol/L）来计量它们的数量。我们用$[\mathrm{H}^+]$来表示这种浓度。在柠檬汁中，$[\mathrm{H}^+]$约为$0.005$ mol/L。在 25°C 的纯水中，它是$10^{-7}$ mol/L；在家用漂白剂中，约为$3 \cdot 10^{-13}$ mol/L。这些值跨越 10 个以上数量级，其中大多数很小，末尾带许多零。对数把它们变成 0 到 14 之间的数。

## 定义

::: definition def:lsc-ph (pH)
设$[\mathrm{H}^+]$为溶液中氢离子的浓度，单位为 mol/L。该溶液的**pH**为
$$ \mathrm{pH} = -\log [\mathrm{H}^+]. $$
:::

负号使通常的数值为正。由@prop:logd-cancel可知，该定义等同于
$$ [\mathrm{H}^+] = 10^{-\mathrm{pH}}. $$
因此，纯水的$\mathrm{pH} = -\log 10^{-7} = 7$，柠檬汁的$\mathrm{pH} = -\log 0.005 \approx 2.3$。溶液的$\mathrm{pH} < 7$为酸性，$\mathrm{pH} > 7$为碱性。@fig:lsc-ph-scale展示了一些液体的约值。

::: figure fig:lsc-ph-scale {fig=s18-lsc-ph-scale width=1}
pH 刻度及约值。每间隔两个刻度标注一次浓度$[\mathrm{H}^+] = 10^{-\mathrm{pH}}$，单位为 mol/L。酸性在 7 的左边，碱性在 7 的右边。
:::

::: proposition prop:lsc-ph-step (刻度每差 1，浓度相差 10 倍)
如果溶液的pH值降低$d$，则$[\mathrm{H}^+]$乘以$10^d$。特别地，pH为3的溶液每升含有比pH为4的溶液多10倍的氢离子，比pH为5的溶液多100倍的氢离子。
:::

::: proof
设 pH 从$p$变为$p - d$。根据指数定律（@thm:rexp-laws），浓度从$10^{-p}$变为$10^{-(p - d)} = 10^{-p} \cdot 10^{d}$。
:::

::: example ex:lsc-blood (血与咖啡)
血液的 pH 约为 7.4，人体把它维持在 7.35 到 7.45 之间。咖啡的 pH 约为 5。求二者的$[\mathrm{H}^+]$，并比较。

对于血液，$[\mathrm{H}^+] = 10^{-7.4} \approx 4.0 \cdot 10^{-8}$ mol/L。对于咖啡，$[\mathrm{H}^+] = 10^{-5}$ mol/L。浓度比是$10^{7.4 - 5} = 10^{2.4} \approx 250$。一杯咖啡中的氢离子浓度约为血液的250倍，尽管两者pH值仅相差2.4。
:::

::: example ex:lsc-ocean (酸化海洋)
海洋表面在18世纪的pH值约为8.2，如今约为8.1，这是因为水会从空气中吸收二氧化碳。$[\mathrm{H}^+]$增加了多少倍？

由@prop:lsc-ph-step可知，该因子为$10^{0.1} \approx 1.26$。氢离子浓度增加了约26%，尽管pH仅变化了0.1。在对数尺度上微小的变化可能代表数量上的大幅变化。
:::

## 水与 pOH

水也含有氢氧根离子 $\mathrm{OH}^-$，在 25 °C 时，两种浓度满足
$$ [\mathrm{H}^+] \cdot [\mathrm{OH}^-] = 10^{-14}. $$
化学家以相同方式定义$\mathrm{pOH} = -\log [\mathrm{OH}^-]$。产物定律给出$\log[\mathrm{H}^+] + \log[\mathrm{OH}^-] = \log 10^{-14} = -14$，所以
$$ \mathrm{pH} + \mathrm{pOH} = 14. $$
在纯水中，两种浓度相等，均为$10^{-7}$，所以$\mathrm{pH} = 7$。在漂白剂中，具有$\mathrm{pH} = 12.5$，其pOH为1.5。

## 稀释酸液

0.1 mol/L 的盐酸产生约 0.1 mol/L 的氢离子，所以它的 pH 为 1。加水直到体积变为原来的 10 倍。浓度变为原来的十分之一，pH 上升 1，变为 2。每稀释 10 倍，pH 就增加 1。

我们能否通过大量稀释使酸变成碱性？不能。水本身会提供$10^{-7}$ mol/L的氢离子。当酸提供的氢离子远少于这个数值时，水决定了pH值，且pH始终低于7。考虑水中的离子，经过仔细计算可得
$$ [\mathrm{H}^+] = \frac{c}{2} + \sqrt{\frac{c^2}{4} + 10^{-14}} $$
对于浓度为$c$ mol/L 的酸，@fig:lsc-ph-dilute展示了结果：pH 以1为步长上升至约6，之后趋于7。

::: figure fig:lsc-ph-dilute {fig=s18-lsc-ph-dilute width=0.85}
0.1 mol/L 的盐酸经$k$次稀释 10 倍后的 pH 值。虚线为$1 + k$。在$k = 5$之前，数据点沿虚线上升，之后位于虚线$\mathrm{pH} = 7$之下。
:::

::: pitfall pit:lsc-ph-mean
一个学生将1升pH为2的酸液与1升pH为4的酸液混合，并说混合后的溶液pH为3。但离子是相加的，而不是pH值相加。2升溶液中含有$0.01 + 0.0001 = 0.0101$摩尔氢离子，因此浓度为$[\mathrm{H}^+] \approx 0.00505$摩尔/升，即$\mathrm{pH} \approx 2.3$。较强的酸几乎决定了整个结果，就像在@sec:lsc-decibels中较响的声音决定了整体音量一样。
:::

::: check chk:lsc-ph
1. 求 $[\mathrm{H}^+] = 10^{-4}$ 和 $[\mathrm{H}^+] = 3 \cdot 10^{-9}$ mol/L 的 pH 值。
2. 求 pH 为 6.5 时的 $[\mathrm{H}^+]$。
3. 醋的 pH 为 2.4，牛奶的 pH 为 6.6。比较它们的氢离子浓度。
4. 某种清洁剂的 pOH 为 3。它的 pH 是多少？它是酸性还是碱性？
:::
