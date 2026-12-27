---
title: 练习
---

::: exercise exr:logl-evaluate {level=1}
不使用计算器计算：$\log_2 40 - \log_2 5$，$\log_6 4 + \log_6 9$，$\log 25 + \log 4$，$\log_3 54 - \log_3 2$和$\log_5 \sqrt[4]{125}$。
:::

::: exercise exr:logl-from-two {level=1}
使用$\log 2 \approx 0.3010$和$\log 3 \approx 0.4771$，且不使用计算器，计算$\log 6$、$\log 1.5$、$\log 0.25$、$\log 72$、$\log 5$和$\log \sqrt{12}$。
:::

::: exercise exr:logl-expand {level=1}
展开成对数的和与差。所有字母都表示正数。
1. $\log(100 x^3)$
2. $\log_2 \frac{x}{4y}$
3. $\ln\left(e^2 \sqrt{x}\right)$
4. $\log_3 \frac{x^2 \sqrt[3]{y}}{9 z^4}$
:::

::: exercise exr:logl-combine {level=1}
化为一个对数。所有字母均为正数。
1. $\log x + 2 \log y - 3 \log z$
2. $\frac12 \log_3 x - \log_3 9$
3. $\ln a - \ln b + 1$
4. $3 \log 2 + \log 5 - 1$
:::

::: exercise exr:logl-calculator {level=1}
使用计算器并运用换底公式计算$\log_5 17$、$\log_{0.5} 10$和$\log_{12} 1000$，结果保留三位小数。用$x^y$按钮验证每个答案。
:::

::: exercise exr:logl-swap {level=1}
不使用计算器计算：$\log_4 64 \cdot \log_{64} 4$、$\log_9 3$、$\log_{1/3} 81$和$\log_{\sqrt{2}} 8$。
:::

::: exercise exr:logl-true-false {level=1}
对每个$x > 0$都成立吗？给出证明或反例。
1. $\log(2x) = 2 \log x$
2. $\log \frac{x}{10} = \log x - 1$
3. $\log(x + 10) = \log x + 1$
4. $\frac12 \log x = \log \sqrt{x}$
5. $\log(x^3) = (\log x)^3$
:::

::: exercise exr:logl-count-digits {level=1}
使用$\log 2 \approx 0.30103$和$\log 7 \approx 0.84510$求出$7^{40}$和$2^{1000}$的位数。
:::

::: exercise exr:logl-paper-rule {level=1}
用两条坐标纸条做一把计算尺。常用对数的一个单位取10厘米，在每条纸上标出1、1.5、2、3、……、10。用这把尺计算$1.5 \cdot 4$、$2.5 \cdot 3$和$\frac{8}{2.5}$。
:::

::: exercise exr:logl-chain {level=2}
设$a$、$b$和$c$为正数，且均不等于1。证明：$\log_a b \cdot \log_b c \cdot \log_c a = 1$。
:::

::: exercise exr:logl-power-base {level=2}
设$b > 0$，且$b \ne 1$、$x > 0$和$m \ne 0$。证明$\log_{b^m} x = \frac{1}{m} \log_b x$。再用它计算$\log_8 32$和$\log_{\sqrt{3}} 27$。
:::

::: exercise exr:logl-swap-powers {level=2}
设$a$、$c$和$b$为正数，且$b \ne 1$。证明$a^{\log_b c} = c^{\log_b a}$。用$a = 4$、$c = 8$和$b = 2$检验这条规则。
:::

::: exercise exr:logl-quotient-again {level=2}
由乘法法则和@prop:logl-reciprocal证明商法则，不使用幂的运算法则。
:::

::: exercise exr:logl-sum-true {level=2}
找出所有满足$\log(a + b) = \log a + \log b$的正数$a$和$b$。证明每一对都满足$a > 1$和$b > 1$，并举出两组这样的数对。
:::

::: exercise exr:logl-bounds {level=2}
用$2^{10} = 1024$和$2^{13} = 8192$证明$0.3 < \log 2 < \frac{4}{13}$。用换底公式估计$\log_2 10$的范围。
:::

::: exercise exr:logl-not-fraction {level=3}
证明$\log_2 3$不能写成整数之比$\frac{p}{q}$。再证明$\log 2$也不能写成整数之比。
:::

::: exercise exr:logl-squares-scale {level=3}
许多计算尺的A刻度在D刻度上方。A刻度从1到100，长度和D刻度从1到10相同。证明D刻度上的每个刻度$x$都位于A刻度上$x^2$的正下方。说明怎样用这两个刻度求$\sqrt{20}$，并解释为什么$\sqrt{2}$和$\sqrt{20}$在A刻度的不同半段上。
:::

::: exercise exr:logl-product-base {level=3}
设$a$、$b$和$ab$为不等于1的正数，且$x > 0$，其中$x \ne 1$。证明
$$ \frac{1}{\log_{ab} x} = \frac{1}{\log_a x} + \frac{1}{\log_b x}. $$
用它从$\log_2 x = 6$和$\log_4 x = 3$计算出$\log_8 x$，并用$x$的值验证结果。
:::

## 讨论一下

1. 一位朋友说：“$\log(a + b) = \log a + \log b$，因为对数就像乘以一个数。”指出这个说法的错误，并说出朋友想表达的正确法则。
2. 布里格斯为什么选用以10为底的常用对数表？今天数学家为什么更爱用底数$e$？
3. 滑尺只能提供三位数字。这对设计桥梁的工程师来说够吗？了解工程师在计算器出现之前如何检查自己的计算结果。
4. 项目：制作@exr:logl-paper-rule中的计算尺，和朋友用纸笔比赛算十道乘法题。谁更快？谁算错的少？
