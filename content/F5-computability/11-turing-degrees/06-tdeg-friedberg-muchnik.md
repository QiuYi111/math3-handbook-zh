---
title: 优先方法
---

克林和波斯特的集合在每一步都需要$\emptyset'$。要使$A$和$B$可枚举，构造在每个阶段都只能用当时已算出的内容做决定，而且永远不能把已放入的数再拿出来。弗里德伯格@friedberg1957和穆奇尼克@muchnik1956各自独立地找到了做到这一点的方法。

::: theorem thm:tdeg-friedberg-muchnik (弗里德伯格和穆奇尼克) {lean="none: the proof uses the priority method, and it is long"}
存在可枚举集$A$和$B$，使得$A \not\le_T B$且$B \not\le_T A$。所以$\mathbf{0} < \deg(A) < \mathbf{0}'$，这回答了波斯特的问题。
:::

::: definition def:tdeg-requirement (要求与优先级) {lean="none: this library has no constructions by the priority method yet"}
*要求*是$R_{2e}$：$\chi_A \ne \varphi^B_e$，以及$R_{2e + 1}$：$\chi_B \ne \varphi^A_e$，对每个$e \in \mathbb{N}$。若$i < j$，则称$R_i$比$R_j$有*更高优先级*。在下面的构造中，$R_i$持有一个*见证*$x_i$，是一个它试图使$\chi \ne \varphi$成立的数。当$R_i$行动时，它记录其运行的使用量，称为*限用*$r_i$。当一个要求失去它的见证时，称它被*初始化*。若它在行动之后被初始化，则称它被*损伤*。
:::

**优先方法**是一种按优先级顺序解决各个要求之间冲突的构造方法。@fig:tdeg-requirements列出了最初的一些要求。

::: figure fig:tdeg-requirements {fig=f5-tdeg-requirements width=0.95}
前八个要求，从左到右按优先级排列。每个要求把一组当作预言机读，并且可以把它的见证放入另一组。$R_i$只能损伤它右侧的要求。
:::

令$\varphi^{Y}_e(x)[s]$表示神谕程序$e$在$x$上最多运行$s$步，其中神谕为$Y$。当$i = 2e$为偶数时，$R_i$的*自身*集合是$A$，其神谕集合是$B$；当$i = 2e + 1$为奇数时，两者分别是$B$和$A$。若一个数在某一阶段是*新*的，则它至少为$1$，且大于迄今用过的每个数：每个见证、$A$或$B$的每个成员，以及每个限制。

::: algorithm alg:tdeg-friedberg-muchnik (弗里德伯格-穆奇尼克构造)
初始时$A_0 = B_0 = \emptyset$，且没有任何要求有见证。在阶段$s = 1, 2, \dots$：

1. 每个满足$i < s$且尚无见证的$R_i$，都会获得一个新见证。
2. 若$i < s$，$R_i$自获得见证$x_i$以来未采取行动，且$\varphi^{Y}_e(x_i)[s]$以输出$0$停机，其中$e = \lfloor i / 2 \rfloor$，$Y$是$R_i$在此阶段的神谕集，则$R_i$*需要注意*。
3. 若某个$R_i$需要注意，则令$i$为需要中最小的那个。把$x_i$放入$R_i$的自身集合，令$r_i$为该次运行的使用量，并将每个满足$j > i$的$R_j$重新初始化。

$A$是各$A_s$的并集，$B$是各$B_s$的并集。
:::

```go file=examples/F5/priority/priority.go region=act
own, oracle := sets[i%2], sets[1-i%2]
r := hier.Run(opp[i/2], func(y int) bool { return oracle[y] }, s, wit[i])
if !r.Halted || r.Out != 0 {
    continue // R_i does not require attention
}
own[wit[i]] = true // now χ(x) = 1 ≠ 0 = φ(x) for x = wit[i]
ev := Event{Stage: s, Req: i, X: wit[i], Use: Use(r)}
fresh = max(fresh, ev.Use) // later witnesses lie above the use
// initialize the lower requirements
for j := i + 1; j < n; j++ {
    if run.Acted[j] {
        ev.Injured = append(ev.Injured, j) // R_j is injured
    }
    wit[j], run.Acted[j] = 0, false
}
```

$R_i$的一次行动保持计算$\varphi^Y_e(x_i) = 0$：较低要求的后续见证都是新的，因此都大于$r_i$，而只有更高的要求才能把小于$r_i$的数放入$Y$。进入$A$或$B$的数会一直留在那里，即使其要求受到损伤。每个要求只被损伤有限次的优先构造使用**有限损伤**，下一个结果表明本构造正是如此。

::: proposition prop:tdeg-finite-injury (有限损伤) {lean="none: this library has no constructions by the priority method yet"}
对每个$i$，$R_i$只在有限多个阶段行动，只在有限多个阶段被初始化，并且最终被满足。
:::

::: proof
我们对$i$作归纳，证明对每个$i$：$R_i$只在有限多个阶段行动。令$i \ge 0$，并假设对每个$j < i$成立；当$i = 0$时，不存在这样的$j$。取阶段$s_0 > i$，此后没有满足$j < i$的$R_j$再行动。$R_i$只在某个满足$j < i$的$R_j$行动时才被初始化，所以在$s_0$之后不再被初始化。因此它从阶段$s_0 + 1$起一直保持同一个见证$x$，至多再行动一次，故只行动有限次。它也只被初始化有限次。

现在令$i = 2e$，最终见证为$x$；奇数情形相同。由于$x$是最终的，在$R_i$获得$x$之后，没有满足$j < i$的$R_j$再行动。每个数只被一个要求用作见证，因为见证都是新的。

*情形1：$R_i$以$x$行动*，发生在阶段$s_1$，使用量为$r$。于是$x \in A$，且$\varphi^{B_{s_1}}_e(x) = 0$。在$s_1$之后，放入$B$的数是满足$j > i$的要求$R_j$的见证，是在$s_1$之后选出的，因此是新的，且大于$r$。所以$B$与$B_{s_1}$在$r$以下一致，且由@prop:ahier-use得$\varphi^B_e(x) = 0 \ne 1 = \chi_A(x)$。*

*情形2：$R_i$从未以$x$行动。*于是$x \notin A$，故$\chi_A(x) = 0$。假设$\varphi^B_e(x) = 0$。它的运行只提出有限个询问，而对所有足够大的$s$，$B_s$与$B$在这些询问上一致。所以对所有足够大的$s$，$\varphi^{B_s}_e(x)[s]$以输出$0$停机，且$R_i$需要注意。对足够大的$s$，没有满足$j < i$的$R_j$需要注意，否则需要中最小的、也是唯一在$s$行动的那个，会是某个满足$k < i$的$R_k$。于是$R_i$以$x$行动，矛盾。因此$\varphi^B_e(x)$无定义或不等于$0$，两种情形下都有$\varphi^B_e(x) \ne \chi_A(x)$。
:::

::: proof (@thm:tdeg-friedberg-muchnik的证明)
每个阶段都是有限计算，因为所有运行都在$s$步后停机。所以$A$和$B$是c.e.的。由@prop:tdeg-finite-injury，每个要求都被满足，故对每个$e$有$\chi_A \ne \varphi^B_e$和$\chi_B \ne \varphi^A_e$。于是$A \not\le_T B$且$B \not\le_T A$。若$A$可判定，则$A \le_T B$。若$K \le_T A$，则$B \le_T K \le_T A$，因为$B$是c.e.的。两者都不成立，所以$\mathbf{0} < \deg(A) < \mathbf{0}'$。
:::

## 一次运行

`FriedbergMuchnik`用`Opponents`中的四个程序代替$\varphi_0, \dots, \varphi_3$运行本构造，因此要求为$R_0, \dots, R_7$。@fig:tdeg-run显示$12$个阶段，@fig:tdeg-injury显示每个见证的存续过程。

- 阶段$1$和$2$：$R_0$获得见证$1$，$R_1$获得$2$，即最小的新数，因为新数至少为$1$。`Wait`在空神谕中找不到任何成员，因而不会停机。
- 阶段$3$和$4$：`Zero`立即停机，因此$R_2$将其见证$3$放入$A$，$R_3$将$4$放入$B$，使用量为$0$。
- 阶段$5$：`Wait`在$2$上以神谕$A = \{ 3 \}$询问$2$和$3$并停机。$R_1$将$2$放入$B$，设下限制$4$，并损伤$R_2$和$R_3$。数$3$和$4$留在$A$和$B$中。
- 阶段$6$：`Wait`在$1$上，经$B = \{ 2, 4 \}$运行，以使用量$3$停机。$R_0$将$1$放入$A$，低于限制$4$，并损伤$R_1$。
- 阶段$7$到$10$：$R_2$以见证$11$行动，$R_1$以$10$行动，使用量为$12$，再次损伤$R_2$；随后$R_2$以$21$行动，$R_3$以$27$行动。

`NextIn`输出一个数$y \ge x \ge 1$，从不输出$0$，所以$R_4$和$R_5$从不行动。它们的见证在集合之外，故它们被满足。`Loop`从不停机，所以$R_6$和$R_7$也从不行动。最后$A = \{ 1, 3, 11, 21 \}$且$B = \{ 2, 4, 10, 27 \}$。$R_1$被损伤一次，$R_2$两次，$R_3$一次。

::: figure fig:tdeg-run {fig=f5-tdeg-run width=1.0}
`FriedbergMuchnik`对`Opponents`运行$12$个阶段。每行是一个有行动的阶段：行动的要求、放入$A$或$B$的数，以及该次运行的使用量。最后一列列出它损伤的要求。
:::

::: figure fig:tdeg-injury {fig=f5-tdeg-injury width=1.0}
同一次运行的时间轴，每行对应$R_0, \dots, R_3$中的一个。条形表示见证被保持的时间，圆点标记行动，叉号标记损伤。结束时$R_2$保持的见证是它的第四个。
:::

::: check chk:tdeg-friedberg-muchnik
1. 在阶段$6$，`Wait`在$2$上的运行仍以新的$A = \{ 1, 3 \}$给出$0$。为什么$R_1$仍被重新初始化？
2. 为什么$R_i$的见证必须是新的，而不能是$A$之外的任意一个数？
3. 哪个要求永远不会受损？
:::
