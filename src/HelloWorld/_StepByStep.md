## 逐步执行 {#step-by-step}

`do` 块可以逐行执行。从前一节的程序开始：

```lean
  let stdin ← IO.getStdin
  let stdout ← IO.getStdout
  stdout.putStrLn "How would you like to be addressed?"
  let input ← stdin.getLine
  let name := input.dropEndWhile Char.isWhitespace
  stdout.putStrLn s!"Hello, {name}!"
```

### 标准 IO {#stdio}

第一行是`let stdin ← IO.getStdin` ，而其余部分是：

```lean
  let stdout ← IO.getStdout
  stdout.putStrLn "How would you like to be addressed?"
  let input ← stdin.getLine
  let name := input.dropEndWhile Char.isWhitespace
  stdout.putStrLn s!"Hello, {name}!"
```

要执行使用 `←` 的 `let` 语句，首先求值箭头右侧的表达式（本例中是`IO.getStdin` ）。 因为这个表达式只是一个变量，所以查找其值。得到的值是内置的原语 `IO` 活动。 下一步是执行这个 `IO` 活动，得到一个表示标准输入流的值，其类型为`IO.FS.Stream` 。 然后在 `do` 块的其余部分中，标准输入与箭头左侧的名称（这里是`stdin` ）关联。

执行第二行 `let stdout ← IO.getStdout` 的过程类似。 首先，求值表达式`IO.getStdout` ，产生一个将返回标准输出的 `IO` 活动。 接下来，执行这个活动，实际返回标准输出。 最后，将此值与 `do` 块的其余部分关联起来，并命名为`stdout` 。

### 提问 {#asking-a-question}

现在已经有了 `stdin` 和`stdout` ，该代码块的其余部分包括一个问题和一个答案：

```lean
  stdout.putStrLn "How would you like to be addressed?"
  let input ← stdin.getLine
  let name := input.dropEndWhile Char.isWhitespace
  stdout.putStrLn s!"Hello, {name}!"
```

块中的第一个语句  由一个表达式组成。 要执行表达式，首先要对其求值。 在这种情况下， 的类型是 。 这意味着它是一个接受流和字符串的函数，返回一个  活动。 表达式使用 访问器记法 进行函数调用。 此函数应用于两个参数：标准输出流和字符串。 表达式的值是一个  活动，它将把字符串和换行符写入输出流。 找到这个值后，下一步是执行它，这会导致字符串和换行符实际写入 。 仅由表达式组成的语句不引入任何新变量。

代码块中的下一个语句是`let input ← stdin.getLine` 。 `IO.FS.Stream.getLine` 的类型是`IO.FS.Stream → IO String` ，这意味着它是从流到将返回字符串的 `IO` 活动的函数。 这又是访问器记法的一个例子。 执行这个 `IO` 活动，程序等待用户输入完整的一行。 假设用户写入 “`David`”。 得到的行（`"David\n"`）与 `input` 关联，其中转义序列 `\n` 表示换行符。

```lean
  let name := input.dropEndWhile Char.isWhitespace
  stdout.putStrLn s!"Hello, {name}!"
```

下一行  是一个 `let` 语句。 与该程序中的其他 `let` 语句不同，它使用 `:=` 而不是 `←`。 这意味着表达式将被求值，但结果值不需要是  活动，也不会被执行。 在这种情况下， 接受一个字符串和一个字符上的谓词，并返回一个新字符串，从中删除了字符串末尾满足谓词的所有字符。 例如，

```lean
#eval "Hello!!!".dropEndWhile (· == '!')
```

会产生

> **Output**
>
> ```text
> Hello
> ```

以及

```lean
#eval "Hello...   ".dropEndWhile (fun c => not (c.isAlphanum))
```

产生

> **Output**
>
> ```text
> Hello
> ```

其中所有非字母数字字符都从字符串的右侧被删除。 在程序的当前行中，空白字符（包括换行符）从输入字符串的右侧被删除，得到 ，它与  关联，用于块的其余部分。

### 问候用户 {#greeting}

`do` 块中剩下要执行的只有一个语句：

```lean
  stdout.putStrLn s!"Hello, {name}!"
```

传递给 `putStrLn` 的字符串参数通过字符串插值构造，产生字符串`"Hello, David!"` 。 由于这个语句是一个表达式，它被求值以产生一个 `IO` 活动，该活动将把这个字符串和换行符打印到标准输出。 一旦表达式被求值，生成的 `IO` 活动就被执行，产生问候语。

### `IO` 活动作为值 {#actions-as-values}

在上面的描述中，可能很难看出为什么求值表达式和执行 `IO` 活动之间的区别是必要的。 毕竟，每个活动都在产生后立即执行。 为什么不像其他语言那样在求值期间简单地执行副作用呢？

答案有两个。首先，将求值与执行分开意味着程序必须明确说明哪些函数可以产生副作用。由于没有副作用的程序部分更适合数学推理，无论是在程序员的头脑中还是使用 Lean 的形式化证明工具，这种分离可以更容易地避免错误。 其次，并非所有的 `IO` 活动都需要在产生时立即执行。在不执行活动的情况下提及活动的能力允许普通函数用作控制结构。

例如，函数 `twice` 接受一个 `IO` 活动作为其参数，返回一个将执行参数活动两次的新活动。

```lean
def twice (action : IO Unit) : IO Unit := do
  action
  action
```

执行

```lean
twice (IO.println "shy")
```

会打印出

> **Output**
>
> ```text
> shy
> shy
> ```

这可以推广为运行底层活动任意次数的版本：

```lean
def nTimes (action : IO Unit) : Nat → IO Unit
  | 0 => pure ()
  | n + 1 => do
    action
    nTimes action n
```

在 `Nat.zero` 的基本情况中，结果是`pure ()` 。 函数 `pure` 创建一个没有副作用的 `IO` 活动，但返回 `pure` 的参数，在本例中是 `Unit` 的构造器。 作为一个什么也不做且不返回任何有趣内容的活动，`pure ()` 既非常无聊又非常有用。 在递归步骤中，使用 `do` 块创建一个活动，该活动首先执行`action` ，然后执行递归调用的结果。 执行 `#eval nTimes (IO.println "Hello") 3` 会产生以下输出：

> **Output**
>
> ```text
> Hello
> Hello
> Hello
> ```

除了将函数用作控制结构外，`IO` 活动是一等值的事实意味着它们可以保存在数据结构中以供以后执行。 例如，函数 `countdown` 接受一个 `Nat` 并返回未执行的 `IO` 活动列表，每个 `Nat` 对应一个：

```lean
def countdown : Nat → List (IO Unit)
  | 0 => [IO.println "Blast off!"]
  | n + 1 => IO.println s!"{n + 1}" :: countdown n
```

这个函数没有副作用，不打印任何东西。 例如，它可以应用于一个参数，并且可以检查结果活动列表的长度：

```lean
def from5 : List (IO Unit) := countdown 5
```

这个列表包含六个元素（每个数字一个，加上零对应的 `"Blast off!"` 活动）：

```lean
#eval from5.length
```

> **Output**
>
> ```text
> 6
> ```

函数 `runActions` 接受活动列表并构造一个按顺序运行所有活动的单个活动：

```lean
def runActions : List (IO Unit) → IO Unit
  | [] => pure ()
  | act :: actions => do
    act
    runActions actions
```

其结构本质上与 `nTimes` 相同，除了不是为每个 `Nat.succ` 执行一个活动，而是要执行每个 `List.cons` 下的活动。 类似地，`runActions` 本身不运行活动。 它创建一个将运行它们的新活动，该活动必须放在作为 `main` 一部分执行的位置：

```lean
def main : IO Unit := runActions from5
```

运行这个程序会产生以下输出：

> **Output**
>
> ```text
> 5
> 4
> 3
> 2
> 1
> Blast off!
> ```

运行这个程序时会发生什么？ 第一步是求值`main` 。这按如下方式进行：

```lean
main
===>
runActions from5
===>
runActions (countdown 5)
===>
runActions
  [IO.println "5",
   IO.println "4",
   IO.println "3",
   IO.println "2",
   IO.println "1",
   IO.println "Blast off!"]
===>
do IO.println "5"
   IO.println "4"
   IO.println "3"
   IO.println "2"
   IO.println "1"
   IO.println "Blast off!"
   pure ()
```

得到的 `IO` 活动是一个 `do` 块。 然后一次执行 `do` 块的每个步骤，产生预期的输出。 最后一步 `pure ()` 没有任何效果，它的存在只是因为 `runActions` 的定义需要一个基本情况。

### 练习 {#step-by-step-exercise}

在纸上逐步执行以下程序：

```lean
def main : IO Unit := do
  let englishGreeting := IO.println "Hello!"
  IO.println "Bonjour!"
  englishGreeting
```

在逐步执行程序时，识别何时求值表达式以及何时执行 `IO` 活动。 当执行 `IO` 活动导致副作用时，写下来。 完成后，用 Lean 运行程序并仔细检查您对副作用的预测是否正确。
