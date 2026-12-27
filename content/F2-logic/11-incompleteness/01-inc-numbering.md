---
title: 哥德尔编号
---

$\mathcal{L}_A$的公式是有限个符号组成的串，推导是公式组成的有限树。为了让算术能谈论它们，我们给每个公式或推导配一个数，并能从数读回原物。任何具有这一性质的编码都可以。我们用质数幂编码，因为F1证明了质因数分解是唯一的（@thm:fundamental-theorem-arithmetic）。

## 序列的编码

设$p_1 = 2$，$p_2 = 3$，$p_3 = 5$；一般地，设$p_i$为第$i$个质数。

::: definition def:inc-godel-number (哥德尔数)
1. 有限数列$(a_1, \dots, a_k)$的*编码*是
$$ \langle a_1, \dots, a_k \rangle = p_1^{a_1 + 1} \, p_2^{a_2 + 1} \cdots p_k^{a_k + 1} , $$
空序列的编码是$\langle \rangle = 1$。
2. $\mathcal{L}_A$的正式字符串中，每个符号$s$取到下表中的数字$\# s$。变量$v_i$取$\# v_i = 17 + i$。
3. 符号串$s_1 s_2 \cdots s_k$的**哥德尔数**是$\ulcorner s_1 \cdots s_k \urcorner = \langle \# s_1, \dots, \# s_k \rangle$。特别地，每个项和每个公式都有哥德尔数。
:::

::: lean def:inc-godel-number
:::

| 符号 | 数字 | 符号 | 数字 | 符号 | 数字 |
|---|---|---|---|---|---|
| $\bot$ | $1$ | $\forall$ | $7$ | $0$ | $12$ |
| $\neg$ | $2$ | $\exists$ | $8$ | $S$ | $13$ |
| $\wedge$ | $3$ | $=$ | $9$ | $+$ | $14$ |
| $\vee$ | $4$ | $($ | $10$ | $\cdot$ | $15$ |
| $\to$ | $5$ | $)$ | $11$ | $<$ | $16$ |
| $\leftrightarrow$ | $6$ | | | $v_i$ | $17 + i$ |

给符号、进而通过符号给公式分配数字，叫做**哥德尔编号**。指数取$a_i + 1$而不取$a_i$，这样即使某项是$0$，它的质数仍然留在编码里。于是可以从编码读出数列的长度。

::: example ex:inc-codes (一些哥德尔数)
1. 公式$\bot$的数是$\langle 1 \rangle = 2^2 = 4$，而$\neg \bot$的数是$\langle 2, 1 \rangle = 2^3 \cdot 3^2 = 72$。
2. 公式$0 = 0$的正式字符串是$= 0 \, 0$。它的数是$\langle 9, 12, 12 \rangle = 2^{10} \cdot 3^{13} \cdot 5^{13} = 1\,992\,903\,750\,000\,000\,000$。
3. 用$x$表示$v_0$。公式$\neg (S(x) = 0)$的正式字符串是$\neg = S v_0 \, 0$，所以它的数是$\langle 2, 9, 13, 17, 12 \rangle = 2^3 \cdot 3^{10} \cdot 5^{14} \cdot 7^{18} \cdot 11^{13}$，一个有$45$位的数。@fig:inc-coding显示了计算过程。
:::

::: figure fig:inc-coding {fig=f2-inc-coding width=0.95}
公式$\neg (S(x) = 0)$的哥德尔数。正式字符串有五个符号。每个符号在数字表中查出其数，第$i$个数$a_i$成为第$i$个质数的指数$a_i + 1$，乘积就是哥德尔数。
:::

这些数很大，但大小无关紧要。除了小例子，我们从不用手去算它们。重要的是，它们决定了所编码的内容。

::: proposition prop:inc-coding-injective (编码是单射)
1. 若$\langle a_1, \dots, a_k \rangle = \langle b_1, \dots, b_m \rangle$，则$k = m$，并且对每个$i$都有$a_i = b_i$。
2. 数$n$是某个序列的编码，当且仅当$n \geq 1$且$p_1, \dots, p_k$中的每个质数都整除$n$，其中$p_k$是整除$n$的最大质数。
3. 不同的串有不同的哥德尔数。特别地，不同的公式有不同的哥德尔数。
:::

::: proof
1. 素数$p_i$在$i \leq k$时整除$\langle a_1, \dots, a_k \rangle$恰好$a_i + 1$次，在$i > k$时完全不整除。由唯一分解可知，两个编码所含的素数和指数都相同。所以，整除编码的素数个数$k$等于$m$，并且$a_i + 1 = b_i + 1$。
2. 一个编码具有所述形式，且$p_1, \dots, p_k$能整除它。反之，若$n$具有这种形式，令$e_i \geq 1$为$p_i$整除$n$的次数，则$n = \langle e_1 - 1, \dots, e_k - 1 \rangle$。当$n = 1$时素数表为空，而$n$是空序列的编码。
3. 表中不同符号的数不同。根据第1部分，哥德尔数相同的两个串，其符号数字序列相同，所以它们是同一个串。公式都是串（@def:fol-formula）。
:::

::: lean prop:inc-coding-injective
:::

第2部分给出了做法：依次用$2, 3, 5, \dots$除$n$，数每个质数整除几次，直到商为$1$。数$100 = 2^2 \cdot 5^2$不是编码，因为$5$整除它而$3$不整除它。数$108 = 2^2 \cdot 3^3$编码数列$(1, 2)$，即串$\bot \neg$。这个串不是公式，所以$108$不是公式的哥德尔数。

## 编码与解码

包 examples/F2/godel 对第5章中 examples/F2/fol 包的公式进行编码。它用$v_0, \dots, v_4$表示$x, y, z, u, w$，其余变量用 v5、v6 等表示。

::: algorithm alg:inc-encode (一个公式的哥德尔数)
输入：$\mathcal{L}_A$的公式$\varphi$。输出：$\ulcorner \varphi \urcorner$。

1. 把$\varphi$写成它的正式字符串：项和原子公式用波兰表示法，只有二元连接词外加括号
2. 把每个符号$s$换成它的数$\# s$，得到$a_1, \dots, a_k$
3. 返回$p_1^{a_1 + 1} \cdots p_k^{a_k + 1}$，用任意大小的数计算
:::

```go file=examples/F2/godel/godel.go region=encode

// Encode is the Gödel number of f: the code of the sequence of the codes of the symbols of its official string.
func Encode(f *fol.Formula) (*big.Int, error) {
    syms, err := Symbols(f)
    if err != nil {
        return nil, err
    }
    codes := make([]int64, len(syms))
    for i, s := range syms {
        if c, ok := Code[s]; ok {
            codes[i] = c
        } else {
            v, _ := strconv.ParseInt(s[1:], 10, 64) // s is v0, v1, ...
            codes[i] = VarBase + v
        }
    }
    return Seq(codes), nil
}
```

::: algorithm alg:inc-decode (数对应的公式)
输入：一个数$n$。输出：满足$\ulcorner \varphi \urcorner = n$的公式$\varphi$，或回答不存在。

1. 按@prop:inc-coding-injective的第2部分，依次用$p_1, p_2, \dots$除$n$；若$n$不是编码，就以“无”停止
2. 把指数$e_1, \dots, e_k$换成数是$e_1 - 1, \dots, e_k - 1$的符号；若某个数没有对应的符号，就以“无”停止
3. 从左到右从串中读出一个公式，第一个符号确定形式，如同@prop:fol-formula-readability的证明所示；若读取失败或有符号剩余，就以“无”停止
:::

第三步无需回头。以$=$或$<$开头的公式后接两个项，而以$\neg$开头的公式后接一个公式。量词后接一个变量和一个公式，而$($后接一个公式、一个联结词、一个公式和$)$。以$S$开头的项后接一个项，而$+$或$\cdot$后接两个项。这份列表为读者提供了相关信息。

```go file=examples/F2/godel/godel.go region=decode

// term reads a term in Polish form: a variable, 0, S t, + t u or · t u.
func (r *reader) term() (*fol.Term, error) {
    s, isVar, err := r.next()
    if err != nil {
        return nil, err
    }
    n, ok := Lang.Funcs[s]
    if isVar {
        return fol.V(s), nil
    } else if !ok {
        return nil, fmt.Errorf("godel: a term cannot start with %s", s)
    }
    args := make([]*fol.Term, n)
    for i := range args {
        if args[i], err = r.term(); err != nil {
            return nil, err
        }
    }
    return fol.F(s, args...), nil
}

// formula reads a formula: ⊥, = t u, < t u, ¬φ, (φ ∘ ψ), ∀v φ or ∃v φ. The first symbol fixes the form, so the
// reader never goes back.
func (r *reader) formula() (*fol.Formula, error) {
    s, isVar, err := r.next()
    if err != nil {
        return nil, err
    }
    switch {
    case isVar:
        return nil, fmt.Errorf("godel: a formula cannot start with the variable %s", s)
    case s == "⊥":
        return fol.Falsum(), nil
    case s == "=" || s == "<":
        t, err := r.term()
        if err != nil {
            return nil, err
        }
        u, err := r.term()
        if err != nil {
            return nil, err
        }
        if s == "=" {
            return fol.Equals(t, u), nil
        }
        return fol.R("<", t, u), nil
    case s == "¬":
        a, err := r.formula()
        if err != nil {
            return nil, err
        }
        return fol.Neg(a), nil
    case s == "∀" || s == "∃":
        x, isVar, err := r.next()
        if err != nil || !isVar {
            return nil, fmt.Errorf("godel: a quantifier must be followed by a variable")
        }
        a, err := r.formula()
        if err != nil {
            return nil, err
        }
        if s == "∀" {
            return fol.Forall(x, a), nil
        }
        return fol.Exists(x, a), nil
    case s == "(":
        a, err := r.formula()
        if err != nil {
            return nil, err
        }
        c, _, err := r.next()
        k, ok := map[string]fol.Kind{"∧": fol.And, "∨": fol.Or, "→": fol.Imp, "↔": fol.Iff}[c]
        if err != nil || !ok {
            return nil, fmt.Errorf("godel: a binary connective is missing")
        }
        b, err := r.formula()
        if err != nil {
            return nil, err
        }
        if c, _, err := r.next(); err != nil || c != ")" {
            return nil, fmt.Errorf("godel: a closing parenthesis is missing")
        }
        return fol.Binary(k, a, b), nil
    }
    return nil, fmt.Errorf("godel: a formula cannot start with %s", s)
}
```

测试会解码第5章中每个算术公式的编号，以及$\mathsf{Q}$中每条公理的编号，并核对这些编号解码后得到的正是该公式。测试还会核对@ex:inc-codes的编号，并确认$100$和$108$会被拒绝。

## 导出的编码

一个导出是一棵树。它的根节点带结论，叶节点带假设，其余每个节点都是某条规则的一步应用。将第3章和第6章中的规则按固定顺序编号为$1, 2, \dots, r$，并给假设叶节点编号$0$。导出$D$的编码按树递归定义：

- 若$D$是标签为$n$的假设$\varphi$，则$\ulcorner D \urcorner = \langle 0, n, \ulcorner \varphi \urcorner \rangle$；
- 若$D$以编号为$j$的规则的一步结束，该步的标签为$n$（当该规则不释放任何假设时为$n = 0$），结论为$\varphi$，前提为$D_1, \dots, D_m$，则$\ulcorner D \urcorner = \langle j, n, \ulcorner \varphi \urcorner, \ulcorner D_1 \urcorner, \dots, \ulcorner D_m \urcorner \rangle$。

所以导出的编码是编码的编码。由@prop:inc-coding-injective的第1部分及对树的归纳可知，编码决定导出。编码的每一项都小于该编码本身，所以前提的编码都小于$\ulcorner D \urcorner$。

::: proposition prop:inc-derivation-check (用数字检验导出)
设$T$是$\mathcal{L}_A$的一组句子，使得有一个程序能对每个数判断它是否为$T$中某个句子的哥德尔数。那么有一个程序能对每一对数$(n, m)$判断$n$是否为某个导出的编码，该导出的结论的哥德尔数为$m$，且其开放假设都属于$T$。该程序的每个循环只遍历一个界限以内的数，这个界限在循环开始前由$n$和$m$算出。
:::

::: proof
该程序按@alg:inc-decode中的方法把$n$分解因数，用不超过$n$的素数做试除。它读取出规则编号、标签和结论编号，并解码结论。它用同样的方法递归处理前提项，这些项都小于$n$。若每一步都成功，就得到了这棵树。它再对树运行第6章的检查器（@alg:fnd-eigenvariable），该检查器访问每个节点的次数有上界。最后，它用$T$的程序检验每个开放假设，并把结论的编号与$m$比较。本描述中的每次搜索都只遍历小于$n$或小于$m$的数，或者遍历树的节点，而节点数少于$n$。
:::

命题的最后一句在@sec:inc-representable中很重要。所有循环的界限都事先固定的程序不会一直运行下去。要让该命题按原文成立，$T$的程序也必须具有这一性质。当$T = \mathsf{Q}$时，检验只需与八个数比较。当$T = \mathsf{PA}$时，还要检验一个句子是否为归纳公理$\mathrm{I}_\varphi$，这是对字符串形状的检查。

::: check chk:inc-numbering
1. 计算$\neg \neg \bot$和$0 < 0$的哥德尔数，将其写成素数幂的乘积。
2. $2^3 \cdot 3^2 \cdot 7^2$是某个序列的编码吗？$2 \cdot 3 \cdot 5$呢？
3. 为什么@prop:inc-derivation-check需要一个判定是否属于$T$的程序，而不只是一个列举$T$的程序？
:::
