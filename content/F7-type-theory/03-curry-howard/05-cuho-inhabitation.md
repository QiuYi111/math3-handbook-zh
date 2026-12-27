---
title: 可居留性
---

本节对给定的类型，寻找一个闭合项，或者证明不存在这样的项。对于不含$\vee$的公式，遍历正规项即可回答该问题，而失败的搜索树则解释了为什么像皮尔斯定律这样的公式没有证明。

## 问题

如果存在闭合项$M$使$\vdash M : A$，就称类型$A$是*可居留的*，并称$M$是$A$的一个居留元。**居留问题**问的是：给定一个类型，它是否可居留。在对应关系下，它就是判定$\vdash_{\mathrm{i}} A$的问题，即直觉主义逻辑的可证性问题。

由@thm:cuho-normalization可知，若$A$有居民，则它有正常居民，因此搜索只需考察正常项。又由@thm:cuho-subformula可知，$A$的任一正常居民中出现的所有类型都是$A$的子公式，因此搜索只需考察$\operatorname{Sub}(A)$中有限多个公式。本节中，公式不含$\vee$；@sec:cuho-kripke处理所有公式。

## 目标与搜索

搜索基于目标进行。一个目标 $\Gamma \vdash A$ 是一个公式集合 $\Gamma$ 和一个公式 $A$，它要求在一个包含每个公式 $\Gamma$ 对应一个变量的上下文中，找到一个 $A$ 的项。只有公式集合有意义：同一个公式的两个变量可以在相同的位置被使用。

正常项的形状（@lem:cuho-normal-shape）说明了如何实现一个目标。若$A = B \to C$，项可取为$\lambda x{:}B.N$，目标变为$\Gamma, B \vdash C$。若$A = B \wedge C$，项可取为一对，并得到两个目标$\Gamma \vdash B$和$\Gamma \vdash C$。若$A$是变量或$\bot$，则项是脊$x\,E_1 \cdots E_k$，或是在$\bot$脊外加一个中止。头部$x$在$\Gamma$中的类型为$H$，消去$E_1, \dots, E_k$沿$H$中的一条*路径*进行。在蕴含$D \to D'$处，路径前往$D'$，并要求给出$D$的论据；在合取$D \wedge D'$处，路径通过$\operatorname{fst}$前往$D$，或通过$\operatorname{snd}$前往$D'$。路径必须止于$A$本身，或当$A$不是$\bot$时止于$\bot$。这些论据成为具有相同$\Gamma$的新目标。

当$A$是蕴含式或合取式时，说项可以“取为”$\lambda$或一对，这是一个断言，因为$B \to C$的正常项也可能是脊。下面的@thm:cuho-inhabitation-decidable的证明表明，这样做不会有任何损失。

::: algorithm alg:cuho-inhabit (寻找居民)
输入：一个不含$\vee$的公式$A$。输出：$A$的一个闭正常项，或答案“不存在”，以及搜索树。

1. 用空的目标列表（即其上方的目标列表）搜索目标$\vdash A$。搜索目标$\Gamma \vdash A$的步骤如下：
2. 如果目标在它上方的目标列表中，就失败。
3. 若$A = B \to C$，就用新变量$x$（对应$B$）搜索$\Gamma, B \vdash C$；若得到$N$，就返回$\lambda x{:}B.N$。
4. 若$A = B \wedge C$，就分别搜索$\Gamma \vdash B$和$\Gamma \vdash C$；若二者分别给出$N_1$和$N_2$，就返回$\langle N_1, N_2 \rangle$。
5. 若$A$是变量或$\bot$，就依次取$\Gamma$中的每个变量$x$（最新的优先），并取它类型中每条止于$A$的路径，或当$A \neq \bot$时止于$\bot$的路径。对每一对这样的变量和路径，搜索该路径诸论据的目标$\Gamma \vdash D$。若所有目标都给出项，就返回这个脊；若路径止于$\bot \neq A$，就在脊外加一个中止。
6. 若没有任何情形产生一个项，则失败。

在第3至第5步中，目标$\Gamma \vdash A$会被加入它所启动的搜索的上层目标列表。
:::

::: lean alg:cuho-inhabit
:::

```go file=examples/F7/cuho/inhabit.go region=cuho-inhabit
// Inhabit searches for a closed term of the type a, a formula built with →, ∧ and ⊥. It gives the term, or nil if
// there is none, and the search tree. A goal Γ ⊢ A → B becomes Γ, x : A ⊢ B, and Γ ⊢ A ∧ B becomes two goals. For
// a goal Γ ⊢ p with p a variable or ⊥, each y : H of Γ is tried with each way of eliminating H down to p, or down
// to ⊥ followed by abort, the latest y first, and the arguments become goals in the same Γ. A goal that is already
// on the path from the root fails.
func Inhabit(a *Prop) (*Term, *Node, error) {
    for _, b := range Subformulas(a) {
        if b.Kind == Or {
            return nil, nil, fmt.Errorf("the search is for formulas without ∨")
        }
    }
    onPath := map[string]bool{}
    var search func(g Context, a *Prop) (*Term, *Node)
    search = func(g Context, a *Prop) (*Term, *Node) {
        k := key(g, a)
        n := &Node{Goal: k}
        if onPath[k] {
            n.Note = "repeats a goal above: fail"
            return nil, n
        }
        onPath[k] = true
        defer delete(onPath, k)
        switch a.Kind {
        case Imp:
            x := fmt.Sprintf("x%d", len(g)+1)
            m, kid := search(g.extend(x, a.A), a.B)
            n.Kids = []*Node{kid}
            if m == nil {
                n.Note = "λ" + x + ": fail"
                return nil, n
            }
            n.Note = "λ" + x
            return La(x, a.A, m), n
        case And:
            m1, k1 := search(g, a.A)
            n.Kids = []*Node{k1}
            if m1 == nil {
                n.Note = "pair: fail"
                return nil, n
            }
            m2, k2 := search(g, a.B)
            n.Kids = append(n.Kids, k2)
            if m2 == nil {
                n.Note = "pair: fail"
                return nil, n
            }
            n.Note = "pair"
            return &Term{Kind: Pair, M: m1, N: m2}, n
        }
        var tried []string
        for i := len(g) - 1; i >= 0; i-- {
            b := g[i]
            for _, q := range paths(b.Type) {
                abort := false
                switch {
                case Equal(q.target, a):
                case q.target.Kind == Bot && a.Kind != Bot:
                    abort = true
                default:
                    continue
                }
                m := Va(b.Name)
                ok := true
                for _, s := range q.steps {
                    switch s.kind {
                    case "fst":
                        m = &Term{Kind: Fst, M: m}
                    case "snd":
                        m = &Term{Kind: Snd, M: m}
                    default:
                        arg, kid := search(g, s.arg)
                        n.Kids = append(n.Kids, kid)
                        if arg == nil {
                            ok = false
                        } else {
                            m = Ap(m, arg)
                        }
                    }
                    if !ok {
                        break
                    }
                }
                if abort {
                    m = &Term{Kind: Abort, T: a, M: m}
                }
                tried = append(tried, b.Name)
                if ok {
                    n.Note = "try " + strings.Join(tried, ", then ") + ": " + m.String()
                    return m, n
                }
            }
        }
        if len(tried) == 0 {
            n.Note = "no hypothesis ends in " + a.String() + ": fail"
        } else {
            n.Note = "try " + strings.Join(tried, ", then ") + ": fail"
        }
        return nil, n
    }
    m, root := search(nil, a)
    return m, root, nil
}
```

`ExampleInhabit`打印演绎推理的搜索树，包含每个节点的目标及其注释：

```text
⊢ (p → q) → (q → r) → p → r   λx1
  p → q ⊢ (q → r) → p → r   λx2
    p → q, q → r ⊢ p → r   λx3
      p, p → q, q → r ⊢ r   try x2: x2 (x1 x3)
        p, p → q, q → r ⊢ q   try x1: x1 x3
          p, p → q, q → r ⊢ p   try x3: x3
term: λx1:p → q.λx2:q → r.λx3:p.x2 (x1 x3)
```

前三个步骤引入$\lambda$，直到目标成为变量$r$。然后，唯一以$r$结尾的公式是$q \to r$，因此项是$x_2$作用于$q$的一个论据；同样的推理给出$q$的$x_1 x_3$。这正是@fig:cuho-opening中所画的项。

## 皮尔士定律

F2 用三值真值表证明了皮尔士定律$((p \to q) \to p) \to p$没有直觉主义推导（@prop:psc-peirce-not-intuitionistic）。搜索树说明了原因：

```text
⊢ ((p → q) → p) → p   λx1: fail
  (p → q) → p ⊢ p   try x1: fail
    (p → q) → p ⊢ p → q   λx2: fail
      (p → q) → p, p ⊢ q   no hypothesis ends in q: fail
```

@fig:cuho-search在三段论树旁边画了这棵树。

::: figure fig:cuho-search {fig=f7-cuho-search width=1.0}
@alg:cuho-inhabit的两棵搜索树，根节点在顶部。每个节点是一个目标$\Gamma \vdash A$，每条边标注搜索所执行的操作：蕴含目标是$\lambda$，或脊的头部变量。左图：三段论$(p \to q) \to (q \to r) \to p \to r$，每个目标都得到满足，项$\lambda x_1.\lambda x_2.\lambda x_3.x_2(x_1 x_3)$可以从边上读出。右图：皮尔士定律$((p \to q) \to p) \to p$，叶目标$(p \to q) \to p, p \vdash q$失败，因为没有假设以$q$结尾，失败结果于是回传到根节点。
:::

::: proposition prop:cuho-peirce (皮尔士定律没有居民)
类型$((p \to q) \to p) \to p$没有闭合项。所以$\nvdash_{\mathrm{i}} ((p \to q) \to p) \to p$。
:::

::: proof
假设它有闭项。由@thm:cuho-normalization可知，它有闭正常项$N$；由@lem:cuho-normal-shape可知，$N$是引入式，因为闭项不是脊、中止或情况式。因此$N = \lambda x{:}(p \to q) \to p.N_1$且$x : (p \to q) \to p \vdash N_1 : p$。项$N_1$不是引入式，因为$p$是变量；它也不是情况式，因为没有$\vee$。在此语境中，脊的头部是$x$，其类型是$(p \to q) \to p$或$p$；这两个都不以$\bot$结尾，所以$N_1$不是中止，且$N_1 = x\,M$且$x : (p \to q) \to p \vdash M : p \to q$。在此语境中，脊没有类型$p \to q$；$M$也不是中止，因为没有脊类型以$\bot$结尾；它也不是情况式，因为没有$\vee$。因此$M$是引入式，$M = \lambda y{:}p.M_1$且$x : (p \to q) \to p, y : p \vdash M_1 : q$。现在$M_1$不是引入式，因为$q$是变量。它也不是脊或脊的中止。头部为$x$和$y$的脊的类型是$(p \to q) \to p$、$p$和$p$，其中没有一个等于$q$或$\bot$。这是矛盾。
:::

::: lean prop:cuho-peirce
:::

## 可判定性

::: theorem thm:cuho-inhabitation-decidable (居民存在问题是可判定的) {lean="none: the proof that the search stops and is complete needs the subformula property and a long count of the goals"}
对每个不含$\vee$的公式$A$，@alg:cuho-inhabit都会停止；并且，当且仅当$A$有居民时，它返回$A$的闭项。因此，直觉主义命题逻辑中不含$\vee$的公式的可证性是可判定的。
:::

::: proof
搜索会停止。树中每个目标$\Gamma \vdash B$中的$B$以及$\Gamma$的公式都属于$\operatorname{Sub}(A)$。根节点满足这一点，而第3至第5步只从$B$的部分和$\Gamma$的公式生成目标。沿一条分支，集合$\Gamma$只增不减，因为第3步添加一个公式，而第4、5步保持$\Gamma$不变。因此它最多改变$s$次，其中$s$是$\operatorname{Sub}(A)$中公式的个数。在$\Gamma$保持不变期间，分支上的目标由第2步来区分，所以最多有$s$个。因此每条分支最多有$s(s + 1)$个节点，且每个节点只有有限多个子节点。所以树是有限的。

搜索是可靠的：每一步都按类型规则返回目标的一个项，因此它返回的项是$A$的闭项。

搜索是完备的。把目标的*搜索树*定义为满足第3至第5步、在每个节点都成功（不做第2步的检验）的有限目标树。我们证明三件事。

(a) 若$\Gamma \vdash N : B$且$N$是正常的，则目标$\Gamma \vdash B$有搜索树。难点在于：一个蕴含式或合取式的正常项可能是脊，而第5步只为变量和$\bot$生成脊。我们先证明一个命题：若$\Gamma$中的一个公式$H$有一条通向$B$的路径，且该路径的各论据目标都有搜索树，则$\Gamma \vdash B$有搜索树。此外，若该路径止于$\bot$，则对每个$C$，$\Gamma \vdash C$也有搜索树。证明是对$B$或对$C$作归纳。若$B$是变量或$\bot$，第5步使用这条路径。若$B = D \to D'$，第3步给出目标$\Gamma, D \vdash D'$。路径加上$D$的一个论据，就从$H$通到$D'$。对新论据的目标$\Gamma, D \vdash D$，应用关于更短的公式$D$的命题（取从$D$出发的空路径），可知它有搜索树。旧的论据目标保持原来的树，只是在每个语境中加上$D$。再对该公式$D'$应用命题，就得到一棵树。若$B = D \wedge D'$，第4步以及加上$\operatorname{fst}$和$\operatorname{snd}$的路径以同样的方式给出结果；$C$的情形也相同。有了这个命题，(a) 可由对$N$的归纳推出，这里用到@lem:cuho-normal-shape的不含情况式的形式。

(b) 若一个目标有搜索树，则它有一个在每条分支上目标都不重复的搜索树。若目标$G$既出现在节点$u$，又出现在$u$下方的节点$v$，就用$v$处的子树替换$u$处的子树。由于搜索树只依赖于目标，这样得到的就是取代$u$处、以$G$为根的目标的一棵搜索树，并且节点数更少。重复此操作，直到没有目标重复。

(c) 假设目标$G$有一棵搜索树，其中每条分支上目标都不重复，并且没有目标出现在列表$L$中。那么，在$L$已在列表中的情况下对$G$进行搜索，会返回一个项。证明是对树的高度作归纳。树的根使用第3至第5步中的某个情形及某些子目标，每个子目标都有一棵子树，对这棵树来说，把$L$换成加上$G$后的列表，仍有同样的性质。搜索按某种顺序尝试这些情形。若它进行到树所用的情形，它就会用同一个列表搜索同样的子目标，由归纳假设它们都返回项。因此搜索会在该情形或更早的某个情形返回一个项。

若$A$有居民，则由@thm:cuho-normalization它有闭正常项，由 (a) 目标$\vdash A$有搜索树，由 (b) 又有一个不重复目标的搜索树。由 (c) 取空列表，搜索返回一个项。
:::

分支很短，但树可能很宽：一个节点可以尝试许多变量和路径，每个都带有一棵子树，而搜索的时间可能随$A$指数增长。Statman 证明了：除非复杂性理论中一个著名的未解问题有出人意料的答案，否则没有方法能做得比这好得多。

::: theorem thm:cuho-statman (斯坦曼) {lean="none: the proof of PSPACE-hardness needs a reduction from quantified Boolean formulas and a model of PSPACE, which Mathlib does not have"}
仅含$\to$的简单类型λ演算的可居留性问题，以及直觉主义命题逻辑蕴含片段的可证性问题，都是PSPACE完全问题[@statman1979]。
:::

PSPACE 是这样一类问题：机器所需的内存量受输入规模的多项式约束。如果 @alg:cuho-inhabit 的搜索只保留当前分支（最多包含 $s(s + 1)$ 个目标），并在搜索完每个子树后将其丢弃，那么该搜索就属于这一类。我们不证明下界；@exr:cuho-statman1979 给出了一个更简单的归约。

::: check chk:cuho-inhabitation
1. 手动运行$(p \to q \to r) \to q \to p \to r$的搜索，并给出所得项。
2. 哪些公式是$p \wedge (q \to r)$中各条路径的终点？每条路径需要哪些参数？
3. 为何在皮尔士定律的树中，目标$(p \to q) \to p, p \vdash q$会失败？
:::
