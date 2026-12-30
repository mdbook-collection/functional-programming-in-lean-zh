# 编程、证明与性能 {#programs-proofs-performance}

本章是关于编程的。程序不仅需要计算出正确的结果，还需要高效地执行。为了编写高效的功能程序，了解如何适当地使用数据结构，以及如何考虑运行程序所需的时间和空间非常重要。

本章也是关于证明的。在 Lean 中进行高效编程最重要的数据结构体之一是数组，但安全使用数组需要证明数组索引在边界内。此外，大多数有趣的数组算法并不遵循结构化递归模式。相反，它们会遍历数组。虽然这些算法会停机，但 Lean 不一定能够自动检查这一点。证明可以用来展示程序为什么会停机。

重写程序使其运行得更快通常会导致代码更难理解。证明还可以表明两个程序始终会计算出相同的答案，即使它们使用不同的算法或实现技术。通过这种方式，缓慢、直白的程序可以作为快速、复杂版本的规范。

将证明和编程相结合，可以使程序既安全又高效。证明允许省略运行时边界检查，它们使许多测试变得不必要，并且它们在不引入任何运行时性能开销的情况下为程序提供了极高的置信度。然而，证明程序的定理可能是耗时且昂贵的，因此其他工具通常更经济。

交互式定理证明是一个深刻的话题。本章仅提供一个示例，面向在 Lean 中编程时出现的证明。大多数有趣的定理与编程没有密切关系。请参阅 继续学习 以获取更多学习资源的列表。然而，就像学习编程一样，在学习编写证明时，没有什么是可以替代实践经验的——是时候开始了！

## 尾递归 {#tail-recursion}

虽然 Lean 的 `do`-记法允许使用传统的循环语法，例如 `for` 和 `while`， 但这些结构在幕后会被翻译为递归函数的调用。在大多数编程语言中， 递归函数相对于循环有一个关键缺点：循环不消耗堆栈空间， 而递归函数消耗与递归调用次数成正比的栈空间。栈空间通常是有限的， 通常有必要将以递归函数自然表达的算法，重写为用显式可变堆来分配栈的循环。

在函数式编程中，情况通常相反。以可变循环自然表达的程序可能会消耗栈空间， 而将它们重写为递归函数可以使它们快速运行。这是函数式编程语言的一个关键方面： *尾调用消除（Tail-call Elimination）*。尾调用是从一个函数到另一个函数的调用， 可以编译成一个普通的跳转，替换当前的栈帧而非压入一个新的栈帧， 而尾调用消除就是实现此转换的过程。

尾调用消除不仅仅是一种可选的优化。它的存在是编写高效函数式代码的基础部分。 为了使其有效，它必须是可靠的。程序员必须能够可靠地识别尾调用， 并且他们必须相信编译器会消除它们。

函数 `NonTail.sum` 将 `Nat` 列表的内容加起来:

```lean
def NonTail.sum : List Nat → Nat
  | [] => 0
  | x :: xs => x + sum xs
```

将此函数应用于列表 `[1, 2, 3]` 会产生以下求值步骤：

```lean

1 + (2 + (3 + 0))


1 + (2 + 3)


1 + 5


6
```

在求值步骤中，括号表示对 `NonTail.sum` 的递归调用。换句话说，要加起来这三个数字， 程序必须首先检查列表是否非空。要将列表的头部（`1`）加到列表尾部的和上， 首先需要计算列表尾部的和：

```lean
1 + (NonTail.sum [2, 3])
```

但是要计算列表尾部的和，程序必须检查它是否为空。 它不是——尾部本身是一个列表，头部为 `2`。 结果步骤正在等待 `NonTail.sum [3]` 的返回：

```lean
1 + (2 + (NonTail.sum [3]))
```

运行时调用栈的重点在于跟踪值 `1`、`2` 和 `3`，以及一个指令将它们加到递归调用的结果上。 随着递归调用的完成，控制权返回到进行调用的栈帧，因此执行每一步加法。 存储列表的头部和添加它们的指令不是免费的；它占用的空间与列表的长度成正比。

函数 `Tail.sum` 也将 `Nat` 列表的内容加起来:

```lean
def Tail.sumHelper (soFar : Nat) : List Nat → Nat
  | [] => soFar
  | x :: xs => sumHelper (x + soFar) xs

def Tail.sum (xs : List Nat) : Nat :=
  Tail.sumHelper 0 xs
```

将其应用于列表 `[1, 2, 3]` 会产生以下求值步骤：

```lean

6
```

内部辅助函数递归地调用自身，但它的调用方式使得在计算最终结果时不需要记住任何东西。 当 `Tail.sumHelper` 到达其基本情况时，控制权可以直接返回给`Tail.sum` ， 因为 `Tail.sumHelper` 的中间调用只是简单地返回其递归调用的结果，未做修改。 换句话说，对于 `Tail.sumHelper` 的每次递归调用，都可以重用单个栈帧。 尾调用消除正是这种栈帧的重用，而 `Tail.sumHelper` 被称为 *尾递归函数（Tail-recursive Function）*。

`Tail.sumHelper` 的第一个参数包含了所有否则需要在调用栈中跟踪的信息——即目前为止遇到的数字之和。 在每次递归调用中，此参数都会更新为新信息，而不是向调用栈添加新信息。 像 `soFar` 这样替换调用栈信息的参数称为 *累加器（Accumulator）*。

在撰写本文时，在作者的计算机上，当传递一个包含 216,856 或更多条目的列表时，`NonTail.sum` 会因栈溢出而崩溃。 另一方面，`Tail.sum` 可以对包含 100,000,000 个元素的列表求和而不会发生栈溢出。 因为在运行 `Tail.sum` 时不需要压入新的栈帧，所以它完全等同于一个带有保存当前列表的可变变量的 `while` 循环。 在每次递归调用时，栈上的函数参数只是简单地替换为列表的下一个节点。

### 尾位置与非尾位置 {#tail-positions}

`Tail.sumHelper` 是尾递归的原因是递归调用处于 *尾位置（Tail Position）*。 通俗地说，当调用者不需要以任何方式修改返回值，而只是直接返回它时，函数调用就处于尾位置。 更正式地说，可以为表达式明确定义尾位置。

如果 `match` 表达式处于尾位置，那么它的每个分支也处于尾位置。 一旦 `match` 选择了一个分支，控制权就会立即转移到该分支。 同样，如果 `if` 表达式本身处于尾位置，那么它的两个分支也都处于尾位置。 最后，如果 `let` 表达式处于尾位置，那么它的主体也是如此。

所有其他位置都不在尾位置。 函数或构造函数的参数不在尾位置，因为求值必须跟踪将应用于参数值的函数或构造函数。 内部函数的主体不在尾位置，因为控制权甚至可能不会传递给它：函数主体直到函数被调用时才会被求值。 同样，函数类型的主体也不在尾位置。 要在 `(x : α) → E` 中对 `E` 求值，必须跟踪结果类型必须包裹在 `(x : α) → ...` 中。

在 `NonTail.sum` 中，递归调用不在尾位置，因为它是 `+` 的参数。 在 `Tail.sumHelper` 中，递归调用处于尾位置，因为它紧跟在模式匹配之下，而模式匹配本身就是函数的主体。

在撰写本文时，Lean 仅消除递归函数中的直接尾调用。 这意味着在 `f` 的定义中对 `f` 的尾调用将被消除，但对其他函数 `g` 的尾调用则不会。 虽然消除对其他函数的尾调用以节省栈帧当然是可能的，但这在 Lean 中尚未实现。

### 反转列表 {#reversing-lists-tail-recursively}

函数 `NonTail.reverse` 通过将每个子列表的头部追加到结果的末尾来反转列表：

```lean
def NonTail.reverse : List α → List α
  | [] => []
  | x :: xs => reverse xs ++ [x]
```

使用它来反转 `[1, 2, 3]` 会产生以下步骤序列：

```lean

(([] ++ [3]) ++ [2]) ++ [1]


([3] ++ [2]) ++ [1]


[3, 2] ++ [1]


[3, 2, 1]
```

尾递归版本在每一步都在累加器上使用 `x :: ·` 而不是 `· ++ [x]`：

```lean
def Tail.reverseHelper (soFar : List α) : List α → List α
  | [] => soFar
  | x :: xs => reverseHelper (x :: soFar) xs

def Tail.reverse (xs : List α) : List α :=
  Tail.reverseHelper [] xs
```

这是因为在使用 `NonTail.reverse` 进行计算时，每个栈帧中保存的上下文是从基本情况开始应用的。 每个“记住”的上下文片段都按后进先出的顺序执行。 另一方面，传递累加器的版本从列表的第一个条目开始修改累加器，而不是从原始的基本情况开始，正如在归约步骤系列中看到的那样：

```lean

[3, 2, 1]
```

换句话说，非尾递归版本从基本情况开始，从右到左通过列表修改递归结果。 列表中的条目按先进先出的顺序影响累加器。 带有累加器的尾递归版本从列表的头部开始，从左到右通过列表修改初始累加器值。

因为加法是可交换的，所以在 `Tail.sum` 中不需要做任何事情来解决这个问题。 追加列表不是可交换的，因此必须小心找到一个在相反方向运行时具有相同效果的操作。 在 `NonTail.reverse` 中，在递归结果之后追加 `[x]` 类似于在以相反顺序构建结果时将 `x` 添加到列表的开头。

### 多重递归调用 {#multiple-call-tail-recursion}

在 `BinTree.mirror` 的定义中，有两个递归调用：

```lean
def BinTree.mirror : BinTree α → BinTree α
  | .leaf => .leaf
  | .branch l x r => .branch (mirror r) x (mirror l)
```

就像命令式语言通常会对 `reverse` 和 `sum` 等函数使用 while 循环一样，它们通常会对这种遍历使用递归函数。 这个函数不能直接使用传递累加器风格重写为尾递归，至少不能使用本书中介绍的技术。

通常，如果每个递归步骤需要多个递归调用，那么将很难使用传递累加器风格。 这种困难类似于将递归函数重写为使用循环和显式数据结构的困难，并且增加了让 Lean 确信函数终止的复杂性。 然而，正如在 `BinTree.mirror` 中一样，多个递归调用通常表示数据结构具有一个包含自身多个递归出现的构造函数。 在这些情况下，结构的深度通常与其整体大小成对数关系，这使得栈和堆之间的权衡不那么明显。 有一些系统的方法可以使这些函数成为尾递归，例如使用 *延续传递风格（Continuation-passing Style）* 和 *去函数化（Defunctionalization）*，但它们超出了本书的范围。

### 练习 {#tail-recursion-exercises}

将以下每个非尾递归函数翻译为传递累加器的尾递归函数：

```lean
def NonTail.length : List α → Nat
  | [] => 0
  | _ :: xs => NonTail.length xs + 1
```

```lean
def NonTail.factorial : Nat → Nat
  | 0 => 1
  | n + 1 => factorial n * (n + 1)
```

`NonTail.filter` 的翻译应产生一个通过尾递归占用恒定栈空间的程序，并且时间与输入列表的长度成线性关系。 相对于原始版本，常数因子的开销是可以接受的：

```lean
def NonTail.filter (p : α → Bool) : List α → List α
  | [] => []
  | x :: xs =>
    if p x then
      x :: filter p xs
    else
      filter p xs
```

## 证明等价 {#proving-tail-rec-equiv}

重写为使用尾递归和累加器的程序可能看起来与原始程序非常不同。 原始递归函数通常更容易理解，但它有在运行时耗尽栈的风险。 在用示例测试程序的两个版本以排除简单错误后，可以使用证明来一劳永逸地证明二者是等价的。

### 证明 `sum` 相等 {#proving-sum-equal}

要证明 `sum` 的两个版本相等，首先用桩（stub）证明编写定理的陈述：

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  skip
```

正如预期，Lean 描述了一个未解决的目标：

> **Lean Error**
>
> ```text
> unsolved goals
> ⊢ NonTail.sum = Tail.sum
> ```

`rfl` 策略无法在此处应用，因为  和  在定义上不相等。 然而，函数除了定义相等外还存在更多相等的方式。还可以通过证明两个函数对相同输入产生相等输出， 来证明它们相等。换句话说，可以通过证明“对于所有可能的输入 \\(x\\)， 都有 \\(f(x) = g(x)\\)”来证明 \\(f = g\\)。此原理称为 *函数外延性（Function Extensionality）*。 函数外延性正是  等于  的原因：它们都对数字列表求和。

在 Lean 的策略语言中，可使用 `funext` 调用函数外延性，后跟一个用于任意参数的名称。 任意参数会作为假设添加到语境中，目标变为证明应用于此参数的函数相等：

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
```

> **Lean Error**
>
> ```text
> unsolved goals
> xs : List Nat
> ⊢ NonTail.sum xs = Tail.sum xs
> ```

此目标可通过对参数 `xs` 进行归纳来证明。当应用于空列表时，`sum` 函数都返回 `0`，这是基本情况。 在输入列表的开头添加一个数字会让两个函数都将该数字添加到结果中，这是归纳步骤。 调用 `induction` 策略会产生两个目标：

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  induction xs with
  | nil => skip
  | cons y ys ih => skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> case nil
> ⊢ NonTail.sum [] = Tail.sum []
> ```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : NonTail.sum ys = Tail.sum ys
> ⊢ NonTail.sum (y :: ys) = Tail.sum (y :: ys)
> ```

`nil` 的基本情况可以使用 `rfl` 解决，因为当传递空列表时，两个函数都返回 `0`：

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  induction xs with
  | nil => rfl
  | cons y ys ih => skip
```

解决归纳步骤的第一步是简化目标，要求 `simp` 展开 `NonTail.sum` 和`Tail.sum` ：

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  induction xs with
  | nil => rfl
  | cons y ys ih =>
    simp [NonTail.sum, Tail.sum]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : NonTail.sum ys = Tail.sum ys
> ⊢ y + NonTail.sum ys = Tail.sumHelper 0 (y :: ys)
> ```

展开 `Tail.sum` 会发现它直接委托给了`Tail.sumHelper` ，它也应该被简化：

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  induction xs with
  | nil => rfl
  | cons y ys ih =>
    simp [NonTail.sum, Tail.sum, Tail.sumHelper]
```

在结果目标中，`sumHelper` 执行了一步计算并将 `y` 加到累加器上：

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : NonTail.sum ys = Tail.sum ys
> ⊢ y + NonTail.sum ys = Tail.sumHelper y ys
> ```

使用归纳假设重写会从目标中删除所有 `NonTail.sum` 的引用：

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  induction xs with
  | nil => rfl
  | cons y ys ih =>
    simp [NonTail.sum, Tail.sum, Tail.sumHelper]
    rw [ih]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : NonTail.sum ys = Tail.sum ys
> ⊢ y + Tail.sum ys = Tail.sumHelper y ys
> ```

这个新目标表明，将某个数字加到列表的和中与在 `sumHelper` 中使用该数字作为初始累加器相同。 为了清晰起见，这个新目标可以作为独立的定理来证明：

```lean
theorem helper_add_sum_accum (xs : List Nat) (n : Nat) :
    n + Tail.sum xs = Tail.sumHelper n xs := by
  skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> xs : List Nat
> n : Nat
> ⊢ n + Tail.sum xs = Tail.sumHelper n xs
> ```

这又是一次归纳证明，其中基本情况使用 `rfl` 证明：

```lean
theorem helper_add_sum_accum (xs : List Nat) (n : Nat) :
    n + Tail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil => rfl
  | cons y ys ih => skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> n y : Nat
> ys : List Nat
> ih : n + Tail.sum ys = Tail.sumHelper n ys
> ⊢ n + Tail.sum (y :: ys) = Tail.sumHelper n (y :: ys)
> ```

由于这是一个归纳步骤，因此目标应该被简化，直到它与归纳假设 `ih` 匹配。 简化，然后使用 `Tail.sum` 和 `Tail.sumHelper` 的定义，得到以下结果：

```lean
theorem helper_add_sum_accum (xs : List Nat) (n : Nat) :
    n + Tail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil => rfl
  | cons y ys ih =>
    simp [Tail.sum, Tail.sumHelper]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> n y : Nat
> ys : List Nat
> ih : n + Tail.sum ys = Tail.sumHelper n ys
> ⊢ n + Tail.sumHelper y ys = Tail.sumHelper (y + n) ys
> ```

理想情况下，归纳假设可以用来替换 `Tail.sumHelper (y + n) ys`，但它们不匹配。 归纳假设可用于 `Tail.sumHelper n ys`，而非 `Tail.sumHelper (y + n) ys`。 换句话说，这个证明到这里被卡住了。

### 第二次尝试 {#proving-sum-equal-again}

与其试图弄清楚证明，不如退一步思考。为什么函数的尾递归版本等于非尾递归版本？ 从根本上讲，在列表中的每个条目中，累加器都会增加与递归结果中添加的量相同的值。 这个见解可以用来写一个优雅的证明。 重点在于，归纳证明必须设置成归纳假设可以应用于 *任何* 累加器值。

放弃之前的尝试，这个见解可以编码为以下陈述：

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  skip
```

在这个陈述中，非常重要的是 `n` 是冒号后面类型的组成部分。 产生的目标以 `∀ (n : Nat)` 开头，这是“对于所有 `n`”的缩写：

> **Lean Error**
>
> ```text
> unsolved goals
> xs : List Nat
> ⊢ ∀ (n : Nat), n + NonTail.sum xs = Tail.sumHelper n xs
> ```

使用归纳策略会产生包含这个“对于所有（for all）”语句的目标：

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil => skip
  | cons y ys ih => skip
```

在 `nil` 情况下，目标是：

> **Lean Error**
>
> ```text
> unsolved goals
> case nil
> ⊢ ∀ (n : Nat), n + NonTail.sum [] = Tail.sumHelper n []
> ```

对于 `cons` 的归纳步骤，归纳假设和具体目标都包含“对于所有 `n`”：

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : ∀ (n : Nat), n + NonTail.sum ys = Tail.sumHelper n ys
> ⊢ ∀ (n : Nat), n + NonTail.sum (y :: ys) = Tail.sumHelper n (y :: ys)
> ```

换句话说，目标变得更难证明，但归纳假设相应地更加有用。

对于以“对于所有 \\(x\\)”开头的陈述的数学证明应该假设存在任意的 \\(x\\)， 并证明该阐述。“任意”意味着不假设 \\(x\\) 的任何额外性质，因此结果语句将适用于 *任何* \\(x\\)。 在 Lean 中，“对于所有”语句是一个依值函数：无论将其应用于哪个特定值，它都将返回命题的证据。 类似地，选择任意 \\(x\\) 的过程与使用 `fun x => ...` 相同。在策略语言中， 选择任意 \\(x\\) 的过程是使用 `intro` 策略执行的，当策略脚本完成后，它会在幕后生成函数。 `intro` 策略应当被提供用于此任意值的名称。

在 `nil` 情况下使用 `intro` 策略会从目标中移除 `∀ (n : Nat),`，并添加假设 `n : Nat`：

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil => intro n
  | cons y ys ih => skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> case nil
> n : Nat
> ⊢ n + NonTail.sum [] = Tail.sumHelper n []
> ```

此命题等式的两边在定义上等于`n` ，因此 `rfl` 就足够了：

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil =>
    intro n
    rfl
  | cons y ys ih => skip
```

`cons` 目标也包含一个“对于所有”：

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : ∀ (n : Nat), n + NonTail.sum ys = Tail.sumHelper n ys
> ⊢ ∀ (n : Nat), n + NonTail.sum (y :: ys) = Tail.sumHelper n (y :: ys)
> ```

这这里建议使用 `intro`。

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil =>
    intro n
    rfl
  | cons y ys ih =>
    intro n
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : ∀ (n : Nat), n + NonTail.sum ys = Tail.sumHelper n ys
> n : Nat
> ⊢ n + NonTail.sum (y :: ys) = Tail.sumHelper n (y :: ys)
> ```

现在，证明目标包含应用于 `y :: ys` 的 `NonTail.sum` 和`Tail.sumHelper` 。 简化器可以使下一步更清晰：

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil =>
    intro n
    rfl
  | cons y ys ih =>
    intro n
    simp [NonTail.sum, Tail.sumHelper]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : ∀ (n : Nat), n + NonTail.sum ys = Tail.sumHelper n ys
> n : Nat
> ⊢ n + (y + NonTail.sum ys) = Tail.sumHelper (y + n) ys
> ```

此目标非常接近于匹配归纳假设。它不匹配的方面有两个：

- 等式的左侧是 `n + (y + NonTail.sum ys)`，但归纳假设需要左侧是一个添加到 `NonTail.sum ys` 的数字。    换句话说，此目标应重写为 `(n + y) + NonTail.sum ys`，这是有效的，因为自然数加法满足结合律。
- 当左侧重写为 `(y + n) + NonTail.sum ys` 时，右侧的累加器参数应为 `n + y` 而非 `y + n` 以进行匹配。    此重写是有效的，因为加法也满足交换律。

加法的结合律和交换律已在 Lean 的标准库中得到证明。结合律的证明名为`Nat.add_assoc` ， 其类型为`(n m k : Nat) → (n + m) + k = n + (m + k)` ， 而交换律的证明称为`Nat.add_comm` ， 其类型为`(n m : Nat) → n + m = m + n` 。 通常，`rw` 策略会提供一个类型为等式的表达式。但是，如果参数是一个返回类型为等式的相关函数， 它会尝试查找函数的参数，以便等式可以匹配目标中的某个内容。 虽然必须反转重写方向，但只有一种机会应用结合律， 因为 `(n + m) + k = n + (m + k)` 中等式的右侧是与证明目标匹配的：

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil =>
    intro n
    rfl
  | cons y ys ih =>
    intro n
    simp [NonTail.sum, Tail.sumHelper]
    rw [←Nat.add_assoc]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : ∀ (n : Nat), n + NonTail.sum ys = Tail.sumHelper n ys
> n : Nat
> ⊢ n + y + NonTail.sum ys = Tail.sumHelper (y + n) ys
> ```

然而，直接使用 `rw [Nat.add_comm]` 重写会导致错误的结果。`rw` 策略猜测了错误的重写位置，导致了意料之外的目标：

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil =>
    intro n
    rfl
  | cons y ys ih =>
    intro n
    simp [NonTail.sum, Tail.sumHelper]
    rw [←Nat.add_assoc]
    rw [Nat.add_comm]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : ∀ (n : Nat), n + NonTail.sum ys = Tail.sumHelper n ys
> n : Nat
> ⊢ NonTail.sum ys + (n + y) = Tail.sumHelper (y + n) ys
> ```

可以通过显式地将 `y` 和 `n` 作为参数提供给 `Nat.add_comm` 来解决此问题：

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil =>
    intro n
    rfl
  | cons y ys ih =>
    intro n
    simp [NonTail.sum, Tail.sumHelper]
    rw [←Nat.add_assoc]
    rw [Nat.add_comm y n]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : ∀ (n : Nat), n + NonTail.sum ys = Tail.sumHelper n ys
> n : Nat
> ⊢ n + y + NonTail.sum ys = Tail.sumHelper (n + y) ys
> ```

现在目标与归纳假设相匹配了。特别是，归纳假设的类型是一个依值函数类型。 将 `ih` 应用于 `n + y` 会产生刚好期望的类型。如果其参数具有期望的类型， `exact` 策略会完成证明目标：

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil => intro n; rfl
  | cons y ys ih =>
    intro n
    simp [NonTail.sum, Tail.sumHelper]
    rw [←Nat.add_assoc]
    rw [Nat.add_comm y n]
    exact ih (n + y)
```

实际的证明只需要一些额外的工作即可使目标与辅助函数的类型相匹配。 第一步仍然是调用函数外延性：

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
```

> **Lean Error**
>
> ```text
> unsolved goals
> xs : List Nat
> ⊢ NonTail.sum xs = Tail.sum xs
> ```

下一步是展开`Tail.sum` ，暴露出`Tail.sumHelper` ：

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  simp [Tail.sum]
```

> **Lean Error**
>
> ```text
> unsolved goals
> xs : List Nat
> ⊢ NonTail.sum xs = Tail.sumHelper 0 xs
> ```

完成这一步后，类型已经近乎匹配了。但是，辅助类型在左侧有一个额外的加数。 换句话说，证明目标是 `NonTail.sum xs = Tail.sumHelper 0 xs`， 但将 `non_tail_sum_eq_helper_accum` 应用于 `xs` 和 `0` 会产生类型 `0 + NonTail.sum xs = Tail.sumHelper 0 xs`。 另一个标准库证明 `Nat.zero_add` 的类型为`(n : Nat) → 0 + n = n` 。 将此函数应用于 `NonTail.sum xs` 会产生类型为 `0 + NonTail.sum xs = NonTail.sum xs` 的表达式， 因此从右往左重写会产生期望的目标：

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  simp [Tail.sum]
  rw [←Nat.zero_add (NonTail.sum xs)]
```

> **Lean Error**
>
> ```text
> unsolved goals
> xs : List Nat
> ⊢ 0 + NonTail.sum xs = Tail.sumHelper 0 xs
> ```

最后，可以使用辅助定理来完成证明：

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  simp [Tail.sum]
  rw [←Nat.zero_add (NonTail.sum xs)]
  exact non_tail_sum_eq_helper_accum xs 0
```

此证明演示了在证明“累加器传递尾递归函数等于非尾递归版本”时可以使用的通用模式。 第一步是发现起始累加器参数和最终结果之间的关系。 例如，以 `n` 的累加器开始 `Tail.sumHelper` 会导致最终的和被添加到 `n` 中， 而以 `ys` 的累加器开始 `Tail.reverseHelper` 会导致最终反转的列表被前置到 `ys` 中。 第二步是将此关系写成定理陈述，并通过归纳法证明它。虽然在实践中， 累加器总是用一些中性值（Neutral，即幺元，例如 `0` 或 `[]`）初始化， 但允许起始累加器为任何值的更通用的陈述是获得足够强的归纳假设所需要的。 最后，将此辅助定理与实际的初始累加器值一起使用会产生期望的证明。 例如，在 `non_tail_sum_eq_tail_sum` 中，累加器指定为 `0`。 这可能需要重写目标以使中性初始累加器值出现在正确的位置。

### 函数归纳法 {#fun-induction}

`non_tail_sum_eq_helper_accum` 的证明紧密遵循 `Tail.sumHelper` 的实现。 然而，实现与数学归纳法所期望的结构之间并没有完美的匹配，这使得必须仔细管理假设`n` 。 在 `non_tail_sum_eq_helper_accum` 的情况下，这只是少量的工作，但是对于定义与 `induction` 所期望的结构相去甚远的函数，其证明需要更多的簿记工作。

除了通过对其中一个参数进行归纳来证明关于递归函数的定理外，Lean 还支持通过对函数的递归调用结构进行归纳来证明。 这种 **函数归纳法（Functional Induction）** 会为函数控制流中不包含递归调用的每个分支产生一个基本情况，并为每个包含递归调用的分支产生归纳步骤。 函数归纳法的证明应该表明定理对于非递归分支成立，并且如果定理对于每个递归调用的结果成立，那么它对于递归分支的结果也成立。

使用函数归纳法简化了`non_tail_sum_eq_helper_accum` ：

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) (n : Nat) :
    n + NonTail.sum xs = Tail.sumHelper n xs := by
  fun_induction Tail.sumHelper with
  | case1 n => skip
  | case2 n y ys ih => skip
```

证明的每个分支都匹配 `Tail.sumHelper` 的相应分支：

```lean
def Tail.sumHelper (soFar : Nat) : List Nat → Nat
  | [] => soFar
  | x :: xs => sumHelper (x + soFar) xs
```

在第一个 `case1` 中，等式的右侧是累加器值，在证明中称为`n` ：

> **Lean Error**
>
> ```text
> unsolved goals
> case case1
> n : Nat
> ⊢ n + NonTail.sum [] = n
> ```

在第二个 `case2` 中，等式的右侧是尾递归循环中的下一步：

> **Lean Error**
>
> ```text
> unsolved goals
> case case2
> n y : Nat
> ys : List Nat
> ih : y + n + NonTail.sum ys = Tail.sumHelper (y + n) ys
> ⊢ n + NonTail.sum (y :: ys) = Tail.sumHelper (y + n) ys
> ```

结果证明可以更简单。 论证的基础（包括所使用的加法属性）是相同的；但是，簿记工作已被移除。 不再需要手动处理累加器值，并且可以直接使用归纳假设，而无需实例化：

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) (n : Nat) :
    n + NonTail.sum xs = Tail.sumHelper n xs := by
  fun_induction Tail.sumHelper with
  | case1 n => simp [NonTail.sum]
  | case2 n y ys ih =>
    simp [NonTail.sum]
    rw [←Nat.add_assoc]
    rw [Nat.add_comm n y]
    assumption
```

`grind` 策略非常适合这种类型的目标。 与 `simp` 和 `rw` 不同，它不是定向的；在内部，它会累积一系列事实，直到它完全证明目标或失败为止。 它预先配置为使用关于算术的基本事实，例如加法的结合律和交换律，并且它会自动使用局部假设，例如归纳假设。 使用 `grind`，这个证明变得简短而切中要害：

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) (n : Nat) :
    n + NonTail.sum xs = Tail.sumHelper n xs := by
  fun_induction Tail.sumHelper <;> grind [NonTail.sum]
```

这个证明也符合向熟练程序员解释证明的方式：“只需检查 `Tail.sumHelper` 的两个分支！”

### 练习 {#tail-recursion-proof-exercises}

#### 热身 {#tail-recursion-proof-exercises-warmup}

使用 `induction` 策略编写你自己的`Nat.zero_add` 、`Nat.add_assoc` 和 `Nat.add_comm` 的证明。

#### 更多累加器证明 {#tail-recursion-proof-exercises-accumulators}

##### 反转列表 {#tail-recursion-proof-exercises-reverse}

将 `sum` 的证明调整为 `NonTail.reverse` 和 `Tail.reverse` 的证明。 第一步是思考传递给 `Tail.reverseHelper` 的累加器值与非尾递归反转之间的关系。 正如在 `Tail.sumHelper` 中将数字添加到累加器中与将其添加到整体的和中相同， 在 `Tail.reverseHelper` 中使用 `List.cons` 将新条目添加到累加器中相当于对整体结果进行了一些更改。 用纸和笔尝试三个或四个不同的累加器值，直到关系变得清晰。 使用此关系来证明一个合适的辅助定理。 尝试使用列表归纳法和函数归纳法来证明这个辅助定理。 然后，写下整体定理。 因为 `NonTail.reverse` 和 `Tail.reverse` 是多态的，所以声明它们的相等性需要使用 `@` 来阻止 Lean 尝试找出为 `α` 使用哪种类型。一旦 `α` 被视为一个普通参数， `funext` 应该与 `α` 和 `xs` 一起调用：

```lean
theorem non_tail_reverse_eq_tail_reverse :
    @NonTail.reverse = @Tail.reverse := by
  funext α xs
```

这会产生一个合适的目标：

> **Lean Error**
>
> ```text
> unsolved goals
> α : Type u_1
> xs : List α
> ⊢ NonTail.reverse xs = Tail.reverse xs
> ```

##### 阶乘 {#tail-recursion-proof-exercises-factorial}

通过找到累加器和结果之间的关系并证明一个合适的辅助定理， 证明上一节练习中的 `NonTail.factorial` 等于你的尾递归版本的解决方案。

## 数组与停机性 {#array-termination}

为了编写高效的代码，选择合适的数据结构非常重要。链表有它的用途：在某些应用程序中， 共享列表的尾部非常重要。但是，大多数可变长有序数据集合的用例都能由数组更好地提供服务， 数组既有较少的内存开销，又有更好的局部性。

然而，数组相对于列表来说有两个缺点：

1. 数组是通过索引访问的，而非通过模式匹配，这为维护安全性增加了 证明义务。
2. 从左到右处理整个数组的循环是一个尾递归函数，但它没有会在每次调用时递减的参数。

高效地使用数组需要知道如何向 Lean 证明数组索引在范围内， 以及如何证明接近数组大小的数组索引也会使程序停机。这两个都使用不等式命题，而非命题等式表示。

### 不等式 {#inequality}

由于不同的类型有不同的序概念，不等式需要由两个类来控制，分别称为  和 。 标准类型类 一节中的表格描述了这些类与语法的关系：

| 表达式 | 脱糖结果 | 类名 |
| --- | --- | --- |
| `x < y` | `LT.lt x y` | `LT` |
| `x ≤ y` | `LE.le x y` | `LE` |
| `x > y` | `LT.lt y x` | `LT` |
| `x ≥ y` | `LE.le y x` | `LE` |

换句话说，一个类型可以定制 `<` 和 `≤` 运算符的含义，而 `>` 和 `≥` 可以从 `<` 和 `≤` 中派生它们的含义。 `LT` 和 `LE` 类具有返回命题而非 `Bool` 的方法：

```lean
class LE (α : Type u) where
  le : α → α → Prop

class LT (α : Type u) where
  lt : α → α → Prop
```

`Nat` 的 `LE` 实例会委托给`Nat.le` ：

```lean
instance : LE Nat where
  le := Nat.le
```

定义 `Nat.le` 需要 Lean 中尚未介绍的一个特性：它是一个归纳定义的关系。

#### 归纳定义的命题、谓词和关系 {#inductive-props}

`Nat.le` 是一个 **归纳定义的关系**。 就像 `inductive` 可以用来创建新的数据类型一样，它也可以用来创建新的命题。 当一个命题接受一个参数时，它被称为 **谓词**，它可能对某些（但不是所有）潜在参数为真。 接受多个参数的命题称为 **关系**。

归纳定义命题的每个构造函数都是证明它的一种方法。 换句话说，命题的声明描述了它为真的不同形式的证据。 一个没有参数且只有一个构造函数的命题很容易证明：

```lean
inductive EasyToProve : Prop where
  | heresTheProof : EasyToProve
```

证明包括使用其构造子：

```lean
theorem fairlyEasy : EasyToProve := by
  constructor
```

实际上，命题 `True` 应该总是很容易证明，它的定义就像`EasyToProve` ：

```lean
inductive True : Prop where
  | intro : True
```

不带参数的归纳定义命题远不如归纳定义的数据类型有趣。 这是因为数据本身很有趣——自然数 `3` 不同于数字 `35`，而订购了 3 个披萨的人如果 30 分钟后收到 35 个披萨会很沮丧。命题的构造子描述了命题可以为真的方式， 但一旦命题被证明，就不需要知道它使用了 **哪些** 底层构造子。 这就是为什么 `Prop` 宇宙中最有趣的归纳定义类型带参数的原因。

归纳定义谓词 `IsThree` 陈述其参数为 3：

```lean
inductive IsThree : Nat → Prop where
  | isThree : IsThree 3
```

这里使用的机制就像 索引族，如 ， 只不过结果类型是一个可以被证明的命题，而非可以被使用的数据。

使用此谓词，可以证明三确实等于三：

```lean
theorem three_is_three : IsThree 3 := by
  constructor
```

类似地，`IsFive` 是一个谓词，它陈述了其参数为 `5`：

```lean
inductive IsFive : Nat → Prop where
  | isFive : IsFive 5
```

如果一个数字是三，那么将它加二的结果应该是五。这可以表示为定理陈述：

```lean
theorem three_plus_two_five : IsThree n → IsFive (n + 2) := by
  skip
```

结果目标具有函数类型：

> **Lean Error**
>
> ```text
> unsolved goals
> n : Nat
> ⊢ IsThree n → IsFive (n + 2)
> ```

因此，可以使用 `intro` 策略将参数转换为假设：

```lean
theorem three_plus_two_five : IsThree n → IsFive (n + 2) := by
  intro three
```

> **Lean Error**
>
> ```text
> unsolved goals
> n : Nat
> three : IsThree n
> ⊢ IsFive (n + 2)
> ```

给定假设 `n` 是三，应该可以使用 `IsFive` 的构造子来完成证明：

```lean
theorem three_plus_two_five : IsThree n → IsFive (n + 2) := by
  intro three
  constructor
```

然而，这会产生一个错误：

> **Lean Error**
>
> ```text
> Tactic `constructor` failed: no applicable constructor found
>
> n : Nat
> three : IsThree n
> ⊢ IsFive (n + 2)
> ```

出现此错误是因为 `n + 2` 与 `5` 在定义上不相等。 在普通的函数定义中，可以对假设 `three` 使用依值模式匹配来将 `n` 细化为 `3`。 依值模式匹配的策略等价为 `cases`，其语法类似于 `induction`：

```lean
theorem three_plus_two_five : IsThree n → IsFive (n + 2) := by
  intro three
  cases three with
  | isThree => skip
```

在剩余情况下，`n` 已细化为 `3`：

> **Lean Error**
>
> ```text
> unsolved goals
> case isThree
> ⊢ IsFive (3 + 2)
> ```

由于 `3 + 2` 在定义上等于 `5`，因此构造子现在适用了：

```lean
theorem three_plus_two_five : IsThree n → IsFive (n + 2) := by
  intro three
  cases three with
  | isThree => constructor
```

标准假命题  没有构造子，因此无法提供直接证据。 为  提供证据的唯一方法是假设本身不可能，类似于用 `nomatch` 来标记类型系统认为无法访问的代码。如 插曲中的证明一节 所述，否定  是  的缩写。 也可以写成 。

四不是三：

```lean
theorem four_is_not_three : ¬ IsThree 4 := by
  skip
```

初始证明目标包含`Not` ：

> **Lean Error**
>
> ```text
> unsolved goals
> ⊢ ¬IsThree 4
> ```

它实际上是一个函数类型的事实可以使用 `unfold` 来揭示：

```lean
theorem four_is_not_three : ¬ IsThree 4 := by
  unfold Not
```

> **Lean Error**
>
> ```text
> unsolved goals
> ⊢ IsThree 4 → False
> ```

因为目标是函数类型，所以可以使用 `intro` 将参数转换为假设。 不需要保留 `unfold`，因为 `intro` 本身可以展开 `Not` 的定义：

```lean
theorem four_is_not_three : ¬ IsThree 4 := by
  intro h
```

> **Lean Error**
>
> ```text
> unsolved goals
> h : IsThree 4
> ⊢ False
> ```

在此证明中，`cases` 策略直接解决了目标：

```lean
theorem four_is_not_three : ¬ IsThree 4 := by
  intro h
  cases h
```

就像对 `Vect String 2` 的模式匹配不需要包含 `Vect.nil` 的情况一样， 对 `IsThree 4` 的情况证明不需要包含 `isThree` 的情况。

#### 自然数不等式 {#inequality-of-natural-numbers}

`Nat.le` 的定义有一个参数和一个索引：

```lean
inductive Nat.le (n : Nat) : Nat → Prop
  | refl : Nat.le n n
  | step : Nat.le n m → Nat.le n (m + 1)
```

参数 `n` 应该是较小的数字，而索引应该是大于或等于 `n` 的数字。 当两个数字相等时使用 `refl` 构造子，而当索引大于 `n` 时使用 `step` 构造子。

从证据的视角来看，证明 \\(n \\leq k\\) 需要找到一些数字 \\(d\\) 使得 \\(n + d = m\\)。 在 Lean 中，证明由 \\(d\\) 个  实例包裹的  构造子组成。 每个  构造子将其索引参数加一，因此 \\(d\\) 个  构造子将 \\(d\\) 加到较大的数字上。 例如，证明四小于或等于七由  周围的三个  组成：

```lean
theorem four_le_seven : 4 ≤ 7 :=
  open Nat.le in
  step (step (step refl))
```

严格小于关系通过在左侧数字上加一来定义：

```lean
def Nat.lt (n m : Nat) : Prop :=
  Nat.le (n + 1) m

instance : LT Nat where
  lt := Nat.lt
```

证明四严格小于七由 `refl` 周围的两个 `step` 组成：

```lean
theorem four_lt_seven : 4 < 7 :=
  open Nat.le in
  step (step refl)
```

这是因为 `4 < 7` 等价于 `5 ≤ 7`。

### 证明停机性 {#proving-termination}

函数 `Array.map` 使用一个函数转换数组，返回一个新数组，其中包含将该函数应用于输入数组的每个元素的结果。 将其编写为尾递归函数遵循通常的模式，即委托给一个在累加器中传递输出数组的函数。 累加器初始化为空数组。 传递累加器的辅助函数还接受一个参数来跟踪数组中的当前索引，该索引从 `0` 开始：

```lean
def Array.map (f : α → β) (arr : Array α) : Array β :=
  arrayMapHelper f arr Array.empty 0
```

辅助函数应在每次迭代时检查索引是否仍在范围内。 如果是，它应该再次循环，将转换后的元素添加到累加器的末尾，并将索引增加 `1`。 如果不是，那么它应该终止并返回累加器。 此代码的初始实现失败，因为 Lean 无法证明数组索引有效：

```lean
def arrayMapHelper (f : α → β) (arr : Array α)
    (soFar : Array β) (i : Nat) : Array β :=
  if i < arr.size then
    arrayMapHelper f arr (soFar.push (f arr[i])) (i + 1)
  else soFar
```

> **Lean Error**
>
> ```text
> failed to prove index is valid, possible solutions:
>   - Use `have`-expressions to prove the index is valid
>   - Use `a[i]!` notation instead, runtime check is performed, and 'Panic' error message is produced if index is not valid
>   - Use `a[i]?` notation instead, result is an `Option` type
>   - Use `a[i]'h` notation instead, where `h` is a proof that index is valid
> α : Type ?u.1811
> β : Type ?u.1814
> f : α → β
> arr : Array α
> soFar : Array β
> i : Nat
> ⊢ i < arr.size
> ```

然而，条件表达式已经检查了有效数组索引所要求的精确条件（即`i < arr.size` ）。 为 `if` 添加一个名称可以解决此问题，因为它添加了一个前提供数组索引策略使用：

```lean
def arrayMapHelper (f : α → β) (arr : Array α)
    (soFar : Array β) (i : Nat) : Array β :=
  if inBounds : i < arr.size then
    arrayMapHelper f arr (soFar.push (f arr[i])) (i + 1)
  else soFar
```

Lean 接受修改后的程序，即使递归调用不是针对输入构造子之一的参数进行的。 实际上，累加器和索引都在增长，而非缩小。

在幕后，Lean 的证明自动化构建了一个停机性证明。 重建这个证明可以更容易地理解 Lean 无法自动识别的情况。

为什么 `arrayMapHelper` 会停机？ 每次迭代都会检查索引 `i` 是否仍在数组 `arr` 的范围内。 如果是，`i` 增加，循环重复。 如果不是，程序终止。 因为 `arr.size` 是一个有限的数字，`i` 只能增加有限次。 即使每次调用时函数的参数都没有减少，`arr.size - i` 也会向零减少。

每次递归调用时减小的值称为 **度量（Measure）**。 可以通过在定义末尾提供 `termination_by` 子句来指示 Lean 使用特定表达式作为停机度量。 对于`arrayMapHelper` ，显式度量如下所示：

```lean
def arrayMapHelper (f : α → β) (arr : Array α)
    (soFar : Array β) (i : Nat) : Array β :=
  if inBounds : i < arr.size then
    arrayMapHelper f arr (soFar.push (f arr[i])) (i + 1)
  else soFar
termination_by arr.size - i
```

类似的停机证明可用于编写`Array.find` ，该函数查找数组中满足布尔函数的第一个元素，并返回该元素及其索引：

```lean
def Array.find (arr : Array α) (p : α → Bool) :
    Option (Nat × α) :=
  findHelper arr p 0
```

同样，辅助函数会停机，因为随着 `i` 的增加，`arr.size - i` 会减少：

```lean
def findHelper (arr : Array α) (p : α → Bool)
    (i : Nat) : Option (Nat × α) :=
  if h : i < arr.size then
    let x := arr[i]
    if p x then
      some (i, x)
    else findHelper arr p (i + 1)
  else none
```

在 `termination_by` 后添加问号（即使用 `termination_by?`）会让 Lean 显式建议它选择的度量：

```lean
def findHelper (arr : Array α) (p : α → Bool)
    (i : Nat) : Option (Nat × α) :=
  if h : i < arr.size then
    let x := arr[i]
    if p x then
      some (i, x)
    else findHelper arr p (i + 1)
  else none
termination_by?
```

> **Output**
>
> ```text
> Try this:
>   [apply] termination_by arr.size - i
> ```

并非所有的停机论证都像这个这么简单。 然而，基于函数参数识别出某个在每次调用中都会减小的表达式，这种基本结构出现在所有停机证明中。 有时，需要创造力才能弄清楚函数为何停机，有时 Lean 需要额外的证明才能接受度量实际上在减小。

### 练习 {#array-termination-exercises}

- 使用尾递归累加器传递函数和 `termination_by` 子句在数组上实现  实例。
- 在恒等单子中使用 `for` ` ... ` `in` ` ...` 循环重新实现 、 和  实例，并比较生成的代码。
- 在恒等单子中使用 `for` ` ... ` `in` ` ...` 循环重新实现数组反转。将其与尾递归函数进行比较。

## 更多不等式 {#more-inequalities}

Lean 的内置证明自动化足以检查 `arrayMapHelper` 和 `findHelper` 是否停机。 所需要做的就是提供一个值随着每次递归调用而减小的表达式。 但是，Lean 的内置自动化不是万能的，它通常需要一些帮助。

### 归并排序 {#merge-sort}

一个停机证明非平凡的函数示例是 `List` 上的归并排序。归并排序包含两个阶段： 首先，将列表分成两半。使用归并排序对每一半进行排序， 然后使用一个将两个已排序列表合并为一个更大的已排序列表的函数合并结果。 基本情况是空列表和单元素列表，它们都被认为已经排序。

要合并两个已排序列表，需要考虑两个基本情况：

1. 如果一个输入列表为空，则结果是另一个列表。
2. 如果两个列表都不为空，则应比较它们的头部。该函数的结果是两个头部中较小的一个，     后面是合并两个列表的剩余项的结果。

这在任何列表上都不是结构化递归。递归停机是因为在每次递归调用中都会从两个列表中的一个中删除一个项， 但它可能是任何一个列表。Lean 在幕后使用这个事实来证明它停机：

```lean
def merge [Ord α] (xs : List α) (ys : List α) : List α :=
  match xs, ys with
  | [], _ => ys
  | _, [] => xs
  | x'::xs', y'::ys' =>
    match Ord.compare x' y' with
    | .lt | .eq => x' :: merge xs' (y' :: ys')
    | .gt => y' :: merge (x'::xs') ys'
```

分割列表的一个简单方法是将输入列表中的每个项添加到两个交替的输出列表中：

```lean
def splitList (lst : List α) : (List α × List α) :=
  match lst with
  | [] => ([], [])
  | x :: xs =>
    let (a, b) := splitList xs
    (x :: b, a)
```

这个分割函数是结构化递归的。

归并排序检查是否已达到基本情况。如果是，则返回输入列表。 如果不是，则分割输入，并合并对每一半排序的结果：

```lean
def mergeSort [Ord α] (xs : List α) : List α :=
  if h : xs.length < 2 then
    match xs with
    | [] => []
    | [x] => [x]
  else
    let halves := splitList xs
    merge (mergeSort halves.fst) (mergeSort halves.snd)
```

Lean 的模式匹配编译器能够判断由测试 `xs.length < 2` 的 `if` 引入的前提 `h` 排除了长度超过一个条目的列表，因此没有“缺少情况”的错误。 然而，即使此程序总是停机，它也不是结构化递归的，并且 Lean 无法自动发现递减度量：

> **Lean Error**
>
> ```text
> fail to show termination for
>   mergeSort
> with errors
> failed to infer structural recursion:
> Not considering parameter α of mergeSort:
>   it is unchanged in the recursive calls
> Not considering parameter #2 of mergeSort:
>   it is unchanged in the recursive calls
> Cannot use parameter xs:
>   failed to eliminate recursive application
>     mergeSort halves.fst
>
>
> Could not find a decreasing measure.
> The basic measures relate at each recursive call as follows:
> (<, ≤, =: relation proved, ? all proofs failed, _: no proof attempted)
>             xs #1
> 1) 70:11-31  ?  ?
> 2) 70:34-54  _  _
>
> #1: xs.length
>
> Please use `termination_by` to specify a decreasing measure.
> ```

它能停机的原因是 `splitList` 总是返回比其输入更短的列表，至少在应用于包含至少两个元素的列表时是这样。 因此，`halves.fst` 和 `halves.snd` 的长度小于 `xs` 的长度。 这可以使用 `termination_by` 子句来表示：

```lean
def mergeSort [Ord α] (xs : List α) : List α :=
  if h : xs.length < 2 then
    match xs with
    | [] => []
    | [x] => [x]
  else
    let halves := splitList xs
    merge (mergeSort halves.fst) (mergeSort halves.snd)
termination_by xs.length
```

有了这个子句，错误信息就变了。 Lean 不会抱怨函数不是结构化递归的，而是指出它无法自动证明 `(splitList xs).fst.length < xs.length`：

> **Lean Error**
>
> ```text
> failed to prove termination, possible solutions:
>   - Use `have`-expressions to prove the remaining goals
>   - Use `termination_by` to specify a different well-founded relation
>   - Use `decreasing_by` to specify your own tactic for discharging this kind of goal
> α : Type u_1
> xs : List α
> h : ¬xs.length < 2
> halves : List α × List α := splitList xs
> ⊢ (splitList xs).fst.length < xs.length
> ```

### 分割列表使其变短 {#splitting-shortens}

还需要证明 `(splitList xs).snd.length < xs.length`。 由于 `splitList` 在向两个列表添加条目之间交替进行，因此最简单的方法是同时证明这两个语句，这样证明的结构就可以遵循用于实现 `splitList` 的算法。 换句话说，最简单的方法是证明`∀(lst : List α), (splitList lst).fst.length < lst.length ∧ (splitList lst).snd.length < lst.length` 。

不幸的是，这个陈述是错误的。 特别是，`splitList []` 是 `([], [])`。两个输出列表的长度都是 `0`，这并不小于输入列表的长度 `0`。 类似地，`splitList ["basalt"]` 求值为`(["basalt"], [])` ，而 `["basalt"]` 并不比 `["basalt"]` 短。 然而，`splitList ["basalt", "granite"]` 求值为`(["basalt"], ["granite"])` ，这两个输出列表都比输入列表短。

事实证明，输出列表的长度始终小于或等于输入列表的长度，但仅当输入列表至少包含两个条目时，它们才严格更短。 事实证明，最容易证明前一个陈述，然后将其扩展到后一个陈述。 从定理的陈述开始：

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> α : Type u_1
> lst : List α
> ⊢ (splitList lst).fst.length ≤ lst.length ∧ (splitList lst).snd.length ≤ lst.length
> ```

由于 `splitList` 在列表上是结构化递归的，因此证明应使用归纳法。 `splitList` 中的结构化递归非常适合归纳证明：归纳法的基本情况与递归的基本情况匹配， 归纳步骤与递归调用匹配。`induction` 策略给出了两个目标：

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  induction lst with
  | nil => skip
  | cons x xs ih => skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> case nil
> α : Type u_1
> ⊢ (splitList []).fst.length ≤ [].length ∧ (splitList []).snd.length ≤ [].length
> ```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> α : Type u_1
> x : α
> xs : List α
> ih : (splitList xs).fst.length ≤ xs.length ∧ (splitList xs).snd.length ≤ xs.length
> ⊢ (splitList (x :: xs)).fst.length ≤ (x :: xs).length ∧ (splitList (x :: xs)).snd.length ≤ (x :: xs).length
> ```

可以通过调用简化器并指示它展开 `splitList` 的定义来证明 `nil` 情况的目标，因为空列表的长度小于或等于空列表的长度。 类似地，在 `cons` 情况下使用 `splitList` 简化会在目标中的长度周围放置`Nat.succ` ：

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  induction lst with
  | nil => simp [splitList]
  | cons x xs ih =>
    simp [splitList]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> α : Type u_1
> x : α
> xs : List α
> ih : (splitList xs).fst.length ≤ xs.length ∧ (splitList xs).snd.length ≤ xs.length
> ⊢ (splitList xs).snd.length ≤ xs.length ∧ (splitList xs).fst.length ≤ xs.length + 1
> ```

这是因为对 `List.length` 的调用消耗了列表 `x :: xs` 的头部，将其转换为`Nat.succ` ，既在输入列表的长度中，也在第一个输出列表的长度中。

在 Lean 中编写 `A ∧ B` 是 `And A B` 的缩写。 `And` 是 `Prop` 宇宙中的一个结构体类型：

```lean
structure And (a b : Prop) : Prop where
  intro ::
  left : a
  right : b
```

换句话说，`A ∧ B` 的证明包括应用于 `left` 字段中 `A` 的证明和应用于 `right` 字段中 `B` 的证明的 `And.intro` 构造子。

`cases` 策略允许证明依次考虑数据类型的每个构造子或命题的每个潜在证明。 它对应于没有递归的 `match` 表达式。 对结构体使用 `cases` 会导致结构体被分解，并为结构体的每个字段添加一个假设，就像模式匹配表达式提取结构体的字段以用于程序中一样。 由于结构体只有一个构造子，因此对结构体使用 `cases` 不会产生额外的目标。

由于 `ih` 是 `List.length (splitList xs).fst ≤ List.length xs ∧ List.length (splitList xs).snd ≤ List.length xs` 的一个证明， 使用 `cases ih` 会产生一个 `List.length (splitList xs).fst ≤ List.length xs` 的假设和一个 `List.length (splitList xs).snd ≤ List.length xs` 的假设：

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  induction lst with
  | nil => simp [splitList]
  | cons x xs ih =>
    simp [splitList]
    cases ih
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons.intro
> α : Type u_1
> x : α
> xs : List α
> left✝ : (splitList xs).fst.length ≤ xs.length
> right✝ : (splitList xs).snd.length ≤ xs.length
> ⊢ (splitList xs).snd.length ≤ xs.length ∧ (splitList xs).fst.length ≤ xs.length + 1
> ```

由于证明的目标也是一个`And` ，因此可以使用 `constructor` 策略应用`And.intro` ， 从而为每个参数生成一个目标：

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  induction lst with
  | nil => simp [splitList]
  | cons x xs ih =>
    simp [splitList]
    cases ih
    constructor
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons.intro.left
> α : Type u_1
> x : α
> xs : List α
> left✝ : (splitList xs).fst.length ≤ xs.length
> right✝ : (splitList xs).snd.length ≤ xs.length
> ⊢ (splitList xs).snd.length ≤ xs.length
>
> case cons.intro.right
> α : Type u_1
> x : α
> xs : List α
> left✝ : (splitList xs).fst.length ≤ xs.length
> right✝ : (splitList xs).snd.length ≤ xs.length
> ⊢ (splitList xs).fst.length ≤ xs.length + 1
> ```

`left` 目标与 `left✝` 假设非常相似，所以 `assumption` 策略将其分派：

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  induction lst with
  | nil => simp [splitList]
  | cons x xs ih =>
    simp [splitList]
    cases ih
    constructor
    case left => assumption
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons.intro.right
> α : Type u_1
> x : α
> xs : List α
> left✝ : (splitList xs).fst.length ≤ xs.length
> right✝ : (splitList xs).snd.length ≤ xs.length
> ⊢ (splitList xs).fst.length ≤ xs.length + 1
> ```

同样，`right` 目标类似于 `right✝` 假设，除了目标仅将 `+ 1` 添加到输入列表的长度。 现在是时候证明不等式成立了。

#### 在较大的一侧加一 {#le-succ-of-le}

证明 `splitList_shorter_le` 所需的不等式是`∀(n m : Nat), n ≤ m → n ≤ m + 1` 。 传入的假设 `n ≤ m` 本质上是在 `Nat.le.step` 构造子的数量上跟踪 `n` 和 `m` 之间的差异。 因此，证明应该在基本情况中添加一个额外的`Nat.le.step` 。

开始时，该陈述如下：

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> n m : Nat
> ⊢ n ≤ m → n ≤ m + 1
> ```

第一步是为假设 `n ≤ m` 引入一个名称：

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  intro h
```

> **Lean Error**
>
> ```text
> unsolved goals
> n m : Nat
> h : n ≤ m
> ⊢ n ≤ m + 1
> ```

证明是通过对该假设进行归纳来进行的：

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  intro h
  induction h with
  | refl => skip
  | step _ ih => skip
```

在 `refl` 的情况下，其中 `n = m`，目标是证明 `n ≤ n + 1`：

> **Lean Error**
>
> ```text
> unsolved goals
> case refl
> n m : Nat
> ⊢ n ≤ n + 1
> ```

在 `step` 的情况下，目标是在假设 `n ≤ m` 下证明`n ≤ m + 1` ：

> **Lean Error**
>
> ```text
> unsolved goals
> case step
> n m m✝ : Nat
> a✝ : n.le m✝
> ih : n ≤ m✝ + 1
> ⊢ n ≤ m✝.succ + 1
> ```

对于 `refl` 情况，可以应用 `step` 构造子：

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  intro h
  induction h with
  | refl => constructor
  | step _ ih => skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> case refl
> n m : Nat
> ⊢ n.le n
> ```

在 `step` 之后，可以使用`refl` ，这只留下了 `step` 的目标：

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  intro h
  induction h with
  | refl => constructor; constructor
  | step _ ih => skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> case step
> n m m✝ : Nat
> a✝ : n.le m✝
> ih : n ≤ m✝ + 1
> ⊢ n ≤ m✝.succ + 1
> ```

对于 step，应用 `step` 构造子将目标转换为归纳假设：

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  intro h
  induction h with
  | refl => constructor; constructor
  | step _ ih => constructor
```

> **Lean Error**
>
> ```text
> unsolved goals
> case step
> n m m✝ : Nat
> a✝ : n.le m✝
> ih : n ≤ m✝ + 1
> ⊢ n.le (m✝ + 1)
> ```

最终证明如下：

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  intro h
  induction h with
  | refl => constructor; constructor
  | step => constructor; assumption
```

为了揭示幕后发生的事情，`apply` 和 `exact` 策略可用于准确指示正在应用哪个构造子。 `apply` 策略通过应用一个返回类型匹配的函数或构造子来解决当前目标，为每个未提供的参数创建新的目标，而如果需要任何新目标，`exact` 就会失败：

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  intro h
  induction h with
  | refl => apply Nat.le.step; exact Nat.le.refl
  | step _ ih => apply Nat.le.step; exact ih
```

证明可以简化：

```lean
theorem Nat.le_succ_of_le (h : n ≤ m) : n ≤ m + 1:= by
  induction h <;> repeat (first | constructor | assumption)
```

在这个简短的策略脚本中，由 `induction` 引入的两个目标都使用 `repeat (first | constructor | assumption)` 来解决。 策略 `first | T1 | T2 | ... | Tn` 表示按顺序尝试 `T1` 到 `Tn`，然后使用第一个成功的策略。 换句话说，`repeat (first | constructor | assumption)` 会尽可能地应用构造子，然后尝试使用假设来解决目标。

通过使用 `grind`，证明可以进一步缩短，它包含一个线性算术求解器：

```lean
theorem Nat.le_succ_of_le (h : n ≤ m) : n ≤ m + 1:= by
  grind
```

最后，证明可以写成一个递归函数：

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1
  | .refl => .step .refl
  | .step h => .step (Nat.le_succ_of_le h)
```

每种证明风格都适用于不同的情况。 详细的证明脚本在初学者阅读代码或证明步骤提供某种见解的情况下很有用。 简短、高度自动化的证明脚本通常更容易维护，因为自动化通常在面对定义和数据类型的细微更改时既灵活又健壮。 递归函数通常从数学证明的角度来看更难理解，也更难维护，但对于开始使用交互式定理证明的程序员来说，它可能是一个有用的桥梁。

#### 完成证明 {#finishing-splitList-shorter-proof}

现在已经证明了两个辅助定理，`splitList_shorter_le` 的其余部分将很快完成。 当前的证明状态还剩下一个目标：

> **Lean Error**
>
> ```text
> unsolved goals
> case cons.intro.right
> α : Type u_1
> x : α
> xs : List α
> left✝ : (splitList xs).fst.length ≤ xs.length
> right✝ : (splitList xs).snd.length ≤ xs.length
> ⊢ (splitList xs).fst.length ≤ xs.length + 1
> ```

使用 `Nat.le_succ_of_le` 以及 `right✝` 假设完成了证明：

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  induction lst with
  | nil => simp [splitList]
  | cons x xs ih =>
    simp [splitList]
    cases ih
    constructor
    case left => assumption
    case right =>
      apply Nat.le_succ_of_le
      assumption
```

下一步是返回到证明归并排序停机所需的实际定理：只要一个列表至少有两个条目，则分割它的两个结果都严格短于它。

```lean
theorem splitList_shorter (lst : List α) (_ : lst.length ≥ 2) :
    (splitList lst).fst.length < lst.length ∧
      (splitList lst).snd.length < lst.length := by
  skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> α : Type u_1
> lst : List α
> x✝ : lst.length ≥ 2
> ⊢ (splitList lst).fst.length < lst.length ∧ (splitList lst).snd.length < lst.length
> ```

模式匹配在策略脚本中与在程序中一样有效。 因为 `lst` 至少有两个条目，所以它们可以用 `match` 暴露出来，它还通过依值模式匹配来细化类型：

```lean
theorem splitList_shorter (lst : List α) (_ : lst.length ≥ 2) :
    (splitList lst).fst.length < lst.length ∧
      (splitList lst).snd.length < lst.length := by
  match lst with
  | x :: y :: xs =>
    skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> α : Type u_1
> lst : List α
> x y : α
> xs : List α
> x✝ : (x :: y :: xs).length ≥ 2
> ⊢ (splitList (x :: y :: xs)).fst.length < (x :: y :: xs).length ∧
>   (splitList (x :: y :: xs)).snd.length < (x :: y :: xs).length
> ```

使用 `splitList` 简化会删除 `x` 和`y` ，导致列表的计算长度每个都获得 `+ 1`：

```lean
theorem splitList_shorter (lst : List α) (_ : lst.length ≥ 2) :
    (splitList lst).fst.length < lst.length ∧
      (splitList lst).snd.length < lst.length := by
  match lst with
  | x :: y :: xs =>
    simp [splitList]
```

> **Lean Error**
>
> ```text
> unsolved goals
> α : Type u_1
> lst : List α
> x y : α
> xs : List α
> x✝ : (x :: y :: xs).length ≥ 2
> ⊢ (splitList xs).fst.length < xs.length + 1 ∧ (splitList xs).snd.length < xs.length + 1
> ```

用 `simp +arith` 替换 `simp` 会删除这些 `+ 1`，因为 `simp +arith` 利用了 `n + 1 < m + 1` 意味着 `n < m` 的事实：

```lean
theorem splitList_shorter (lst : List α) (_ : lst.length ≥ 2) :
    (splitList lst).fst.length < lst.length ∧
      (splitList lst).snd.length < lst.length := by
  match lst with
  | x :: y :: xs =>
    simp +arith [splitList]
```

> **Lean Error**
>
> ```text
> unsolved goals
> α : Type u_1
> lst : List α
> x y : α
> xs : List α
> x✝ : (x :: y :: xs).length ≥ 2
> ⊢ (splitList xs).fst.length ≤ xs.length ∧ (splitList xs).snd.length ≤ xs.length
> ```

此目标现在匹配`splitList_shorter_le` ，可用于结束证明：

```lean
theorem splitList_shorter (lst : List α) (_ : lst.length ≥ 2) :
    (splitList lst).fst.length < lst.length ∧
      (splitList lst).snd.length < lst.length := by
  match lst with
  | x :: y :: xs =>
    simp +arith [splitList]
    apply splitList_shorter_le
```

证明 `mergeSort` 停机所需的事实可以从结果 `And` 中提取出来：

```lean
theorem splitList_shorter_fst (lst : List α) (h : lst.length ≥ 2) :
    (splitList lst).fst.length < lst.length :=
  splitList_shorter lst h |>.left

theorem splitList_shorter_snd (lst : List α) (h : lst.length ≥ 2) :
    (splitList lst).snd.length < lst.length :=
  splitList_shorter lst h |>.right
```

#### 一个更简单的证明 {#splitList-shorter-le-simpler-proof}

除了使用普通归纳法，`splitList_shorter_le` 还可以使用函数归纳法来证明，从而为 `splitList` 的每个分支产生一个情况：

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  fun_induction splitList with
  | case1 => skip
  | case2 x xs a b splitEq ih => skip
```

第一种情况匹配 `splitList` 的基本情况。 `splitList` 的 *两个* 应用都被替换为第一个分支的结果：

> **Lean Error**
>
> ```text
> unsolved goals
> case case1
> α : Type u_1
> ⊢ ([], []).fst.length ≤ [].length ∧ ([], []).snd.length ≤ [].length
> ```

第二种情况匹配 `splitList` 的递归分支。 除了归纳假设之外，`splitList` 中 `let` 的值也在假设中被跟踪：

> **Lean Error**
>
> ```text
> unsolved goals
> case case2
> α : Type u_1
> x : α
> xs a b : List α
> splitEq : splitList xs = (a, b)
> ih : (splitList xs).fst.length ≤ xs.length ∧ (splitList xs).snd.length ≤ xs.length
> ⊢ (x :: b, a).fst.length ≤ (x :: xs).length ∧ (x :: b, a).snd.length ≤ (x :: xs).length
> ```

虽然第二种情况看起来有点复杂，但完成证明所需的一切都已存在。 实际上，`grind` 可以立即证明这两个目标：

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  fun_induction splitList <;> grind
```

### 归并排序停机证明 {#merge-sort-terminates}

归并排序有两个递归调用，一个用于 `splitList` 返回的每个子列表。 每个递归调用都需要证明传递给它的列表的长度短于输入列表的长度。 通常分两步编写停机证明会更方便：首先，写下允许 Lean 验证停机的命题，然后证明它们。 否则，可能会投入大量精力来证明命题，却发现它们并不是所需的在更小的输入上建立递归调用的内容。

`sorry` 策略可以证明任何目标，即使是错误的目标。 它不适用于生产代码或最终证明，但它是一种便捷的方法，可以提前“勾勒出”证明或程序。 任何使用 `sorry` 的定义或定理都会附有警告。

使用 `sorry` 的 `mergeSort` 停机论证的初始草图可以通过将 Lean 无法证明的目标复制到 `have` 表达式中来编写。 在 Lean 中，`have` 类似于 `let`。 当使用 `have` 时，名称是可选的。 通常，`let` 用于定义引用关键值的名称，而 `have` 用于局部证明命题，当 Lean 在寻找“数组查找是否在范围内”或“函数是否停机”的证据时，可以找到这些命题。

```lean
def mergeSort [Ord α] (xs : List α) : List α :=
  if h : xs.length < 2 then
    match xs with
    | [] => []
    | [x] => [x]
  else
    let halves := splitList xs
    have : halves.fst.length < xs.length := by
      sorry
    have : halves.snd.length < xs.length := by
      sorry
    merge (mergeSort halves.fst) (mergeSort halves.snd)
termination_by xs.length
```

警告位于名称 `mergeSort` 上：

> **Lean Warning**
>
> ```text
> declaration uses 'sorry'
> ```

因为没有错误，所以建议的命题足以建立停机证明。

证明从应用辅助定理开始：

```lean
def mergeSort [Ord α] (xs : List α) : List α :=
  if h : xs.length < 2 then
    match xs with
    | [] => []
    | [x] => [x]
  else
    let halves := splitList xs
    have : halves.fst.length < xs.length := by
      apply splitList_shorter_fst
    have : halves.snd.length < xs.length := by
      apply splitList_shorter_snd
    merge (mergeSort halves.fst) (mergeSort halves.snd)
termination_by xs.length
```

两个证明都失败了，因为 `splitList_shorter_fst` 和 `splitList_shorter_snd` 都需要证明`xs.length ≥ 2` ：

> **Lean Error**
>
> ```text
> unsolved goals
> α : Type ?u.3
> inst✝ : Ord α
> xs : List α
> h : ¬xs.length < 2
> halves : List α × List α := ⋯
> ⊢ xs.length ≥ 2
> ```

要检查这是否足以完成证明，请使用 `sorry` 添加它并检查错误：

```lean
def mergeSort [Ord α] (xs : List α) : List α :=
  if h : xs.length < 2 then
    match xs with
    | [] => []
    | [x] => [x]
  else
    let halves := splitList xs
    have : xs.length ≥ 2 := by sorry
    have : halves.fst.length < xs.length := by
      apply splitList_shorter_fst
      assumption
    have : halves.snd.length < xs.length := by
      apply splitList_shorter_snd
      assumption
    merge (mergeSort halves.fst) (mergeSort halves.snd)
termination_by xs.length
```

同样，只会有一个警告。

> **Lean Warning**
>
> ```text
> declaration uses 'sorry'
> ```

有一个有希望的假设可用：`h : ¬List.length xs < 2`，它来自 `if`。 显然，如果不是`xs.length < 2` ，那么`xs.length ≥ 2` 。 `grind` 策略解决了这个目标，程序现在已完成：

```lean
def mergeSort [Ord α] (xs : List α) : List α :=
  if h : xs.length < 2 then
    match xs with
    | [] => []
    | [x] => [x]
  else
    let halves := splitList xs
    have : xs.length ≥ 2 := by
      grind
    have : halves.fst.length < xs.length := by
      apply splitList_shorter_fst
      assumption
    have : halves.snd.length < xs.length := by
      apply splitList_shorter_snd
      assumption
    merge (mergeSort halves.fst) (mergeSort halves.snd)
termination_by xs.length
```

该函数可以在示例上进行测试：

```lean
#eval mergeSort ["soapstone", "geode", "mica", "limestone"]
```

> **Output**
>
> ```text
> ["geode", "limestone", "mica", "soapstone"]
> ```

```lean
#eval mergeSort [5, 3, 22, 15]
```

> **Output**
>
> ```text
> [3, 5, 15, 22]
> ```

### 用减法迭代表示除法 {#division-as-iterated-subtraction}

正如乘法是迭代的加法，指数是迭代的乘法，除法可以理解为迭代的减法。 本书中对递归函数的第一个描述给出了除法的一个版本，当除数不为零时停机，但 Lean 并不接受。 证明除法终止需要使用关于不等式的事实。

Lean 无法证明除法的这个定义会停机：

```lean
def div (n k : Nat) : Nat :=
  if n < k then
    0
  else
    1 + div (n - k) k
```

> **Lean Error**
>
> ```text
> fail to show termination for
>   div
> with errors
> failed to infer structural recursion:
> Not considering parameter k of div:
>   it is unchanged in the recursive calls
> Cannot use parameter n:
>   failed to eliminate recursive application
>     div (n - k) k
>
>
> failed to prove termination, possible solutions:
>   - Use `have`-expressions to prove the remaining goals
>   - Use `termination_by` to specify a different well-founded relation
>   - Use `decreasing_by` to specify your own tactic for discharging this kind of goal
> k n : Nat
> h✝ : ¬n < k
> ⊢ n - k < n
> ```

这是一件好事，因为它确实不会停机！ 当 `k` 为 `0` 时，`n` 的值不会减小，因此程序是一个无限循环。

重写该函数以获取 `k` 不为 `0` 的证据，允许 Lean 自动证明停机：

```lean
def div (n k : Nat) (ok : k ≠ 0) : Nat :=
  if h : n < k then
    0
  else
    1 + div (n - k) k ok
```

`div` 的这个定义会停机，因为第一个参数 `n` 在每次递归调用时都更小。 这可以使用 `termination_by` 子句来表示：

```lean
def div (n k : Nat) (ok : k ≠ 0) : Nat :=
  if h : n < k then
    0
  else
    1 + div (n - k) k ok
termination_by n
```

### 练习 {#inequalities-exercises}

在不使用 `grind` 的情况下证明以下定理：

- 对于所有自然数 \\(n\\)，\\(0 \< n + 1\\)。
- 对于所有自然数 \\(n\\)，\\(0 \\leq n\\)。
- 对于所有自然数 \\(n\\) 和 \\(k\\)，\\((n + 1) - (k + 1) = n - k\\)。
- 对于所有自然数 \\(n\\) 和 \\(k\\)，如果 \\(k \< n\\) 则 \\(n \\neq 0\\)。
- 对于所有自然数 \\(n\\)，\\(n - n = 0\\)。
- 对于所有自然数 \\(n\\) 和 \\(k\\)，如果 \\(n + 1 \< k\\) 则 \\(n \< k\\)。

## 安全数组索引 {#Fin}

`Array` 和 `Nat` 的 `GetElem` 实例需要证明提供的 `Nat` 小于数组。 在实践中，这些证明通常最终会连同索引一起传递给函数。 与其分别传递索引和证明，可以使用名为 `Fin` 的类型将索引和证明捆绑到单个值中。 这可以使代码更易阅。

类型 `Fin n` 表示严格小于 `n` 的数字。 换句话说，`Fin 3` 描述 `0`、`1` 和 `2`，而 `Fin 0` 没有任何值。 `Fin` 的定义类似于`Subtype` ，因为 `Fin n` 是一个包含 `Nat` 和小于 `n` 的证明的结构体：

```lean
structure Fin (n : Nat) where
  val  : Nat
  isLt : LT.lt val n
```

Lean 包含  和  的实例，允许将  值方便地用作数字。 换句话说， 的输出为 `5`，而非类似 `{val := 5, isLt := _}` 的值。

当提供的数字大于边界时，`Fin` 的 `OfNat` 实例不会失败，而是返回一个对边界取模的值。 这意味着 `#eval (45 : Fin 10)` 的结果是 `5`，而非编译时错误。

在返回类型中，将  作为找到的索引返回，能够让它与其所在的数据结构的连接更加清晰。 上一节中的  返回一个索引，调用者不能立即使用它来执行数组查找，因为有关其有效性的信息已丢失。 更具体类型的值可以直接使用，而不会使程序变得复杂得多：

```lean
def findHelper (arr : Array α) (p : α → Bool) (i : Nat) :
    Option (Fin arr.size × α) :=
  if h : i < arr.size then
    let x := arr[i]
    if p x then
      some (⟨i, h⟩, x)
    else findHelper arr p (i + 1)
  else none
```

```lean
def Array.find (arr : Array α) (p : α → Bool) : Option (Fin arr.size × α) :=
  findHelper arr p 0
```

### 练习 {#Fin-exercises}

编写一个函数 `Fin.next? : Fin n → Option (Fin n)` 当 `Fin` 在边界内时返回下一个最大的`Fin` ，否则返回`none` 。 检查

```lean
#eval (3 : Fin 8).next?
```

输出

> **Output**
>
> ```text
> some 4
> ```

并且

```lean
#eval (7 : Fin 8).next?
```

输出

> **Output**
>
> ```text
> none
> ```

## 插入排序与数组可变性 {#insertion-sort-mutation}

虽然插入排序的最差时间复杂度并不是最优，但它仍然有一些有用的属性：

- 它简单明了，易于实现和理解
- 它是一种原地排序算法，不需要额外的空间来运行
- 它是一种稳定排序
- 当输入已经排序得差不多时，它很快

原地算法在 Lean 中特别有用，因为它管理内存的方式。 在某些情况下，会复制数组的操作通常可以优化为直接修改。这包括交换数组中的元素。

大多数语言和具有自动内存管理的运行时系统，包括 JavaScript、JVM 和 .NET，都使用跟踪垃圾回收。 当需要回收内存时，系统从许多 *根*（例如调用栈和全局值）开始， 然后通过递归地追踪指针来确定可以到达哪些值。任何无法到达的值都会被释放，从而释放内存。

引用计数是追踪式垃圾回收的替代方法，它被许多语言使用，包括 Python、Swift 和 Lean。 在引用计数系统中，内存中的每个对象都有一个字段来跟踪对它的引用数。 当建立一个新引用时，计数器会增加。当一个引用不再存在时，计数器会减少。 当计数器达到零时，对象会立即被释放。

与追踪式垃圾回收器相比，引用计数有一个主要的缺点：循环引用会导致内存泄漏。 如果对象 \\(A\\) 引用对象 \\(B\\)，而对象 \\(B\\) 引用对象 \\(A\\)， 它们将永远不会被释放，即使程序中没有其他内容引用 \\(A\\) 或 \\(B\\)。 循环引用要么是由不受控制的递归引起的，要么是由可变引用引起的。由于 Lean 不支持这两者， 因此不可能构造循环引用。

引用计数意味着 Lean 运行时系统用于分配和释放数据结构的原语可以检查引用计数是否即将降至零， 并重新使用现有对象而非分配一个新对象。当使用大型数组时，这一点尤其重要。

针对 Lean 数组的插入排序的实现应满足以下条件：

1. Lean 应当接受没有 `partial` 标注的函数
2. 若传递了一个没有其他引用的数组，它应原地修改数组，而非分配一个新数组

第一个条件很容易检查：如果 Lean 接受该定义，则满足该条件。 然而，第二个条件需要一种测试方法。Lean 提供了一个名为 `dbgTraceIfShared` 的内置函数，其签名如下：

```lean
#check dbgTraceIfShared
```

> **Output**
>
> ```text
> dbgTraceIfShared.{u} {α : Type u} (s : String) (a : α) : α
> ```

它接受一个字符串和一个值作为参数，如果该值有多个引用，则使用该字符串将消息打印到标准错误，并返回值。 严格来说，这不是一个纯函数。 但是，它旨在仅在开发期间使用，以检查函数实际上是否能够重用内存而不是分配和复制。

学习使用 `dbgTraceIfShared` 时，重要的是要知道 `#eval` 报告的共享值比编译代码中多得多。 这可能会令人困惑。 重要的是使用 `lake` 构建可执行文件，而不是在编辑器中进行实验。

插入排序由两个循环组成。 外部循环将指针从左向右移动穿过要排序的数组。 每次迭代后，指针左侧的数组区域已排序，而右侧的区域可能尚未排序。 内部循环获取指针指向的元素并将其向左移动，直到找到合适的位置并恢复循环不变量。 换句话说，每次迭代都将数组的下一个元素插入到已排序区域中的适当位置。

### 内部循环 {#inner-insertion-sort-loop}

插入排序的内部循环可以实现为一个尾递归函数，它接受数组和正在插入的元素的索引作为参数。 正在插入的元素会反复与其左侧的元素交换，直到左侧的元素更小或到达数组的开头。 内部循环在用于索引数组的 `Fin` 内部的 `Nat` 上是结构递归的：

```lean
def insertSorted [Ord α] (arr : Array α) (i : Fin arr.size) : Array α :=
  match i with
  | ⟨0, _⟩ => arr
  | ⟨i' + 1, _⟩ =>
    match Ord.compare arr[i'] arr[i] with
    | .lt | .eq => arr
    | .gt =>
      insertSorted (arr.swap i' i) ⟨i', by grind⟩
```

如果索引 `i` 为 `0`，则插入到已排序区域的元素已到达区域的开头，并且是最小的。 如果索引为`i' + 1` ，则应将 `i'` 处的元素与 `i` 处的元素进行比较。 请注意，虽然 `i` 是`Fin arr.size` ，但 `i'` 只是一个`Nat` ，因为它来自 `i` 的 `val` 字段。 尽管如此，用于检查数组索引符号的证明自动化包括线性整数算术求解器，因此 `i'` 自动可用作索引。

查找并比较这两个元素。 如果左侧的元素小于或等于正在插入的元素，则循环结束，不变量已恢复。 如果左侧的元素大于正在插入的元素，则交换元素，内部循环重新开始。 `Array.swap` 将其两个索引都作为`Nat` ，在幕后使用与数组索引相同的策略来确保它们在范围内。

尽管如此，用于递归调用的  需要证明  在交换两个元素的结果范围内。 `simp` 策略的数据库包含交换数组的两个元素不会改变其大小的事实，并且 `[*]` 参数指示它另外使用由 `have` 引入的假设。 省略带有  证明的 `have` 表达式会显示以下目标：

### 外部循环 {#outer-insertion-sort-loop}

插入排序的外部循环将指针从左向右移动，在每次迭代时调用`insertSorted` ，将指针处的元素插入到数组中的正确位置。 循环的基本形式类似于 `Array.map` 的实现：

```lean
def insertionSortLoop [Ord α] (arr : Array α) (i : Nat) : Array α :=
  if h : i < arr.size then
    insertionSortLoop (insertSorted arr ⟨i, h⟩) (i + 1)
  else
    arr
```

发生错误是因为没有在每次递归调用时减少的参数：

> **Lean Error**
>
> ```text
> fail to show termination for
>   insertionSortLoop
> with errors
> failed to infer structural recursion:
> Not considering parameter α of insertionSortLoop:
>   it is unchanged in the recursive calls
> Not considering parameter #2 of insertionSortLoop:
>   it is unchanged in the recursive calls
> Cannot use parameter arr:
>   the type Array α does not have a `.brecOn` recursor
> Cannot use parameter i:
>   failed to eliminate recursive application
>     insertionSortLoop (insertSorted arr ⟨i, h⟩) (i + 1)
>
>
> Could not find a decreasing measure.
> The basic measures relate at each recursive call as follows:
> (<, ≤, =: relation proved, ? all proofs failed, _: no proof attempted)
>             arr i #1
> 1) 569:4-55   ? ?  ?
>
> #1: arr.size - i
>
> Please use `termination_by` to specify a decreasing measure.
> ```

虽然 Lean 可以证明在每次迭代中向常数界限增加的 `Nat` 会导致函数终止，但此函数没有常数界限，因为数组在每次迭代中都被替换为调用 `insertSorted` 的结果。

在构造终止证明之前，使用 `partial` 修饰符测试定义以确保它返回预期的答案可能会很方便：

```lean
partial def insertionSortLoop [Ord α] (arr : Array α) (i : Nat) : Array α :=
  if h : i < arr.size then
    insertionSortLoop (insertSorted arr ⟨i, h⟩) (i + 1)
  else
    arr
```

```lean
#eval insertionSortLoop #[5, 17, 3, 8] 0
```

> **Output**
>
> ```text
> #[3, 5, 8, 17]
> ```

```lean
#eval insertionSortLoop #["metamorphic", "igneous", "sedimentary"] 0
```

> **Output**
>
> ```text
> #["igneous", "metamorphic", "sedimentary"]
> ```

#### 停机性 {#insertionSortLoop-termination}

同样，该函数会停机是因为正在处理的索引和数组大小之差在每次递归调用时都会减小。 然而，这一次，Lean 不接受 `termination_by`：

```lean
def insertionSortLoop [Ord α] (arr : Array α) (i : Nat) : Array α :=
  if h : i < arr.size then
    insertionSortLoop (insertSorted arr ⟨i, h⟩) (i + 1)
  else
    arr
termination_by arr.size - i
```

> **Lean Error**
>
> ```text
> failed to prove termination, possible solutions:
>   - Use `have`-expressions to prove the remaining goals
>   - Use `termination_by` to specify a different well-founded relation
>   - Use `decreasing_by` to specify your own tactic for discharging this kind of goal
> α : Type u_1
> inst✝ : Ord α
> arr : Array α
> i : Nat
> h : i < arr.size
> ⊢ (insertSorted arr ⟨i, h⟩).size - (i + 1) < arr.size - i
> ```

问题在于 Lean 无法知道 `insertSorted` 返回的数组与传递给它的数组大小相同。 为了证明 `insertionSortLoop` 会停机，首先有必要证明 `insertSorted` 不会改变数组的大小。 将未经证明的停机条件从错误消息复制到函数中，并使用 `sorry`「证明」它，可以暂时接受该函数：

```lean
def insertionSortLoop [Ord α] (arr : Array α) (i : Nat) : Array α :=
  if h : i < arr.size then
    have : (insertSorted arr ⟨i, h⟩).size - (i + 1) < arr.size - i := by
      sorry
    insertionSortLoop (insertSorted arr ⟨i, h⟩) (i + 1)
  else
    arr
termination_by arr.size - i
```

> **Lean Warning**
>
> ```text
> declaration uses `sorry`
> ```

由于 `insertSorted` 在要插入的元素的索引上是结构化递归的，所以应该通过索引归纳进行证明。 在基本情况下，数组返回不变，因此其长度肯定不会改变。对于归纳步骤， 归纳假设是在下一个更小的索引上的递归调用不会改变数组的长度。 这里有两种情况需要考虑：要么元素已完全插入到已排序区域中，并且数组返回不变， 在这种情况下长度也不会改变，要么元素在递归调用之前与下一个元素交换。 然而，在数组中交换两个元素不会改变它的大小， 并且归纳假设指出以下一个索引的递归调用返回的数组与其参数大小相同。因此，大小仍然保持不变。

将自然语言的定理陈述翻译为 Lean，并使用本章中的技术进行操作，足以证明基本情况并在归纳步骤中取得进展：

```lean
theorem insert_sorted_size_eq [Ord α] (arr : Array α) (i : Fin arr.size) :
    (insertSorted arr i).size = arr.size := by
  match i with
  | ⟨j, isLt⟩ =>
    induction j with
    | zero => simp [insertSorted]
    | succ j' ih =>
      simp [insertSorted]
```

在归纳步骤中使用 `insertSorted` 的简化揭示了 `insertSorted` 中的模式匹配：

> **Lean Error**
>
> ```text
> unsolved goals
> case succ
> α : Type u_1
> inst✝ : Ord α
> arr : Array α
> i : Fin arr.size
> j' : Nat
> ih : ∀ (isLt : j' < arr.size), (insertSorted arr ⟨j', isLt⟩).size = arr.size
> isLt : j' + 1 < arr.size
> ⊢ (match compare arr[j'] arr[j' + 1] with
>     | Ordering.lt => arr
>     | Ordering.eq => arr
>     | Ordering.gt => insertSorted (arr.swap j' (j' + 1) ⋯ ⋯) ⟨j', ⋯⟩).size =
>   arr.size
> ```

当面对包含 `if` 或 `match` 的目标时，`split` 策略（不要与归并排序定义中使用的 `splitList` 函数混淆） 会用一个新目标替换原目标，用于控制流的每条路径：

```lean
theorem insert_sorted_size_eq [Ord α] (arr : Array α) (i : Fin arr.size) :
    (insertSorted arr i).size = arr.size := by
  match i with
  | ⟨j, isLt⟩ =>
    induction j with
    | zero => simp [insertSorted]
    | succ j' ih =>
      simp [insertSorted]
      split
```

因为通常一个陈述 *如何* 被证明并不重要，重要的是它 *被* 证明了，所以 Lean 输出中的证明通常被替换为 `⋯`。 此外，每个新目标都有一个假设，表明哪个分支导致了该目标，在本例中命名为 `heq✝`：

> **Lean Error**
>
> ```text
> unsolved goals
> case h_1
> α : Type u_1
> inst✝ : Ord α
> arr : Array α
> i : Fin arr.size
> j' : Nat
> ih : ∀ (isLt : j' < arr.size), (insertSorted arr ⟨j', isLt⟩).size = arr.size
> isLt : j' + 1 < arr.size
> x✝ : Ordering
> heq✝ : compare arr[j'] arr[j' + 1] = Ordering.lt
> ⊢ arr.size = arr.size
>
> case h_2
> α : Type u_1
> inst✝ : Ord α
> arr : Array α
> i : Fin arr.size
> j' : Nat
> ih : ∀ (isLt : j' < arr.size), (insertSorted arr ⟨j', isLt⟩).size = arr.size
> isLt : j' + 1 < arr.size
> x✝ : Ordering
> heq✝ : compare arr[j'] arr[j' + 1] = Ordering.eq
> ⊢ arr.size = arr.size
>
> case h_3
> α : Type u_1
> inst✝ : Ord α
> arr : Array α
> i : Fin arr.size
> j' : Nat
> ih : ∀ (isLt : j' < arr.size), (insertSorted arr ⟨j', isLt⟩).size = arr.size
> isLt : j' + 1 < arr.size
> x✝ : Ordering
> heq✝ : compare arr[j'] arr[j' + 1] = Ordering.gt
> ⊢ (insertSorted (arr.swap j' (j' + 1) ⋯ ⋯) ⟨j', ⋯⟩).size = arr.size
> ```

与其为这两个简单情况编写证明，不如在 `split` 后添加 `<;> try rfl`， 这样这两个直接的情况会立即消失，只留下一个目标：

```lean
theorem insert_sorted_size_eq [Ord α] (arr : Array α) (i : Fin arr.size) :
    (insertSorted arr i).size = arr.size := by
  match i with
  | ⟨j, isLt⟩ =>
    induction j with
    | zero => simp [insertSorted]
    | succ j' ih =>
      simp [insertSorted]
      split <;> try rfl
```

> **Lean Error**
>
> ```text
> unsolved goals
> case h_3
> α : Type u_1
> inst✝ : Ord α
> arr : Array α
> i : Fin arr.size
> j' : Nat
> ih : ∀ (isLt : j' < arr.size), (insertSorted arr ⟨j', isLt⟩).size = arr.size
> isLt : j' + 1 < arr.size
> x✝ : Ordering
> heq✝ : compare arr[j'] arr[j' + 1] = Ordering.gt
> ⊢ (insertSorted (arr.swap j' (j' + 1) ⋯ ⋯) ⟨j', ⋯⟩).size = arr.size
> ```

不幸的是，归纳假设不足以证明这个目标。归纳假设指出对 `arr` 调用 `insertSorted` 不会改变大小， 但证明目标是要证明用交换的结果来进行递归调用的结果不会改变大小。成功完成证明需要一个归纳假设， 该假设适用于传递给 `insertSorted` 的任何数组，以及作为参数的更小的索引。

可以使用 `induction` 策略的 `generalizing` 选项来获得强归纳假设。 此选项会将语境中的附加假设引入到一个语句中，该语句用于生成基本情况、归纳假设和在归纳步骤中显示的目标。 对 `arr` 进行推广会产生更强的假设：

```lean
theorem insert_sorted_size_eq [Ord α] (arr : Array α) (i : Fin arr.size) :
    (insertSorted arr i).size = arr.size := by
  match i with
  | ⟨j, isLt⟩ =>
    induction j generalizing arr with
    | zero => simp [insertSorted]
    | succ j' ih =>
      simp [insertSorted]
      split <;> try rfl
```

在生成的证明目标中，`arr` 现在是归纳假设中「对于所有」语句的一部分：

> **Lean Error**
>
> ```text
> unsolved goals
> case h_3
> α : Type u_1
> inst✝ : Ord α
> j' : Nat
> ih : ∀ (arr : Array α) (i : Fin arr.size) (isLt : j' < arr.size), (insertSorted arr ⟨j', isLt⟩).size = arr.size
> arr : Array α
> i : Fin arr.size
> isLt : j' + 1 < arr.size
> x✝ : Ordering
> heq✝ : compare arr[j'] arr[j' + 1] = Ordering.gt
> ⊢ (insertSorted (arr.swap j' (j' + 1) ⋯ ⋯) ⟨j', ⋯⟩).size = arr.size
> ```

然而，整个证明开始变得难以控制。 下一步是引入一个变量表示交换结果的长度，证明它等于`arr.size` ，然后证明这个变量也等于递归调用产生的数组的长度。 之后可以将这些相等语句链接在一起来证明目标。 然而，使用函数归纳法要容易得多：

```lean
theorem insert_sorted_size_eq [Ord α]
    (arr : Array α) (i : Fin arr.size) :
    (insertSorted arr i).size = arr.size := by
  fun_induction insertSorted with
  | case1 arr => skip
  | case2 arr i this isLt => skip
  | case3 arr i this isEq => skip
  | case4 arr i this isGt ih => skip
```

第一个目标是索引 `0` 的情况。 在这里，数组没有被修改，因此证明其大小未被修改不需要任何复杂的步骤：

> **Lean Error**
>
> ```text
> unsolved goals
> case case1
> α : Type u_1
> inst✝ : Ord α
> arr✝ arr : Array α
> isLt✝ : 0 < arr.size
> ⊢ arr.size = arr.size
> ```

接下来的两个目标是相同的，涵盖了元素比较的 `.lt` 和 `.eq` 情况。 局部假设 `isLt` 和 `isEq` 将允许选择 `match` 的正确分支：

> **Lean Error**
>
> ```text
> unsolved goals
> case case2
> α : Type u_1
> inst✝ : Ord α
> arr✝ arr : Array α
> i : Nat
> this : i + 1 < arr.size
> isLt : compare arr[i] arr[⟨i.succ, this⟩] = Ordering.lt
> ⊢ (match compare arr[i] arr[⟨i.succ, this⟩] with
>     | Ordering.lt => arr
>     | Ordering.eq => arr
>     | Ordering.gt => insertSorted (arr.swap i ↑⟨i.succ, this⟩ ⋯ ⋯) ⟨i, ⋯⟩).size =
>   arr.size
> ```

> **Lean Error**
>
> ```text
> unsolved goals
> case case3
> α : Type u_1
> inst✝ : Ord α
> arr✝ arr : Array α
> i : Nat
> this : i + 1 < arr.size
> isEq : compare arr[i] arr[⟨i.succ, this⟩] = Ordering.eq
> ⊢ (match compare arr[i] arr[⟨i.succ, this⟩] with
>     | Ordering.lt => arr
>     | Ordering.eq => arr
>     | Ordering.gt => insertSorted (arr.swap i ↑⟨i.succ, this⟩ ⋯ ⋯) ⟨i, ⋯⟩).size =
>   arr.size
> ```

在最后一种情况下，一旦 `match` 被归约，还需要做一些工作来证明插入的下一步保留了数组的大小。 特别是，归纳假设指出下一步的大小等于交换结果的大小，但期望的结论是它等于原始数组的大小：

> **Lean Error**
>
> ```text
> unsolved goals
> case case4
> α : Type u_1
> inst✝ : Ord α
> arr✝ arr : Array α
> i : Nat
> this : i + 1 < arr.size
> isGt : compare arr[i] arr[⟨i.succ, this⟩] = Ordering.gt
> ih : (insertSorted (arr.swap i ↑⟨i.succ, this⟩ ⋯ ⋯) ⟨i, ⋯⟩).size = (arr.swap i ↑⟨i.succ, this⟩ ⋯ ⋯).size
> ⊢ (match compare arr[i] arr[⟨i.succ, this⟩] with
>     | Ordering.lt => arr
>     | Ordering.eq => arr
>     | Ordering.gt => insertSorted (arr.swap i ↑⟨i.succ, this⟩ ⋯ ⋯) ⟨i, ⋯⟩).size =
>   arr.size
> ```

Lean 库包含定理 ，它指出交换数组的两个元素不会改变其大小。 默认情况下，`grind` 不使用这个事实，但是一旦指示它这样做，它就可以处理所有四种情况：

```lean
theorem insert_sorted_size_eq [Ord α]
    (arr : Array α) (i : Fin arr.size) :
    (insertSorted arr i).size = arr.size := by
  fun_induction insertSorted <;> grind
```

这个证明现在可以用来替换 `insertionSortLoop` 中的 `sorry`。 特别是，这个定理允许 `grind` 成功：

```lean
def insertionSortLoop [Ord α] (arr : Array α) (i : Nat) : Array α :=
  if h : i < arr.size then
    have : (insertSorted arr ⟨i, h⟩).size - (i + 1) < arr.size - i := by
      grind [insert_sorted_size_eq]
    insertionSortLoop (insertSorted arr ⟨i, h⟩) (i + 1)
  else
    arr
termination_by arr.size - i
```

### 驱动函数 {#insertion-sort-driver-function}

插入排序本身会调用`insertionSortLoop` ，以将数组中已排序区域与未排序区域的分界索引初始化为 `0`：

```lean
def insertionSort [Ord α] (arr : Array α) : Array α :=
   insertionSortLoop arr 0
```

一些快速测试表明该函数至少不是明显错误的：

```lean
#eval insertionSort #[3, 1, 7, 4]
```

> **Output**
>
> ```text
> #[1, 3, 4, 7]
> ```

```lean
#eval insertionSort #[ "quartz", "marble", "granite", "hematite"]
```

> **Output**
>
> ```text
> #["granite", "hematite", "marble", "quartz"]
> ```

### 它真的是插入排序吗？ {#insertion-sort-in-place}

插入排序被 *定义* 为原地排序算法。尽管它具有二次最差运行时间，但它仍然有用， 因为它是一种稳定的排序算法，不会分配额外的空间，并且可以有效处理几乎已排序的数据。 如果内层循环的每次迭代都分配一个新数组，那么该算法就不会 *真正* 成为插入排序。

Lean 的数组操作（例如 `Array.set` 和`Array.swap` ）会检查所讨论的数组的引用计数是否大于 1。 如果是，则该数组对代码的多个部分可见，这意味着它必须被复制。 否则，Lean 将不再是一种纯函数式语言。但是，当引用计数恰好为 1 时，没有其他潜在的值观察者。 在这种情况下，数组原语会就地改变数组。程序其他不知道的部分不会对它造成破坏。

Lean 的证明逻辑在纯函数式程序的级别上，而非在底层实现上工作。 这意味着发现程序是否不必要地复制了数据的最好方法是测试它。 在需要改变的每个点添加对 `dbgTraceIfShared` 的调用，当所讨论的值有多个引用时， 它会将提供的消息打印到 `stderr`。

插入排序刚好有一个地方有复制而非改变的风险：调用 。 将  替换为  会让程序在无法改变数组时发出 `shared RC array to swap`。 然而，对程序的这一更改也会更改证明，因为现在调用了一个附加函数。 添加一个局部假设，即  保留其参数的长度，并将其添加到对 `simp` 的一些调用中，足以修复程序和证明。

插入排序的完整形式化验证代码为：

```lean
def insertSorted [Ord α] (arr : Array α) (i : Fin arr.size) : Array α :=
  match i with
  | ⟨0, _⟩ => arr
  | ⟨i' + 1, _⟩ =>
    have : i' < arr.size := by
      grind
    match Ord.compare arr[i'] arr[i] with
    | .lt | .eq => arr
    | .gt =>
      have : (dbgTraceIfShared "array to swap" arr).size = arr.size := by
        grind [dbgTraceIfShared]
      insertSorted
        ((dbgTraceIfShared "array to swap" arr).swap i' i)
        ⟨i', by grind [dbgTraceIfShared]⟩

theorem insert_sorted_size_eq [Ord α]
    (arr : Array α) (i : Fin arr.size) :
    (insertSorted arr i).size = arr.size := by
  fun_induction insertSorted <;> grind [dbgTraceIfShared]

def insertionSortLoop [Ord α] (arr : Array α) (i : Nat) : Array α :=
  if h : i < arr.size then
    have : (insertSorted arr ⟨i, h⟩).size - (i + 1) < arr.size - i := by
      grind [insert_sorted_size_eq]
    insertionSortLoop (insertSorted arr ⟨i, h⟩) (i + 1)
  else
    arr
termination_by arr.size - i

def insertionSort [Ord α] (arr : Array α) : Array α :=
  insertionSortLoop arr 0
```

要检查形式化验证是否实际起作用，需要一点技巧。首先，当所有参数在编译时都已知时， Lean 编译器会积极地优化函数调用。仅仅编写一个将 `insertionSort` 应用于大数组的程序是不够的， 因为生成的编译代码可能只包含已排序的数组作为常量。确保编译器不会优化排序例程的最简单方法是从 `stdin` 读取数组。其次，编译器会执行死代码消除。如果从未使用 `let` 绑定的变量， 则向程序中添加额外的 `let` 并不一定会导致运行代码中更多的引用。为了确保不会完全消除额外的引用， 重点在于确保以某种方式使用了额外的引用。

测试形式化验证代码的第一步是编写`getLines` ，它从标准输入读取一行数组：

```lean
def getLines : IO (Array String) := do
  let stdin ← IO.getStdin
  let mut lines : Array String := #[]
  let mut currLine ← stdin.getLine
  while !currLine.isEmpty do
     -- Drop trailing newline:
    lines := lines.push (currLine.dropEnd 1).copy
    currLine ← stdin.getLine
  pure lines
```

`IO.FS.Stream.getLine` 返回一行完整的文本，包括结尾的换行。当到达文件结尾标记时，它返回`""` 。

接下来，需要两个单独的 `main` 例程。两者都从标准输入读取要排序的数组， 确保在编译时不会用它们的返回值替换对 `insertionSort` 的调用。然后两者都打印到控制台， 确保对 `insertionSort` 的调用不会被完全优化掉。其中一个只打印排序后的数组， 而另一个同时打印排序后的数组和原始数组。第二个函数应该触发一个警告， 即 `Array.swap` 必须分配一个新数组：

```lean
def mainUnique : IO Unit := do
  let lines ← getLines
  for line in insertionSort lines do
    IO.println line

def mainShared : IO Unit := do
  let lines ← getLines
  IO.println "--- Sorted lines: ---"
  for line in insertionSort lines do
    IO.println line

  IO.println ""
  IO.println "--- Original data: ---"
  for line in lines do
    IO.println line
```

实际的 `main` 只需根据提供的命令行参数选择两个 main 活动二者之一：

```lean
def main (args : List String) : IO UInt32 := do
  match args with
  | ["--shared"] => mainShared; pure 0
  | ["--unique"] => mainUnique; pure 0
  | _ =>
    IO.println "Expected either \"--shared\" or \"--unique\""
    pure 1
```

在没有参数的情况下运行它会产生预期的用法信息：

文件 `test-data` 包含以下岩石：

```text
schist
feldspar
diorite
pumice
obsidian
shale
gneiss
marble
flint

```

对这些岩石使用形式化验证的插入排序，结果按字母顺序打印出来：

然而，保留对原始数组的引用的版本会导致对 `Array.swap` 的第一次调用在 `stderr` 上发出通知（即 `shared RC array to swap`）：

仅出现一个 `shared RC` 通知这一事实意味着数组仅被复制了一次。 这是因为由对 `Array.swap` 的调用产生的副本本身是唯一的，因此不需要进行进一步的复制。 在命令式语言中，由于忘记在按引用传递数组之前显式复制数组，可能会导致微妙的 Bug。 在运行 `sort --shared` 时，数组会安需复制，以保持 Lean 程序的纯函数语义，但仅此而已。

### 其他可变性的机会 {#insertion-sort-other-mutation-opportunities}

当引用唯一时，使用修改而非复制并不仅限于数组更新操作。 Lean 还会尝试「回收」引用计数即“将降至零的构造函数，重新使用它们而不是分配新数据。 这意味着，例如，`List.map` 将原地修改链表，至少在无人能注意到的情况下。 优化 Lean 代码中的热循环最重要的步骤之一是确保被修改的数据不会被从多个位置引用。

### 练习 {#insertion-sort-exercises}

- 编写一个反转数组的函数。测试如果输入数组的引用计数为一，则你的函数不会分配一个新数组。

- 为数组实现归并排序或快速排序。证明你的实现会停机，并测试它不会分配比预期更多的数组。这是一个具有挑战性的练习！

## 特殊类型 {#runtime-special-types}

理解数据在内存中的表示非常重要。通常，可以从数据类型的定义中理解它的表示。 每个构造子对应于内存中的一个对象，该对象有一个包含标记和引用计数的头。 构造子的参数分别由指向其他对象的指针表示。换句话说，`List` 实际上是一个链表， 从 `structure` 中提取一个字段实际上只是跟随一个指针。

然而，这个规则有一些重要的例外。编译器对许多类型进行了特殊处理。 例如，类型 `UInt32` 被定义为`Fin (2 ^ 32)` ，但在运行时它会被替换为基于机器字的实际原生实现。 类似地，尽管 `Nat` 的定义暗示了一个类似于 `List Unit` 的实现， 但实际的运行时表示会对足够小的数字使用立即（immediate）机器字， 对较大的数字则使用高效的任意精度算术库。Lean 编译器会将使用模式匹配的定义转换为与其表示对应的适当操作， 并且对加法和减法等操作的调用会被映射到底层算术库中的快速操作。 毕竟，加法不应该花费与加数大小成线性的时间。

由于某些类型具有特殊表示，因此在使用它们时需要小心。 这些类型中的大多数由编译器特殊处理的 `structure` 组成。对于这些结构体， 直接使用构造子或字段访问器可能会触发从高效表示到方便证明的低效表示的昂贵转换。 例如， 被定义为包含字符列表的结构体，但字符串的运行时表示使用了 UTF-8， 而非指向字符的指针链表。将构造子应用于字符列表会创建一个以 UTF-8 编码它们的字节数组， 而访问结构体的字段需要线性时间来解码 UTF-8 的表示并分配一个链表。数组的表示方式类似。 从逻辑角度来看，数组是包含数组元素列表的结构体，但运行时表示则是一个动态大小的数组。 在运行时，构造子会将列表转换为数组，而字段访问器则会在数组中分配一个链表。 编译器用高效的版本替换了各种数组操作，这些版本在可能的情况下会改变数组，而非分配一个新的数组。

类型本身和命题的证明都会从编译后的代码中完全擦除。换句话说，它们不会占用任何空间， 证明过程中可能执行的任何计算也同样会被擦除， 这意味着证明可以利用字符串和数组作为归纳定义列表的简便接口，包括使用归纳法来证明它们， 而不会在程序运行时施加缓慢的转换步骤。对于这些内置类型，数据的简便逻辑表示并不意味着程序一定会很慢。

如果一个结构体类型只有一个非类型，非证明的字段，那么构造子自身会在运行时消失， 并被替换为其单个参数。换句话说，其子类型与其底层类型完全相同，不会带有额外的间接层。 同样，`Fin` 在内存中只是`Nat` ，并且可以创建单字段结构体来跟踪 `Nat` 或 `String` 的不同用法， 而无需支付性能损失。如果一个构造子没有非类型，非证明的参数，那么该构造子也会消失， 并被一个常量值替换，否则指针将用于该常量值。这意味着`true` 、`false` 和 `none` 是常量值， 而非指向堆分配对象的指针。

以下类型拥有特殊的表示：

| 类型 | 逻辑表示 | 运行时表示 |
| --- | --- | --- |
| `Nat` | 一元（Unary），每个 `Nat.succ` 都有一个指针 | 高效的任意精度整数 |
| `Int` | 一个和类型（Sum Type），具有正值或负值的构造子，每个都包含一个 `Nat` | 高效的任意精度整数 |
| `BitVec w` | 一个具有适当界限 `2^w` 的 `Fin` | 高效的任意精度整数 |
| `UInt8`, `UInt16`, `UInt32`, `UInt64`, `USize` | 正确宽度的位向量 | 固定精度机器整数 |
| `Int8`, `Int16`, `Int32`, `Int64`, `ISize` | 相同宽度的包装无符号整数 | 固定精度机器整数 |
| `Char` | 一个 `UInt32` 配对一个它是有效代码点的证明 | 普通字符 |
| `String` | 结构体，包含名为 `toByteArray` 的 `ByteArray` 字段和数组是合法 UTF-8 编码的证明 | UTF-8 编码的字符串和字符数 |
| `Array α` | 一个结构体，包含一个 `List α` 在名为 `toList` 的字段中 | 指向 `α` 值的指针的打包数组 |
| `Sort u` | 一个类型 | 完全擦除 |
| 命题的证明 | 当被视为证据类型时，命题所暗示的任何数据 | 完全擦除 |

### 练习 {#runtime-special-types-exercise}

 的定义 没有利用 Lean 将  编译为高效类型的优势。 在运行时，它本质上是一个链表。 或者，可以定义一个子类型，允许在内部使用 Lean 的快速  类型，如 子类型的初始部分 所述。 在运行时，证明将被擦除。 因为生成的结构体只有一个数据字段，所以它被表示为该字段，这意味着  的这种新表示与  的表示相同。

在证明了定理 `∀ {n k : Nat}, n ≠ 0 → k ≠ 0 → n + k ≠ 0` 之后，为 `Pos` 的这种新表示定义 `ToString` 和 `Add` 的实例。然后，定义 `Mul` 的实例，并在此过程中证明任何必要的定理。

## 总结 {#programs-proofs-summary}

### 尾递归 {#programs-proofs-tail-recursion}

尾递归是一种递归，其中递归调用的结果会立即返回，而非以其他方式使用。 这些递归调用称为「尾调用」。尾调用很有趣，因为它们可以编译成跳转指令而非调用指令， 并且可以重新使用当前栈帧，而非压入新的一帧。换句话说，尾递归函数实际上就是循环。

使递归函数更快的常用方法是使用累加器传递风格对其进行重写。 它不使用调用栈来记住如何处理递归调用的结果，而是使用一个名为「累加器」的附加参数来收集此信息。 例如，用于反转列表的尾递归函数的累加器按相反顺序包含已经处理过的列表项。

在 Lean 中，只有自尾调用（self-tail-call）会被优化为循环。 换句话说，两个以互相尾调用结束的函数不会被优化。

### 引用计数与原地更新 {#programs-proofs-reference-counting}

与 Java、C# 和大多数 JavaScript 实现中那样使用跟踪垃圾收集器不同， Lean 使用引用计数进行内存管理。这意味着内存中的每个值都包含一个字段， 该字段跟踪引用它的其他值的数量，并且运行时系统在引用出现或消失时维护这些计数。 引用计数也用在了 Python、PHP 和 Swift 中。

当要求分配一个新对象时，Lean 的运行时系统能够回收引用计数降为零的现有对象。 此外，如果数组的引用计数为一，则数组操作（如 `Array.set` 和`Array.swap` ）将修改原数组， 而非分配一个修改后的副本。如果 `Array.swap` 持有对数组的唯一引用， 那么程序的其他部分就无法分辨它是被改变了还是被复制了。

在 Lean 中编写高效的代码需要使用尾递归，并小心确保大数组被唯一使用。 虽然可以通过检查函数的定义来识别尾调用，但了解一个值是否被唯一引用可能需要阅读整个程序。 调试辅助函数 `dbgTraceIfShared` 可以用在程序的关键位置来检查一个值是否被共享。

### 证明程序的正确性 {#programs-proofs-proving-programs-correct}

以累加器传递样式重写程序，或进行其他使程序运行更快的转换，也可能会让程序更难理解。 保留程序的原始版本（正确性更加明显）是有用的，然后将其用作优化版本的可执行规范。 虽然单元测试等技术在 Lean 中与在任何其他语言中一样有效， 但 Lean 还允许使用数学证明来完全确保函数的两个版本对 **所有** 可能的输入返回相同的结果。

通常，证明两个函数相等是使用函数外延性（`funext` 策略）完成的， 该原则指出如果两个函数对每个输入都返回相同的值，则它们相等。 如果函数是递归的，那么归纳法通常是证明它们输出相同的好方法。 通常，函数的递归定义会对某个特定参数进行递归调用；这个参数是归纳的好选择。 在某些情况下，归纳假设不够强。 解决这个问题通常需要思考如何构建定理陈述的更通用版本，以提供足够强的归纳假设。 特别是，为了证明一个函数等价于一个累加器传递版本， 需要一个将任意初始累加器值与原始函数的最终结果联系起来的定理陈述。

### 安全的数组索引 {#programs-proofs-safe-array-indices}

类型 `Fin n` 表示严格小于 `n` 的自然数。 `Fin` 是“finite”（有限）的缩写。 与子类型一样，`Fin n` 是一个包含 `Nat` 和证明该 `Nat` 小于 `n` 的结构。 不存在类型为 `Fin 0` 的值。

如果 `arr` 是一个`Array α` ，那么 `Fin arr.size` 总是包含一个适合作为 `arr` 索引的数字。

Lean 为 `Fin` 提供了大多数有用的数字类型类的实例。 `Fin` 的 `OfNat` 实例执行模运算，而不是在提供的数字大于 `Fin` 可以接受的范围时在编译时失败。

### 临时证明 {#programs-proofs-provisional-proofs}

有时，假装一个陈述已被证明而实际上没有做证明工作是有用的。 当确保一个陈述的证明适用于某些任务时，这很有用，例如在另一个证明中进行重写， 确定数组访问是安全的，或者表明递归调用是在比原始参数更小的值上进行的。 花时间证明某件事，结果却发现其他证明会更有用，这是非常令人沮丧的。

`sorry` 策略使 Lean 临时接受一个陈述，就好像它是一个真正的证明一样。 它可以被看作类似于 C# 中抛出 `NotImplementedException` 的存根方法。 任何依赖于 `sorry` 的证明在 Lean 中都会包含一个警告。

小心！ `sorry` 策略可以证明*任何*陈述，甚至是错误的陈述。 证明 `3 < 2` 可能会导致越界数组访问持续到运行时，从而意外地使程序崩溃。 在开发过程中使用 `sorry` 很方便，但将其保留在代码中是危险的。

### 证明终止性 {#programs-proofs-proving-termination}

当一个递归函数不使用结构体递归时，Lean 无法自动确定它是否停机。 在这些情况下，该函数可以用 `partial` 标记为偏函数。但是，也可以提供证明函数停机的证明。

偏函数有一个关键的缺点：它们不能在类型检查或证明中展开。 这意味着 Lean 作为交互式定理证明器的价值不能应用于它们。 此外，证明一个预期停机的函数实际上总是停机，可以消除更多潜在的 bug 来源。

递归函数末尾允许的 `termination_by` 子句可用于指定递归函数停机的原因。 该子句将函数的参数映射到一个表达式，该表达式预期在每次递归调用时都会变小。 可能减小的表达式的示例包括不断增长的数组索引与数组大小之间的差、 每次递归调用时减半的列表长度，或一对列表，其中恰好一个在每次递归调用时都会缩小。

Lean 包含的证明自动化可以自动确定某些表达式在每次调用时都会缩小，但许多有趣的程序需要手动证明。 这些证明可以使用 `have` 提供，`have` 是 `let` 的一个版本，旨在局部提供证明而非值。

编写递归函数的一个好方法是从声明它们为 `partial` 开始，并通过测试调试它们， 直到它们返回正确的答案。然后，可以删除 `partial` 并用 `termination_by` 子句替换它。 Lean 会在需要证明的每个递归调用上放置错误高亮，其中包含需要证明的语句。 每个这样的语句都可以放在 `have` 中，证明为 `sorry`。 如果 Lean 接受该程序并且它仍然通过测试，最后一步就是实际证明使 Lean 接受它的定理。 这种方法可以防止浪费时间来证明一个有缺陷的程序的停机性。
