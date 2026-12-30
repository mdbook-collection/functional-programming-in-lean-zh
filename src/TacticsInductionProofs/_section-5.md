## 其他数据类型的归纳 {#induction-other-types}

数学归纳通过为 `Nat.zero` 提供基本情况和为 `Nat.succ` 提供归纳步骤来证明自然数的命题。 归纳原则对于其他数据类型也是有效的。 没有递归参数的构造函数形成基本情况，而具有递归参数的构造函数形成归纳步骤。 进行归纳证明的能力是它们被称为 *归纳* 数据类型的原因。

这方面的一个例子是对二叉树的归纳。 对二叉树进行归纳是一种证明技术，通过两个步骤证明一个命题对 *所有* 二叉树成立：

1. 证明该命题对  成立。这称为基本情况。
2. 在假设该命题对某些任意选择的树  和  成立的前提下，证明它对  成立，其中  是任意选择的新数据点。这称为 *归纳步骤*。假设该命题对  和  成立的假设称为 *归纳假设*。

`BinTree.count` 计算树中分支的数量：

```lean
def BinTree.count : BinTree α → Nat
  | .leaf => 0
  | .branch l _ r =>
    1 + l.count + r.count
```

镜像树不会改变树中的分支数量。 可以通过对树进行归纳证明这一点。 第一步是声明定理并调用 `induction`：

```lean
theorem BinTree.mirror_count (t : BinTree α) :
    t.mirror.count = t.count := by
  induction t with
  | leaf => skip
  | branch l x r ihl ihr => skip
```

基本情况表明，计算镜像叶子的数量与计算叶子相同：

> **Lean Error**
>
> ```text
> unsolved goals
> case leaf
> α : Type
> ⊢ leaf.mirror.count = leaf.count
> ```

归纳步骤允许假设镜像左右子树不会影响其分支计数，并要求证明镜像具有这些子树的分支也保留整体分支计数：

> **Lean Error**
>
> ```text
> unsolved goals
> case branch
> α : Type
> l : BinTree α
> x : α
> r : BinTree α
> ihl : l.mirror.count = l.count
> ihr : r.mirror.count = r.count
> ⊢ (l.branch x r).mirror.count = (l.branch x r).count
> ```

基本情况成立，因为镜像 `leaf` 结果为`leaf` ，因此左右两边定义上相等。 这可以通过使用带有展开 `BinTree.mirror` 指令的 `simp` 表达：

```lean
theorem BinTree.mirror_count (t : BinTree α) :
    t.mirror.count = t.count := by
  induction t with
  | leaf => simp [BinTree.mirror]
  | branch l x r ihl ihr => skip
```

在归纳步骤中，目标中没有任何东西与归纳假设立即匹配。 使用 `BinTree.count` 和 `BinTree.mirror` 的定义简化显示了关系：

```lean
theorem BinTree.mirror_count (t : BinTree α) :
    t.mirror.count = t.count := by
  induction t with
  | leaf => simp [BinTree.mirror]
  | branch l x r ihl ihr =>
    simp [BinTree.mirror, BinTree.count]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case branch
> α : Type
> l : BinTree α
> x : α
> r : BinTree α
> ihl : l.mirror.count = l.count
> ihr : r.mirror.count = r.count
> ⊢ 1 + r.mirror.count + l.mirror.count = 1 + l.count + r.count
> ```

可以使用两个归纳假设重写目标的左侧，使其与右侧几乎相同：

```lean
theorem BinTree.mirror_count (t : BinTree α) :
    t.mirror.count = t.count := by
  induction t with
  | leaf => simp [BinTree.mirror]
  | branch l x r ihl ihr =>
    simp [BinTree.mirror, BinTree.count]
    rw [ihl, ihr]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case branch
> α : Type
> l : BinTree α
> x : α
> r : BinTree α
> ihl : l.mirror.count = l.count
> ihr : r.mirror.count = r.count
> ⊢ 1 + r.count + l.count = 1 + l.count + r.count
> ```

`simp` 策略在传递 `+arith` 选项时可以使用额外的算术等式。 这足以证明此目标，从而得到：

```lean
theorem BinTree.mirror_count (t : BinTree α) :
    t.mirror.count = t.count := by
  induction t with
  | leaf => simp [BinTree.mirror]
  | branch l x r ihl ihr =>
    simp [BinTree.mirror, BinTree.count]
    rw [ihl, ihr]
    simp +arith
```

除了要展开的定义外，简化器还可以传递等式证明的名称以在简化证明目标时用作重写。 `BinTree.mirror_count` 还可以这样写：

```lean
theorem BinTree.mirror_count (t : BinTree α) :
    t.mirror.count = t.count := by
  induction t with
  | leaf => simp [BinTree.mirror]
  | branch l x r ihl ihr =>
    simp +arith [BinTree.mirror, BinTree.count, ihl, ihr]
```

随着证明变得更加复杂，手动列出假设会变得繁琐。 此外，手动编写假设名称可能会使重复使用证明步骤来处理多个子目标变得更加困难。 `simp` 或 `simp +arith` 的参数 `*` 指示它们在简化或解决目标时使用 *所有* 假设。 换句话说，证明也可以这样写：

```lean
theorem BinTree.mirror_count (t : BinTree α) :
    t.mirror.count = t.count := by
  induction t with
  | leaf => simp [BinTree.mirror]
  | branch l x r ihl ihr =>
    simp +arith [BinTree.mirror, BinTree.count, *]
```

因为两个分支都在使用简化器，证明可以简化为：

```lean
theorem BinTree.mirror_count (t : BinTree α) :
    t.mirror.count = t.count := by
  induction t <;> simp +arith [BinTree.mirror, BinTree.count, *]
```
