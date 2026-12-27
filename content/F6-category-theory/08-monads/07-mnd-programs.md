---
title: 程序中的单子
---

Moggi 认识到，单子的 Kleisli 范畴是带有副作用的程序模型@moggi1991。一个接收$X$中的输入，并可能失败、做出选择或改变状态的程序，是一个态射$X \to T(Y)$。将一个程序接在另一个程序之后运行，就是 Kleisli 复合。Wadler 将这一思想发展为一种函数式编程风格@wadler1995。

## 程序作为Kleisli态射

将 Kleisli morphism $k \colon X \to T(Y)$ 写成一个程序，将元素 $m \in T(X)$ 写成产生值于 $X$ 的计算。编程语言使用称为 bind 的操作，记作 $m \gg\!= k$：
$$ m \gg\!= k = \mu_Y(T(k)(m)) , \qquad \mathrm{return} = \eta . $$
所以$g \circ_T f$将$x$映射到$f(x) \gg\!= g$。克莱斯利范畴的法则变为三条关于bind的规则：
$$ \mathrm{return}(a) \gg\!= k = k(a) , \qquad m \gg\!= \mathrm{return} = m , \qquad (m \gg\!= k) \gg\!= h = m \gg\!= (x \mapsto k(x) \gg\!= h) . $$
这种风格的程序从未提及$\mu$。相反，bind 和 return 决定了单调：$T(f)(m) = m \gg\!= (\eta \circ f)$和$\mu_X(M) = M \gg\!= 1_{T(X)}$。以下是三个实例。

1. *也许吧。* 一个在$0$处失败的除法是映射$\mathbb{N} \times \mathbb{N} \to \mathbb{N} + 1$。绑定在首次失败时停止。这在程序语言中称为@prop:mnd-maybe-partial。
2. *列表。* 一个返回所有答案的程序是一个映射 $X \to Y^\ast$。Bind 将每个答案代入下一个程序并连接结果。
3. *状态。* 固定一个状态集合$S$。读取和修改状态的程序是一个映射$X \to (Y \times S)^S$。下一部分将描述这个单子。

## 状态 Monad

由@prop:adj-exponential可知，$- \times S$是$(-)^S$在$\mathsf{Set}$上的左伴随。由@thm:mnd-from-adjunction可知，$T(X) = (X \times S)^S$是一个单子。单位将$x$映射到保持状态的函数$s \mapsto (x, s)$。余单位在状态上求值，因此$\mu_X$将$p \colon S \to T(X) \times S$映射到函数$s \mapsto p_1(s)(p_2(s))$：先运行$p$，再在新状态上运行它返回的程序。包`monad`用 Go 函数实现了这个单子。

```go file=examples/F6/monad/monad.go region=state
// State is a program that reads a state of type S and returns a value of
// type A and a new state.
type State[S, A any] func(S) (A, S)

// Return is the unit: it returns a and keeps the state.
func Return[S, A any](a A) State[S, A] {
    return func(s S) (A, S) { return a, s }
}

// Bind runs p, then runs k on its value: the Kleisli composite.
func Bind[S, A, B any](p State[S, A], k func(A) State[S, B]) State[S, B] {
    return func(s S) (B, S) {
        a, s1 := p(s)
        return k(a)(s1)
    }
}

// Tick returns the counter and adds one to it.
func Tick() State[int, int] {
    return func(n int) (int, int) { return n, n + 1 }
}
```

函数`Label`用`Tick`对列表的成员进行编号。从状态$5$出发，它将列表$[a, b, c]$标记为$[5{:}a, 6{:}b, 7{:}c]$，并保持状态为$8$。测试验证这一点，并检查从$0$出发的两个标记返回$1$且状态为$2$。

编程中还有三种单子。针对幺半群$M$的写入器单子$M \times -$是@def:mnd-monad之后的第三个实例，用于收集日志。读取器单子$X \mapsto X^R$将一个固定的环境$r \in R$传递给每个程序。延续单子$X \mapsto R^{(R^X)}$源自$R^{(-)} \colon \mathsf{Set} \to \mathsf{Set}^{\mathrm{op}}$与其对偶之间的伴随关系。

## Lean 中的单子 {#sec:mnd-link-f4 link=F4}

本节将本章与F4联系起来，其余部分并不依赖于此内容。在Lean中，`Monad`是一个类型类（F4，@def:cls-type-class），用于函数`m : Type → Type`。它具有`pure`，即$\eta$，以及`bind`，写作`>>=`。`do`记法是一种表示链式绑定的方式：每行`let x ← e`都将`e`绑定到该块的其余部分。`Option`是maybe单子。`List`是列表单子，其`Monad`实例位于Mathlib的`Mathlib.Data.List.Monad`中。

```lean
def safeDiv (a b : Nat) : Option Nat :=
  if b = 0 then none else some (a / b)

def twoSteps (a b c : Nat) : Option Nat := do
  let x ← safeDiv a b
  let y ← safeDiv x c
  pure (x + y)

example : twoSteps 100 5 2 = some 30 := rfl
example : twoSteps 100 0 2 = none := rfl
example : ([1, 2] >>= fun x => [x, 10 * x]) = [1, 10, 2, 20] := rfl
```

状态单子是`StateM S`，用`get`和`set`读取和写入状态。Go 包中的标记程序变为如下内容。

```lean
def tick : StateM Nat Nat := do
  let n ← get
  set (n + 1)
  pure n

def label : List String → StateM Nat (List (Nat × String))
  | [] => pure []
  | x :: xs => do
    let n ← tick
    let rest ← label xs
    pure ((n, x) :: rest)

example : (label ["a", "b", "c"]).run' 5 = [(5, "a"), (6, "b"), (7, "c")] := rfl
```

类`Monad`不包含定律。类`LawfulMonad`加入了这些定律，三条绑定规则就是定理`pure_bind`、`bind_pure`和`bind_assoc`。`Option`和`List`的实例通过实例搜索找到，其中第二个实例在`import Mathlib.Data.List.Monad`之后。Kleisli 复合是运算符`>=>`。

```lean
example {m : Type → Type} [Monad m] [LawfulMonad m] {α β γ : Type}
    (x : m α) (f : α → m β) (g : β → m γ) :
    (x >>= f >>= g) = (x >>= fun a => f a >>= g) :=
  bind_assoc x f g

example : (safeDiv 100 >=> fun x => safeDiv x 2) 5 = some 10 := rfl
```

一个Lean `Monad`是类型范畴上的一个绑定形式的单子。Mathlib将其转化为意义为@def:mnd-monad的单子，并通过`CategoryTheory.ofTypeMonad`，`kleisliCatEquivKleisli`将两个Kleisli范畴关联起来。

::: check chk:mnd-programs
1. 用 bind 和 return 表示列表 monad 的 $T(f)$，并在 $f(x) = x + 1$ 上对 $[1, 2]$ 计算它。
2. 对于带有$S = \mathbb{N}$的状态单子，$\mathrm{Tick} \gg\!= (n \mapsto \mathrm{Tick})$从状态$3$返回什么，新的状态是什么？
3. 在 Lean 的`Option`单子中计算`twoSteps 7 2 0`。
:::
