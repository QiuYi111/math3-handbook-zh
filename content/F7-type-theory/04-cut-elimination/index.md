---
title: 相继式演算与割消去
---

第三章证明了自然演绎中的每一条推导都可以化为正规形式，并由此得出子公式性质、一致性以及析取性质。本章在另一个演算——根岑的序贯演算中证明同样的结论。序贯$\Gamma \Rightarrow C$表示$\Gamma$中的公式推出$C$。该演算中的每条规则都有一个联结词，位于箭头的右侧或左侧。唯一允许前提中出现结论中未出现公式的规则是切规则。根岑的主定理指出，切规则是不必要的。@fig:cutel-opening展示了一个含切规则的推导，以及主定理所构造的不含切规则的推导。

::: figure fig:cutel-opening {fig=f7-cutel-opening width=1.0}
同一个序贯，两个推导。左图：一个$p \wedge q \Rightarrow q$的推导，在$q \wedge p$上使用切，由第三章的证明项$\lambda x{:}p \wedge q.\operatorname{fst} \langle \operatorname{snd} x, \operatorname{fst} x \rangle$构造而成；其切以及上方两个$q \wedge p$的规则已标出。右图：由@alg:cutel-eliminate中的程序据此生成的不含切的推导。树下的数字表示它们的规模，分别为$8$和$2$条规则。
:::

从下往上阅读，不使用切规则的规则是证明搜索的一步，而搜索中的每一个公式都是起始公式的一部分。这使得序贯演算成为决策过程的自然场所，本章结尾给出了两个这样的决策过程。Dyckhoff 的演算 G4ip 修改了左蕴含规则，使得搜索不会陷入循环。经典演算 LK 允许右边有多个公式，它完全不需要回溯就能判定经典永真式。文本中的每个例子都可以用 Go 包`examples/F7/seq`再次运行，身边我们还使用了 Lean 的战术`itauto`，它是 G4ip 的一种实现。

## 目标

学完本章后，你可以：

- 在 LJ 演算中推导序贯，并逐条验证推导规则；
- 证明弱化和收缩是可容许的，并使用反演引理。
- 在自然演绎和序贯演算之间进行转换，并把切看作一种迂回；
- 对切公式和前提的高度作归纳，证明主定理，并说明消去切时推导的规模如何增长；
- 从无切推导中得出子公式性质、一致性、析取性质、可判定性和克雷格插值；
- 运行兰兰的证明程序 G4ip 和经典证明程序 LK，并阅读它们的推导过程及其失败分支。

## 预备知识

你需要第三章：证明项（@def:cuho-proof-term）和 Curry–Howard 对应（@thm:cuho-curry-howard）、迂回与正规项（@def:cuho-detour），以及@sec:cuho-kripke中的 Kripke 模型，它用来反驳那些没有推导的序贯。从第二章你需要代入引理（@prop:stlc-substitution）。从 F2 你需要自然演绎（@def:pnd-rule、@def:pnd-intuitionistic）、子公式（@def:plf-subformula）、真值赋值（@def:plf-truth-assignment）和 König 引理（@thm:psc-konig）。@sec:cutel-g4ip使用了没有无限下降链的序，并证明了它所需的唯一一条关于这种序的事实。
