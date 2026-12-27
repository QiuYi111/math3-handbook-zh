---
title: 检验、区间与多重检验
---

睡眠数据在第 5 章给出了 95% 的$t$区间$[0.70, 2.46]$，并在@sec:hyt-t-tests中给出$\mu = 0$的 p 值 0.0028。两个结果一致：0 不在该区间内，而且检验在 0.05 水平上拒绝 0。这并非偶然。置信集是由一组检验都不拒绝的参数值所组成的集合。

## 对偶性

::: theorem thm:hyt-duality (测验与置信区间)
1. 对每个$\theta_0 \in \Theta$，设$A(\theta_0)$为水平$\alpha$的$H_0 : \theta = \theta_0$检验的接受域。那么
$$ C(x) = \{\theta_0 \in \Theta : x \in A(\theta_0)\} $$
是一个置信水平为$1 - \alpha$的置信集。
2. 设$C(X)$为水平$1 - \alpha$的置信集。对每个$\theta_0$，当$\theta_0 \notin C(X)$时拒绝$H_0 : \theta = \theta_0$的检验，其水平为$\alpha$。
:::

::: proof
第 1 部分中，$\theta \in C(x)$成立当且仅当$x \in A(\theta)$成立。因此对每个$\theta$，
$$ P_\theta\bigl(\theta \in C(X)\bigr) = P_\theta\bigl(X \in A(\theta)\bigr) \ge 1 - \alpha , $$
因为对$\theta$的检验以不超过$\alpha$的概率拒绝真实参数$\theta$。这就是@def:cint-confidence-set。第 2 部分中，检验以概率$P_{\theta_0}(\theta_0 \notin C(X)) \le \alpha$拒绝真实的$\theta_0$。
:::

::: lean thm:hyt-duality
:::

证明只有两行，但这个定理把本章的每个检验与一个区间一一对应起来，反过来也一样。@fig:hyt-duality展示的是正态样本方差的情形。在由$(\sigma^2, s^2)$构成的平面上，自由度 9 的$\sigma^2 = \sigma_0^2$检验在下列条件下接受：
$$ 0.300\, \sigma_0^2 \le s^2 \le 2.114\, \sigma_0^2 , $$
因为在$H_0$下，$\frac{9 s^2}{\sigma_0^2}$服从$\chi^2(9)$分布，其中$\chi^2_{9, 0.975} = 2.700$，$\chi^2_{9, 0.025} = 19.023$。这些区域构成一条带状区域。在$\sigma_0^2$处垂直切过这条带状区域，得到的是某一次检验的接受域。在观测值$s^2$处水平切割，得到的是置信集。对睡眠差值，$s^2 = 1.513$，切割位置为$[0.716, 5.042]$，即@prop:cint-variance-interval所给出的区间。

::: figure fig:hyt-duality {fig=p2-hyt-duality width=1}
水平为 0.05、自由度为 9 的$\sigma^2 = \sigma_0^2$检验的接受带，该接受带位于直线$s^2 = 0.300\,\sigma_0^2$和$s^2 = 2.114\,\sigma_0^2$之间。在$\sigma_0^2 = 2$处的竖直线段是一次检验的接受域$[0.600, 4.227]$。在$s^2 = 1.513$处的水平线段是 95% 置信区间$[0.716, 5.042]$。
:::

第 5 章的区间就是这样从检验得到的。$t$区间是双侧 t 检验接受的$\mu_0$的集合。似然区间是@sec:hyt-likelihood-ratio的似然比检验接受的$\theta_0$的集合。威尔逊区间是反推得分检验得到的。区间比检验报告的信息更多：它给出数据不会拒绝的每一个值，而不只是一个值。

## 许多测试

一项研究检验$m$个假设，每个假设检验的水平为$\alpha$，则至少有某些原假设被误拒的可能性更大。对 20 个相互独立的真正零假设在 0.05 的水平上做检验，至少出现一次拒绝的概率为$1 - 0.95^{20} = 0.64$。

::: definition def:hyt-fwer (族错误率)
对于$m$个零假设$H_1, \ldots, H_m$的检验，**族错误率**是指至少有一个真实零假设被拒绝的概率。无论真实零假设是哪些，只要该概率至多为$\alpha$，就称该程序在水平$\alpha$上控制了它。
:::

::: lean def:hyt-fwer
:::

S22 提到过邦费罗尼校正：每个假设在水平$\frac{\alpha}{m}$下检验。由并集界（@thm:union-bound），族错误率至多为$m_0 \cdot \frac\alpha m \le \alpha$，其中$m_0$是真实零假设的个数。这是@prop:cint-bonferroni的检验形式，卡尔洛·埃米利奥·邦费罗尼于 1936 年证明了其背后的不等式 [@bonferroni1936]。该校正使每个检验都严格得多。斯特尔·霍尔姆在 1979 年提出了一个具有同样保证但拒绝更多假设的程序 [@holm1979]。

::: algorithm alg:hyt-holm (霍尔姆方法)
输入：p 值$p_1, \ldots, p_m$，水平$\alpha$。输出：被拒绝的假设集合。

1. 排序p值：$p_{(1)} \le p_{(2)} \le \cdots \le p_{(m)}$，对应假设$H_{(1)}, \ldots, H_{(m)}$。
2. 对于$j = 1, 2, \ldots, m$：若$p_{(j)} \le \frac{\alpha}{m - j + 1}$，拒绝$H_{(j)}$；否则停止。
3. 返回被拒绝的假设。
:::

第一个阈值是邦费罗尼阈值$\frac\alpha m$。每拒绝一个假设，计数就减少一个，下一个阈值将$\alpha$除以剩余的个数。函数`Holm`完成这些步骤，它属于`examples/P2/hypothesis`。

```go file=examples/P2/hypothesis/hypothesis.go region=holm
m := len(p)
idx := make([]int, m)
for i := range idx {
    idx[i] = i
}
sort.Slice(idx, func(a, b int) bool { return p[idx[a]] < p[idx[b]] })
rej := make([]bool, m)
for k, i := range idx {
    if p[i] > alpha/float64(m-k) {
        break // the first acceptance stops the procedure
    }
    rej[i] = true
}
```

::: proposition prop:hyt-holm (霍尔姆方法控制族错误率)
设每个$p_i$在$H_i$为真时对所有$u \in [0, 1]$都满足$P(p_i \le u) \le u$。那么无论各 p 值之间有什么依赖关系，霍尔姆方法都能把族错误率控制在水平$\alpha$。它拒绝邦费罗尼校正所拒绝的每个假设。
:::

::: proof
设$I_0$为真实零假设的集合，共有$m_0 \ge 1$个元素；若$m_0 = 0$，则不会误拒。设$E$为对所有$i \in I_0$，$p_i > \frac{\alpha}{m_0}$都成立的事件。由并集界和假设，
$$ P(E^c) \le \sum_{i \in I_0} P\Bigl(p_i \le \frac{\alpha}{m_0}\Bigr) \le m_0 \cdot \frac{\alpha}{m_0} = \alpha . $$
下面证明：在$E$上，该方法不拒绝任何真实零假设。设$j$是真实零假设的 p 值中最小者排序后的名次。排在它前面的$j - 1$个假设是假零假设，所以$j - 1 \le m - m_0$，且$\frac{\alpha}{m - j + 1} \le \frac{\alpha}{m_0}$。在$E$上，$p_{(j)} > \frac{\alpha}{m_0} \ge \frac{\alpha}{m - j + 1}$，所以该方法在第$j$步或更早停止，不会拒绝任何真实零假设。因此拒绝真实零假设的概率至多为$P(E^c) \le \alpha$。

对于第二个结论，邦费罗尼校正拒绝那些满足$p_i \le \frac\alpha m$的假设，它们在排序后位于最前面。每个阈值$\frac{\alpha}{m - j + 1}$都至少为$\frac{\alpha}{m}$，所以霍尔姆方法在拒绝这些假设之前不会停止。
:::

::: lean prop:hyt-holm
:::

$p_i$的假设由@thm:hyt-p-uniform给出。这就是**霍尔姆方法**。证明不需要独立性假设：并集界对任意事件都成立。一个 Go 测试用固定种子在 2000 组随机 p 值上检验了第二个结论。

::: example ex:hyt-ten-p-values (十个p值)
一项研究比较两组之间的十个指标，得到排序后的 p 值
$$ 0.001, \; 0.004, \; 0.006, \; 0.009, \; 0.020, \; 0.041, \; 0.12, \; 0.27, \; 0.48, \; 0.81 . $$
在0.05水平下，其中有六个小于0.05。Bonferroni临界值为0.005，拒绝了两个。Holm的临界值为$\frac{0.05}{10} = 0.005$、$\frac{0.05}{9} = 0.00556$、$\frac{0.05}{8} = 0.00625$和$\frac{0.05}{7} = 0.00714$。前三个p值通过检验，0.009未通过，因此Holm拒绝了三个（@fig:hyt-multiple）。
:::

::: figure fig:hyt-multiple {fig=p2-hyt-multiple width=1}
@ex:hyt-ten-p-values 的十个排序后的p值以对数尺度表示，Bonferroni阈值为0.005（虚线），Holm的上升阈值$\frac{0.05}{10 - j + 1}$（阶梯状）。Bonferroni拒绝前两个，Holm拒绝前三个；第四个p值为0.009，高于阶梯线，从而终止了该过程。
:::

::: pitfall pit:hyt-significant-not-important (重要并不等于显著。)
当$n = 10{,}000$且$\sigma = 1$时，均值为 0.03 会得到$z = \sqrt{10000} \cdot 0.03 = 3$，p 值为 0.0027。这个效应是真实的，但可能小到无关紧要。S22 第 11 章提醒不要把“显著”读成“大”。应报告估计值及其置信区间，这里是$0.03 \pm 0.0196$，由读者来判断大小。
:::

::: check chk:hyt-duality
1. 均值的 95% 置信区间为$[2.1, 3.4]$。相应的双侧检验在水平 0.05 下拒绝哪些$\mu_0$值？
2. 在水平 0.05 下对 p 值 0.010、0.013、0.020 和 0.400 应用霍尔姆方法。
3. 为什么@prop:hyt-holm的证明不需要p值相互独立？
:::
