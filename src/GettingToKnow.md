# 了解 Lean {#getting-to-know}

按照惯例，介绍一门编程语言通常会编译并运行一个在控制台上显示「Hello, world!」的程序。这个简单的程序能确保语言工具安装正确，且程序员能够运行已编译的代码。

然而，自 20 世纪 70 年代以来，编程发生了许多变化。如今，编译器通常集成到了文本编辑器中，编程环境会在编写程序时提供反馈。 Lean 也是如此：它实现了语言服务器协议（Language Server Protocol，LSP）的扩展版本，允许它与文本编辑器通信并在用户键入时提供反馈。

从 Python、Haskell 到 JavaScript 等各种语言都提供**读取-求值-打印-循环（REPL）**， 也称为交互式顶层环境或浏览器控制台，可以在其中输入表达式或语句。然后，该语言会计算并显示用户输入的结果。另一方面，Lean 将这些特性集成到了与编辑器的交互中，它提供的命令能让文本编辑器将程序的反馈集成到程序文本中。本章简要介绍了在编辑器中与 Lean 的交互，而 Hello, World! 则描述了如何在批处理模式下以传统的命令行方式使用 Lean。

阅读本书最好的方式是在编辑器中打开 Lean，输入书中的每个示例并运行他们，然后看看会发生什么。

## 求值表达式 {#evaluating}

作为学习 Lean 的程序员，最重要的是理解求值的工作原理。求值是求得表达式的值的过程，就像算术那样。 例如，\\(15 - 6\\) 的值为 \\(9\\)，\\(2 × (3 + 1)\\) 的值为 \\(8\\)。要得到后一个表达式的值，首先将 \\(3 + 1\\) 替换为 \\(4\\)， 得到 \\(2 × 4\\)，它本身又可以归约为 \\(8\\)。有时，数学表达式包含变量：在知道 \\(x\\) 的值之前， 无法计算 \\(x + 1\\) 的值。在 Lean 中，程序首先是表达式，思考计算的主要方式是对表达式求值。

大多数编程语言都是 **命令式的（Imperative）**，其中程序由一系列语句组成， 这些语句会按顺序执行以得到程序的结果。程序可以访问可变内存， 因此变量引用的值可以随时间而改变。除了可变状态外，程序还可能产生其他副作用， 例如删除文件、建立传出的网络连接、抛出或捕获异常以及从数据库读取数据等等。 "**副作用（Side Effect）**"本质上是一个统称，用于描述程序运行过程中可能发生的事情， 这些事情不遵循数学表达式求值的模型。

然而，在 Lean 中，程序的工作方式与数学表达式相同。变量一旦被赋予一个值， 就不能再被重新赋值。求值表达式不会产生副作用。如果两个表达式的值相同， 那么用一个表达式替换另一个表达式并不会导致程序计算出不同的结果。 这并不意味着不能使用 Lean 向控制台写入 `Hello, world!`，而是执行 I/O 并不是以求值表达式的方式使用 Lean 的核心部分。因此，本章重点介绍如何使用 Lean 交互式地求值表达式，而下一章将介绍如何编写、编译并运行 `Hello, world!` 程序。

要让 Lean 对一个表达式求值，请在编辑器中的表达式前面加上 `#eval`， 然后它会返回结果。通常可以将光标或鼠标指针放在 `#eval` 上查看结果。例如，

```lean
#eval 1 + 2
```

会产生值

> **Output**
>
> ```text
> 3
> ```

Lean 遵循一般的算术运算符优先级和结合性规则。也就是说，

```lean
#eval 1 + 2 * 5
```

会产生值 `11` 而非 `15`。

虽然普通的数学记法和大多数编程语言都使用括号（例如 `f(x)`）将函数应用到其参数上， 但 Lean 只是将参数写在函数后边（例如 `f x`）。 函数应用是最常见的操作之一，因此保持简洁很重要。与其编写

```text
#eval String.append("Hello, ", "Lean!")

```

来计算`"Hello, Lean!"` ，不如编写

```lean
#eval String.append "Hello, " "Lean!"
```

其中函数的两个参数只是写在后面用空格隔开。

就像算术运算的顺序需要在表达式中使用括号（如 `(1 + 2) * 5`）表示一样， 当函数的参数需要通过另一个函数调用来计算时，括号也是必需的。例如，在

```lean
#eval String.append "great " (String.append "oak " "tree")
```

中需要括号，否则第二个 `String.append` 将被解释为第一个函数的参数，而非一个接受 `"oak "` 和 `"tree"` 作为参数的函数。必须先得到内部 `String.append` 调用的值，然后才能将其追加到 `"great "` 后面，从而产生最终的值`"great oak tree"` 。

命令式语言通常有两种条件：根据布尔值确定要执行哪些指令的条件 **语句（Statement）**， 以及根据布尔值确定要计算两个表达式中哪一个的条件 **表达式（Expression）**。 例如，在 C 和 C++ 中，条件语句使用 `if` 和 `else` 编写，而条件表达式使用三元运算符 `?` 和 `:` 编写。 在 Python 中，条件语句以 `if` 开头，而条件表达式则将 `if` 放在中间。 由于 Lean 是一种面向表达式的函数式语言，因此没有条件语句，只有条件表达式。 条件表达式使用 `if`、`then` 和 `else` 编写。例如，

```lean
String.append "it is " (if 1 > 2 then "yes" else "no")
```

会求值为

```lean
String.append "it is " (if false then "yes" else "no")
```

进而求值为

```lean
String.append "it is " "no"
```

最终求值为`"it is no"` 。

为了简洁起见，这样的一系列求值步骤有时会用箭头连接起来：

```lean
String.append "it is " (if 1 > 2 then "yes" else "no")
===>
String.append "it is " (if false then "yes" else "no")
===>
String.append "it is " "no"
===>
"it is no"
```

### 可能遇到的消息 {#evaluating-messages}

要求 Lean 求值一个缺少参数的函数应用会导致错误消息。特别是，例子

```lean
#eval String.append "it is "
```

会产生一个相当长的错误消息：

> **Lean Error**
>
> ```text
> Could not synthesize a `ToExpr`, `Repr`, or `ToString` instance for type
>   String → String
> ```

出现此消息是因为 Lean 函数仅应用于某些参数时会返回等待其余参数的新函数。 Lean 无法将函数显示给用户，因此在被要求这样做时会返回错误。

### 练习 {#evaluating-exercises}

以下表达式的值是什么？先手工计算出来，然后在 Lean 中输入检查你的答案。

- `42 + 19`
- `String.append "A" (String.append "B" "C")`
- `String.append (String.append "A" "B") "C"`
- `if 3 == 3 then 5 else 7`
- `if 3 == 4 then "equal" else "not equal"`

## 类型 {#getting-to-know-types}

类型根据它们可以计算的值对程序进行分类。类型在程序中扮演着多种角色：

1. 它们允许编译器对值的内存表示做出决策。

2. 它们帮助程序员向他人传达他们的意图，作为函数输入和输出的轻量级规范。     编译器确保程序遵守此规范。

3. 它们防止各种潜在的错误，例如将数字添加到字符串，从而减少程序所需的测试数量。

4. 它们帮助 Lean 编译器自动化生成可以节省样板代码的辅助代码。

Lean 的类型系统异常富有表现力。 类型可以编码强规范，例如“此排序函数返回其输入的排列”，以及灵活规范，例如“此函数具有不同的返回类型，具体取决于其参数的值”。 类型系统甚至可以用作证明数学定理的完整逻辑。 然而，这种尖端表达能力并不会使更简单的类型变得不必要，理解这些更简单的类型是使用更高级功能的前提。

Lean 中的每个程序都必须有一个类型。特别是，每个表达式在求值之前都必须有一个类型。 到目前为止的示例中，Lean 能够自行发现类型，但有时需要提供一个。 这通过在括号内使用冒号运算符来完成：

```lean
#eval (1 + 2 : Nat)
```

这里，`Nat` 是 **自然数** 的类型，它们是任意精度的无符号整数。 在 Lean 中，`Nat` 是非负整数文字的默认类型。 此默认类型并非总是最佳选择。 在 C 语言中，当减法结果小于零时，无符号整数会下溢到最大可表示数。 然而，`Nat` 可以表示任意大的无符号数，因此没有最大数可以下溢。 因此，当答案本应为负数时，`Nat` 上的减法返回`zero` 。 例如，

```lean
#eval (1 - 2 : Nat)
```

求值为 `0` 而不是 `-1`。 要使用可以表示负整数的类型，请直接提供它：

```lean
#eval (1 - 2 : Int)
```

有了这个类型，结果是 `-1`，符合预期。

要检查表达式的类型而不对其求值，请使用 `#check` 而不是 `#eval`。 例如：

```lean
#check (1 - 2 : Int)
```

报告`1 - 2 : Int` ，而无需实际执行减法。

当程序无法获得类型时，`#check` 和 `#eval` 都会返回错误。 例如：

```lean
#check String.append ["hello", " "] "world"
```

输出

> **Lean Error**
>
> ```text
> Application type mismatch: The argument
>   ["hello", " "]
> has type
>   List String
> but is expected to have type
>   String
> in the application
>   String.append ["hello", " "]
> ```

因为 `String.append` 的第一个参数预期是字符串，但却提供了一个字符串列表。

## 函数和定义 {#functions-and-definitions}

在 Lean 中，定义使用 `def` 关键字引入。例如，要定义名称 `hello` 来引用字符串`"Hello"` ，请编写：

```lean
def hello := "Hello"
```

在 Lean 中，新名称使用冒号加等号运算符 `:=` 而非 `=` 定义。这是因为 `=` 用于描述现有表达式之间的相等性，而使用两个不同的运算符有助于避免混淆。

在 `hello` 的定义中，表达式 `"Hello"` 足够简单，Lean 能够自动确定定义的类型。然而，大多数定义并不那么简单，因此通常需要添加类型。这可以通过在要定义的名称后使用冒号来完成：

```lean
def lean : String := "Lean"
```

现在名称已经定义，它们可以使用了，因此

```lean
#eval String.append hello (String.append " " lean)
```

输出

> **Output**
>
> ```text
> "Hello Lean"
> ```

在 Lean 中，定义的名称只能在其定义之后使用。

在很多语言中，函数定义的语法与其他值的不同。例如，Python 函数定义以 `def` 关键字开头，而其他定义则以等号定义。在 Lean 中，函数使用与其他值相同的 `def` 关键字定义。尽管如此，像 `hello` 这类的定义引入的名字会 *直接* 引用其值，而非每次调用一个零参函数返回等价的值。

### 定义函数 {#defining-functions}

在 Lean 中有多种方法可以定义函数，最简单的方法是在定义的类型之前放置函数的参数，并用空格分隔。例如，可以编写一个将其参数加 1 的函数：

```lean
def add1 (n : Nat) : Nat := n + 1
```

使用 `#eval` 测试此函数会得到 `8`，符合预期：

```lean
#eval add1 7
```

就像将函数应用于多个参数会用空格分隔一样，接受多个参数的函数定义也是在参数名与类型之间加上空格。函数 `maximum` 的结果等于其两个参数中最大的一个，它接受两个 `Nat` 参数 `n` 和`k` ，并返回一个`Nat` 。

```lean
def maximum (n : Nat) (k : Nat) : Nat :=
  if n < k then
    k
  else n
```

类似地，函数 `spaceBetween` 用空格连接两个字符串。

```lean
def spaceBetween (before : String) (after : String) : String :=
  String.append before (String.append " " after)
```

当向 `maximum` 这样的已定义函数提供参数时，其结果会首先用提供的值替换函数体中对应的参数名称，然后对产生的函数体求值。例如：

```lean

if 13 < 14 then 14 else 13


14
```

求值为自然数、整数和字符串的表达式具有表明其类型的类型（分别为`Nat` 、`Int` 和`String` ）。函数也是如此。一个接受 `Nat` 并返回 `Bool` 的函数类型为`Nat → Bool` ，而一个接受两个 `Nat` 并返回一个 `Nat` 的函数类型为`Nat → Nat → Nat` 。

作为特例，当函数的名称直接与 `#check` 一起使用时，Lean 会返回函数的签名。输入 `#check add1` 会得到`add1 (n : Nat) : Nat` 。然而，Lean 可以通过将函数名称写在括号中来“欺骗”它显示函数的类型，这会导致函数被视为普通表达式，因此 `#check (add1)` 会得到`add1 : Nat → Nat` ，而 `#check (maximum)` 会得到`maximum : Nat → Nat → Nat` 。这个箭头也可以用 ASCII 替代箭头 `->` 来写，因此前面的函数类型可以分别写成 `example : Nat -> Nat := add1` 和`example : Nat -> Nat -> Nat := maximum` 。

在幕后，所有函数实际上都只接受一个参数。像 `maximum` 这样看起来接受多个参数的函数，实际上是接受一个参数然后返回一个新函数。这个新函数接受下一个参数，并且这个过程会一直持续到不再需要更多参数为止。这可以通过向多参数函数提供一个参数来观察：`#check maximum 3` 会得到`maximum 3 : Nat → Nat` ，而 `#check spaceBetween "Hello "` 会得到`spaceBetween "Hello " : String → String` 。使用返回函数的函数来实现多参数函数被称为 *柯里化*，以数学家 Haskell Curry 命名。函数箭头是右结合的，这意味着 `Nat → Nat → Nat` 应该用括号括起来写成`Nat → (Nat → Nat)` 。

#### 练习 {#function-definition-exercises}

- 定义一个函数 ，类型为 ，它通过将第一个参数放在第二个和第三个参数之间创建一个新的字符串。 应该求值为 。
-  的类型是什么？用 Lean 检查你的答案。
- 定义一个函数 ，类型为 ，它计算给定高度、宽度和深度的长方体的体积。

### 定义类型 {#defining-types}

大多数类型化编程语言都有某种定义类型别名的方法，例如 C 语言的 `typedef`。然而，在 Lean 中，类型是语言的一等公民——它们像任何其他表达式一样。这意味着定义可以引用类型，就像它们可以引用其他值一样。

例如，如果 `String` 太长，可以定义一个更短的缩写`Str` ：

```lean
def Str : Type := String
```

然后可以使用 `Str` 作为定义的类型，而不是`String` ：

```lean
def aStr : Str := "This is a string."
```

这之所以有效，是因为类型遵循 Lean 的其余规则。类型是表达式，在表达式中，定义的名称可以替换为其定义。因为 `Str` 被定义为`String` ，所以 `aStr` 的定义是有意义的。

#### 你可能遇到的消息 {#abbrev-vs-def}

由于 Lean 支持重载整数文字的方式，尝试使用类型定义变得更加复杂。如果 `Nat` 太短，可以定义一个更长的名称`NaturalNumber` ：

```lean
def NaturalNumber : Type := Nat
```

然而，使用 `NaturalNumber` 作为定义的类型而不是 `Nat` 并不会产生预期的效果。特别是，定义：

```lean
def thirtyEight : NaturalNumber := 38
```

导致以下错误：

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   OfNat NaturalNumber 38
> numerals are polymorphic in Lean, but the numeral `38` cannot be used in a context where the expected type is
>   NaturalNumber
> due to the absence of the instance above
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

此错误发生是因为 Lean 允许数字字面量被 *重载*。当有意义时，自然数字面量可以用于新类型，就像这些类型是内置到系统中一样。这是 Lean 使数学表示方便的使命的一部分，而数学的不同分支使用数字表示法用于非常不同的目的。允许这种重载的特定功能在查找重载之前不会用它们的定义替换所有定义的名称，这就是导致上述错误消息的原因。

解决此限制的一种方法是在定义的右侧提供类型`Nat` ，从而使 `Nat` 的重载规则用于 `38`：

```lean
def thirtyEight : NaturalNumber := (38 : Nat)
```

该定义仍然是类型正确的，因为 `NaturalNumber` 与 `Nat` 是相同的类型——根据定义！

另一种解决方案是为 `NaturalNumber` 定义一个重载，其工作方式与 `Nat` 的重载等效。然而，这需要 Lean 更高级的功能。

最后，使用 `abbrev` 而非 `def` 为 `Nat` 定义新名称，允许重载解析用其定义替换定义的名称。使用 `abbrev` 编写的定义总是展开的。例如，

```lean
abbrev N : Type := Nat
```

和

```lean
def thirtyNine : N := 39
```

被接受，没有问题。

在幕后，一些定义在重载解析期间被内部标记为可展开，而另一些则不被标记。要展开的定义称为 *可归约的*。对可归约性的控制对于 Lean 的扩展至关重要：完全展开所有定义可能导致非常大的类型，这些类型机器处理起来很慢，用户也难以理解。使用 `abbrev` 生成的定义被标记为可归约的。

## 结构 {#structures}

编写程序的第一步通常是识别问题域的概念，然后在代码中为它们找到合适的表示。 有时，一个域概念是其他更简单概念的集合。 在这种情况下，将这些更简单的组件组合到一个单独的"包"中会很方便，然后可以为其赋予有意义的名称。 在 Lean 中，这是通过 **结构（Structure）** 来完成的，它类似于 C 或 Rust 中的 `struct` 和 C# 中的 `record`。

定义结构会向 Lean 引入一个全新的类型，该类型不能化简为任何其他类型。 这很有用，因为多个结构可能表示不同的概念，但包含相同的数据。 例如，一个点可以用笛卡尔坐标或极坐标表示，每个坐标都是一对浮点数。 定义单独的结构可以防止 API 客户端将一个结构与另一个结构混淆。

Lean 的浮点数类型称为`Float` ，浮点数以通常的记法编写。

```lean
#check 1.2
```

> **Output**
>
> ```text
> 1.2 : Float
> ```

```lean
#check -454.2123215
```

> **Output**
>
> ```text
> -454.2123215 : Float
> ```

```lean
#check 0.0
```

> **Output**
>
> ```text
> 0.0 : Float
> ```

当浮点数以小数点形式编写时，Lean 会推断类型为`Float` 。如果没有小数点，则可能需要类型注解。

```lean
#check 0
```

> **Output**
>
> ```text
> 0 : Nat
> ```

```lean
#check (0 : Float)
```

> **Output**
>
> ```text
> 0 : Float
> ```

笛卡尔点是一个具有两个 `Float` 字段的结构，分别称为 `x` 和`y` 。 这使用 `structure` 关键字声明。

```lean
structure Point where
  x : Float
  y : Float
```

在此声明之后，`Point` 是一个新的结构类型。 创建结构类型值的典型方法是在花括号内为其所有字段提供值。 笛卡尔平面的原点是 `x` 和 `y` 都为零的地方：

```lean
def origin : Point := { x := 0.0, y := 0.0 }
```

`#eval origin` 的结果看起来很像 `origin` 的定义。

> **Output**
>
> ```text
> { x := 0.000000, y := 0.000000 }
> ```

因为结构的存在是为了"打包"数据集合，为其命名并将其作为单个单元处理，所以能够提取结构的各个字段也很重要。 这使用点符号完成，就像在 C、Python、Rust 或 JavaScript 中一样。

```lean
#eval origin.x
```

> **Output**
>
> ```text
> 0.000000
> ```

```lean
#eval origin.y
```

> **Output**
>
> ```text
> 0.000000
> ```

这可以用来定义接受结构作为参数的函数。 例如，点的加法是通过添加底层坐标值来执行的。 应该是这样的情况：

```lean
#eval addPoints { x := 1.5, y := 32 } { x := -8, y := 0.2 }
```

产生

> **Output**
>
> ```text
> { x := -6.500000, y := 32.200000 }
> ```

函数本身接受两个 `Point` 作为参数，分别称为 `p1` 和`p2` 。 结果点基于 `p1` 和 `p2` 的 `x` 和 `y` 字段：

```lean
def addPoints (p1 : Point) (p2 : Point) : Point :=
  { x := p1.x + p2.x, y := p1.y + p2.y }
```

类似地，两点之间的距离，即它们的 `x` 和 `y` 组件差值的平方和的平方根，可以写成：

```lean
def distance (p1 : Point) (p2 : Point) : Float :=
  Float.sqrt (((p2.x - p1.x) ^ 2.0) + ((p2.y - p1.y) ^ 2.0))
```

例如，\\((1, 2)\\) 和 \\((5, -1)\\) 之间的距离是 \\(5\\)：

```lean
#eval distance { x := 1.0, y := 2.0 } { x := 5.0, y := -1.0 }
```

> **Output**
>
> ```text
> 5.000000
> ```

多个结构可能具有相同名称的字段。 三维点数据类型可以共享字段 `x` 和`y` ，并用相同的字段名实例化：

```lean
structure Point3D where
  x : Float
  y : Float
  z : Float
```

```lean
def origin3D : Point3D := { x := 0.0, y := 0.0, z := 0.0 }
```

这意味着必须知道结构的预期类型才能使用花括号语法。 如果类型未知，Lean 将无法实例化结构。 例如，

```lean
#check { x := 0.0, y := 0.0 }
```

会导致错误

> **Lean Error**
>
> ```text
> invalid {...} notation, expected type is not known
> ```

通常，可以通过提供类型注解来解决这种情况。

```lean
#check ({ x := 0.0, y := 0.0 } : Point)
```

> **Output**
>
> ```text
> { x := 0.0, y := 0.0 } : Point
> ```

为了使程序更简洁，Lean 还允许在花括号内进行结构类型注解。

```lean
#check { x := 0.0, y := 0.0 : Point}
```

> **Output**
>
> ```text
> { x := 0.0, y := 0.0 } : Point
> ```

### 更新结构 {#updating-structures}

想象一个函数`zeroX` ，它将 `Point` 的 `x` 字段替换为 `0`。 在大多数编程语言社区中，这句话意味着 `x` 指向的内存位置要被新值覆盖。 然而，Lean 是一种函数式编程语言。 在函数式编程社区中，这种陈述几乎总是意味着分配一个新的`Point` ，其中 `x` 字段指向新值，所有其他字段指向输入的原始值。 编写 `zeroX` 的一种方法是按字面意思遵循此描述，填写 `x` 的新值并手动传输`y` ：

```lean
def zeroX (p : Point) : Point :=
  { x := 0, y := p.y }
```

然而，这种编程风格有缺点。 首先，如果向结构添加新字段，那么所有更新任何字段的位置都必须更新，这会导致维护困难。 其次，如果结构包含多个相同类型的字段，那么复制粘贴编码会导致字段内容重复或交换的真正风险。 最后，程序变得冗长且官僚化。

Lean 提供了一种方便的语法来替换结构中的某些字段，同时保持其他字段不变。 这通过在结构初始化中使用 `with` 关键字来完成。 未更改字段的来源出现在 `with` 之前，新字段出现在之后。 例如，`zeroX` 可以只用新的 `x` 值编写：

```lean
def zeroX (p : Point) : Point :=
  { p with x := 0 }
```

请记住，此结构更新语法不会修改现有值——它创建与旧值共享某些字段的新值。 给定点`fourAndThree` ：

```lean
def fourAndThree : Point :=
  { x := 4.3, y := 3.4 }
```

计算它，然后使用 `zeroX` 计算它的更新，然后再次计算它会产生原始值：

```lean
#eval fourAndThree
```

> **Output**
>
> ```text
> { x := 4.300000, y := 3.400000 }
> ```

```lean
#eval zeroX fourAndThree
```

> **Output**
>
> ```text
> { x := 0.000000, y := 3.400000 }
> ```

```lean
#eval fourAndThree
```

> **Output**
>
> ```text
> { x := 4.300000, y := 3.400000 }
> ```

结构更新不修改原始结构这一事实的一个后果是，更容易推理从旧值计算新值的情况。 对旧结构的所有引用继续引用所有提供的新值中的相同字段值。

### 幕后的原理 {#behind-the-scenes}

每个结构都有一个**构造器**。 这里，术语“构造器”可能是混淆的来源。 与 Java 或 Python 等语言中的构造器不同，Lean 中的构造器不是在数据类型初始化时运行的任意代码。 相反，构造器只是收集要存储在新分配的数据结构中的数据。 不可能提供预处理数据或拒绝无效参数的自定义构造器。 这实际上是“构造器”这个词在两种上下文中具有不同但相关含义的情况。

默认情况下，名为 `S` 的结构的构造器命名为 `S.mk`。 这里，`S` 是命名空间限定符，`mk` 是构造器本身的名称。 除了使用花括号初始化语法外，构造器也可以直接应用。

```lean
#check Point.mk 1.5 2.8
```

然而，这通常不被认为是好的 Lean 风格，Lean 甚至使用标准结构初始化器语法返回其反馈。

> **Output**
>
> ```text
> { x := 1.5, y := 2.8 } : Point
> ```

构造器具有函数类型，这意味着它们可以在期望函数的任何地方使用。 例如，`Point.mk` 是一个接受两个`Float` （分别为 `x` 和`y` ）并返回新 `Point` 的函数。

```lean
#check (Point.mk)
```

> **Output**
>
> ```text
> Point.mk : Float → Float → Point
> ```

要覆盖结构的构造器名称，请在开头用两个冒号编写。 例如，要使用 `Point.point` 而不是`Point.mk` ，请写：

```lean
structure Point where
  point ::
  x : Float
  y : Float
```

除了构造器外，还为结构的每个字段定义了访问器函数。 这些函数与字段同名，在结构的命名空间中。 对于`Point` ，生成访问器函数 `Point.x` 和`Point.y` 。

```lean
#check (Point.x)
```

> **Output**
>
> ```text
> Point.x : Point → Float
> ```

```lean
#check (Point.y)
```

> **Output**
>
> ```text
> Point.y : Point → Float
> ```

实际上，正如花括号结构构造语法在幕后被转换为对结构构造器的调用一样，在 `addPoints` 的先前定义中的语法 `x` 被转换为对 `x` 访问器的调用。 也就是说，`#eval origin.x` 和 `#eval Point.x origin` 都产生

> **Output**
>
> ```text
> 0.000000
> ```

访问器点符号不仅可用于结构字段。 它也可以用于接受任意数量参数的函数。 更一般地，访问器记法具有形式 `TARGET.f ARG1 ARG2 ...`。 如果 `TARGET` 具有类型 `T`，则调用名为 `T.f` 的函数。 `TARGET` 成为其最左边的 `T` 类型参数，这通常但不总是第一个参数，`ARG1 ARG2 ...` 按顺序作为其余参数提供。 例如，`String.append` 可以使用访问器记法从字符串调用，尽管 `String` 不是具有 `append` 字段的结构。

```lean
#eval "one string".append " and another"
```

> **Output**
>
> ```text
> "one string and another"
> ```

在该示例中，`TARGET` 表示`"one string"` ，`ARG1` 表示`" and another"` 。

函数`Point.modifyBoth` （即在 `Point` 命名空间中定义的`modifyBoth` ）将函数应用于 `Point` 中的两个字段：

```lean
def Point.modifyBoth (f : Float → Float) (p : Point) : Point :=
  { x := f p.x, y := f p.y }
```

即使 `Point` 参数在函数参数之后，它也可以与点符号一起使用：

```lean
#eval fourAndThree.modifyBoth Float.floor
```

> **Output**
>
> ```text
> { x := 4.000000, y := 3.000000 }
> ```

在这种情况下，`TARGET` 表示`fourAndThree` ，而 `ARG1` 是`Float.floor` 。 这是因为访问器记法的目标用作类型匹配的第一个参数，不一定是第一个参数。

### 练习 {#structure-exercises}

- 定义一个名为  的结构，包含长方体的高度、宽度和深度，每个都是 。
- 定义一个名为  的函数，计算长方体的体积。
- 定义一个名为  的结构，通过其端点表示线段，并定义一个函数 `length : Segment → Float` 来计算线段的长度。 最多应该有两个字段。
-  的声明引入了哪些名称？
- 以下  和  的声明引入了哪些名称？它们的类型是什么？

    ```lean
    structure Hamster where
      name : String
      fluffy : Bool
    ```

    ```lean
    structure Book where
      makeBook ::
      title : String
      author : String
      price : Float
    ```

## 数据类型和模式匹配 {#datatypes-and-patterns}

结构使多个独立的数据片段能够组合成一个连贯的整体，由一个全新的类型表示。 将值集合组合在一起的类型（如结构）称为 **积类型（Product Types）**。 但是，许多域概念不能自然地表示为结构。 例如，应用程序可能需要跟踪用户权限，其中一些用户是文档所有者，一些可以编辑文档，其他人只能阅读它们。 计算器有许多二元运算符，如加法、减法和乘法。 结构不提供编码多种选择的简单方法。

类似地，虽然结构是跟踪固定字段集的绝佳方法，但许多应用程序需要可能包含任意数量元素的数据。 大多数经典数据结构（如树和列表）都具有递归结构，其中列表的尾部本身就是一个列表，或者二叉树的左右分支本身就是二叉树。 在上述计算器中，表达式本身的结构是递归的。 例如，加法表达式中的被加数本身可能是乘法表达式。

允许选择的数据类型称为 **和类型（Sum Types）**，可以包含自身实例的数据类型称为 **递归数据类型（Recursive Datatypes）**。 递归和类型称为 **归纳数据类型（Inductive Datatypes）**，因为可以使用数学归纳法来证明关于它们的陈述。 在编程时，归纳数据类型通过模式匹配和递归函数来使用。

许多内置类型实际上是标准库中的归纳数据类型。 例如，`Bool` 是一个归纳数据类型：

```lean
inductive Bool where
  | false : Bool
  | true : Bool
```

这个定义有两个主要部分。 第一行提供新类型的名称（`Bool`），而其余行各自描述一个构造器。 与结构的构造器一样，归纳数据类型的构造器仅仅是其他数据的惰性接收者和容器，而不是插入任意初始化和验证代码的地方。 与结构不同，归纳数据类型可以有多个构造器。 这里有两个构造器，`true` 和`false` ，都不接受任何参数。 就像结构声明将其名称放在以声明类型命名的命名空间中一样，归纳数据类型将其构造器的名称放在一个命名空间中。 在 Lean 标准库中，`true` 和 `false` 从这个命名空间重新导出，以便可以单独编写，而不是分别作为 `Bool.true` 和`Bool.false` 。

从数据建模的角度来看，归纳数据类型在许多相同的上下文中使用，其他语言中可能使用密封抽象类。 在 C# 或 Java 等语言中，可能会编写类似的 `Bool` 定义：

```text
abstract class Bool {}
class True : Bool {}
class False : Bool {}

```

但是，这些表示的具体细节是相当不同的。特别是，每个非抽象类都创建了新类型和新的数据分配方式。在面向对象的示例中，`True` 和 `False` 都是比 `Bool` 更具体的类型，而 Lean 定义仅引入新类型`Bool` 。

非负整数的类型 `Nat` 是一个归纳数据类型：

```lean
inductive Nat where
  | zero : Nat
  | succ (n : Nat) : Nat
```

这里，`zero` 表示 0，而 `succ` 表示某个其他数字的后继。 在 `succ` 的声明中提到的 `Nat` 正是正在定义的类型`Nat` 。 **后继（Successor）** 意味着"比...大一"，所以五的后继是六，32,185的后继是32,186。 使用这个定义，`4` 表示为`Nat.succ (Nat.succ (Nat.succ (Nat.succ Nat.zero)))` 。

这个定义几乎就像 `Bool` 的定义，只是名称略有不同。 唯一的真正区别是 `succ` 后面跟着`(n : Nat)` ，它指定构造器 `succ` 接受一个类型为 `Nat` 的参数，恰好命名为`n` 。 名称 `zero` 和 `succ` 在以其类型命名的命名空间中，因此必须分别称为 `Nat.zero` 和`Nat.succ` 。

参数名称（如`n` ）可能出现在 Lean 的错误消息中以及编写数学证明时提供的反馈中。 Lean 还有一个可选语法，用于按名称提供参数。 但是，通常参数名称的选择不如结构字段名称的选择重要，因为它不构成 API 的很大一部分。

在 C# 或 Java 中，`Nat` 可以定义如下：

```text
abstract class Nat {}
class Zero : Nat {}
class Succ : Nat {
    public Nat n;
    public Succ(Nat pred) {
        n = pred;
    }
}

```

就像上面的 `Bool` 示例一样，这定义了比 Lean 等价物更多的类型。 此外，这个示例突出了 Lean 数据类型构造器更像抽象类的子类，而不像 C# 或 Java 中的构造器，因为这里显示的构造器包含要执行的初始化代码。

和类型也类似于在 TypeScript 中使用字符串标签来编码识别联合。 在 TypeScript 中，`Nat` 可以定义如下：

和类型也类似于在 TypeScript 中使用字符串标签来编码识别联合。 在 TypeScript 中，`Nat` 可以定义如下：

```text
interface Zero {
    tag: "zero";
}

interface Succ {
    tag: "succ";
    predecessor: Nat;
}

type Nat = Zero | Succ;

```

就像 C# 和 Java 一样，这种编码最终比 Lean 中的类型更多，因为 `Zero` 和 `Succ` 各自都是一个类型。 它也说明了 Lean 构造器对应于 JavaScript 或 TypeScript 中包含标识内容标签的对象。

### 模式匹配 {#pattern-matching}

在许多语言中，这些类型的数据通过首先使用实例检查操作符来检查收到的是哪个子类，然后读取给定子类中可用字段的值来使用。 实例检查确定运行哪些代码，确保该代码所需的数据可用，而字段本身提供数据。 在 Lean 中，这两个目的同时由 **模式匹配（Pattern Matching）** 完成。

使用模式匹配的函数示例是`isZero` ，这是一个函数，当其参数为 `Nat.zero` 时返回`true` ，否则返回 false。

```lean
def isZero (n : Nat) : Bool :=
  match n with
  | Nat.zero => true
  | Nat.succ k => false
```

`match` 表达式提供函数的参数 `n` 进行解构。 如果 `n` 由 `Nat.zero` 构造，则采用模式匹配的第一个分支，结果为`true` 。 如果 `n` 由 `Nat.succ` 构造，则采用第二个分支，结果为`false` 。

逐步地，`isZero Nat.zero` 的求值过程如下：

```lean
isZero Nat.zero
===>
match Nat.zero with
| Nat.zero => true
| Nat.succ k => false
===>
true
```

`isZero 5` 的求值类似地进行：

```lean
isZero 5
===>
isZero (Nat.succ (Nat.succ (Nat.succ (Nat.succ (Nat.succ Nat.zero)))))
===>
match Nat.succ (Nat.succ (Nat.succ (Nat.succ (Nat.succ Nat.zero)))) with
| Nat.zero => true
| Nat.succ k => false
===>
false
```

`isZero` 模式第二分支中的 `k` 不是装饰性的。 它使作为 `Nat.succ` 参数的 `Nat` 以提供的名称可见。 然后可以使用该较小的数字来计算表达式的最终结果。

正如某个数字 \\(n\\) 的后继比 \\(n\\) 大一（即 \\(n + 1\\)），数字的前驱比它小一。 如果  是一个查找  的前驱的函数，那么以下示例应该找到预期的结果：

```lean
#eval pred 5
```

> **Output**
>
> ```text
> 4
> ```

```lean
#eval pred 839
```

> **Output**
>
> ```text
> 838
> ```

因为 `Nat` 不能表示负数，`Nat.zero` 有点让人困惑。 通常，在使用 `Nat` 时，通常会产生负数的运算符被重新定义为产生 `zero` 本身：

```lean
#eval pred 0
```

> **Output**
>
> ```text
> 0
> ```

要找到 `Nat` 的前驱，第一步是检查使用哪个构造器创建它。 如果是`Nat.zero` ，则结果为`Nat.zero` 。 如果是`Nat.succ` ，则名称 `k` 用于引用其下面的`Nat` 。 这个 `Nat` 是所需的前驱，所以 `Nat.succ` 分支的结果是`k` 。

```lean
def pred (n : Nat) : Nat :=
  match n with
  | Nat.zero => Nat.zero
  | Nat.succ k => k
```

将此函数应用于 `5` 产生以下步骤：

```lean

4
```

模式匹配可以与结构以及和类型一起使用。 例如，从 `Point3D` 提取第三维的函数可以写成如下形式：

```lean
def depth (p : Point3D) : Float :=
  match p with
  | { x:= h, y := w, z := d } => d
```

在这种情况下，只使用 `Point3D.z` 访问器会简单得多，但结构模式有时是编写函数的最简单方法。

### 递归函数 {#recursive-functions}

引用正在定义的名称的定义称为 **递归定义（Recursive Definitions）**。 归纳数据类型允许是递归的；实际上，`Nat` 是这种数据类型的示例，因为 `succ` 需要另一个`Nat` 。 递归数据类型可以表示任意大的数据，仅受可用内存等技术因素限制。 正如在数据类型定义中不可能为每个自然数写下一个构造器一样，也不可能为每种可能性写下模式匹配情况。

递归数据类型与递归函数很好地互补。 在 `Nat` 上的简单递归函数检查其参数是否为偶数。 在这种情况下，`Nat.zero` 是偶数。 像这样的代码的非递归分支称为 **基本情况（Base Cases）**。 奇数的后继是偶数，偶数的后继是奇数。 这意味着用 `Nat.succ` 构建的数字是偶数当且仅当其参数不是偶数。

```lean
def even (n : Nat) : Bool :=
  match n with
  | Nat.zero => true
  | Nat.succ k => not (even k)
```

这种思维模式对于在 `Nat` 上编写递归函数是典型的。 首先，确定对 `Nat.zero` 做什么。 然后，确定如何将任意 `Nat` 的结果转换为其后继的结果，并将此转换应用于递归调用的结果。 这种模式称为 **结构递归（Structural Recursion）**。

与许多语言不同，Lean 默认确保每个递归函数最终会到达基本情况。 从编程角度来看，这排除了意外的无限循环。 但这个特性在证明定理时特别重要，因为无限循环会造成重大困难。 其结果是 Lean 不会接受尝试在原始数字上递归调用自身的 `even` 版本：

```lean
def evenLoops (n : Nat) : Bool :=
  match n with
  | Nat.zero => true
  | Nat.succ k => not (evenLoops n)
```

错误消息的重要部分是 Lean 无法确定递归函数总是到达基本情况（因为它没有）。

> **Lean Error**
>
> ```text
> fail to show termination for
>   evenLoops
> with errors
> failed to infer structural recursion:
> Not considering parameter n of evenLoops:
>   it is unchanged in the recursive calls
> no parameters suitable for structural recursion
>
> well-founded recursion cannot be used, `evenLoops` does not take any (non-fixed) arguments
> ```

尽管加法需要两个参数，但只需要检查其中一个。 要将零加到数字 \\(n\\)，只需返回 \\(n\\)。 要将 \\(k\\) 的后继加到 \\(n\\)，取将 \\(k\\) 加到 \\(n\\) 的结果的后继。

```lean
def plus (n : Nat) (k : Nat) : Nat :=
  match k with
  | Nat.zero => n
  | Nat.succ k' => Nat.succ (plus n k')
```

在 `plus` 的定义中，选择名称 `k'` 来表示它与参数 `k` 相关联，但不相同。 例如，走过 `plus 3 2` 的求值产生以下步骤：

```lean

5
```

思考加法的一种方法是 \\(n + k\\) 将  应用到 \\(n\\) 上 \\(k\\) 次。 类似地，乘法 \\(n × k\\) 将 \\(n\\) 加到自身 \\(k\\) 次，减法 \\(n - k\\) 取 \\(n\\) 的前驱 \\(k\\) 次。

```lean
def times (n : Nat) (k : Nat) : Nat :=
  match k with
  | Nat.zero => Nat.zero
  | Nat.succ k' => plus n (times n k')
```

```lean
def minus (n : Nat) (k : Nat) : Nat :=
  match k with
  | Nat.zero => n
  | Nat.succ k' => pred (minus n k')
```

不是每个函数都可以使用结构递归轻松编写。 将加法理解为迭代`Nat.succ` ，乘法理解为迭代加法，减法理解为迭代前驱，这表明除法的实现是迭代减法。 在这种情况下，如果分子小于除数，结果为零。 否则，结果是将分子分子减去除数再除以除数的后继。

```lean
def div (n : Nat) (k : Nat) : Nat :=
  if n < k then
    0
  else Nat.succ (div (n - k) k)
```

只要第二个参数不是 `0`，这个程序就会终止，因为它总是向基本情况进展。 但是，它不是结构递归的，因为它不遵循为零找到结果并将较小 `Nat` 的结果转换为其后继结果的模式。 特别是，函数的递归调用应用于另一个函数调用的结果，而不是输入构造器的参数。 因此，Lean 用以下消息拒绝它：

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

此消息意味着  需要手动终止证明。 这个主题在 最后一章 中探讨。

## 多态性 {#polymorphism}

就像大多数语言一样，Lean 中的类型可以接受参数。 例如，类型 `List Nat` 描述自然数列表，`List String` 描述字符串列表，`List (List Point)` 描述点列表的列表。 这与 C# 或 Java 等语言中的 `List<Nat>`、`List<String>` 或 `List<List<Point>>` 非常相似。 正如 Lean 使用空格向函数传递参数一样，它使用空格向类型传递参数。

在函数式编程中，术语 **多态性（Polymorphism）** 通常指接受类型作为参数的数据类型和定义。 这与面向对象编程社区不同，在那里这个术语通常指可能覆盖其超类某些行为的子类。 在本书中，“多态性”始终指该词的第一种含义。 这些类型参数可以在数据类型或定义中使用，这允许相同的数据类型或定义与通过用其他类型替换参数名称而产生的任何类型一起使用。

`Point` 结构体要求 `x` 和 `y` 字段都是`Float` 。 然而，关于点没有什么需要为每个坐标使用特定表示的要求。 `Point` 的多态版本，称为`PPoint` ，可以接受一个类型作为参数，然后将该类型用于两个字段：

```lean
structure PPoint (α : Type) where
  x : α
  y : α
```

就像函数定义的参数紧跟在被定义的名称之后一样，结构的参数紧跟在结构名称之后。 在 Lean 中，当没有更具体的名称时，习惯上使用希腊字母来命名类型参数。 `Type` 是一个描述其他类型的类型，所以`Nat` 、`List String` 和 `PPoint Int` 都具有类型 `Type`。

就像 `List` 一样，`PPoint` 可以通过提供特定类型作为其参数来使用：

```lean
def natOrigin : PPoint Nat :=
  { x := Nat.zero, y := Nat.zero }
```

在这个例子中，两个字段都被期望是`Nat` 。 正如通过用参数值替换参数变量来调用函数一样，向 `PPoint` 提供类型 `Nat` 作为参数会产生一个结构，其中字段 `x` 和 `y` 具有类型`Nat` ，因为参数名 `α` 已被参数类型 `Nat` 替换。 类型是 Lean 中的普通表达式，所以将参数传递给多态类型（如`PPoint` ）不需要任何特殊语法。

定义也可能接受类型作为参数，这使它们具有多态性。 函数 `replaceX` 用新值替换 `PPoint` 的 `x` 字段。 为了让 `replaceX` 能够与 **任何** 多态点一起工作，它本身必须是多态的。 这通过将其第一个参数作为点字段的类型来实现，后续参数引用第一个参数的名称。

```lean
def replaceX (α : Type) (point : PPoint α) (newX : α) : PPoint α :=
  { point with x := newX }
```

换句话说，当参数 `point` 和 `newX` 的类型提到 `α` 时，它们指的是 **作为第一个参数提供的任何类型**。 这类似于函数参数名称在函数体中出现时引用所提供的值的方式。

这可以通过询问 Lean 检查 `replaceX` 的类型，然后询问它检查 `replaceX Nat` 的类型来看出。

```lean
#check (replaceX)
```

> **Output**
>
> ```text
> replaceX : (α : Type) → PPoint α → α → PPoint α
> ```

这个函数类型包括第一个参数的 **名称**，类型中的后续参数引用这个名称。 正如函数应用的值是通过在函数体中用提供的参数值替换参数名称来找到的一样，函数应用的类型是通过在函数返回类型中用提供的值替换参数名称来找到的。 提供第一个参数 `Nat` 会导致类型其余部分中 `α` 的所有出现都被替换为`Nat` ：

```lean
#check replaceX Nat
```

> **Output**
>
> ```text
> replaceX Nat : PPoint Nat → Nat → PPoint Nat
> ```

因为其余参数没有明确命名，所以在提供更多参数时不会发生进一步的替换：

```lean
#check replaceX Nat natOrigin
```

> **Output**
>
> ```text
> replaceX Nat natOrigin : Nat → PPoint Nat
> ```

```lean
#check replaceX Nat natOrigin 5
```

> **Output**
>
> ```text
> replaceX Nat natOrigin 5 : PPoint Nat
> ```

通过将类型作为参数传递来确定整个函数应用表达式的类型这一事实对求值能力没有影响。

```lean
#eval replaceX Nat natOrigin 5
```

> **Output**
>
> ```text
> { x := 5, y := 0 }
> ```

多态函数通过接受命名类型参数并让后续类型引用参数名称来工作。 然而，类型参数本身没有什么特殊之处允许它们被命名。 给定一个表示正号或负号的数据类型：

```lean
inductive Sign where
  | pos
  | neg
```

可以编写一个以符号为参数的函数。 如果参数是正数，函数返回一个`Nat` ，如果是负数，则返回一个`Int` ：

```lean
def posOrNegThree (s : Sign) :
    match s with | Sign.pos => Nat | Sign.neg => Int :=
  match s with
  | Sign.pos => (3 : Nat)
  | Sign.neg => (-3 : Int)
```

因为类型是第一类的，可以使用 Lean 语言的普通规则来计算，所以它们可以通过对数据类型进行模式匹配来计算。 当 Lean 检查这个函数时，它使用函数体中的 `match` 表达式对应于类型中的 `match` 表达式这一事实，使 `Nat` 成为 `pos` 情况的预期类型，使 `Int` 成为 `neg` 情况的预期类型。

将 `posOrNegThree` 应用于 `pos` 会导致函数体和返回类型中的参数名 `s` 都被替换为`pos` 。 求值可以在表达式及其类型中发生：

```lean

3
```

### 链表 {#linked-lists}

Lean 的标准库包含一个规范的链表数据类型，称为`List` ，以及使其更便于使用的特殊语法。 列表用方括号编写。 例如，包含小于 10 的质数的列表可以写成：

```lean
def primesUnder10 : List Nat := [2, 3, 5, 7]
```

在幕后，`List` 是一个归纳数据类型，定义如下：

```lean
inductive List (α : Type) where
  | nil : List α
  | cons : α → List α → List α
```

标准库中的实际定义略有不同，因为它使用了尚未介绍的功能，但本质上是相似的。 这个定义说  接受单个类型作为其参数，就像  一样。 这个类型是存储在列表中的条目的类型。 根据构造器， 可以用  或  构建。 构造器  表示空列表，构造器  用于非空列表。  的第一个参数是列表的头部，第二个参数是它的尾部。 包含 \\(n\\) 个条目的列表包含 \\(n\\) 个  构造器，其中最后一个以  作为其尾部。

`primesUnder10` 示例可以通过直接使用 `List` 的构造器更明确地编写：

```lean
def explicitPrimesUnder10 : List Nat :=
  List.cons 2 (List.cons 3 (List.cons 5 (List.cons 7 List.nil)))
```

这两个定义完全等价，但 `primesUnder10` 比 `explicitPrimesUnder10` 更容易阅读。

使用 `List` 的函数可以用与使用 `Nat` 的函数大致相同的方式定义。 实际上，将链表视为每个 `succ` 构造器都悬挂着额外数据字段的 `Nat` 是一种思考方式。 从这个角度来看，计算列表长度的过程就是将每个 `cons` 替换为`succ` ，将最后的 `nil` 替换为`zero` 。 正如 `replaceX` 将点字段的类型作为参数一样，`length` 接受列表条目的类型。 例如，如果列表包含字符串，那么第一个参数是`String` ：`length String ["Sourdough", "bread"]`。 它应该像这样计算：

```lean

2
```

`length` 的定义既是多态的（因为它将列表条目类型作为参数），也是递归的（因为它引用自身）。 通常，函数遵循数据的形状：递归数据类型导致递归函数，多态数据类型导致多态函数。

```lean
def length (α : Type) (xs : List α) : Nat :=
  match xs with
  | List.nil => Nat.zero
  | List.cons y ys => Nat.succ (length α ys)
```

诸如 `xs` 和 `ys` 之类的名称通常用来表示未知值的列表。 名称中的 `s` 表示它们是复数，所以它们读作"exes"和"whys"而不是"x s"和"y s"。

为了更容易阅读列表上的函数，方括号记法 `[]` 可以用来对 `nil` 进行模式匹配，中缀 `::` 可以用来代替`cons` ：

```lean
def length (α : Type) (xs : List α) : Nat :=
  match xs with
  | [] => 0
  | y :: ys => Nat.succ (length α ys)
```

### 隐式参数 {#implicit-parameters}

`replaceX` 和 `length` 使用起来都有些繁琐，因为类型参数通常由后续值唯一确定。 实际上，在大多数语言中，编译器完全能够自行确定类型参数，只是偶尔需要用户的帮助。 Lean 也是如此。 在定义函数时，可以通过将参数包装在花括号而不是圆括号中来声明参数为 **隐式的**。 例如，具有隐式类型参数的 `replaceX` 版本如下所示：

```lean
def replaceX {α : Type} (point : PPoint α) (newX : α) : PPoint α :=
  { point with x := newX }
```

它可以与 `natOrigin` 一起使用而无需明确提供`Nat` ，因为 Lean 可以从后续参数中 **推断`α`**  的值：

```lean
#eval replaceX natOrigin 5
```

> **Output**
>
> ```text
> { x := 5, y := 0 }
> ```

类似地，`length` 可以重新定义为隐式接受条目类型：

```lean
def length {α : Type} (xs : List α) : Nat :=
  match xs with
  | [] => 0
  | y :: ys => Nat.succ (length ys)
```

这个 `length` 函数可以直接应用于`primesUnder10` ：

```lean
#eval length primesUnder10
```

> **Output**
>
> ```text
> 4
> ```

在标准库中，Lean 将此函数称为`List.length` ，这意味着用于结构字段访问的点语法也可以用来查找列表的长度：

```lean
#eval primesUnder10.length
```

> **Output**
>
> ```text
> 4
> ```

正如 C# 和 Java 有时需要明确提供类型参数一样，Lean 并不总是能够找到隐式参数。 在这些情况下，可以使用它们的名称来提供它们。 例如，只适用于整数列表的 `List.length` 版本可以通过将 `α` 设置为 `Int` 来指定：

```lean
#check List.length (α := Int)
```

> **Output**
>
> ```text
> List.length : List Int → Nat
> ```

### 更多内置数据类型 {#more-built-in-types}

除了列表之外，Lean 的标准库还包含许多其他结构体和归纳数据类型，可用于各种场景。

#### `Option` 可空类型 {#Option}

并非每个列表都有第一个条目，有些列表是空的。许多集合操作可能无法得出它们正在查找的内容。例如，查找列表中第一个条目的函数可能找不到任何此类条目。因此，必须有一种方法来表示没有第一个条目。 许多语言都有一个 `null` 值来表示没有值。Lean 没有为现有类型配备一个特殊的 `null` 值，而是提供了一个名为 `Option` 的数据类型，为其他类型配备了一个缺失值指示器。例如，一个可为空的 `Int` 由 `Option Int` 表示，一个可为空的字符串列表由类型 `Option (List String)` 表示。引入一个新类型来表示可空性意味着类型系统确保无法忘记对 `null` 的检查，因为 `Option Int` 不能在需要 `Int` 的上下文中使用。

`Option` 有两个构造器，分别称为 `some` 和`none` ，分别表示底层类型的非空和空版本。非空构造器 `some` 包含基础值，而 `none` 不接受任何参数：

```lean
inductive Option (α : Type) : Type where
  | none : Option α
  | some (val : α) : Option α
```

`Option` 类型非常类似于 C# 和 Kotlin 中的可空类型，但并不完全相同。在这些语言中，如果一个类型（例如 `Boolean`）总是引用该类型的实际值（`true` 和 `false`），则类型 `Boolean?` 或 `Nullable<Boolean>` 还额外允许 `null` 值。在类型系统中跟踪这一点非常有用：类型检查器和其他工具可以帮助程序员记住检查 `null`，并且通过类型签名显式描述可空性的 API 比不描述的可空性 API 更有信息量。然而，这些可空类型与 Lean 的 `Option` 有一个非常重要的区别，那就是它们不允许多层可空性。`Option (Option Int)` 可以通过`none` 、`some none` 或 `some (some 360)` 构造。另一方面，Kotlin 将 `T??` 视为与 `T?` 等价。这种微妙的差异在实践中很少相关，但有时可能很重要。

要查找列表中的第一个条目（如果存在），使用`List.head?` 。问号是名称的一部分，与在 C# 或 Kotlin 中使用问号表示可空类型无关。在 `List.head?` 的定义中，下划线用于表示列表的尾部。在模式匹配中，下划线匹配任何东西，但不会引入变量来引用匹配的数据。使用下划线而不是名称是向读者清楚地传达输入的一部分被忽略的一种方式。

```lean
def List.head? {α : Type} (xs : List α) : Option α :=
  match xs with
  | [] => none
  | y :: _ => some y
```

Lean 的命名约定是使用后缀 `?` 定义可能失败的组操作的版本，该版本返回一个`Option` ；使用后缀 `!` 定义版本，当提供无效输入时崩溃；使用后缀 `D` 定义版本，当操作本应失败时返回默认值。按照这个模式，`List.head` 要求调用者提供数学证据证明列表不为空，`List.head?` 返回一个`Option` ，`List.head!` 当传递空列表时崩溃，`List.headD` 接收一个默认值，在列表为空时返回。问号和感叹号是名称的一部分，而不是特殊语法，因为 Lean 的命名规则比许多语言更宽松。

因为 `head?` 定义在 `List` 命名空间中，它可以使用访问器表示法：

```lean
#eval primesUnder10.head?
```

> **Output**
>
> ```text
> some 2
> ```

然而，在空列表上测试它会导致两个错误：

```lean
#eval [].head?
```

> **Lean Error**
>
> ```text
> don't know how to synthesize implicit argument `α`
>   @List.nil ?m.3
> context:
> ⊢ Type ?u.71462
> ```

> **Lean Error**
>
> ```text
> don't know how to synthesize implicit argument `α`
>   @_root_.List.head? ?m.3 []
> context:
> ⊢ Type ?u.71462
> ```

这是因为 Lean 无法完全确定表达式的类型。特别是，它既找不到 `List.head?` 的隐式类型参数，也找不到 `List.nil` 的隐式类型参数。在 Lean 的输出中，`?m.XYZ` 表示一个无法推断的部分程序。这些未知部分称为 **元变量**，它们出现在一些错误消息中。为了评估表达式，Lean 需要能够找到它的类型，而类型不可用是因为空列表没有可以从其中找到类型的条目。显式提供类型允许 Lean 继续执行：

```lean
#eval [].head? (α := Int)
```

> **Output**
>
> ```text
> none
> ```

类型也可以通过类型标注提供：

```lean
#eval ([] : List Int).head?
```

> **Output**
>
> ```text
> none
> ```

错误消息提供了一个有用的线索。两个消息都使用 **相同的** 元变量来描述缺失的隐式参数，这意味着 Lean 已经确定两个缺失的部分将共享一个解决方案，即使它无法确定实际值。

#### `Prod` 积类型 {#prod}

结构体  （是“Product”的简称）是一个通用的将两个值连接在一起的方式。例如， 包含一个  和一个 。换句话说， 可以被替换为 。 非常类似于 C# 的元组、Kotlin 的 `Pair` 和 `Triple` 类型以及 C++ 的 `tuple`。许多应用程序最好通过定义自己的结构来实现，即使是简单的案例 ，因为使用领域术语可以使代码更易读。此外，定义结构类型通过为不同的领域概念分配不同的类型来捕获更多的错误，防止它们被混淆。另一方面，有些情况下定义新类型的开销不值得，另外一些库已经足够通用，以至于没有比**偶对（Pair）**更具体的概念了。最后，标准库包含许多方便函数，使内置的 Pair 类型更容易使用。

结构体 `Prod` 使用两个类型参数定义：

```lean
structure Prod (α : Type) (β : Type) : Type where
  fst : α
  snd : β
```

列表使用非常频繁，因此有特殊的语法使其更易读。出于同样的原因，积类型和其构造器都有特殊的语法。类型 `Prod α β` 通常写为`α × β` ，模仿集合的笛卡尔积的通常表示法。类似地，`Prod` 可以使用通常的数学表示法表示偶对。换句话说，不必写：

```lean
def fives : String × Int := { fst := "five", snd := 5 }
```

只需写：

```lean
def fives : String × Int := ("five", 5)
```

两种表示法都是右结合的。这意味着以下定义是等价的：

```lean
def sevens : String × Int × Nat := ("VII", 7, 4 + 3)
```

```lean
def sevens : String × (Int × Nat) := ("VII", (7, 4 + 3))
```

换句话说，所有大于两个类型的积类型及其对应的构造器实际上是嵌套的积类型和嵌套的偶对。

####  和类型 {#Sum}

和类型 `Sum` 是允许在两个不同类型的值之间进行选择的一般方式。例如，`Sum String Int` 要么是一个`String` ，要么是一个`Int` 。类似于`Prod` ，当编写非常通用的代码时，在没有任何有意义的领域特定类型的小部分代码中，或者当标准库包含有用函数时，应该使用`Sum` 。在大多数情况下，使用自定义归纳数据类型更可读和更易维护。

正像`Prod` ，当编写非常通用的代码时，在没有任何有意义的领域特定类型的小部分代码中，或者当标准库包含有用函数时，应该使用`Sum` 。在大多数情况下，使用自定义归纳数据类型更可读和更易维护。

类型为 `Sum α β` 的值要么是构造器 `inl` 应用于类型为 `α` 的值，要么是构造器 `inr` 应用于类型为 `β` 的值：

```lean
inductive Sum (α : Type) (β : Type) : Type where
  | inl : α → Sum α β
  | inr : β → Sum α β
```

这些名字分别是“左注入”（left injection）和“右注入”（right injection）的缩写。正如笛卡尔积表示法用于`Prod` ，“圆加”表示法用于`Sum` ，所以 `α ⊕ β` 是另一种写法`Sum α β` 。对于 `Sum.inl` 和 `Sum.inr` 没有特殊的语法。

例如，如果宠物名字可以是狗名字或猫名字，那么可以引入一个字符串的和类型：

```lean
def PetName : Type := String ⊕ String
```

在实际程序中，最好自定义一个归纳数据类型，用于此目的，并使用有意义的构造器名字。这里，`Sum.inl` 用于狗名字，`Sum.inr` 用于猫名字。这些构造器可以用于编写动物名字的列表：

```lean
def animals : List PetName :=
  [Sum.inl "Spot", Sum.inr "Tiger", Sum.inl "Fifi",
   Sum.inl "Rex", Sum.inr "Floof"]
```

模式匹配可以用于区分两个构造器。例如，一个计算动物名字列表中狗数量的函数（即 `Sum.inl` 构造器的数量）看起来像这样：

```lean
def howManyDogs (pets : List PetName) : Nat :=
  match pets with
  | [] => 0
  | Sum.inl _ :: morePets => howManyDogs morePets + 1
  | Sum.inr _ :: morePets => howManyDogs morePets
```

函数调用在中缀运算符之前求值，所以 `howManyDogs morePets + 1` 与 `(howManyDogs morePets) + 1` 相同。正如预期的那样，`#eval howManyDogs animals` 得到 `3`。

####  单元类型 {#Unit}

`Unit` 是一个只有一个无参数构造器的类型，称为`unit` 。换句话说，它只描述一个值，该值由该构造器应用于没有任何参数。`Unit` 定义如下：

```lean
inductive Unit : Type where
  | unit : Unit
```

在自身，`Unit` 并不是特别有用。然而，在多态代码中，它可以用于表示缺失数据的占位符。例如，以下归纳数据类型表示算术表达式：

```lean
inductive ArithExpr (ann : Type) : Type where
  | int : ann → Int → ArithExpr ann
  | plus : ann → ArithExpr ann → ArithExpr ann → ArithExpr ann
  | minus : ann → ArithExpr ann → ArithExpr ann → ArithExpr ann
  | times : ann → ArithExpr ann → ArithExpr ann → ArithExpr ann
```

类型参数 `ann` 表示标注，每个构造器都标注了。来自解析器的表达式可能带有源位置标注，所以返回类型 `ArithExpr SourcePos` 确保解析器在每个子表达式中放置一个`SourcePos` 。然而，来自解析器的表达式不会带有源位置，所以它们的类型可以是`ArithExpr Unit` 。

此外，因为所有 Lean 函数都有参数，其他语言中的零参数函数可以表示为接受 `Unit` 参数的函数。在返回位置，`Unit` 类型类似于 C 语言派生语言中的 `void`。在 C 家族中，返回 `void` 的函数将控制权返回给它的调用者，但不会返回任何有趣的价值。通过成为故意无趣的价值，`Unit` 允许这种情况被表达，而无需在类型系统中要求特殊用途的 `void` 功能。`Unit` 的构造器可以写为空括号：`() : Unit`。

#### `Empty` 空类型 {#Empty}

`Empty` 数据类型没有任何构造子。 因此，它表示不可达代码，因为任何调用序列都无法以 `Empty` 类型的返回值终止。

`Empty` 的使用频率远不及`Unit` 。然而，它在一些特殊情况下很有用。许多多态数据类型并非在其所有构造子中使用其所有类型参数。例如，`Sum.inl` 和 `Sum.inr` 各自只使用 `Sum` 的一个类型参数。将 `Empty` 用作 `Sum` 的类型参数之一可以在程序的特定点排除一个构造子。这能让我们在具有额外限制的语境中使用泛型代码。

#### 命名：和类型，积类型与单元类型 {#sum-products-units}

一般来说，提供多个构造器的类型称为**和类型**，而单个构造器接受多个参数的类型称为***积类型***。这些术语与普通算术中使用的和与积有关。当涉及的类型包含有限数量的值时，这种关系最容易看到。如果  和  是分别包含 \\(n\\) 和 \\(k\\) 个不同值的类型，那么  包含 \\(n + k\\) 个不同值，而  包含 \\(n \\times k\\) 个不同值。例如， 有两个值： 和 ，而  有一个值：。积  有两个值： 和 ，而和  有三个值：，，和 。同样，\\(2 \\times 1 = 2\\)，和 \\(2 + 1 = 3\\)。

### 你可能遇到的消息 {#polymorphism-messages}

并非所有可定义的结构或归纳类型都可以具有类型 `Type`。 特别是，如果构造器将任意类型作为参数，那么归纳类型必须具有不同的类型。 这些错误通常会说一些关于"宇宙层级"的内容。 例如，对于这个归纳类型：

```lean
inductive MyType : Type where
  | ctor : (α : Type) → α → MyType
```

Lean 给出以下错误：

> **Lean Error**
>
> ```text
> Invalid universe level in constructor `MyType.ctor`: Parameter `α` has type
>   Type
> at universe level
>   2
> which is not less than or equal to the inductive type's resulting universe level
>   1
> ```

后面的章节描述了为什么会这样，以及如何修改定义使其工作。 现在，尝试将类型作为整个归纳类型的参数，而不是构造器的参数。

类似地，如果构造器的参数是一个以正在定义的数据类型为参数的函数，那么定义会被拒绝。 例如：

```lean
inductive MyType : Type where
  | ctor : (MyType → Int) → MyType
```

产生消息：

> **Lean Error**
>
> ```text
> (kernel) arg #1 of 'MyType.ctor' has a non positive occurrence of the datatypes being declared
> ```

出于技术原因，允许这些数据类型可能会破坏 Lean 的内部逻辑，使其不适合用作定理证明器。

接受两个参数的递归函数不应该对对进行匹配，而应该独立地匹配每个参数。 否则，Lean 中检查递归调用是否在较小值上进行的机制无法看到输入值与递归调用中的参数之间的连接。 例如，这个确定两个列表是否具有相同长度的函数被拒绝：

```lean
def sameLength (xs : List α) (ys : List β) : Bool :=
  match (xs, ys) with
  | ([], []) => true
  | (x :: xs', y :: ys') => sameLength xs' ys'
  | _ => false
```

错误消息是：

> **Lean Error**
>
> ```text
> fail to show termination for
>   sameLength
> with errors
> failed to infer structural recursion:
> Not considering parameter α of sameLength:
>   it is unchanged in the recursive calls
> Not considering parameter β of sameLength:
>   it is unchanged in the recursive calls
> Cannot use parameter xs:
>   failed to eliminate recursive application
>     sameLength xs' ys'
> Cannot use parameter ys:
>   failed to eliminate recursive application
>     sameLength xs' ys'
>
>
> Could not find a decreasing measure.
> The basic measures relate at each recursive call as follows:
> (<, ≤, =: relation proved, ? all proofs failed, _: no proof attempted)
>               xs ys
> 1) 1760:28-46  ?  ?
> Please use `termination_by` to specify a decreasing measure.
> ```

问题可以通过嵌套模式匹配来解决：

```lean
def sameLength (xs : List α) (ys : List β) : Bool :=
  match xs with
  | [] =>
    match ys with
    | [] => true
    | _ => false
  | x :: xs' =>
    match ys with
    | y :: ys' => sameLength xs' ys'
    | _ => false
```

下一节描述的同时匹配是解决问题的另一种方式，通常更优雅。

忘记归纳类型的参数也会产生令人困惑的消息。 例如，当参数 `α` 没有在 `ctor` 的类型中传递给 `MyType` 时：

```lean
inductive MyType (α : Type) : Type where
  | ctor : α → MyType
```

Lean 用以下错误回复：

> **Lean Error**
>
> ```text
> type expected, got
>   (MyType : Type → Type)
> ```

错误消息是说 `MyType` 的类型，即 `Type → Type`，本身并不描述类型。 `MyType` 需要一个参数才能成为真正的类型。

当在其他上下文中省略类型参数时，可能出现相同的消息，比如在定义的类型签名中：

```lean
inductive MyType (α : Type) : Type where
  | ctor : α → MyType α
```

```lean
def ofFive : MyType := ctor 5
```

> **Lean Error**
>
> ```text
> type expected, got
>   (MyType : Type → Type)
> ```

评估使用多态类型的表达式可能会触发 Lean 无法显示值的情况。 `#eval` 命令评估提供的表达式，使用表达式的类型来确定如何显示结果。 对于某些类型，例如函数，此过程失败，但 Lean 完全能够自动生成大多数其他类型的显示代码。 例如，不需要为 `WoodSplittingTool` 提供任何特定的显示代码：

```lean
inductive WoodSplittingTool where
  | axe
  | maul
  | froe
```

```lean
#eval WoodSplittingTool.axe
```

> **Output**
>
> ```text
> WoodSplittingTool.axe
> ```

Lean 在这里使用的自动化存在限制。 `allTools` 是所有三个工具的列表：

```lean
def allTools : List WoodSplittingTool := [
  WoodSplittingTool.axe,
  WoodSplittingTool.maul,
  WoodSplittingTool.froe
]
```

评估它会导致错误：

```lean
#eval allTools
```

> **Lean Error**
>
> ```text
> Could not synthesize a `ToExpr`, `Repr`, or `ToString` instance for type
>   List WoodSplittingTool
> ```

这是因为 Lean 试图使用内置表中的代码来显示列表，但此代码要求 `WoodSplittingTool` 的显示代码已经存在。 可以通过指示 Lean 在定义数据类型时生成此显示代码，而不是在 `#eval` 的最后时刻作为一部分来解决此错误，方法是向其定义添加`deriving Repr` ：

```lean
inductive Firewood where
  | birch
  | pine
  | beech
deriving Repr
```

评估 `Firewood` 列表成功：

```lean
def allFirewood : List Firewood := [
  Firewood.birch,
  Firewood.pine,
  Firewood.beech
]
```

```lean
#eval allFirewood
```

> **Output**
>
> ```text
> [Firewood.birch, Firewood.pine, Firewood.beech]
> ```

### 练习 {#polymorphism-exercises}

- 编写一个函数来查找列表中的最后一个条目。它应该返回一个 。
- 编写一个函数，查找列表中满足给定谓词的第一个条目。从  开始定义。
- 编写一个函数 ，它交换偶对中的两个字段。从  开始定义。
- 使用自定义数据类型重写  示例，并将其与使用  的版本进行比较。
- 编写一个函数 ，将两个列表合并为一个列表对。结果列表的长度应与最短输入列表的长度相同。从  开始定义。
- 编写一个多态函数 ，返回列表中的前 \\(n\\) 个条目，其中 \\(n\\) 是一个 。如果列表包含少于 \\(n\\) 个条目，则结果列表应为整个输入列表。 应该产生 ，而  应该产生 。
- 使用类型和算术之间的类比，编写一个函数，将乘法分配到和上。换句话说，它应该具有类型 。
- 使用类型和算术之间的类比，编写一个函数，将乘法分配到和上。换句话说，它应该具有类型 。

## 附加语法 {#getting-to-know-conveniences}

Lean 包含许多便利功能，使程序更加简洁。

### 自动隐式参数 {#automatic-implicit-parameters}

在 Lean 中编写多态函数时，通常不需要列出所有隐式参数。 相反，可以简单地提到它们。 如果 Lean 能够确定它们的类型，那么它们会自动插入为隐式参数。 换句话说，之前的 `length` 定义：

```lean
def length {α : Type} (xs : List α) : Nat :=
  match xs with
  | [] => 0
  | y :: ys => Nat.succ (length ys)
```

可以不写`{α : Type}` ：

```lean
def length (xs : List α) : Nat :=
  match xs with
  | [] => 0
  | y :: ys => Nat.succ (length ys)
```

这可以大大简化接受许多隐式参数的高度多态定义。

### 模式匹配定义 {#pattern-matching-definitions}

使用 `def` 定义函数时，命名参数然后立即用模式匹配使用它是很常见的。 例如，在 `length` 中，参数 `xs` 仅在 `match` 中使用。 在这些情况下，`match` 表达式的情况可以直接编写，根本不需要命名参数。

第一步是将参数类型移到冒号右侧，使返回类型成为函数类型。 例如，`length` 的类型是`List α → Nat` 。 然后，用模式匹配的每个情况替换 `:=`：

```lean
def length : List α → Nat
  | [] => 0
  | y :: ys => Nat.succ (length ys)
```

这种语法也可以用来定义接受多个参数的函数。 在这种情况下，它们的模式用逗号分隔。 例如， 接受一个数字 \\(n\\) 和一个列表，并返回删除前 \\(n\\) 个条目后的列表。

```lean
def drop : Nat → List α → List α
  | Nat.zero, xs => xs
  | _, [] => []
  | Nat.succ n, x :: xs => drop n xs
```

命名参数和模式也可以在同一个定义中使用。 例如，一个接受默认值和可选值的函数，当可选值为 `none` 时返回默认值，可以写成：

```lean
def fromOption (default : α) : Option α → α
  | none => default
  | some x => x
```

这个函数在标准库中称为`Option.getD` ，可以用点符号调用：

```lean
#eval (some "salmonberry").getD ""
```

> **Output**
>
> ```text
> "salmonberry"
> ```

```lean
#eval none.getD ""
```

> **Output**
>
> ```text
> ""
> ```

### 局部定义 {#local-definitions}

在计算中命名中间步骤通常很有用。 在许多情况下，中间值本身就代表有用的概念，明确命名它们可以使程序更易读。 在其他情况下，中间值被多次使用。 与大多数其他语言一样，在 Lean 中写两次相同的代码会导致计算两次，而将结果保存在变量中会导致计算结果被保存和重用。

例如，`unzip` 是一个将对列表转换为列表对的函数。 当对列表为空时，`unzip` 的结果是一对空列表。 当对列表的头部有一个对时，该对的两个字段被添加到拆分列表其余部分的结果中。 `unzip` 的这个定义完全遵循了这个描述：

```lean
def unzip : List (α × β) → List α × List β
  | [] => ([], [])
  | (x, y) :: xys =>
    (x :: (unzip xys).fst, y :: (unzip xys).snd)
```

不幸的是，有一个问题：这段代码比需要的更慢。 对列表中的每个条目都会导致两次递归调用，这使得这个函数的时间复杂度是指数级的。 然而，两次递归调用会有相同的结果，所以没有理由进行两次递归调用。

在 Lean 中，递归调用的结果可以使用 `let` 命名并保存。 使用 `let` 的局部定义类似于使用 `def` 的顶层定义：它需要一个要局部定义的名称、如果需要的话可以有参数、一个类型签名，然后是跟在 `:=` 后面的主体。 在局部定义之后，局部定义可用的表达式（称为 `let` 表达式的 **主体**）必须在新行上，从文件中小于或等于 `let` 关键字列的位置开始。 在 `unzip` 中使用 `let` 的局部定义如下：

```lean
def unzip : List (α × β) → List α × List β
  | [] => ([], [])
  | (x, y) :: xys =>
    let unzipped : List α × List β := unzip xys
    (x :: unzipped.fst, y :: unzipped.snd)
```

要在单行中使用 `let`，用分号将局部定义与主体分开。

当一个模式足以匹配数据类型的所有情况时，使用 `let` 的局部定义也可以使用模式匹配。 在 `unzip` 的情况下，递归调用的结果是一个对。 因为对只有一个构造函数，名称 `unzipped` 可以被对模式替换：

```lean
def unzip : List (α × β) → List α × List β
  | [] => ([], [])
  | (x, y) :: xys =>
    let (xs, ys) : List α × List β := unzip xys
    (x :: xs, y :: ys)
```

与手动编写访问器调用相比，明智地使用 `let` 的模式可以使代码更易读。

`let` 和 `def` 之间最大的区别是递归 `let` 定义必须通过写 `let rec` 明确表示。 例如，反转列表的一种方法涉及一个递归辅助函数，如下定义：

```lean
def reverse (xs : List α) : List α :=
  let rec helper : List α → List α → List α
    | [], soFar => soFar
    | y :: ys, soFar => helper ys (y :: soFar)
  helper xs []
```

辅助函数遍历输入列表，每次将一个条目移动到`soFar` 。 当它到达输入列表的末尾时，`soFar` 包含输入的反转版本。

### 类型推断 {#type-inference}

在许多情况下，Lean 可以自动确定表达式的类型。 在这些情况下，可以从顶层定义（使用 `def`）和局部定义（使用 `let`）中省略显式类型。 例如，对 `unzip` 的递归调用不需要注解：

```lean
def unzip : List (α × β) → List α × List β
  | [] => ([], [])
  | (x, y) :: xys =>
    let unzipped := unzip xys
    (x :: unzipped.fst, y :: unzipped.snd)
```

作为经验法则，省略字面值（如字符串和数字）的类型通常有效，尽管 Lean 可能为字面数字选择比预期类型更具体的类型。 Lean 通常可以确定函数应用的类型，因为它已经知道参数类型和返回类型。 省略函数定义的返回类型通常有效，但函数参数通常需要注解。 不是函数的定义，如示例中的`unzipped` ，如果它们的主体不需要类型注解，则不需要类型注解，这个定义的主体是一个函数应用。

当使用显式 `match` 表达式时，可以省略 `unzip` 的返回类型：

```lean
def unzip (pairs : List (α × β)) :=
  match pairs with
  | [] => ([], [])
  | (x, y) :: xys =>
    let unzipped := unzip xys
    (x :: unzipped.fst, y :: unzipped.snd)
```

一般来说，宁可类型注解过多，也不要过少，这是一个好主意。 首先，显式类型向读者传达关于代码的假设。 即使 Lean 可以自己确定类型，不必重复查询 Lean 的类型信息仍然可以使代码更易读。 其次，显式类型有助于定位错误。 程序对其类型越明确，错误消息就越有信息量。 这在像 Lean 这样具有非常表达力的类型系统的语言中尤其重要。 第三，显式类型使得首先编写程序更容易。 类型是一个规范，编译器的反馈可以是编写满足规范的程序的有用工具。 最后，Lean 的类型推断是一个尽力而为的系统。 因为 Lean 的类型系统如此有表达力，所以没有"最佳"或最通用的类型来为所有表达式找到。 这意味着即使你得到了一个类型，也不能保证它是给定应用的 **正确** 类型： 例如，`14` 可以是 `Nat` 或`Int` ：

```lean
#check 14
```

> **Output**
>
> ```text
> 14 : Nat
> ```

```lean
#check (14 : Int)
```

> **Output**
>
> ```text
> 14 : Int
> ```

缺少类型注解可能会给出令人困惑的错误消息。 从 `unzip` 的定义中省略所有类型：

```lean
def unzip pairs :=
  match pairs with
  | [] => ([], [])
  | (x, y) :: xys =>
    let unzipped := unzip xys
    (x :: unzipped.fst, y :: unzipped.snd)
```

会导致关于 `match` 表达式的消息：

> **Lean Error**
>
> ```text
> Invalid match expression: This pattern contains metavariables:
>   []
> ```

这是因为 `match` 需要知道被检查的值的类型，但该类型不可用。 "元变量"是程序的未知部分，在错误消息中写作 `?m.XYZ`——它们在多态性章节中有描述。 在这个程序中，参数上的类型注解是必需的。

即使一些非常简单的程序也需要类型注解。 例如，恒等函数只是返回传递给它的任何参数。 带有参数和类型注解，它看起来像这样：

```lean
def id (x : α) : α := x
```

Lean 能够自己确定返回类型：

```lean
def id (x : α) := x
```

然而，省略参数类型会导致错误：

```lean
def id x := x
```

> **Lean Error**
>
> ```text
> Failed to infer type of binder `x`
> ```

一般来说，说“推断失败”或提到元变量的消息通常表明需要更多的类型注解。 特别是在学习 Lean 时，明确提供大多数类型是有用的。

### 同时匹配 {#simultaneous-matching}

模式匹配表达式，就像模式匹配定义一样，可以同时匹配多个值。 要检查的表达式和它们匹配的模式都用逗号分隔，类似于定义中使用的语法。 这是一个使用同时匹配的 `drop` 版本：

```lean
def drop (n : Nat) (xs : List α) : List α :=
  match n, xs with
  | Nat.zero, ys => ys
  | _, [] => []
  | Nat.succ n , y :: ys => drop n ys
```

同时匹配类似于匹配对，但有一个重要区别。 Lean 跟踪被匹配的表达式和模式之间的连接，这些信息用于包括检查终止性和传播静态类型信息等目的。 结果，匹配对的 `sameLength` 版本被终止检查器拒绝，因为 `xs` 和 `x :: xs'` 之间的连接被中间的对遮蔽了：

```lean
def sameLength (xs : List α) (ys : List β) : Bool :=
  match (xs, ys) with
  | ([], []) => true
  | (x :: xs', y :: ys') => sameLength xs' ys'
  | _ => false
```

> **Lean Error**
>
> ```text
> fail to show termination for
>   sameLength
> with errors
> failed to infer structural recursion:
> Not considering parameter α of sameLength:
>   it is unchanged in the recursive calls
> Not considering parameter β of sameLength:
>   it is unchanged in the recursive calls
> Cannot use parameter xs:
>   failed to eliminate recursive application
>     sameLength xs' ys'
> Cannot use parameter ys:
>   failed to eliminate recursive application
>     sameLength xs' ys'
>
>
> Could not find a decreasing measure.
> The basic measures relate at each recursive call as follows:
> (<, ≤, =: relation proved, ? all proofs failed, _: no proof attempted)
>               xs ys
> 1) 1748:28-46  ?  ?
> Please use `termination_by` to specify a decreasing measure.
> ```

同时匹配两个列表是被接受的：

```lean
def sameLength (xs : List α) (ys : List β) : Bool :=
  match xs, ys with
  | [], [] => true
  | x :: xs', y :: ys' => sameLength xs' ys'
  | _, _ => false
```

### 自然数模式 {#natural-number-patterns}

在数据类型和模式章节中， 的定义如下：

```lean
def even (n : Nat) : Bool :=
  match n with
  | Nat.zero => true
  | Nat.succ k => not (even k)
```

就像有特殊语法使列表模式比直接使用 `List.cons` 和 `List.nil` 更易读一样，自然数可以使用字面数字和 `+` 进行匹配。 例如，`even` 也可以这样定义：

```lean
def even : Nat → Bool
  | 0 => true
  | n + 1 => not (even n)
```

在这种记法中，`+` 模式的参数起不同的作用。 在幕后，左参数（上面的`n` ）成为一些 `Nat.succ` 模式的参数，右参数（上面的 `1`）确定要在模式周围包装多少个`Nat.succ` 。 `halve` 中的显式模式，它将 `Nat` 除以二并丢弃余数：

```lean
def halve : Nat → Nat
  | Nat.zero => 0
  | Nat.succ Nat.zero => 0
  | Nat.succ (Nat.succ n) => halve n + 1
```

可以被数字字面值和 `+` 替换：

```lean
def halve : Nat → Nat
  | 0 => 0
  | 1 => 0
  | n + 2 => halve n + 1
```

在幕后，两个定义完全等价。 记住：`halve n + 1` 等价于`(halve n) + 1` ，而不是`halve (n + 1)` 。

使用这种语法时，`+` 的第二个参数应该总是一个字面`Nat` 。 尽管加法是可交换的，但在模式中翻转参数可能会导致如下错误：

```lean
def halve : Nat → Nat
  | 0 => 0
  | 1 => 0
  | 2 + n => halve n + 1
```

> **Lean Error**
>
> ```text
> Invalid pattern(s): `n` is an explicit pattern variable, but it only occurs in positions that are inaccessible to pattern matching:
>   .(Nat.add 2 n)
> ```

这个限制使 Lean 能够将模式中 `+` 记法的所有使用转换为底层 `Nat.succ` 的使用，在幕后保持语言更简单。

### 匿名函数 {#anonymous-functions}

Lean 中的函数不必在顶层定义。 作为表达式，函数使用 `fun` 语法产生。 函数表达式以关键字 `fun` 开始，后跟一个或多个参数，使用 `=>` 与返回表达式分开。 例如，一个给数字加一的函数可以写成：

```lean
#check fun x => x + 1
```

> **Output**
>
> ```text
> fun x => x + 1 : Nat → Nat
> ```

类型注解的写法与 `def` 相同，使用括号和冒号：

```lean
#check fun (x : Int) => x + 1
```

> **Output**
>
> ```text
> fun x => x + 1 : Int → Int
> ```

类似地，隐式参数可以用花括号写：

```lean
#check fun {α : Type} (x : α) => x
```

> **Output**
>
> ```text
> fun {α} x => x : {α : Type} → α → α
> ```

这种匿名函数表达式的风格通常被称为 **lambda 表达式**，因为在编程语言的数学描述中使用的典型记法使用希腊字母 λ（lambda），而 Lean 有关键字 `fun`。 尽管 Lean 确实允许使用 `λ` 代替 `fun`，但最常见的是写 `fun`。

匿名函数也支持 `def` 中使用的多模式风格。 例如，一个返回自然数前驱（如果存在）的函数可以写成：

```lean
#check fun
  | 0 => none
  | n + 1 => some n
```

> **Output**
>
> ```text
> fun x =>
>   match x with
>   | 0 => none
>   | n.succ => some n : Nat → Option Nat
> ```

注意 Lean 对函数的描述有一个命名参数和一个 `match` 表达式。 Lean 的许多便利语法简写在幕后展开为更简单的语法，抽象有时会泄漏。

使用 `def` 接受参数的定义可以重写为函数表达式。 例如，一个将其参数加倍的函数可以写成如下：

```lean
def double : Nat → Nat := fun
  | 0 => 0
  | k + 1 => double k + 2
```

当匿名函数非常简单时，如`fun x => x + 1` ，创建函数的语法可能相当冗长。 在那个特定的例子中，六个非空白字符用于引入函数，其主体只包含三个非空白字符。 对于这些简单情况，Lean 提供了简写。 在被括号包围的表达式中，居中点字符 `·` 可以代表一个参数，括号内的表达式成为函数的主体。 那个特定的函数也可以写成 `(· + 1)`。

居中点总是从 **最接近** 的周围括号集合创建一个函数。 例如，`(· + 5, 3)` 是一个返回数字对的函数，而 `((· + 5), 3)` 是一个函数和数字的对。 如果使用多个点，那么它们从左到右成为参数：

```lean

(1, ·) 2
```

匿名函数可以以与使用 `def` 或 `let` 定义的函数完全相同的方式应用。 命令 `#eval (fun x => x + x) 5` 的结果是：

> **Output**
>
> ```text
> 10
> ```

而 `#eval (· * 2) 5` 的结果是：

> **Output**
>
> ```text
> 10
> ```

### 命名空间 {#namespaces}

Lean 中的每个名称都出现在一个 **命名空间** 中，这是一个名称集合。 名称使用 `.` 放置在命名空间中，所以 `List.map` 是 `List` 命名空间中的名称`map` 。 不同命名空间中的名称不会相互冲突，即使它们在其他方面相同。 这意味着 `List.map` 和 `Array.map` 是不同的名称。 命名空间可以嵌套，所以 `Project.Frontend.User.loginTime` 是嵌套命名空间 `Project.Frontend.User` 中的名称 `loginTime`。

名称可以直接在命名空间内定义。 例如，名称 `double` 可以在 `Nat` 命名空间中定义：

```lean
def Nat.double (x : Nat) : Nat := x + x
```

因为 `Nat` 也是一个类型的名称，所以点符号可用于在类型为 `Nat` 的表达式上调用`Nat.double` ：

```lean
#eval (4 : Nat).double
```

> **Output**
>
> ```text
> 8
> ```

除了直接在命名空间中定义名称外，还可以使用 `namespace` 和 `end` 命令将一系列声明放在命名空间中。 例如，这在命名空间 `NewNamespace` 中定义了 `triple` 和`quadruple` ：

```lean
namespace NewNamespace
def triple (x : Nat) : Nat := 3 * x
def quadruple (x : Nat) : Nat := 2 * x + 2 * x
end NewNamespace
```

要引用它们，在它们的名称前加上 `NewNamespace.`：

```lean
#check NewNamespace.triple
```

> **Output**
>
> ```text
> NewNamespace.triple (x : Nat) : Nat
> ```

```lean
#check NewNamespace.quadruple
```

> **Output**
>
> ```text
> NewNamespace.quadruple (x : Nat) : Nat
> ```

命名空间可以被 **打开**，这允许其中的名称在不明确限定的情况下使用。 在表达式前写 `open` `MyNamespace` `in` 会使 `MyNamespace` 的内容在表达式中可用。 例如，`timesTwelve` 在打开 `NewNamespace` 后使用 `quadruple` 和`triple` ：

```lean
def timesTwelve (x : Nat) :=
  open NewNamespace in
  quadruple (triple x)
```

命名空间也可以在命令之前打开。 这允许命令的所有部分引用命名空间的内容，而不仅仅是单个表达式。 为此，在命令前放置 `open` `...` `in`。

```lean
open NewNamespace in
#check quadruple
```

> **Output**
>
> ```text
> NewNamespace.quadruple (x : Nat) : Nat
> ```

函数签名显示名称的完整命名空间。 命名空间还可以为文件其余部分的 **所有** 后续命令打开。 为此，只需从顶层使用的 `open` 中省略 `in`。

### `if let` {#if-let}

当消费具有和类型的值时，通常只有一个构造函数是感兴趣的。 例如，给定这个表示 Markdown 内联元素子集的类型：

```lean
inductive Inline : Type where
  | lineBreak
  | string : String → Inline
  | emph : Inline → Inline
  | strong : Inline → Inline
```

一个识别字符串元素并提取其内容的函数可以写成：

```lean
def Inline.string? (inline : Inline) : Option String :=
  match inline with
  | Inline.string s => some s
  | _ => none
```

编写这个函数主体的另一种方式是将 `if` 与 `let` 一起使用：

```lean
def Inline.string? (inline : Inline) : Option String :=
  if let Inline.string s := inline then
    some s
  else none
```

这非常像模式匹配 `let` 语法。 区别在于它可以与和类型一起使用，因为在 `else` 情况下提供了回退。 在某些上下文中，使用 `if let` 而不是 `match` 可以使代码更易读。

### 位置结构参数 {#positional-structure-arguments}

结构章节展示了两种构造结构的方式：

1. 可以直接调用构造函数，如 。
2. 可以使用大括号记法，如 。

在某些上下文中，位置传递参数而不是按名称传递参数可能很方便，但不直接命名构造函数。 例如，定义各种类似的结构类型可以帮助保持领域概念分离，但阅读代码的自然方式可能将它们中的每一个基本上视为元组。 在这些上下文中，参数可以用尖括号 `⟨` 和 `⟩` 括起来。 `Point` 可以写成`⟨1, 2⟩` 。 小心！ 尽管它们看起来像小于号 `<` 和大于号 `>`，但这些括号是不同的。 它们可以分别使用 `\<` 和 `\>` 输入。

就像命名构造函数参数的大括号记法一样，这种位置语法只能在 Lean 可以确定结构类型的上下文中使用，要么从类型注解，要么从程序中的其他类型信息。 例如，`#eval ⟨1, 2⟩` 产生以下错误：

> **Lean Error**
>
> ```text
> Invalid `⟨...⟩` notation: The expected type of this term could not be determined
> ```

错误声称没有可用的类型信息。 添加注解，如 `#eval (⟨1, 2⟩ : Point)` 中，解决了问题：

> **Output**
>
> ```text
> { x := 1.000000, y := 2.000000 }
> ```

### 字符串插值 {#string-interpolation}

在 Lean 中，用 `s!` 作为字符串前缀会触发 **插值**，其中字符串内花括号中包含的表达式被替换为它们的值。 这类似于 Python 中的 `f`-字符串和 C# 中的 `$`-前缀字符串。 例如，

```lean
#eval s!"three fives is {NewNamespace.triple 5}"
```

产生输出

> **Output**
>
> ```text
> "three fives is 15"
> ```

不是所有表达式都可以插值到字符串中。 例如，尝试插值一个函数会导致错误。

```lean
#check s!"three fives is {NewNamespace.triple}"
```

产生错误

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   ToString (Nat → Nat)
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

这是因为没有将函数转换为字符串的标准方法。 正如 Lean 编译器维护一个表，描述如何显示各种类型的表达式求值结果，它维护一个表，描述如何将各种类型的值转换为字符串。 消息 `failed to synthesize instance` 意味着 Lean 编译器没有在此表中找到给定类型的条目。 类型类章节更详细地描述了这种机制，包括添加新条目的方法。

## 总结 {#getting-to-know-summary}

### 求值表达式 {#summary_evaluating-expressions}

在 Lean 中，计算在表达式被求值时发生。 这遵循数学表达式的通常规则：子表达式按照通常的运算顺序被它们的值替换，直到整个表达式变成一个值。 在求值 `if` 或 `match` 时，分支中的表达式直到条件或匹配主体的值被找到后才被求值。

一旦被赋值，变量就永远不会改变。 与数学类似，但与大多数编程语言不同，Lean 变量只是值的占位符，而不是可以写入新值的地址。 变量的值可以来自使用 `def` 的全局定义、使用 `let` 的局部定义、作为函数的命名参数，或来自模式匹配。

### 函数 {#summary_functions}

在 Lean 中，函数是一等公民，这意味着它们可以作为参数传递给其他函数，保存在变量中，并像任何其他值一样使用。 每个 Lean 函数只接受一个参数。 为了编码一个接受多个参数的函数，Lean 使用一种称为柯里化的技术，即提供第一个参数会返回一个期望剩余参数的函数。 为了编码一个不接受任何参数的函数，Lean 使用 `Unit` 类型，这是信息量最少的参数。

创建函数主要有三种方法：

1. 匿名函数使用 `fun` 编写。    例如，一个交换  字段的函数可以写成
2. 非常简单的匿名函数可以通过在括号内放置一个或多个居中点 `·` 来编写。    每个居中点都成为函数的一个参数，括号界定其主体。    例如，一个从其参数中减去一的函数可以写成 `(· - 1)` 而不是 。
3. 函数可以使用 `def` 或 `let` 通过添加参数列表或使用模式匹配表示法来定义。

### 类型 {#summary_types}

Lean 检查每个表达式都有一个类型。 类型，例如 、、 和 ，描述了最终可能为表达式找到的值。 与其他语言一样，Lean 中的类型可以表达由 Lean 编译器检查的程序的轻量级规范，从而无需某些类别的单元测试。 与大多数语言不同，Lean 的类型还可以表达任意数学，从而统一了编程和定理证明的世界。 虽然使用 Lean 证明定理超出了本书的范围，但 **[Theorem Proving in Lean 4](https://leanprover.github.io/theorem_proving_in_lean4/)** 包含有关此主题的更多信息。

有些表达式可以被赋予多种类型。 例如，`3` 可以是 `Int` 或`Nat` 。 在 Lean 中，这应该被理解为两个独立的表达式，一个类型为`Nat` ，另一个类型为`Int` ，它们恰好以相同的方式编写，而不是同一事物的两种不同类型。

Lean 有时能够自动确定类型，但通常需要用户提供类型。 这是因为 Lean 的类型系统非常富有表现力。 即使 Lean 可以找到一个类型，它也可能找不到所需的类型——`3` 可能旨在用作`Int` ，但如果没有进一步的约束，Lean 会给它 `Nat` 类型。 总的来说，明确编写大多数类型是一个好主意，只让 Lean 填充非常明显的类型。 这可以改善 Lean 的错误消息，并有助于使程序员的意图更清晰。

一些函数或数据类型将类型作为参数。 它们被称为**多态**。 多态性允许程序计算列表的长度，而无需关心列表中条目的类型。 因为类型在 Lean 中是一等公民，所以多态性不需要任何特殊的语法，因此类型的传递方式与其他参数一样。 在函数类型中命名参数允许后续类型引用该名称，当函数应用于参数时，通过将参数的名称替换为应用它的实际值来找到结果项的类型。

### 结构和归纳类型 {#summary_structures-inductive-types}

可以使用 `structure` 或 `inductive` 功能将全新的数据类型引入 Lean。 这些新类型不被认为等同于任何其他类型，即使它们的定义在其他方面是相同的。 数据类型具有**构造函数**，用于解释其值的构造方式，每个构造函数都接受一定数量的参数。 Lean 中的构造函数与面向对象语言中的构造函数不同：Lean 的构造函数是数据的惰性持有者，而不是初始化已分配对象的活动代码。

通常，`structure` 用于引入乘积类型（即，只有一个构造函数并接受任意数量参数的类型），而 `inductive` 用于引入和类型（即，具有许多不同构造函数的类型）。 使用 `structure` 定义的数据类型为每个字段提供一个访问器函数。 结构和归纳数据类型都可以通过模式匹配来使用，它使用用于调用所述构造函数的语法的子集来公开存储在构造函数内部的值。 模式匹配意味着知道如何创建值就意味着知道如何使用它。

### 递归 {#summary_recursion}

当被定义的名称在定义本身中使用时，定义是递归的。 因为 Lean 除了是一种编程语言之外，还是一个交互式定理证明器，所以对递归定义有一定的限制。 在 Lean 的逻辑方面，循环定义可能导致逻辑不一致。

为了确保递归定义不会破坏 Lean 的逻辑方面，Lean 必须能够证明所有递归函数都会终止，无论它们使用什么参数调用。 在实践中，这意味着要么递归调用都在输入的结构上更小的部分上执行，这确保了总是朝着基本情况取得进展，要么用户必须提供其他一些证据来证明函数总是终止。 同样，递归归纳类型不允许具有将**来自**该类型的函数作为参数的构造函数，因为这会使编码非终止函数成为可能。
