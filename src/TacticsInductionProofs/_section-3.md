## 归纳策略 {#induction-tactic}

通过递归函数编写归纳证明，使用诸如 `congrArg` 之类的辅助函数并不总是能很好地表达证明背后的意图。 虽然递归函数确实具有归纳的结构，但它们应该被视为一种证明的 *编码*。 此外，Lean 的策略系统提供了许多自动构建证明的机会，这是显式编写递归函数时无法实现的。 Lean 提供了一种归纳 *策略*，可以在单个策略块中完成整个归纳证明。 在幕后，Lean 构建了对应于归纳使用的递归函数。

要使用 `induction` 策略证明`plusR_zero_left` ，首先编写其签名（使用 `theorem`，因为这确实是一个证明）。 然后，使用 `by induction k` 作为定义的主体：

```lean
theorem plusR_zero_left (k : Nat) : k = Nat.plusR 0 k := by
  induction k
```

产生的消息表明有两个目标：

> **Lean Error**
>
> ```text
> unsolved goals
> case zero
> ⊢ 0 = Nat.plusR 0 0
>
> case succ
> n✝ : Nat
> a✝ : n✝ = Nat.plusR 0 n✝
> ⊢ n✝ + 1 = Nat.plusR 0 (n✝ + 1)
> ```

策略块是在 Lean 类型检查器处理文件时运行的程序，有点像功能更强大的 C 预处理器宏。 策略生成实际的程序。

在策略语言中，可能有多个目标。每个目标由类型和一些假设组成。 这些类似于使用下划线作为占位符——目标中的类型表示要证明的内容，假设表示在作用域内且可以使用的内容。 在 `case zero` 的目标中，没有假设，类型是 `Nat.zero = Nat.plusR 0 Nat.zero` ——这是定理陈述，其中 `0` 代替`k` 。 在 `case succ` 的目标中，有两个假设，分别命名为 `n✝` 和 `n_ih✝`。 在幕后，`induction` 策略创建了一个依赖模式匹配来优化整体类型，`n✝` 表示模式中 `Nat.succ` 的参数。 假设 `n_ih✝` 表示递归调用生成的函数在 `n✝` 上的结果。 其类型是定理的整体类型，只是用 `n✝` 代替`k` 。 `case succ` 目标的类型是定理陈述的整体，用 `Nat.succ n✝` 代替`k` 。

使用 `induction` 策略得到的两个目标对应于数学归纳描述中的基本情况和归纳步骤。 基本情况是 `case zero`。 在 `case succ` 中，`n_ih✝` 对应于归纳假设，而整个 `case succ` 是归纳步骤。

编写证明的下一步是依次关注两个目标中的每一个。 就像在 `do` 块中使用 `pure ()` 来表示“什么也不做”一样，策略语言有一个语句 `skip` 也什么也不做。 当 Lean 的语法需要一个策略时，但尚不清楚应该使用哪个策略时，可以使用 `skip`。 将 `with` 添加到 `induction` 语句的末尾提供了一种类似于模式匹配的语法：

```lean
theorem plusR_zero_left (k : Nat) : k = Nat.plusR 0 k := by
  induction k with
  | zero => skip
  | succ n ih => skip
```

每个 `skip` 语句都有一个与之关联的消息。 第一个显示了基本情况：

> **Lean Error**
>
> ```text
> unsolved goals
> case zero
> ⊢ 0 = Nat.plusR 0 0
> ```

第二个显示了归纳步骤：

> **Lean Error**
>
> ```text
> unsolved goals
> case succ
> n : Nat
> ih : n = Nat.plusR 0 n
> ⊢ n + 1 = Nat.plusR 0 (n + 1)
> ```

在归纳步骤中，不可访问的带匕首的名称已被提供的名称替换，分别为 `succ` 后的 `n` 和`ih` 。

`induction` ` ...` `with` 后的 case 不是模式：它们由目标的名称和零个或多个名称组成。 名称用于在目标中引入的假设；如果提供的名称超过目标引入的名称数，则会出现错误：

```lean
theorem plusR_zero_left (k : Nat) : k = Nat.plusR 0 k := by
  induction k with
  | zero => skip
  | succ n ih lots of names => skip
```

> **Lean Error**
>
> ```text
> Too many variable names provided at alternative `succ`: 5 provided, but 2 expected
> ```

关注基本情况，`rfl` 策略在 `induction` 策略中与在递归函数中一样有效：

```lean
theorem plusR_zero_left (k : Nat) : k = Nat.plusR 0 k := by
  induction k with
  | zero => rfl
  | succ n ih => skip
```

在递归函数版本的证明中，类型注释使得预期类型更容易理解。 在策略语言中，有许多具体的方法可以转换目标，使其更容易解决。 `unfold` 策略用其定义替换定义的名称：

```lean
theorem plusR_zero_left (k : Nat) : k = Nat.plusR 0 k := by
  induction k with
  | zero => rfl
  | succ n ih =>
    unfold Nat.plusR
```

现在，目标中等式的右侧已变为 `Nat.plusR 0 n + 1` 而不是`Nat.plusR 0 (Nat.succ n)` ：

> **Lean Error**
>
> ```text
> unsolved goals
> case succ
> n : Nat
> ih : n = Nat.plusR 0 n
> ⊢ n + 1 = Nat.plusR 0 n + 1
> ```

代替使用诸如 `congrArg` 之类的函数和运算符如 `▸`，存在允许使用等式证明转换证明目标的策略。 最重要的策略之一是 `rw`，它接受等式证明列表，并在目标中用右侧替换左侧。 这几乎在 `plusR_zero_left` 中完成了正确的操作：

```lean
theorem plusR_zero_left (k : Nat) : k = Nat.plusR 0 k := by
  induction k with
  | zero => rfl
  | succ n ih =>
    unfold Nat.plusR
    rw [ih]
```

然而，重写的方向不正确。 将 `n` 替换为 `Nat.plusR 0 n` 使得目标更复杂而不是更简单：

> **Lean Error**
>
> ```text
> unsolved goals
> case succ
> n : Nat
> ih : n = Nat.plusR 0 n
> ⊢ Nat.plusR 0 n + 1 = Nat.plusR 0 (Nat.plusR 0 n) + 1
> ```

通过在 `rw` 调用中的 `ih` 前加一个左箭头，可以解决这个问题，指示它用左侧替换等式的右侧：

```lean
theorem plusR_zero_left (k : Nat) : k = Nat.plusR 0 k := by
  induction k with
  | zero => rfl
  | succ n ih =>
    unfold Nat.plusR
    rw [←ih]
```

这个重写使得等式的两边相同，Lean 会自己处理 `rfl`。 证毕。
