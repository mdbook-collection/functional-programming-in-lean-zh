# Hello, World! {#hello-world}

虽然 Lean 被设计为一个丰富的交互式环境，程序员无需离开他们最喜欢的文本编辑器， 就能从语言中获得相当多的反馈，但它同时也是一门可以编写现实程序的语言。 这意味着它还具有批量编译器、构建系统、包管理器以及编写程序所需的一切工具。

上一章介绍了 Lean 函数式编程的基础知识，本章将解释如何开始一个编程项目、编译它并运行出结果。运行并与环境交互的程序（例如通过读取标准输入或创建文件）很难和将计算理解为数学表达式的求值相协调。除了介绍 Lean 构建工具之外，本章还提供了一种思考函数式程序与世界如何交互的方法。

## 运行程序 {#running-a-program}

运行 Lean 程序最简单的方法是使用 Lean 可执行文件的 `--run` 选项。 创建一个名为 `Hello.lean` 的文件并输入以下内容：

```lean
def main : IO Unit := IO.println "Hello, world!"
```

然后，从命令行运行：

```bash
$ lean --run Hello.lean
```

```text
lean --run Hello.lean
```

程序显示 `Hello, world!` 并退出。

### 问候语的剖析 {#hello-world-parts}

当使用 `--run` 选项调用 Lean 时，它会调用程序的 `main` 定义。 对于不从命令行接受参数的程序，`main` 的类型应该是`IO Unit` 。 这意味着 `main` 不是一个函数，因为它的类型中没有箭头 (`→`)。 `main` 不是一个具有副作用的函数，而是由要执行的效果的描述组成。

正如 前一章 所讨论的， 是最简单的归纳类型。 它有一个名为  的构造器，不接受任何参数。 C 语言传统中的语言有一个 `void` 函数的概念，它不返回任何值。 在 Lean 中，所有函数都接受一个参数并返回一个值，而使用  类型可以表示没什么参数或返回值。 如果  表示一比特信息，那么  表示零比特信息。

`IO α` 是一个程序类型，当执行时，它会抛出异常或返回 `α` 类型的值。 在执行期间，该程序可能具有副作用。这些程序被称为 `IO` **活动（Action）**。 Lean 区分表达式的 **求值（Evaluation）**（严格遵循用变量值替换值和无副作用地归约子表达式的数学模型）和 `IO` 活动的 **执行（Execution）**（依赖外部系统与世界交互）。 `IO.println` 是一个从字符串到 `IO` 活动的函数，当执行时，它会将给定字符串写入标准输出。 因为此活动在发出字符串的过程中不读取环境中任何有趣的信息，所以 `IO.println` 的类型是`String → IO Unit` 。 如果它确实返回了有趣的东西，那么 `IO` 活动的类型将不是`Unit` 。

### 函数式编程与副作用 {#fp-effects}

Lean 的计算模型基于数学表达式的求值，其中变量被赋予一个不随时间变化的值。 求值表达式的结果不会改变，再次求值相同的表达式总是会产生相同的结果。

另一方面，有用的程序必须与世界交互。 一个既不执行输入也不执行输出的程序无法向用户请求数据、在磁盘上创建文件或打开网络连接。 Lean 是用 Lean 本身编写的，Lean 编译器当然会读取文件、创建文件并与文本编辑器交互。 一个总是产生相同结果的语言如何支持读取磁盘文件的程序，而这些文件的内容可能会随时间变化呢？

这种明显的矛盾可以通过对副作用的不同思考方式来解决。 想象一家出售咖啡和三明治的咖啡馆。 这家咖啡馆有两名员工：一名厨师负责完成订单，一名柜台工作人员负责与顾客互动并下订单。 厨师是一个脾气暴躁的人，他真的不喜欢与外界接触，但他非常擅长始终如一地提供咖啡馆闻名的食物和饮料。 然而，为了做到这一点，厨师需要安静，不能被打扰交谈。 柜台工作人员很友好，但在厨房里完全无能。 顾客与柜台工作人员互动，柜台工作人员将所有实际烹饪委托给厨师。 如果厨师对顾客有疑问，例如澄清过敏，他们会给柜台工作人员发一张小纸条，柜台工作人员与顾客互动并将结果传回给厨师。

在这个类比中，厨师就是 Lean 语言。 当收到订单时，厨师忠实而一致地提供所需的东西。 柜台工作人员是周围的运行时系统，它与世界交互，可以接受付款、分发食物并与顾客交谈。 两位员工共同承担餐厅的所有职能，但他们的职责是分开的，每个人都执行他们最擅长的任务。 正如让顾客远离可以使厨师专注于制作真正出色的咖啡和三明治一样，Lean 缺乏副作用使得程序可以作为形式数学证明的一部分使用。 它还有助于程序员理解程序的各个部分，因为没有隐藏的状态变化会在组件之间产生微妙的耦合。 厨师的笔记代表通过评估 Lean 表达式产生的 `IO` 活动，而柜台工作人员的回复是从效果中传回的值。

这种副作用模型与 Lean 语言、其编译器和运行时系统 (Run-Time System，RTS) 的整体聚合工作方式非常相似。 运行时系统中的原语（Primitive，用 C 语言编写）实现了所有基本副作用。 当运行程序时，RTS 调用 `main` 活动，该活动将新的 `IO` 活动返回给 RTS 执行。 RTS 执行这些活动，委托用户 Lean 代码执行计算。 从 Lean 的内部角度来看，程序没有副作用，`IO` 活动只是要执行的任务的描述。 从程序用户的外部角度来看，存在一个副作用层，它为程序的核心逻辑创建了一个接口。

### 真实世界的函数式编程 {#fp-world-passing}

考虑 Lean 中副作用的另一种方式，就是将 `IO` 活动看做一个函数，它将整个世界作为参数输入，并返回一个值和一个新的世界。 在这种情况下，从标准输入读取一行文本是一个**纯（Pure）**函数，因为每次都提供一个不同的世界作为参数。 将一行文本写入标准输出也是一个纯函数，因为函数返回的世界与它开始时的世界不同。 程序确实需要小心，永远不要重复使用世界，也不要未能返回一个新世界——毕竟，这相当于时间旅行或世界末日。 谨小慎微的抽象边界可以使这种编程风格变得安全。 如果每个原语 `IO` 活动都接受一个世界并返回一个新世界，并且它们只能与保持此不变性的工具结合使用，那么问题就不会发生。

当然，这种模型无法真正实现，毕竟整个世界无法变成 Lean 的值放入内存中。然而，可以实现一个此模型的变体，它带有代表世界的抽象标识。当程序启动时，它会提供一个世界标识。然后将此标识传递给 `IO` 原语，之后它们的返回标识同样地传递到下一步。在程序结束时，标识将返回给操作系统。

这种副作用模型很好地描述了 `IO` 活动作为 RTS 执行任务的描述在 Lean 内部是如何表示的。 用于转换现实世界的实际函数隐藏在抽象屏障之后。但实际的程序通常不只有一个作用，而是由一系列作用组成。 为了使程序能够使用多个作用，Lean 中有一种名为 `do` -表示法的子语言，它允许这些原始 `IO` 活动安全地组合成一个更大、更有用的程序。

### 组合  活动 {#combining-io-actions}

大多数有用的程序除了产生输出外，还接受输入。 此外，它们可能会根据输入做出决策，将输入数据作为计算的一部分。 以下程序名为 `HelloName.lean`，它会询问用户的姓名，然后向他们问好：

```lean
def main : IO Unit := do
  let stdin ← IO.getStdin
  let stdout ← IO.getStdout

  stdout.putStrLn "How would you like to be addressed?"
  let input ← stdin.getLine
  let name := input.dropEndWhile Char.isWhitespace

  stdout.putStrLn s!"Hello, {name}!"
```

在此程序中，`main` 活动由一个 `do` 块组成。 该块包含一系列 **语句（Statement）**，这些语句既可以是局部变量（使用 `let` 引入），也可以是要执行的活动。 正如 SQL 可以被认为是与数据库交互的专用语言一样，`do` 语法可以被认为是 Lean 中专门用于建模命令式程序的专用子语言。 使用 `do` 块构建的 `IO` 活动通过按顺序执行语句来执行。

该程序可以像之前的程序一样运行：

```bash
$ lean --run HelloName.lean
```

```text
lean --run HelloName.lean
```

如果用户回复 `David`，则与程序交互的会话会读取回应：

```text
How would you like to be addressed?
David
Hello, David!

```

类型签名行与 `Hello.lean` 的类型签名行相同：

```lean
def main : IO Unit := do
```

唯一的区别是它以关键字 `do` 结尾，这会启动一系列命令。 `do` 关键字后面的每个缩进行都是同一系列命令的一部分。

前两行，读取：

```lean
  let stdin ← IO.getStdin
  let stdout ← IO.getStdout
```

通过执行库活动 `IO.getStdin` 和`IO.getStdout` ，分别检索 `stdin` 和 `stdout` 句柄（Handle）。 在 `do` 块中，`let` 的含义与普通表达式略有不同。 通常，`let` 中的局部定义只能在一个表达式中使用，该表达式紧跟在局部定义之后。 在 `do` 块中，由 `let` 引入的局部绑定在 `do` 块的其余所有语句中都可用，而不仅仅是下一个语句。 此外，`let` 通常使用 `:=` 将被定义的名称与其定义连接起来，而 `do` 中的某些 `let` 绑定则使用左箭头 (`←` 或 `<-`)。 使用箭头意味着表达式的值是一个 `IO` 活动，该活动应该被执行，其结果保存在局部变量中。 换句话说，如果箭头右侧的表达式类型为`IO α` ，那么在 `do` 块的其余部分中，该变量的类型为`α` 。 `IO.getStdin` 和 `IO.getStdout` 是 `IO` 活动，以便允许在程序中局部覆盖 `stdin` 和`stdout` ，这很方便。 如果它们像 C 语言中的全局变量一样，那么就不存在有意义的方法来覆盖它们，但 `IO` 活动每次执行时都可以返回不同的值。

`do` 块的下一部分负责询问用户的姓名：

```lean
  stdout.putStrLn "How would you like to be addressed?"
  let input ← stdin.getLine
  let name := input.dropEndWhile Char.isWhitespace
```

第一行将问题写入 ，第二行从  请求输入，第三行从输入行中删除尾随换行符（以及任何其他尾随空格）。  的定义使用 `:=`，而不是 `←`，因为  是一个普通的字符串函数，而不是  活动。

最后，程序的最后一行是：

```lean
  stdout.putStrLn s!"Hello, {name}!"
```

它使用 字符串插值 将提供的名称插入到问候字符串中，并将结果写入 。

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

## 创建项目 {#starting-a-project}

随着 Lean 中编写的程序变得越来越复杂，基于提前编译器（Ahead-of-Time，AoT）的工作流变得更具吸引力， 因为它可以生成可执行文件。与其他语言类似，Lean 具有构建多文件包和管理依赖项的工具。 标准的 Lean 构建工具称为 Lake（「Lean Make」的缩写）。 Lake 通常使用 TOML 文件进行配置，该文件声明性地指定依赖项并描述要构建的内容。 对于高级用例，Lake 也可以在 Lean 本身中进行配置。

### 入门 {#lake-new}

要创建一个使用 Lake 的项目，请在一个不包含名为 `greeting` 的文件或目录的目录下执行命令 `lake new greeting`。 这将创建一个名为 `greeting` 的目录，其中包含以下文件：

- `Main.lean` 是 Lean 编译器将查找 `main` 活动的文件。
- `Greeting.lean` 和 `Greeting/Basic.lean` 是程序支持库的脚手架。
- `lakefile.toml` 包含 `lake` 构建应用程序所需的配置。
- `lean-toolchain` 包含项目使用的特定版本 Lean 的标识符。

此外，`lake new` 将项目初始化为 Git 存储库，并配置其 `.gitignore` 文件以忽略中间构建产物。 通常，应用程序逻辑的大部分将位于程序的库集合中，而 `Main.lean` 将包含围绕这些部分的小包装器， 执行诸如解析命令行和执行核心应用程序逻辑之类的操作。 要在已存在的目录中创建项目，请运行 `lake init` 而不是 `lake new`。

默认情况下，库文件 `Greeting/Basic.lean` 包含一个单独的定义：

```text
def hello := "world"

```

库文件 `Greeting.lean` 导入 `Greeting/Basic.lean`：

```text
-- This module serves as the root of the `Greeting` library.
-- Import modules here that should be built as part of the library.
import Greeting.Basic

```

这意味着在 `Greeting/Basic.lean` 中定义的所有内容也可用于导入 `Greeting.lean` 的文件。 在 `import` 语句中，点号被解释为磁盘上的目录。

可执行源文件 `Main.lean` 包含：

```text
import Greeting

def main : IO Unit :=
  IO.println s!"Hello, {hello}!"

```

因为 `Main.lean` 导入 `Greeting.lean` 而 `Greeting.lean` 导入 `Greeting/Basic.lean`， 所以 `hello` 的定义在 `main` 中可用。

要构建包，请运行命令 `lake build`。

经过大量构建命令后，生成的二进制文件已放置在 `.lake/build/bin` 中。 运行 `./.lake/build/bin/greeting` 会得到 `Hello, world!`。 除了直接运行二进制文件外，可以使用命令 `lake exe` 在必要时构建二进制文件然后运行它。 运行 `lake exe greeting` 也会得到 `Hello, world!`。

### Lakefile {#lakefiles}

`lakefile.toml` 描述了一个**包**，它是用于分发的 Lean 代码的有条理集合，类似于 `npm` 或 `nuget` 包或 Rust crate。 包可以包含任意数量的库或可执行文件。 [Lake 的文档](https://lean-lang.org/doc/reference/latest/find/?domain=Verso.Genre.Manual.section&name=lake-config-toml)描述了 Lake 配置中的可用选项。 生成的 `lakefile.toml` 包含以下内容：

```text
name = "greeting"
version = "0.1.0"
defaultTargets = ["greeting"]

[[lean_lib]]
name = "Greeting"

[[lean_exe]]
name = "greeting"
root = "Main"

```

此初始的 Lake 配置包含三个项：

- **包**配置，位于文件顶部，
- 一个 **库** 声明，名为 `Greeting`，
- 一个 **可执行文件**，名为 `greeting`。

每个 Lake 配置文件都将包含一个包，但可以有任意数量的依赖项、库或可执行文件。 按照惯例，包和可执行文件名以小写字母开头，而库名以大写字母开头。 依赖项是其他 Lean 包的声明（无论是本地的还是来自远程 Git 存储库的） Lake 配置文件中的项目允许配置诸如源文件位置、模块层次结构和编译器标志等内容。 不过一般来说，默认值就够用了。 用 Lean 格式编写的 Lake 配置文件还可以包含**外部库**，这些是非 Lean 编写的库，要与生成的可执行文件静态链接； **自定义目标**，这些是不适合库/可执行文件分类的构建目标； 以及**脚本**，它们本质上是 `IO` 动作（类似于`main` ），但另外还可以访问有关包配置的元数据。

库、可执行文件和自定义目标都称为 **目标（Target）**。 默认情况下，`lake build` 构建在 `defaultTargets` 列表中指定的目标。 要构建非默认目标，请在 `lake build` 后将目标名称指定为参数。

### 库和导入 {#libraries-and-imports}

Lean 库由分层组织的源文件集合组成，可以从中导入名称，称为**模块**。 默认情况下，库有一个与其名称匹配的单个根文件。 在这种情况下，库 `Greeting` 的根文件是 `Greeting.lean`。 `Main.lean` 的第一行 `import Greeting` 使 `Greeting.lean` 的内容在 `Main.lean` 中可用。

可以通过创建名为 `Greeting` 的目录并将其放在其中来向库添加其他模块文件。 可以通过将目录分隔符替换为点来导入这些名称。 例如，创建文件 `Greeting/Smile.lean` 并包含以下内容：

```text
def Expression.happy : String := "a big smile"

```

这意味着 `Main.lean` 可以按如下方式使用定义：

```text
import Greeting
import Greeting.Smile

open Expression

def main : IO Unit :=
  IO.println s!"Hello, {hello}, with {happy}!"

```

模块名称层次结构与命名空间层次结构分离。 在 Lean 中，模块是代码的分发单元，而命名空间是代码的组织单元。 也就是说，在模块 `Greeting.Smile` 中定义的名称不会自动位于相应的命名空间 `Greeting.Smile` 中。 特别是，`Expression.happy` 位于 `Expression` 命名空间中。 模块可以将名称放入任何它们喜欢的命名空间中，导入它们的代码可以 `open` 命名空间，也可以不这样做。 `import` 用于使源文件的内容可用，而 `open` 使命名空间中的名称在当前上下文中无需前缀即可使用。

`open Expression` 行使名称 `Expression.happy` 在 `main` 中可以作为 `happy` 访问。 命名空间也可以**选择性地**打开，只让其中一些名称无需显式前缀即可使用。 这是通过将所需的名称写在括号中来完成的。 例如，`Nat.toFloat` 将自然数转换为`Float` 。 可以使用 `open Nat (toFloat)` 使其作为 `toFloat` 可用。

## 实例：`cat` {#example-cat}

标准的 Unix 实用程序 `cat` 接受多个命令行选项，后跟零个或多个输入文件。 如果没有提供文件，或者其中一个是横线（`-`），那么它将标准输入作为相应的输入，而不是读取文件。 输入的内容会一个接一个地写入标准输出。 如果指定的输入文件不存在，这会在标准错误上注明，但 `cat` 会继续连接剩余的输入。 如果任何输入文件不存在，则返回非零退出代码。

本节描述了 `cat` 的简化版本，称为 `feline`。 与常用的 `cat` 版本不同，`feline` 没有用于编号行、指示非打印字符或显示帮助文本等功能的命令行选项。 此外，它无法从与终端设备关联的标准输入中读取多次。

要充分学习本节内容，请自己动手操作。复制粘贴代码示例是可以的，但最好手动输入它们。这使得学习输入代码、从错误中恢复以及解释编译器反馈的机械过程变得更加容易。

### 开始 {#example-cat-start}

实现 `feline` 的第一步是创建一个包并决定如何组织代码。 在这种情况下，因为程序非常简单，所有代码都将放在 `Main.lean` 中。 第一步是运行 `lake new feline`。 编辑 Lakefile 以删除库，并删除生成的库代码和从 `Main.lean` 中对它的引用。 完成这些后，`lakefile.toml` 应该包含：

```text
name = "feline"
version = "0.1.0"
defaultTargets = ["feline"]

[[lean_exe]]
name = "feline"
root = "Main"

```

`Main.lean` 应该包含类似的内容：

```text
def main : IO Unit :=
  IO.println s!"Hello, cats!"

```

或者，运行 `lake new feline exe` 指示 `lake` 使用不包含库部分的模板，使得无需编辑文件。

通过运行 `lake build` 确保可以构建代码。

### 连接流 {#example-cat-streams}

现在已经构建了程序的基本骨架，是时候实际输入代码了。 `cat` 的正确实现可以用于无限的 IO 流，例如 `/dev/random`，这意味着它不能在输出之前将其输入读入内存。 此外，它不应一次处理一个字符，因为这会导致性能变差。相反，最好一次读取连续的数据块，一次将数据定向到标准输出。

第一步是决定要读取多大的块。 为了简单起见，这个实现使用保守的 20 KB 块。 `USize` 类似于 C 中的 `size_t`——它是一个无符号整数类型，足够大以表示所有有效的数组大小。

```lean
def bufsize : USize := 20 * 1024
```

#### 流 {#streams}

`feline` 的主要工作由 `dump` 完成，它一次读取一个块的输入，将结果转储到标准输出，直到抵达输入的末尾。 输入的结束由 `read` 返回空字节数组表示：

```lean
partial def dump (stream : IO.FS.Stream) : IO Unit := do
  let buf ← stream.read bufsize
  if buf.isEmpty then
    pure ()
  else
    let stdout ← IO.getStdout
    stdout.write buf
    dump stream
```

`dump` 函数被声明为偏函数 `partial`，因为它在不是立即小于参数的输入上递归调用自身。 当函数被声明为偏函数时，Lean 不要求证明它终止。 另一方面，偏函数也远不如正确性证明那样易于处理，因为在 Lean 的逻辑中允许无限循环会使其不健全。 然而，没有办法证明 `dump` 终止，因为无限输入（例如来自 `/dev/random`）意味着它实际上不会终止。 在这种情况下，没有其他选择只能将函数声明为 `partial`。

类型 `IO.FS.Stream` 表示 POSIX 流。 在幕后，它表示为一个结构体，该结构为每个 POSIX 流操作都有一个字段。 每个操作都表示为提供相应操作的 IO 活动：

```lean
structure Stream where
  flush   : IO Unit
  read    : USize → IO ByteArray
  write   : ByteArray → IO Unit
  getLine : IO String
  putStr  : String → IO Unit
  isTty   : BaseIO Bool
```

类型 `BaseIO` 是 `IO` 的变体，排除了运行时错误。 Lean 编译器包含 `IO` 活动（例如在 `dump` 中调用的`IO.getStdout` ）来获取表示标准输入、标准输出和标准错误的流。 这些是 `IO` 活动而不是普通定义，因为 Lean 允许在进程中替换这些标准 POSIX 流，这使得通过编写自定义的 `IO.FS.Stream` 来捕获程序输出到字符串等操作变得更容易。

`dump` 中的控制流本质上是一个 `while` 循环。 当调用 `dump` 时，如果流已到达文件末尾，`pure ()` 通过返回 `Unit` 的构造函数来终止函数。 如果流尚未到达文件末尾，则读取一个块，其内容被写入`stdout` ，之后 `dump` 直接调用自身。 递归调用继续，直到 `stream.read` 返回空字节数组，这表示文件结束。

当 `if` 表达式作为 `do` 中的语句出现时，如在 `dump` 中，`if` 的每个分支都被隐式提供一个 `do`。 换句话说，`else` 后面的步骤序列被视为要执行的 `IO` 活动序列，就像它们在开头有一个 `do` 一样。 在 `if` 分支中用 `let` 引入的名称只在其自己的分支中可见，在 `if` 外部不在作用域内。

调用  时不会有耗尽堆栈空间的危险，因为递归调用作为函数的最后一步发生，其结果直接返回而不是被操作或计算。 这种递归被称为**尾递归**，在 本书后面 有更详细的描述。 由于编译的代码不需要保留任何状态，Lean 编译器可以将递归调用编译为跳转。

如果 `feline` 只是将标准输入重定向到标准输出，那么 `dump` 就足够了。 但是，它还需要能够打开作为命令行参数提供的文件并输出其内容。 当其参数是存在的文件名时，`fileStream` 返回读取文件内容的流。 当参数不是文件时，`fileStream` 发出错误并返回`none` 。

```lean
def fileStream (filename : System.FilePath) : IO (Option IO.FS.Stream) := do
  let fileExists ← filename.pathExists
  if not fileExists then
    let stderr ← IO.getStderr
    stderr.putStrLn s!"File not found: {filename}"
    pure none
  else
    let handle ← IO.FS.Handle.mk filename IO.FS.Mode.read
    pure (some (IO.FS.Stream.ofHandle handle))
```

将文件作为流打开需要两个步骤。 首先，通过在读取模式下打开文件来创建文件句柄。 Lean 文件句柄跟踪底层文件描述符。 当没有对文件句柄值的引用时，终结器会关闭文件描述符。 其次，使用 `IO.FS.Stream.ofHandle` 给文件句柄提供与 POSIX 流相同的接口，它用在文件句柄上工作的相应 `IO` 活动填充 `Stream` 结构的每个字段。

#### 处理输入 {#handling-input}

`feline` 的主循环是另一个尾递归函数，称为`process` 。 为了在任何输入无法读取时返回非零退出代码，`process` 接受一个参数`exitCode` ，它表示整个程序的当前退出代码。 此外，它还接受要处理的输入文件列表。

```lean
def process (exitCode : UInt32) (args : List String) : IO UInt32 := do
  match args with
  | [] => pure exitCode
  | "-" :: args =>
    let stdin ← IO.getStdin
    dump stdin
    process exitCode args
  | filename :: args =>
    let stream ← fileStream ⟨filename⟩
    match stream with
    | none =>
      process 1 args
    | some stream =>
      dump stream
      process exitCode args
```

就像 `if` 一样，用作 `do` 中语句的 `match` 的每个分支都被隐式提供其自己的 `do`。

有三种可能性。 一种是没有更多文件需要处理，在这种情况下 `process` 返回错误代码不变。 另一种是指定的文件名是`"-"` ，在这种情况下 `process` 转储标准输入的内容，然后处理剩余的文件名。 最后一种可能性是指定了实际的文件名。 在这种情况下，使用 `fileStream` 尝试将文件作为 POSIX 流打开。 其参数被封装在 `⟨ ... ⟩` 中，因为 `FilePath` 是包含字符串的单字段结构。 如果文件无法打开，它会被跳过，对 `process` 的递归调用将退出代码设置为 `1`。 如果可以，则转储它，对 `process` 的递归调用保持退出代码不变。

`process` 不需要标记为 `partial`，因为它是结构递归的。 每个递归调用都提供输入列表的尾部，所有 Lean 列表都是有限的。 因此，`process` 不会引入任何非终止性。

#### Main {#example-cat-main}

最后一步是编写  活动。 与先前的示例不同，`feline` 中的  是一个函数。 在 Lean 中， 可以有三种类型之一：

-  对应于无法读取命令行参数且始终以退出代码 `0` 表示成功的程序，
-  对应于 C 中的 `int main(void)`，用于没有参数但返回退出代码的程序，以及
-  对应于 C 中的 `int main(int argc, char **argv)`，用于接受参数并发出成功或失败信号的程序。

如果没有提供参数，`feline` 应该从标准输入读取，就像使用单个 `"-"` 参数调用一样。 否则，参数应该一个接一个地处理。

```lean
def main (args : List String) : IO UInt32 :=
  match args with
  | [] => process 0 ["-"]
  | _ =>  process 0 args
```

### 喵！ {#example-cat-running}

要检查 `feline` 是否工作，第一步是使用 `lake build` 构建它。 首先，当不带参数调用时，它应该输出从标准输入接收的内容。 检查

```bash
$ echo "It works!" | lake exe feline

```

```text
echo "It works!" | lake exe feline

```

输出 `It works!`。

其次，当使用文件作为参数调用时，它应该打印它们。 如果文件 `test1.txt` 包含

```text
It's time to find a warm spot

```

`test2.txt` 包含

```text
and curl up!

```

那么命令

```bash
$ lake exe feline test1.txt test2.txt
```

```text
lake exe feline test1.txt test2.txt
```

应该输出

```text
It's time to find a warm spot
and curl up!

```

最后，`-` 参数应该被适当处理。

```bash
$ echo "and purr" | lake exe feline test1.txt - test2.txt

```

```text
echo "and purr" | lake exe feline test1.txt - test2.txt

```

应该产生

```text
It's time to find a warm spot
and purr
and curl up!

```

### 练习 {#example-cat-exercise}

扩展 `feline` 使其支持用法信息。扩展版本应接受命令行参数 `--help`，产生关于可用命令行选项的文档并写入到标准输出。

## 额外的便利功能 {#hello-world-conveniences}

### 嵌套活动 {#nested-actions}

`feline` 中的许多函数都表现出一种重复模式，其中 `IO` 活动的结果被赋予一个名称，然后立即且仅使用一次。 例如，在 `dump` 中：

```lean
partial def dump (stream : IO.FS.Stream) : IO Unit := do
  let buf ← stream.read bufsize
  if buf.isEmpty then
    pure ()
  else
    let stdout ← IO.getStdout
    stdout.write buf
    dump stream
```

模式出现在 `stdout` 中：

```lean
    let stdout ← IO.getStdout
    stdout.write buf
```

类似地，`fileStream` 包含以下代码片段：

```lean
  let fileExists ← filename.pathExists
  if not fileExists then
```

当 Lean 编译 `do` 块时，由括号下紧跟左箭头组成的表达式被提升到最近的封闭 `do`，它们的结果被绑定到唯一的名称。 这个唯一的名称替换表达式的原始位置。 这意味着 `dump` 也可以写成如下形式：

```lean
partial def dump (stream : IO.FS.Stream) : IO Unit := do
  let buf ← stream.read bufsize
  if buf.isEmpty then
    pure ()
  else
    (← IO.getStdout).write buf
    dump stream
```

这个版本的 `dump` 避免了引入只使用一次的名称，这可以大大简化程序。 Lean 从嵌套表达式上下文中提升的 `IO` 活动称为**嵌套活动**。

`fileStream` 可以使用相同的技术来简化：

```lean
def fileStream (filename : System.FilePath) : IO (Option IO.FS.Stream) := do
  if not (← filename.pathExists) then
    (← IO.getStderr).putStrLn s!"File not found: {filename}"
    pure none
  else
    let handle ← IO.FS.Handle.mk filename IO.FS.Mode.read
    pure (some (IO.FS.Stream.ofHandle handle))
```

在这种情况下，`handle` 的局部名称也可以使用嵌套活动来消除，但生成的表达式会很长且复杂。 尽管使用嵌套活动通常是好的风格，但有时命名中间结果仍然是有帮助的。

然而，重要的是要记住，嵌套活动只是在周围的 `do` 块中出现的 `IO` 活动的简短记法。 执行它们所涉及的副作用仍然以相同的顺序发生，副作用的执行不与表达式的求值交织在一起。 因此，嵌套活动不能从 `if` 的分支中提升。

作为这可能令人困惑的示例，考虑以下辅助定义，它们在向世界宣布已被执行后返回数据：

```lean
def getNumA : IO Nat := do
  (← IO.getStdout).putStrLn "A"
  pure 5
```

```lean
def getNumB : IO Nat := do
  (← IO.getStdout).putStrLn "B"
  pure 7
```

这些定义旨在替代更复杂的 `IO` 代码，这些代码可能验证用户输入、读取数据库或打开文件。

当数字 A 为五时打印 `0`，否则打印数字 B 的程序可能如下所示：

```lean
def test : IO Unit := do
  let a : Nat := if (← getNumA) == 5 then 0 else (← getNumB)
  (← IO.getStdout).putStrLn s!"The answer is {a}"
```

这个程序等效于：

```lean
def test : IO Unit := do
  let x ← getNumA
  let y ← getNumB
  let a : Nat := if x == 5 then 0 else y
  (← IO.getStdout).putStrLn s!"The answer is {a}"
```

它无论 `getNumA` 的结果是否等于 `5` 都会运行`getNumB` 。 为了防止这种混淆，嵌套活动不允许在不是 `do` 中的行的 `if` 中使用，并产生以下错误消息：

> **Lean Error**
>
> ```text
> invalid use of `(<- ...)`, must be nested inside a 'do' expression
> ```

### `do` 的灵活布局 {#do-layout-syntax}

在 Lean 中，`do` 表达式对空白敏感。 `do` 中的每个 `IO` 活动或局部绑定都应该在自己的行上开始，并且它们都应该有相同的缩进。 几乎所有的 `do` 使用都应该这样写。 然而，在一些罕见的情况下，可能需要手动控制空白和缩进，或者在单行上有多个小活动可能会很方便。 在这些情况下，换行符可以用分号替换，缩进可以用大括号替换。

例如，以下所有程序都是等效的：

```lean
-- This version uses only whitespace-sensitive layout
def main : IO Unit := do
  let stdin ← IO.getStdin
  let stdout ← IO.getStdout

  stdout.putStrLn "How would you like to be addressed?"
  let name := (← stdin.getLine).trimAscii
  stdout.putStrLn s!"Hello, {name}!"
```

```lean
-- This version is as explicit as possible
def main : IO Unit := do {
  let stdin ← IO.getStdin;
  let stdout ← IO.getStdout;

  stdout.putStrLn "How would you like to be addressed?";
  let name := (← stdin.getLine).trimAscii;
  stdout.putStrLn s!"Hello, {name}!"
}
```

```lean
-- This version uses a semicolon to put two actions on the same line
def main : IO Unit := do
  let stdin ← IO.getStdin; let stdout ← IO.getStdout

  stdout.putStrLn "How would you like to be addressed?"
  let name := (← stdin.getLine).trimAscii
  stdout.putStrLn s!"Hello, {name}!"
```

地道的 Lean 代码很少在 `do` 中使用大括号。

### 使用 `#eval` 运行 `IO` 活动 {#eval-io}

Lean 的 `#eval` 命令可以用来执行 `IO` 活动，而不仅仅是求值它们。 通常，向 Lean 文件添加 `#eval` 命令会使 Lean 求值提供的表达式，将结果值转换为字符串，并在工具提示和信息窗口中提供该字符串。 与因为 `IO` 活动无法转换为字符串而失败不同，`#eval` 执行它们，执行它们的副作用。 如果执行的结果是 `Unit` 值 `()`，则不显示结果字符串，但如果它是可以转换为字符串的类型，则 Lean 显示结果值。

这意味着，给定 `countdown` 和 `runActions` 的先前定义，

```lean
#eval runActions (countdown 3)
```

会显示

> **Output**
>
> ```text
> 3
> 2
> 1
> Blast off!
> ```

这是运行 `IO` 活动产生的输出，而不是活动本身的某种不透明表示。 换句话说，对于 `IO` 活动，`#eval` 既**求值**提供的表达式又**执行**结果活动值。

使用 `#eval` 快速测试 `IO` 活动比编译和运行整个程序要方便得多。 然而，存在一些限制。 例如，从标准输入读取只是返回空输入。 此外，每当 Lean 需要更新它提供给用户的诊断信息时，`IO` 活动就会重新执行，这可能在不可预测的时间发生。 例如，读取和写入文件的活动可能会意外地这样做。

## 总结 {#hello-world-summary}

### 求值与执行 {#evaluation-vs-execution}

副作用是程序执行中超出数学表达式求值范围的部分，例如读取文件、抛出异常或驱动工业机械。虽然大多数语言允许在求值期间发生副作用，但 Lean 不会。 相反，Lean 有一个名为 `IO` 的类型，它表示使用副作用的程序的**描述**。 这些描述然后由语言的运行时系统执行，该系统调用 Lean 表达式求值器来执行特定计算。 `IO α` 类型的值被称为 `IO`** 活动**。 最简单的是`pure` ，它返回其参数且没有实际副作用。

`IO` 活动也可以理解为以整个世界为参数并返回发生副作用的新世界的函数。 在幕后，`IO` 库确保世界永远不会被复制、创建或销毁。 虽然这种副作用模型实际上无法实现，因为整个宇宙太大而无法放入内存，但真实世界可以由通过程序传递的令牌表示。

程序启动时会执行  活动 。  可以有三种类型之一：

-  用于无法读取命令行参数且始终返回退出代码 `0` 的简单程序，
-  用于没有参数但可能发出成功或失败信号的程序，以及
-  用于接受命令行参数并发出成功或失败信号的程序。

### `do` 记法 {#do-notation}

Lean 标准库提供了许多基本的  活动，这些活动表示诸如读取和写入文件以及与标准输入和标准输出交互等效果。 这些基本的  活动使用 `do` 记法组合成更大的  活动， 这是一种内置的领域特定语言，用于编写带副作用程序的描述。 `do` 表达式包含一系列**语句**，这些语句可能是：

- 表示  活动的表达式，
- 使用 `let` 和 `:=` 的普通局部定义，其中定义的名称引用所提供表达式的值，或
- 使用 `let` 和 `←` 的局部定义，其中定义的名称引用执行所提供表达式的值的结果。

使用 `do` 编写的 `IO` 活动一次执行一个语句。

此外，直接出现在 `do` 下的 `if` 和 `match` 表达式被隐式认为在每个分支中都有自己的 `do`。 在 `do` 表达式内部，**嵌套活动**是括号下紧跟左箭头的表达式。 Lean 编译器隐式地将它们提升到最近的封闭 `do`，这可能是 `match` 或 `if` 表达式分支的隐式部分，并给它们一个唯一的名称。 这个唯一的名称然后替换嵌套活动的原始位置。

### 编译和运行程序 {#compiling-and-running-programs}

由具有 `main` 定义的单个文件组成的 Lean 程序可以使用 `lean --run FILE` 运行。 虽然这可能是开始简单程序的好方法，但大多数程序最终会升级到多文件项目，应该在运行之前编译。

Lean 项目组织成**包**，这些包是库和可执行文件的集合，以及有关依赖项和构建配置的信息。 包使用 Lake（一个 Lean 构建工具）来描述。 使用 `lake new` 在新目录中创建 Lake 包，或使用 `lake init` 在当前目录中创建一个。 Lake 包配置是另一种领域特定语言。 使用 `lake build` 来构建项目。

### 偏函数 {#partiality}

遵循表达式求值的数学模型的一个结果，就是每个表达式都必定有一个值。这排除了不完全的模式匹配（即无法覆盖数据类型的全部构造器）和可能陷入无限循环的程序。 Lean 确保所有 `match` 表达式覆盖所有情况，并且所有递归函数要么是结构递归的，要么有显式的终止证明。

然而，一些真实程序需要无限循环的可能性，因为它们处理可能无限的数据，例如 POSIX 流。 Lean 提供了一个逃生舱：定义被标记为 `partial` 的偏函数不需要终止。 这是有代价的。 由于类型是 Lean 语言的一等部分，函数可以返回类型。 然而，偏函数在类型检查期间不会被求值，因为函数中的无限循环可能会导致类型检查器进入死循环。此外，数学证明无法检查偏函数的定义，这意味着使用它们的程序更难进行形式化证明。
