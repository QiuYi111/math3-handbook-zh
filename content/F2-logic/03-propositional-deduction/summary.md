---
title: 本章小结
---

- 一个证明系统具有有限证明，算法可以检验，且它应当是正确且完备的（@sec:pnd-why）。一张表有$2^n$行，不包含量词的形式，且证明可以很短。
- 一个推导是由推理规则构建的公式树（@def:pnd-rule，@def:pnd-derivation）。标签记录该规则消去了哪些假设，其余的假设就是开放假设（@def:pnd-open-assumption）。$\Gamma \vdash \varphi$表示：从$\varphi$的一个推导出发，其所有开放假设都在$\Gamma$中（@def:pnd-derivable）。
- 每个连接词都有引入规则和消去规则（@fig:pnd-rule-chart）。${\to}\mathrm{I}$消去一个假设，${\to}\mathrm{E}$是假言推理，${\vee}\mathrm{E}$是分情形证明，${\bot}\mathrm{E}$从$\bot$推出任何公式。$\neg \varphi$表示$\varphi \to \bot$，$\varphi \leftrightarrow \psi$表示两个蕴含式的合取。
- 规则RAA从“由$\neg \varphi$推出$\bot$的推导”得出$\varphi$。借助它，我们能推出$\varphi \vee \neg \varphi$、$\neg \neg \varphi \to \varphi$以及皮尔斯定律（@prop:pnd-excluded-middle、@prop:pnd-double-negation、@prop:pnd-peirce）。不用它，就得到直觉主义逻辑（@def:pnd-intuitionistic），后者能推出$\neg \neg (p \vee \neg p)$，但不能推出$p \vee \neg p$。
- 关于推导的定理都用推导上的归纳法证明（@lem:pnd-induction-derivations）：弱化、所用假设的有限性、切割和$\Gamma \cup \{\varphi\} \vdash \psi \iff \Gamma \vdash \varphi \to \psi$（@prop:pnd-weakening，@prop:pnd-finite-assumptions，@prop:pnd-cut，@prop:pnd-move-assumption）。导出规则，如否定后件式和德摩根定律（@prop:pnd-de-morgan），只是推导的简写。
- 希尔伯特系统有三个公理模式以及假言推理（@def:pnd-hilbert-system）。它的演绎定理（@thm:pnd-deduction）恰好需要H1和H2，并且它在$\to$和$\bot$中推出的公式与自然演绎相同（@thm:pnd-hilbert-equivalent，@alg:pnd-hilbert-to-nd）。
- @alg:pnd-check从根节点向上检查推导，并用标签作用域管理假设，在线性时间内完成（@prop:pnd-check）。用带编号的行和方框排布的写法所包含的信息与树相同。
- 在Lean中，规则是项：${\to}\mathrm{I}$是`fun`，${\to}\mathrm{E}$是应用，RAA是`Classical.byContradiction`（@sec:pnd-lean）。

## 记号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Gamma \vdash \varphi$ | $\varphi$ 在自然演绎中可由 $\Gamma$ 推出 | @sec:pnd-trees |
| $\vdash \varphi$ | $\varphi$ 没有任何假设也可推出 | @sec:pnd-trees |
| $\Gamma \vdash_{\mathrm{i}} \varphi$ | $\varphi$ 可不用RAA由 $\Gamma$ 推出 | @sec:pnd-classical |
| $\Gamma \vdash_{\mathrm{H}} \varphi$ | $\varphi$ 可由 $\Gamma$ 在希尔伯特系统中推出 | @sec:pnd-hilbert |
