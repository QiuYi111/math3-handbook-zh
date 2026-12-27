---
title: Lean 中的候选
---

候选的定义对项做量化，而$\forall X.A$的解释对所有候选做量化。在 Lean 中，项的集合是一个谓词`R : T → Prop`，对所有候选的量化是形如`∀ R : T → Prop, ...`的项。本节用 Lean 写出这些条件，并说明`Prop`（@sec:sysf-impredicative）的非直谓性在哪里支撑了证明。

下面的代码适用于任意项类型`T`，只要给定一步归约`Step`和谓词`Neutral`。SN 是归纳谓词：如果一个项的所有一步归约项都在 SN 中，那么这个项也在 SN 中；这正是@prop:girsn-sn-candidate中 CR3 证明的形式。候选是一个结构，每个条件对应一个字段。

```lean
namespace Girsn
universe u
variable {T : Type u} (Step : T → T → Prop) (Neutral : T → Prop)

inductive SN : T → Prop where
  | intro {m : T} : (∀ n, Step m n → SN n) → SN m

structure Candidate (R : T → Prop) : Prop where
  cr1 : ∀ m, R m → SN Step m
  cr2 : ∀ m n, R m → Step m n → R n
  cr3 : ∀ m, Neutral m → (∀ n, Step m n → R n) → R m

theorem sn_candidate : Candidate Step Neutral (SN Step) where
  cr1 := fun _ h => h
  cr2 := fun _ _ h hs => match h with | .intro k => k _ hs
  cr3 := fun _ _ k => .intro k
```

@prop:girsn-forall的交集是@def:girsn-interpretation中关于$\forall X.A$的子句；当把$X$读作`R`时，`F R`是$A$的解释：

```lean
def Inter (F : (T → Prop) → T → Prop) : T → Prop :=
  fun m => ∀ R, Candidate Step Neutral R → F R m

theorem inter_candidate (F : (T → Prop) → T → Prop)
    (hF : ∀ R, Candidate Step Neutral R → Candidate Step Neutral (F R)) :
    Candidate Step Neutral (Inter Step Neutral F) where
  cr1 := fun m h => (hF _ (sn_candidate Step Neutral)).cr1 m (h _ (sn_candidate Step Neutral))
  cr2 := fun m n h hs R hR => (hF R hR).cr2 m n (h R hR) hs
  cr3 := fun m hn k R hR => (hF R hR).cr3 m hn (fun n hs => k n hs R hR)
end Girsn
```

`cr1`的证明和@thm:girsn-candidates的证明一样，都用候选 SN：这个族必须有一个成员。该文件已在 Lean 4.36.0 中通过检查，`#print axioms Girsn.inter_candidate`报告它不依赖任何公理。

`Inter`的类型体现了非直谓性。`#check @Girsn.Inter`给出

```text
{T : Type u_1} → (T → T → Prop) → (T → Prop) → ((T → Prop) → T → Prop) → T → Prop
```

值`Inter Step Neutral F m`对所有`R : T → Prop`、类型`Type u`中的元素进行量化，它仍是一个`Prop`。因此，`Inter Step Neutral F`又是一个谓词`T → Prop`，它是`R`之一，而该谓词是量化对象，后续证明可以将其输入到`hF`。这是@thm:girsn-adequacy中情况${\forall}\mathrm{E}$的步骤，其中候选项$[\![C]\!]\rho$可能通过相同的交集构造。对于这类术语集合`Type`，相同的定义会使论域失效：

```lean
def InterT (F : (Nat → Type) → Nat → Type) (m : Nat) := ∀ R : Nat → Type, F R m
#check @InterT   -- ((Nat → Type) → Nat → Type) → Nat → Type 1
```

结果在`Type 1`中，所以`InterT F`不是那些`R : Nat → Type`中的一员，不能传回给`F`。一个具有层次化宇宙、且没有非直谓类型的直谓理论，无法以这种形式表述$\forall X.A$的解释。Lean 中@thm:girsn-girard的完整证明还要加入带德布鲁因索引的系统 F 项、替换引理，以及@thm:girsn-adequacy的归纳，并从@exr:girsn-lean-cr2开始。
