---
title: 答案与解法
---

## 自我检测

::: answer chk:lsc-orders
1. $\log 2500 \approx 3.40$，所以 3。$\log 0.004 \approx -2.40$，所以 $-2$。$\log(8 \cdot 10^{-5}) \approx -4.10$，所以 $-4$。
2. $5 \log 100 = 10$ 厘米，和 $5 \log 10 = 5$ 厘米。
3. $\sqrt{4 \cdot 400} = 40$ 和 $\sqrt{2 \cdot 50} = 10$。
4. 是的，因为 $2.5 < \sqrt{10} \approx 3.16$。
:::

::: answer chk:lsc-decibels
1. 30分贝，$10 \log 50 \approx 17$分贝和$-30$分贝。
2. $10^{-12} \cdot 10^{4.5} \approx 3.2 \cdot 10^{-8}\ \mathrm{W/m^2}$.
3. $55 - 10 \log 3 \approx 50$ 分贝。
4. 强度降为原来的十六分之一，因此声级是$90 - 10 \log 16 \approx 78$dB。
:::

::: answer chk:lsc-ph
1. 4，以及$-\log(3 \cdot 10^{-9}) \approx 8.5$。
2. $10^{-6.5} \approx 3.2 \cdot 10^{-7}$摩尔/升。
3. 醋中的氢离子数是它的$10^{6.6 - 2.4} = 10^{4.2} \approx 16\,000$倍。
4. $\mathrm{pH} = 14 - 3 = 11$，所以它是碱性的。
:::

::: answer chk:lsc-earthquakes
1. $\log \frac{25}{0.001} = \log 25\,000 \approx 4.4$.
2. 幅值比是 $10^2 = 100$，能量比是 $10^3 = 1000$。
3. 大约是32，因为$10^{1.5} \approx 31.6$。
4. 由$\frac{1}{1.5} = \frac23 \approx 0.67$。
:::

::: answer chk:lsc-stars-music
1. 织女星，倍数为$10^{0.4 \cdot 5} = 100$。
2. 金星比它亮$10^{0.4 \cdot 3.1} \approx 17$倍。
3. $12 \log_2 1.5 \approx 7.02$，约7个半音。
4. $440 \cdot 2^{3/12} \approx 523$赫兹。
:::

## 练习题

::: solution exr:lsc-orders
对数大约是 2.65，$-1.15$，5.51，23.78 和 $\log 86\,400 \approx 4.94$。因此，数量级是 3，$-1$，6，24 和 5。科学记数法中的指数是 2，$-2$，5，23 和 4。它们各不相同，因为第一个因子 4.5、7、3.2、6 和 8.64 都大于 3.16。
:::

::: solution exr:lsc-place
在$10 \log x$厘米处：3.01厘米、13.01厘米、26.99厘米和$-5.23$厘米。从2到500的距离是$10 \log 250 \approx 23.98$厘米。
:::

::: solution exr:lsc-db-ratios
30分贝，约7.0分贝，$-20$分贝和约$-6.0$分贝。接下来，$10^{1.3} \approx 20$，$10^{2.7} \approx 500$和$10^{-2} = 0.01$。
:::

::: solution exr:lsc-levels
$10^{-12} \cdot 10^{7.5} \approx 3.2 \cdot 10^{-5}\ \mathrm{W/m^2}$。接着，$10 \log(3 \cdot 10^7) \approx 74.8$dB。
:::

::: solution exr:lsc-ph-values
pH值分别为3、约3.7和约8.2。接着是$10^{-4.5} \approx 3.2 \cdot 10^{-5}$mol/L和$10^{-9}$mol/L。
:::

::: solution exr:lsc-tomato
番茄汁，倍数为$10^{6.6 - 4.2} = 10^{2.4} \approx 250$。
:::

::: solution exr:lsc-quakes
差值为1.5。振幅比是$10^{1.5} \approx 32$，能量比是$10^{2.25} \approx 180$。
:::

::: solution exr:lsc-star-ratios
$10^{0.4 \cdot 5} = 100$。金星比天狼星亮$10^{0.4 \cdot 3.1} \approx 17$倍。
:::

::: solution exr:lsc-choir
10名歌手增加10分贝，100名歌手增加20分贝。50人的合唱团产生$70 + 10 \log 50 \approx 87$分贝。强度大了50倍，但耳朵判断的是比值，音量只增加17分贝。
:::

::: solution exr:lsc-distance
在20米处，距离是原来的10倍，所以声级是$100 - 20 = 80$dB。在8米处，距离因子是4，所以是$100 - 10 \log 16 \approx 88$dB。在20米处的声级是80dB。
:::

::: solution exr:lsc-safe
每降低3分贝，可暴露时间减半，$L - 85$分贝相当于$\frac{L - 85}{3}$个这样的步长。在100分贝时，为$t = 8 \cdot 2^{-5} = 0.25$小时，即15分钟。在94分贝时，为$t = 8 \cdot 2^{-3} = 1$小时。要持续2分钟，解指数方程$\frac{1}{30} = 8 \cdot 2^{-(L - 85)/3}$：得$L = 85 + 3 \log_2 240 \approx 108.7$分贝。
:::

::: solution exr:lsc-dilute
要把pH提高1，体积必须是原来的10倍：再加9升。要提高2，体积必须是100升：再加99升。
:::

::: solution exr:lsc-mix
2升中含有$0.001 + 0.00001 = 0.00101$mol，所以$[\mathrm{H}^+] = 0.000505$mol/L，$\mathrm{pH} \approx 3.3$。
:::

::: solution exr:lsc-energy
1. 由$\log E = 1.5M + 4.8$可知，震级增加$\frac{\log 2}{1.5} \approx 0.2$会使能量翻倍，增加$\frac{3}{1.5} = 2$会使能量变为原来的1000倍。
2. $10^{1.5 \cdot 2} = 1000$次地震。
:::

::: solution exr:lsc-cents
$1200 \log_2 1.25 \approx 386$分，约比4个半音的400分低14分。从440赫兹到1000赫兹之间有$12 \log_2 \frac{1000}{440} \approx 14.2$个半音。
:::

::: solution exr:lsc-mean
提示：展开 $(\sqrt{a} - \sqrt{b})^2 \ge 0$。对数尺度上的中点永远不会位于普通尺度上中点的右侧。
:::

::: solution exr:lsc-quake-law
提示：第一部分，从1500往下减一步。第二部分，将该数字的因子$\frac{1}{10}$乘以每次地震的能量因子$10^{1.5}$。能量最大的类别获胜。
:::

::: solution exr:lsc-weak-acid
提示：水提供$10^{-7}$ mol/L 的氢离子，是酸提供的氢离子量的十倍。该公式给出$[\mathrm{H}^+] \approx 1.05 \cdot 10^{-7}$ mol/L。
:::
