---
title: 其他证明系统
---

自然演绎有很多规则，却只有一个公理，即假设。旧式的证明系统有很多公理，却只有一条规则。G. 弗雷格的《概念文字》（1879）通过肯定前件［modus ponens］@frege1879从一组公理导出公式，这类系统以 D. 希尔伯特命名。本节给出一个小的系统，证明它的演绎定理，并说明它导出的公式与自然演绎相同。

## 希尔伯特系统

::: definition def:pnd-hilbert-system (希尔伯特系统)
本节的公式只由变量和$\bot$用$\to$构造，并且$\neg \varphi$表示$\varphi \to \bot$。公理是以下三个模式的全部实例
$$ \begin{aligned} &\mathrm{H1} \quad \varphi \to (\psi \to \varphi) \\ &\mathrm{H2} \quad (\varphi \to (\psi \to \chi)) \to ((\varphi \to \psi) \to (\varphi \to \chi)) \\ &\mathrm{H3} \quad \neg \neg \varphi \to \varphi \end{aligned} $$
有一条规则，称为假言推理：由$\varphi \to \psi$和$\varphi$推出$\psi$。从集合$\Gamma$出发的希尔伯特推导是一个有限的公式列表$\varphi_1, \dots, \varphi_m$。其中每一项$\varphi_i$要么是$\Gamma$的成员，要么是公理，要么是由$\varphi_j$和$\varphi_k$通过假言推理得到的，其中$j, k < i$。这里的假言推理指的是：$\varphi_j = \varphi_k \to \varphi_i$。如果存在一个从$\Gamma$出发且以$\varphi$结尾的希尔伯特推导，我们就写$\Gamma \vdash_{\mathrm{H}} \varphi$。这称为**希尔伯特系统**。
:::

::: lean def:pnd-hilbert-system
:::

希尔伯特导出是一份列表，而非一棵树，且没有任何内容会被释放。一条公式可以被多次使用，而无需复制。代价是，即使对于简单的公式，导出过程也很难找到。

::: example ex:pnd-hilbert-identity (恒等式)
$\vdash_{\mathrm{H}} \varphi \to \varphi$的证明共五行，见@fig:pnd-hilbert。第1行是H2，取$\psi = \varphi \to \varphi$和$\chi = \varphi$。第2行是H1，取$\psi = \varphi \to \varphi$。假言推理得到第3行。第4行是H1，取$\psi = \varphi$。假言推理得到第5行。在自然演绎中，同一公式只需一步。
:::

::: figure fig:pnd-hilbert {fig=f2-pnd-hilbert width=0.95}
希尔伯特系统中的公式$\varphi \to \varphi$（左），分五行列出并注明理由；在自然演绎中（右），它只需一步${\to}\mathrm{I}$。图示中的程序会逐条检查：每一条公理行是否符合其公理模式，每一行假言推理是否与其所引用的两条前提行一致。
:::

## 演绎定理

规则${\to}\mathrm{I}$把从假设$\varphi$出发的推导变成对$\varphi \to \psi$的推导。希尔伯特系统没有这条规则，但有一个关于其所有推导的定理能达到同样效果，这就是**演绎定理**。

::: theorem thm:pnd-deduction (演绎定理)
对于每一组公式$\Gamma$以及所有公式$\varphi$和$\psi$：$\Gamma \cup \{\varphi\} \vdash_{\mathrm{H}} \psi$当且仅当$\Gamma \vdash_{\mathrm{H}} \varphi \to \psi$。
:::

::: proof
若$\Gamma \vdash_{\mathrm{H}} \varphi \to \psi$，将$\varphi$与$\psi$加到$\varphi \to \psi$的推导中；第二条由假言推理得出。由此得到$\Gamma \cup \{\varphi\} \vdash_{\mathrm{H}} \psi$。

反过来，设$\psi_1, \dots, \psi_m$是来自$\Gamma \cup \{\varphi\}$的希尔伯特导出。我们通过关于$i$的强归纳法证明：对每个$i$都有$\Gamma \vdash_{\mathrm{H}} \varphi \to \psi_i$。分三种情况讨论。

1. $\psi_i = \varphi$然后 $\varphi \to \psi_i$是 $\varphi \to \varphi$，这@ex:pnd-hilbert-identity无需任何假设即可导出。
2. $\psi_i$是公理或$\Gamma$的成员。由三条直线$\psi_i$，然后由H1得到$\psi_i \to (\varphi \to \psi_i)$，再由假言推理得到$\varphi \to \psi_i$，从$\Gamma$推出$\varphi \to \psi_i$。
3. $\psi_i$由$\psi_j = \psi_k \to \psi_i$和$\psi_k$及$j, k < i$推出。根据归纳假设，有$\Gamma \vdash_{\mathrm{H}} \varphi \to (\psi_k \to \psi_i)$和$\Gamma \vdash_{\mathrm{H}} \varphi \to \psi_k$。将两个推导过程依次写出，并添加命题H2的一个实例$(\varphi \to (\psi_k \to \psi_i)) \to ((\varphi \to \psi_k) \to (\varphi \to \psi_i))$以及两次假言推理。最后一行是$\varphi \to \psi_i$。

对于$i = m$这得到$\Gamma \vdash_{\mathrm{H}} \varphi \to \psi$。
:::

::: lean thm:pnd-deduction
:::

证明是一个算法：它将从$\Gamma \cup \{\varphi\}$推导出$m$行的过程，转化为从$\Gamma$推导出$\varphi \to \psi$行的过程，函数`Deduce`/F2/nd 实现了这一转换。情况2和情况3每增加一行就增加三行，情况1则一次性增加五行，因此结果最多有$3m + 2$行（@exr:pnd-deduce-bound）。归结定理是H1和H2成为公理的原因：情况2需要H1，情况3需要H2，情况1需要两者都成立。

## 两个系统一致

我们把希尔伯特系统与自然演绎中具有相同公式的部分进行比较。一个每条公式均由变量和$\bot$通过$\to$构造的推导，仅能使用规则${\to}\mathrm{I}$、${\to}\mathrm{E}$、${\bot}\mathrm{E}$和RAA。在其中一个方向上，这种翻译是一个算法。

::: algorithm alg:pnd-hilbert-to-nd (从希尔伯特推导到树)
输入：一个从$\Gamma$出发的希尔伯特推导$\varphi_1, \dots, \varphi_m$，并注明每一行的依据。输出：为每一行构造一棵树$T_i$。

1. 对于$i = 1, \dots, m$：
2. 若$\varphi_i \in \Gamma$：设$T_i$为标记为$0$的叶$\varphi_i$
3. 若$\varphi_i$是公理：令$T_i$为@ex:pnd-h1、@ex:pnd-h2或@prop:pnd-double-negation的推导
4. 如果$\varphi_i$由$\varphi_j = \varphi_k \to \varphi_i$和$\varphi_k$推出：令$T_i$为${\to}\mathrm{E}$，前提为$T_j$和$T_k$
5. 返回 $T_m$
:::

该程序逐行遵循算法。函数`axiomND`构建了第3步的三个推导。

```go file=examples/F2/nd/hilbert.go region=hilbert-to-nd
nd := make([]*Derivation, len(lines))
for i, l := range lines {
    switch l.Why {
    case "hyp":
        nd[i] = &Derivation{Rule: "hyp", Labels: []int{0}, Concl: l.F}
    case "mp":
        nd[i] = &Derivation{Rule: "impE", Concl: l.F, Sub: []*Derivation{nd[l.From[0]], nd[l.From[1]]}}
    default:
        nd[i] = axiomND(Norm(l.F), l.Why)
    }
}
return nd[len(nd)-1]
```

::: theorem thm:pnd-hilbert-equivalent (两个系统一致)
设$\Gamma$和$\varphi$由变量和$\bot$通过$\to$构造。那么$\Gamma \vdash_{\mathrm{H}} \varphi$当且仅当存在一个自然演绎中对$\varphi$的推导，该推导的所有公式也按同样方式构造，且其未消去的假设都是$\Gamma$中公式的公式。
:::

::: proof
设$\varphi_1, \dots, \varphi_m$是来自$\Gamma$的希尔伯特导出。我们通过关于$i$的强归纳法证明，@alg:pnd-hilbert-to-nd的树$T_i$是$\varphi_i$的一个导出，其开放前提为成对的$(\gamma, 0)$，且满足$\gamma \in \Gamma$。对于$\Gamma$中的成员，这一点显然成立。对于公理，$T_i$是一个没有开放前提的导出。对于假言推理，$T_j$和$T_k$由归纳假设得出，${\to}\mathrm{E}$不消去任何前提，$T_i$的开放前提正是$T_j$和$T_k$的开放前提。$T_i$中的公式由公理和$\Gamma$中的公式构成，因此由变量和$\bot$与$\to$构成。

反之，我们通过归纳法（@lem:pnd-induction-derivations）证明：对于每一个这样的推导$D$的$\psi$，以及每一个包含$D$中开放假设公式的集合$\Delta$，都有$\Delta \vdash_{\mathrm{H}} \psi$。

1. $D$是一片叶子 $\psi$。然后 $\psi \in \Delta$，且那条线 $\psi$ 是希尔伯特导出。
2. $D$以${\to}\mathrm{E}$结束，源自$\alpha \to \psi$和$\alpha$。两个前提的开放假设位于$\Delta$，因此有$\Delta \vdash_{\mathrm{H}} \alpha \to \psi$和$\Delta \vdash_{\mathrm{H}} \alpha$，运用肯定后件可得$\psi$。
3. $D$以${\to}\mathrm{I}^n$和$\psi = \alpha \to \beta$结尾。前提中的开放假设位于$\Delta \cup \{\alpha\}$，因为仅消除了配对$(\alpha, n)$。所以$\Delta \cup \{\alpha\} \vdash_{\mathrm{H}} \beta$，而@thm:pnd-deduction给出$\Delta \vdash_{\mathrm{H}} \alpha \to \beta$。
4. $D$以${\bot}\mathrm{E}$结束。然后$\Delta \vdash_{\mathrm{H}} \bot$。添加H1的一个实例$\bot \to (\neg \psi \to \bot)$，即$\bot \to \neg \neg \psi$；运用肯定前件得到$\neg \neg \psi$，H3与肯定前件结合得到$\psi$。
5. $D$以$\mathrm{RAA}^n$结尾。如同情况3中的$\Delta \cup \{\neg \psi\} \vdash_{\mathrm{H}} \bot$，所以$\Delta \vdash_{\mathrm{H}} \neg \psi \to \bot$，即$\neg \neg \psi$。然后由H3和假言推理得到$\psi$。

对于$\Delta = \Gamma$和$D$，由$\varphi$可得$\Gamma \vdash_{\mathrm{H}} \varphi$。
:::

::: lean thm:pnd-hilbert-equivalent
:::

@alg:pnd-hilbert-to-nd的翻译可以使树比线条列表大得多，因为一条被使用两次的线会被复制两次。通过归结定理的反向过程，列表也会变长：每次使用${\to}\mathrm{I}$会使它变为三倍。@exr:pnd-hilbert-all通过增加更多公理将希尔伯特系统扩展到$\wedge$和$\vee$。

## 序列

在自然演绎的同一著作中，G. 费根特森引入了第三种证明系统——序算（sequent calculus）[@gentzen1935]。一个序式$\Gamma \Rightarrow \Delta$是两个有限公式列表的组合，读作“如果$\Gamma$中的所有公式成立，则$\Delta$中的某个公式成立”。其规则作用于两侧：每个联结词都有一个将其引入左侧的规则和一个将其引入右侧的规则，且没有规则会消去联结词。只有一个规则称为“割”（cut）会消去一个公式：从$\Gamma \Rightarrow \Delta, \varphi$和$\varphi, \Gamma \Rightarrow \Delta$推出$\Gamma \Rightarrow \Delta$，这与自然演绎中的@prop:pnd-cut类似。费根特森证明了每个推导都可以改写为不含“割”的形式。于是，推导中的每个公式都是结论公式的子公式，这使得在命题逻辑中寻找推导成为有限过程。F13将再次回到这个定理。

::: check chk:pnd-hilbert
1. $(p \to q) \to (r \to (p \to q))$对应哪个方案？
2. 使用@thm:pnd-deduction来证明$\varphi \to \psi, \psi \to \chi \vdash_{\mathrm{H}} \varphi \to \chi$。
3. $\neg \neg p \to p$是否能在不使用H3的情况下，由@thm:pnd-hilbert-equivalent和@sec:pnd-classical导出？
:::
