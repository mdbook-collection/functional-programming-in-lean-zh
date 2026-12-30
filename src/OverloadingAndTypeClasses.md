# 重载与类型类 {#type-classes}

在许多语言中，内置数据类型有特殊的优待。例如，在 C 和 Java 中，`+` 可以被用于 `float` 和 `int`，但不能用于其他第三方库的数字。类似地，数字字面量可以被直接用于内置类型，但是不能用于用户定义的数字类型。其他语言为运算符提供 ***重载（overloading）*** 机制，使得同一个运算符可以在新的类型有意义。在这些语言中，比如 C++ 和 C#，多种内置运算符都可以被重载，编译器使用类型检查来选择一个特定的实现。

除了数字字面量和运算符，许多语言还可以重载函数或方法。 在 C++，Java，C# 和 Kotlin 中，对于不同的数字和类型参数，一个方法可以有多种实现。 编译器使用参数的数字和它们的类型来决定使用哪个重载。

函数和运算符的重载有一个关键的受限之处：多态函数无法限定它们的类型参数为重载存在的那些类型。 例如，一个重载方法可能在字符串，字节数组和文件指针上有定义，但是没有任何方法能写第二个方法能在任意这些类型上适用。 如果想这样做的话，这第二个方法必须本身也为每一个类型都有一个原始方法的重载，最终产生许多繁琐的定义而不是一个简单的多态定义。 这种限制的另一个后果是一些运算符（例如 Java 中的等号）对 **每一个** 参数组合都要有定义，即使这样做是完全没必要的。 如果程序员没有很谨慎的话，这可能会导致程序在运行时崩溃，或者静静地计算出错误的结果。

Lean 用 ***类型类（type classes）*** 机制（源于 Haskell）来实现重载。 这使得运算符，函数和字面量重载与多态有一个很好的配合。 一个类型类描述了一族可重载的运算符。 要将这些运算符重载到新的类型上，你需要创建一个包含对新类型的每一个运算的实现方式的 **实例（instance）** 。 例如，类型类  描述了可加的类型，一个对  类型的  实例提供了  上加法的实现。

**类** 和 **实例** 这两个词可能会使面向对象程序员感到混淆，因为 Lean 中的它们与面向对象语言中的类和实例关系不大。 然而，它们有相同的基本性质：在日常语言中，“类”这个词指的是具有某些共同属性的组。 虽然面向对象编程中的类确实描述了具有共同属性的对象组，但该术语还指代描述此类对象组的特定编程语言机制。 类型类也是描述共享共同属性的类型（即某些操作的实现）的一种方式，但它们与面向对象编程中的类并没有其他共同点。

Lean 的类型类更像是 Java 或 C# 中的 **接口（interface）**。 类型类和接口都描述了在概念上有联系的运算的集合，这些运算为一个类型或一个类型集合实现。 类似地，类型类的实例也很像 Java 或 C# 中描述实现了的接口的类，而不是 Java 或 C# 中类的实例。 不像 Java 或 C# 的接口，对于一个类型，该类型的作者并不能访问的类型类也可以给这个类型实例。 从这种意义上讲，这和 Rust 的 traits 很像。

## 正数 {#positive-numbers}

在一些应用场景下，我们只需要用到正数。对于编译器和解释器来说，它们通常使用起始于1的行和列数来表示源代码位置，并且一个用于表示非空列表的数据结构永远不会出现长度为零的情况。 一种表示正数的方法与 `Nat` 非常相似，只是基础情况是 `one` 而不是`zero` ：

```lean
inductive Pos : Type where
  | one : Pos
  | succ : Pos → Pos
```

这个数据类型很好的代表了我们期望的值的集合，但是它用起来并不是很方便。比如说，无法使用数字字面量。

```lean
def seven : Pos := 7
```

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   OfNat Pos 7
> numerals are polymorphic in Lean, but the numeral `7` cannot be used in a context where the expected type is
>   Pos
> due to the absence of the instance above
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

而是必须要直接使用构造器。

```lean
def seven : Pos :=
  Pos.succ (Pos.succ (Pos.succ (Pos.succ (Pos.succ (Pos.succ Pos.one)))))
```

类似地，加法和乘法用起来也很费劲。

```lean
def fourteen : Pos := seven + seven
```

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   HAdd Pos Pos ?m.3
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

```lean
def fortyNine : Pos := seven * seven
```

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   HMul Pos Pos ?m.3
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

这些错误消息都以 `failed to synthesize` 开头。这意味着这个错误是因为使用的操作符重载还没有被实现，并且指出了应该实现的类型类。

### 类和实例 {#classes-and-instances}

一个类型类是由名称，一些参数，和一族 ***方法（Method）*** 组成。参数定义了可重载运算符的类型，而方法则是可重载运算符的名称和类型签名。这里再次出现了与面向对象语言之间的术语冲突。在面向对象编程中，一个方法本质上是一个与内存中的一个特定对象有关联的函数，并且具有访问该对象的私有状态的特权。我们通过方法与对象进行交互。在 Lean 中，“方法”这个词项指的是一个被声明为可重载的运算符，与对象、值或是私有字段并无特殊关联。

一种重载加法的方法是定义一个名为 `Plus` 的类型类，其加法方法名为`plus` 。 一旦为 `Nat` 定义了 `Plus` 的实例，就可以使用 `Plus.plus` 将两个 `Nat` 相加：

```lean
#eval Plus.plus 5 3
```

> **Output**
>
> ```text
> 8
> ```

添加更多实例可以使 `Plus.plus` 接受更多类型的参数。

在以下类型类声明中，`Plus` 是类的名称，`α : Type` 是唯一的参数，`plus : α → α → α` 是唯一的方法：

```lean
class Plus (α : Type) where
  plus : α → α → α
```

该声明表示存在一个类型类`Plus` ，它重载了关于类型 `α` 的操作。 具体到这段代码，存在一个名为 `plus` 的重载操作，它接受两个 `α` 并返回一个`α` 。

类型类是一等公民，就像类型是一等公民一样。我们其实可以说，类型类是另一种类型。 `Plus` 的类型是 `Type → Type`，因为它接受一个类型作为参数 (`α`) 并产生一个新类型，该类型描述了 `Plus` 的运算符对 `α` 的重载。

写一个实例来为特定类型重载 `plus` ：

```lean
instance : Plus Nat where
  plus := Nat.add
```

`instance` 后面的冒号表示 `Plus Nat` 确实是一个类型。 类 `Plus` 的每个方法都应使用 `:=` 赋值。 在这种情况下，只有一个方法：`plus`。

默认情况下，类型类方法定义在与类型类同名的命名空间中。 如果将该命名空间打开（使用 `open` 指令）会使该方法使用起来十分方便——这样用户就不用先输入类名了。 `open` 指令后跟的括号表示只有括号内指定的名称才可以被访问。

```lean
open Plus (plus)
```

```lean
#eval plus 5 3
```

> **Output**
>
> ```text
> 8
> ```

为 `Pos` 定义加法函数和 `Plus Pos` 的实例允许 `plus` 用于将 `Pos` 和 `Nat` 值相加：

```lean
def Pos.plus : Pos → Pos → Pos
  | Pos.one, k => Pos.succ k
  | Pos.succ n, k => Pos.succ (n.plus k)

instance : Plus Pos where
  plus := Pos.plus

def fourteen : Pos := plus seven seven
```

因为还没有 `Plus Float` 的实例，所以尝试用 `plus` 将两个浮点数相加会失败，并显示一条熟悉的消息：

```lean
#eval plus 5.2 917.25861
```

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   Plus Float
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

这些错误意味着 Lean 无法为给定的类型类找到实例。

### 重载加法 {#overloaded-addition}

Lean 的内置加法运算符是名为 `HAdd` 的类型类的语法糖，它灵活地允许加法参数具有不同的类型。 `HAdd` 是**异构加法**的缩写。 例如，可以编写一个 `HAdd` 实例，以允许将 `Nat` 添加到 `Float` 中，从而产生一个新的`Float` 。 当程序员编写 `x + y` 时，它被解释为`HAdd.hAdd x y` 。

虽然对  的完全通用性的理解依赖于 本章另一节 中讨论的功能，但有一个更简单的类型类称为 ，它不允许混合参数的类型。 Lean 库的设置使得在搜索两个参数具有相同类型的  实例时，会找到  的实例。

定义 `Add Pos` 的实例允许 `Pos` 值使用普通的加法语法：

```lean
instance : Add Pos where
  add := Pos.plus
```

```lean
def fourteen : Pos := seven + seven
```

### 转换为字符串 {#conversion-to-strings}

另一个有用的内置类称为 。  的实例提供了一种将值从给定类型转换为字符串的标准方法。 例如，当一个值出现在插值字符串中时，会使用  实例，它决定了在  描述的开头 使用的  函数将如何显示一个值。

例如，将 `Pos` 转换为 `String` 的一种方法是揭示其内部结构。 函数 `posToString` 接受一个`Bool` ，它决定是否对 `Pos.succ` 的使用进行括号括起来，在对函数的初始调用中应为`true` ，在所有递归调用中应为`false` 。

```lean
def posToString (atTop : Bool) (p : Pos) : String :=
  let paren s := if atTop then s else "(" ++ s ++ ")"
  match p with
  | Pos.one => "Pos.one"
  | Pos.succ n => paren s!"Pos.succ {posToString false n}"
```

将此函数用于 `ToString` 实例：

```lean
instance : ToString Pos where
  toString := posToString true
```

结果是信息丰富但又但可能过于冗长的输出：

```lean
#eval s!"There are {seven}"
```

> **Output**
>
> ```text
> "There are Pos.succ (Pos.succ (Pos.succ (Pos.succ (Pos.succ (Pos.succ Pos.one)))))"
> ```

另一方面，每个正数都有一个对应的`Nat` 。 将其转换为`Nat` ，然后使用 `ToString Nat` 实例（即 `ToString` 对 `Nat` 的重载）是生成更短输出的快捷方法：

```lean
def Pos.toNat : Pos → Nat
  | Pos.one => 1
  | Pos.succ n => n.toNat + 1
```

```lean
instance : ToString Pos where
  toString x := toString (x.toNat)
```

```lean
#eval s!"There are {seven}"
```

> **Output**
>
> ```text
> "There are 7"
> ```

当定义了多个实例时，最新的实例优先。 此外，如果一个类型具有 `ToString` 实例，那么它也可以用于显示 `#eval` 的结果，因此 `#eval seven` 输出 `7`。

### 重载乘法 {#overloaded-multiplication}

对于乘法，有一个名为  的类型类，它允许混合参数类型，就像  一样。 就像  被解释为  一样， 被解释为 。 对于两个相同类型参数相乘的常见情况，一个  实例就足够了。

`Mul` 的实例允许将普通乘法语法与 `Pos` 一起使用：

```lean
def Pos.mul : Pos → Pos → Pos
  | Pos.one, k => k
  | Pos.succ n, k => n.mul k + k

instance : Mul Pos where
  mul := Pos.mul
```

有了这个实例，乘法就可以正常工作了：

```lean
#eval [seven * Pos.one,
       seven * seven,
       Pos.succ Pos.one * seven]
```

> **Output**
>
> ```text
> [7, 49, 14]
> ```

### 数字字面量 {#literal-numbers}

写一串构造器来表示正数是非常不方便的。一种解决问题的方法是提供一个将 `Nat` 转换为 `Pos` 的函数。 然而，这种方法也有缺点。 首先，因为 `Pos`  不能表示 `0`，所以生成的函数要么将 `Nat` 转换为更大的数字，要么返回`Option Pos` 。 这两种方法对用户来说都不是特别方便。其次，需要显式调用函数会让使用正数的程序不如使用 `Nat` 的程序那么方便。 在精确的类型和方便的 API 之间权衡一下后，精确的类型还是没那么有用。

有三个类型类用于重载数字字面量：`Zero`，`One`，和`OfNat` 。 因为许多类型的值很自然地写作 `0` ，所以 `Zero` 类允许重写这些特定值。 它的定义如下：

```lean
class Zero (α : Type) where
  zero : α
```

因为 `0` 不是正数，所以不应该有 `Zero Pos` 的实例。

类似地，许多类型的值很自然地写作 `1` 。所以 `One` 类允许重写这些特定值：

```lean
class One (α : Type) where
  one : α
```

`One Pos` 的实例很有意义：

```lean
instance : One Pos where
  one := Pos.one
```

有了这个实例，`1` 可以用于`Pos.one` ：

```lean
#eval (1 : Pos)
```

> **Output**
>
> ```text
> 1
> ```

在 Lean 中，自然数字面量使用名为 `OfNat` 的类型类来解释：

```lean
class OfNat (α : Type) (_ : Nat) where
  ofNat : α
```

该类型类接受两个参数：`α` 是为其重载自然数的类型，未命名的 `Nat` 参数是程序中遇到的实际字面量数字。 然后，方法 `ofNat` 用作数字字面量的值。 因为该类包含 `Nat` 参数，所以可以只为那些数字有意义的值定义实例。

`OfNat` 表明类型类的参数不必是类型。 因为 Lean 中的类型是语言的一等公民，可以作为参数传递给函数，并使用 `def` 和 `abbrev` 进行定义，所以在灵活性较差的语言无法允许的位置，没有障碍阻止非类型参数。 这种灵活性允许为特定值和特定类型提供重载操作。 此外，它还允许 Lean 标准库安排在存在 `OfNat α 0` 实例时存在 `Zero α` 实例，反之亦然。 类似地，`One α` 的实例意味着 `OfNat α 1` 的实例，就像 `OfNat α 1` 的实例意味着 `One α` 的实例一样。

表示小于 4 的自然数的和类型可以定义如下：

```lean
inductive LT4 where
  | zero
  | one
  | two
  | three
```

虽然允许将**任何**字面量数字用于此类型没有意义，但小于 4 的数字显然有意义：

```lean
instance : OfNat LT4 0 where
  ofNat := LT4.zero

instance : OfNat LT4 1 where
  ofNat := LT4.one

instance : OfNat LT4 2 where
  ofNat := LT4.two

instance : OfNat LT4 3 where
  ofNat := LT4.three
```

有了这些实例，以下示例就可以工作了：

```lean
#eval (3 : LT4)
```

> **Output**
>
> ```text
> LT4.three
> ```

```lean
#eval (0 : LT4)
```

> **Output**
>
> ```text
> LT4.zero
> ```

另一方面，仍然不允许使用越界字面量：

```lean
#eval (4 : LT4)
```

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   OfNat LT4 4
> numerals are polymorphic in Lean, but the numeral `4` cannot be used in a context where the expected type is
>   LT4
> due to the absence of the instance above
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

对于`Pos` ，`OfNat` 实例应该适用于除 `Nat.zero` 之外的**任何`Nat`** 。 另一种说法是，对于所有自然数`n` ，实例应该适用于`n + 1` 。 就像 `α` 这样的名称自动成为 Lean 自己填充的函数的隐式参数一样，实例也可以接受自动隐式参数。 在这种情况下，参数 `n` 代表任何`Nat` ，并且实例是为一个比它大一的 `Nat` 定义的：

```lean
instance : OfNat Pos (n + 1) where
  ofNat :=
    let rec natPlusOne : Nat → Pos
      | 0 => Pos.one
      | k + 1 => Pos.succ (natPlusOne k)
    natPlusOne n
```

因为 `n` 代表比用户写的少一的`Nat` ，所以辅助函数 `natPlusOne` 返回一个比其参数大一的`Pos` 。 这使得可以对正数使用自然数字面量，但不能对零使用：

```lean
def eight : Pos := 8
```

```lean
def zero : Pos := 0
```

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   OfNat Pos 0
> numerals are polymorphic in Lean, but the numeral `0` cannot be used in a context where the expected type is
>   Pos
> due to the absence of the instance above
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

### 练习 {#positive-numbers-exercises}

#### 另一种表示法 {#positive-numbers-another-representation}

表示正数的另一种方法是作为某个 `Nat` 的后继。 将 `Pos` 的定义替换为一个结构，其构造函数名为`succ` ，其中包含一个`Nat` ：

```lean
structure Pos where
  succ ::
  pred : Nat
```

定义`Add` 、`Mul`、`ToString` 和 `OfNat` 的实例，以方便地使用此版本的`Pos` 。

#### 偶数 {#even-numbers-ex}

定义一个只表示偶数的数据类型。定义 、 和  的实例，以方便地使用它。  需要在 下一节 中介绍的功能。

#### HTTP 请求 {#http-request-ex}

HTTP 请求以 HTTP 方法的标识（例如 `GET` 或 `POST`）、URI 和 HTTP 版本开头。 定义一个表示 HTTP 方法的有趣子集的归纳类型，以及一个表示 HTTP 响应的结构。 响应应该有一个 `ToString` 实例，以便可以调试它们。 使用类型类将不同的 `IO` 操作与每个 HTTP 方法相关联，并编写一个测试工具作为 `IO` 操作，该操作调用每个方法并打印结果。

## 类型类与多态 {#tc-polymorphism}

编写适用于给定函数**任何**重载的函数可能很有用。 例如，`IO.println` 适用于任何具有 `ToString` 实例的类型。 这通过在所需实例周围使用方括号来表示：`IO.println` 的类型是`{α : Type} → [ToString α] → α → IO Unit` 。 该类型表示 `IO.println` 接受一个类型为 `α` 的参数，Lean 应该自动确定该参数，并且必须有一个可用于 `α` 的 `ToString` 实例。 它返回一个 `IO` 操作。

### 检查多态函数的类型 {#checking-polymorphic-types}

对接受隐式参数，或使用了类型类的函数进行类型检查时，我们需要用到一些额外的语法。简单地写

```lean
#check (IO.println)
```

会产生一个带有元变量的类型：

> **Output**
>
> ```text
> IO.println : ?m.2620 → IO Unit
> ```

这里显示出了元变量是因为即使 Lean 尽全力去寻找隐式参数，但还是没有找到足够的类型信息来做到这一点。要理解函数的签名，可以在函数名之前加上一个 at 符号 (`@`) 来抑制此功能：

```lean
#check @IO.println
```

> **Output**
>
> ```text
> @IO.println : {α : Type u_1} → [ToString α] → α → IO Unit
> ```

`Type` 后面有一个 `u_1`，这里使用了目前尚未介绍的 Lean 的特性。我们可以暂时忽略 `Type` 的这些参数。

### 定义含隐式实例的多态函数 {#defining-polymorphic-functions-with-instance-implicits}

一个对列表中所有条目求和的函数需要两个实例：`Add` 允许对条目进行加法运算，而 `0` 的 `OfNat` 实例为返回空列表提供了一个合理的值：

```lean
def List.sumOfContents [Add α] [OfNat α 0] : List α → α
  | [] => 0
  | x :: xs => x + xs.sumOfContents
```

该函数也可以使用 `Zero α` 要求而不是 `OfNat α 0` 来定义。 两者是等效的，但 `Zero α` 更易于阅读：

```lean
def List.sumOfContents [Add α] [Zero α] : List α → α
  | [] => 0
  | x :: xs => x + xs.sumOfContents
```

该函数可用于 `Nat` 列表：

```lean
def fourNats : List Nat := [1, 2, 3, 4]
```

```lean
#eval fourNats.sumOfContents
```

> **Output**
>
> ```text
> 10
> ```

但不能用于 `Pos` 数字列表：

```lean
def fourPos : List Pos := [1, 2, 3, 4]
```

```lean
#eval fourPos.sumOfContents
```

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   Zero Pos
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

Lean 标准库包含此函数，称为`List.sum` 。

方括号中所需实例的规范称为**隐式实例（Instance implicits）**。 在幕后，每个类型类都定义了一个结构，该结构具有每个重载操作的字段。实例是该结构类型的值，每个字段包含一个实现。 在调用时，Lean负责为每个隐式实例参数找到一个实例值传递。普通的隐式参数和隐式实例最重要的不同就是 Lean 寻找参数值的策略。 对于普通的隐式参数，Lean使用一种称为**归一化（unification）**的技术来找到一个唯一的能使程序通过类型检查的参数值。 这个过程只依赖于函数定义中和调用时的具体类型。对于隐式实例，Lean 会查阅内置的实例值表。

就像  的  实例将自然数  作为自动隐式参数一样，实例本身也可以接受实例隐式参数。 关于多态性的部分 介绍了一种多态点类型：

```lean
structure PPoint (α : Type) where
  x : α
  y : α
```

点的加法应该将底层的 `x` 和 `y` 字段相加。 因此，`PPoint` 的 `Add` 实例需要这些字段具有的任何类型的 `Add` 实例。 换句话说，`PPoint` 的 `Add` 实例需要 `α` 的另一个 `Add` 实例：

```lean
instance [Add α] : Add (PPoint α) where
  add p1 p2 := { x := p1.x + p2.x, y := p1.y + p2.y }
```

当 Lean 遇到两个点的加法时，它会搜索并找到此实例。然后它会进一步搜索 `Add α` 实例。

以这种方式构造的实例值是类型类的结构体类型的值。成功的递归实例搜索会产生一个结构体值，该结构体值引用另一个结构体值。 `Add (PPoint Nat)` 的实例包含对找到的 `Add Nat` 实例的引用。

这种递归搜索过程意味着类型类比普通的重载函数提供了更强大的功能。 多态实例库是一组代码构建块，编译器将根据所需的类型自行组装。 接受实例参数的多态函数是对类型类机制的潜在请求，以在幕后组装辅助函数。 API 的客户端无需手动将所有必要的部件连接在一起。

### 方法和隐式参数 {#method-implicit-params}

`OfNat.ofNat` 的类型可能令人惊讶。 它是`: {α : Type} → (n : Nat) → [OfNat α n] → α` ，其中 `Nat` 参数 `n` 作为显式函数参数出现。 然而，在方法的声明中，`ofNat` 的类型仅为`α` 。 这种看似的差异是因为声明一个类型类实际上会产生以下结果：

- 声明一个包含了每个重载操作的实现的结构体类型
- 声明一个与类同名的命名空间
- 对于每个方法，会在类的命名空间中声明一个函数，该函数从实例中获取其实现。

这类似于声明新结构也声明访问器函数的方式。主要区别在于结构的访问器函数将结构值作为显式参数，而类型类方法将实例值作为隐式实例，由 Lean 自动查找。

为了让 Lean 找到一个实例，它的参数必须是可用的。这意味着类型类的每个参数都必须是出现在实例之前的方法的参数。 当这些参数是隐式的时最方便，因为 Lean 会完成发现它们的值的工作。 例如，`Add.add` 的类型为`{α : Type} → [Add α] → α → α → α` 。 在这种情况下，类型参数 `α` 可以是隐式的，因为 `Add.add` 的参数提供了有关用户预期类型的信息。 然后可以使用此类型来搜索 `Add` 实例。

然而，在 `OfNat.ofNat` 的情况下，要解码的特定 `Nat` 字面量不作为任何其他参数类型的一部分出现。 这意味着 Lean 在尝试找出隐式参数 `n` 时将没有任何信息可供使用。结果将是一个非常不方便的 API。 因此，在这些情况下，Lean 选择为类方法提供一个显式参数。

### 练习 {#type-class-polymorphism-exercises}

#### 偶数字面量 {#even-numbers-literals-ex}

为 上一节练习 中的偶数数据类型编写一个使用递归实例搜索的  实例。

#### 递归实例搜索深度 {#recursive-instance-search-depth-ex}

Lean 编译器尝试进行递归实例搜素的次数是有限的。这限制了前面的练习中定义的偶数字面量的尺寸。通过实验确定这个上限是多少。

## 控制实例搜索 {#out-params}

要方便地相加两个 `Pos` 类型，并产生另一个`Pos` ，一个 `Add` 类的的实例就足够了。但是，在许多情况下，参数可能有不同的类型，重载一个灵活的 **异质** 运算符是更为有用的。例如，让 `Nat` 和`Pos` ，或 `Pos` 和 `Nat` 相加总会是一个`Pos` ：

```lean
def addNatPos : Nat → Pos → Pos
  | 0, p => p
  | n + 1, p => Pos.succ (addNatPos n p)

def addPosNat : Pos → Nat → Pos
  | p, 0 => p
  | p, n + 1 => Pos.succ (addPosNat p n)
```

这些函数允许自然数与正数相加，但它们不能与 `Add` 类型类一起使用，该类型类要求 `add` 的两个参数具有相同的类型。

### 异质重载 {#heterogeneous-operators}

如 重载加法 一节所述，Lean 提供了一个名为  的类型类来重载异质加法。  类接受三个类型参数：两个参数类型和返回类型。  和  的实例允许使用普通的加法表示法来混合类型：

```lean
instance : HAdd Nat Pos Pos where
  hAdd := addNatPos

instance : HAdd Pos Nat Pos where
  hAdd := addPosNat
```

有了上面两个实例，就有了下面的例子：

```lean
#eval (3 : Pos) + (5 : Nat)
```

> **Output**
>
> ```text
> 8
> ```

```lean
#eval (3 : Nat) + (5 : Pos)
```

> **Output**
>
> ```text
> 8
> ```

`HAdd` 类型类的定义与以下 `HPlus` 的定义及其相应实例非常相似：

```lean
class HPlus (α : Type) (β : Type) (γ : Type) where
  hPlus : α → β → γ
```

```lean
instance : HPlus Nat Pos Pos where
  hPlus := addNatPos

instance : HPlus Pos Nat Pos where
  hPlus := addPosNat
```

然而，`HPlus` 的实例远不如 `HAdd` 的实例有用。 当尝试将这些实例与 `#eval` 一起使用时，会发生错误：

```lean
#eval toString (HPlus.hPlus (3 : Pos) (5 : Nat))
```

> **Lean Error**
>
> ```text
> typeclass instance problem is stuck
>   HPlus Pos Nat ?m.6
>
> Note: Lean will not try to resolve this typeclass instance problem because the third type argument to `HPlus` is a metavariable. This argument must be fully determined before Lean will try to resolve the typeclass.
>
> Hint: Adding type annotations and supplying implicit arguments to functions can give Lean more information for typeclass resolution. For example, if you have a variable `x` that you intend to be a `Nat`, but Lean reports it as having an unresolved type like `?m`, replacing `x` with `(x : Nat)` can get typeclass resolution un-stuck.
> ```

发生这种情况是因为类型中存在元变量，而 Lean 无法解决它。

如 多态性的初步描述 中所述，元变量表示程序中无法推断的未知部分。 当一个表达式被写在 `#eval` 之后时，Lean 会尝试自动确定其类型。在这种情况下，它无法做到自动确定类型。 因为  的第三个类型参数是未知的，所以 Lean 无法执行类型类实例搜索，但实例搜索是 Lean 确定表达式类型的唯一方法。 也就是说，只有当表达式应具有类型  时， 实例才能应用，但程序中除了实例本身之外没有任何东西表明它应具有此类型。

解决该问题的一种方法是通过向整个表达式添加类型注释来确保所有三种类型都可用：

```lean
#eval (HPlus.hPlus (3 : Pos) (5 : Nat) : Pos)
```

> **Output**
>
> ```text
> 8
> ```

然而，对于正数库的用户来说，这个解决方案不是很方便。

### 输出参数 {#output-parameters}

这个问题也可以通过将 `γ` 声明为**输出参数**来解决。 多数类型类参数是作为搜索算法的输入：它们被用于选取一个实例。 例如，在 `OfNat` 实例中，类型和自然数都用于选择自然数字面量的特定解释。 然而，在一些情况下，在尽管有些类型参数仍然处于未知状态时就开始进行搜索是更方便的。这样就能使用在搜索中发现的实例来决定元变量的值。 在开始搜索实例时不需要用到的参数就是这个过程的结果，该参数使用 `outParam` 修饰符声明：

```lean
class HPlus (α : Type) (β : Type) (γ : outParam Type) where
  hPlus : α → β → γ
```

有了这个输出参数，类型类实例搜索就能够在不预先知道 `γ` 的情况下选择一个实例。例如：

```lean
#eval HPlus.hPlus (3 : Pos) (5 : Nat)
```

> **Output**
>
> ```text
> 8
> ```

认为输出参数相当于是定义某种函数在思考时可能会有帮助。任意给定的，类型类的实例都有一个或更多输出参数提供给 Lean。 这能指导 Lean 通过输入（的类型参数）来确定输出（的类型）。一个可能是递归的实例搜索过程，最终会比简单的重载更为强大。 输出参数能够决定程序中的其他类型，实例搜索能够将一族附属实例组合成具有这种类型的程序。

### 默认实例 {#default-instances}

确定一个参数是否是一个输入或输出参数控制了 Lean 会在何时启动类型类搜索。具体而言，直到所有输入都变为已知，类型类搜索才会开始。然而，在一些情况下，输出参数是不足的。此时，即使一些输入参数仍然处于未知状态，实例搜索也应该开始。这有点像是 Python 或 Kotlin 中可选函数参数的默认值，但在这里是默认**类型**。

**默认实例** 是当 **并不是全部输入均为已知时** 可用的实例。当一个默认实例能被使用时，它就将会被使用。这能帮助程序成功通过类型检查，而不是因为关于未知类型和元变量的错误而失败。但另一方面，默认类型会让实例选取变得不那么可预测。具体而言，如果一个不合适的实例被选取了，那么表达式将可能具有和预期不同的类型。这会导致令人困惑的类型错误发生在程序中。明智地选择要使用默认实例的地方！

默认实例可以发挥作用的一个例子是，可以从 `Add` 实例派生出的 `HPlus` 实例。 换句话说，普通加法是异质加法的一种特殊情况，其中所有三种类型恰好相同。 这可以使用以下实例来实现：

```lean
instance [Add α] : HPlus α α α where
  hPlus := Add.add
```

有了这个实例，`hPlus` 就可以用于任何可加类型，比如`Nat` ：

```lean
#eval HPlus.hPlus (3 : Nat) (5 : Nat)
```

> **Output**
>
> ```text
> 8
> ```

然而，这个实例只会在两个参数的类型都已知的情况下使用。 例如，

```lean
#check HPlus.hPlus (5 : Nat) (3 : Nat)
```

产生类型

> **Output**
>
> ```text
> HPlus.hPlus 5 3 : Nat
> ```

正如预期的那样，但是

```lean
#check HPlus.hPlus (5 : Nat)
```

产生一个包含两个元变量的类型，一个用于剩余参数，一个用于返回类型：

> **Output**
>
> ```text
> HPlus.hPlus 5 : ?m.15752 → ?m.15754
> ```

在绝大多数情况下，当有人为加法提供一个参数时，另一个参数将具有相同的类型。 要将此实例设为默认实例，请应用 `default_instance` 属性：

```lean
@[default_instance]
instance [Add α] : HPlus α α α where
  hPlus := Add.add
```

有了这个默认实例，这个例子就有了一个更有用的类型：

```lean
#check HPlus.hPlus (5 : Nat)
```

结果为：

> **Output**
>
> ```text
> HPlus.hPlus 5 : Nat → Nat
> ```

每个存在于可重载异质和同构版本中的运算符都遵循默认实例的模式，该模式允许在需要异质的上下文中使用同构版本。 中缀运算符被替换为对异质版本的调用，并在可能的情况下选择同构默认实例。

同样，简单地写 `5` 会得到一个`Nat` ，而不是一个带有元变量的类型，该元变量正在等待更多信息以选择 `OfNat` 实例。 这是因为 `Nat` 的 `OfNat` 实例是默认实例。

默认实例也可以被分配**优先级**，这会影响在多个实例可能适用的情况下选择哪个实例。 有关默认实例优先级的更多信息，请参阅 Lean 手册。

### 练习 {#out-params-exercises}

定义一个 `HMul (PPoint α) α (PPoint α)` 的实例，该实例将两个投影都乘以标量。 它应该适用于任何存在 `Mul α` 实例的类型`α` 。 例如，

```lean
#eval {x := 2.5, y := 3.7 : PPoint Float} * 2.0
```

应该产生

> **Output**
>
> ```text
> { x := 5.000000, y := 7.400000 }
> ```

## 数组和索引 {#indexing}

命题，证明与索引一节 描述了如何使用索引表示法按位置查找列表中的条目。 此语法也由类型类管理，并且可以用于各种不同的类型。

### 数组 {#array-indexing}

例如，对于大多数用途，Lean 数组比链表效率高得多。 在 Lean 中，类型  是一个动态大小的数组，用于保存类型为  的值，非常类似于 Java `ArrayList`、C++ `std::vector` 或 Rust `Vec`。 不像是  在每次使用  构造器时都会有一个指针指向每个节点，数组占用连续的内存区域，这对于处理器缓存要好得多。 此外，在数组中查找值需要常量时间，而在链表中查找则需要与所访问索引成比例的时间。

在像 Lean 这样的纯函数式语言中，在数据结构中改变某位置上的数据的值是不可能的。相反，Lean 会制作一个副本，该副本具有所需的修改。 当使用一个数组时，Lean 编译器和运行时包含了一个优化：当该数组只被引用了一次时，会在幕后将制作副本优化为原地操作。

数组的写法与列表类似，但以 `#` 开头：

```lean
def northernTrees : Array String :=
  #["sloe", "birch", "elm", "oak"]
```

可以使用 `Array.size` 计数数组中的值。 例如，`northernTrees.size` 为 `4`。 对于小于数组大小的索引，可以使用索引表示法来查找相应的值，就像列表一样。 也就是说，`northernTrees[2]` 为`"elm"` 。 同样，编译器需要一个索引值未越界的证明。尝试去查找越界的值会导致编译时错误，就和列表一样。 例如，`northernTrees[8]` 会导致：

> **Lean Error**
>
> ```text
> failed to prove index is valid, possible solutions:
>   - Use `have`-expressions to prove the index is valid
>   - Use `a[i]!` notation instead, runtime check is performed, and 'Panic' error message is produced if index is not valid
>   - Use `a[i]?` notation instead, result is an `Option` type
>   - Use `a[i]'h` notation instead, where `h` is a proof that index is valid
> ⊢ 8 < northernTrees.size
> ```

### 非空列表 {#non-empty-list-indexing}

一个表示非空列表的数据类型可以被定义为一个结构，这个结构有一个列表头字段，和一个尾字段。尾字段是一个常规的，可能为空的列表。

```lean
structure NonEmptyList (α : Type) : Type where
  head : α
  tail : List α
```

例如，非空列表`idahoSpiders` （其中包含一些原产于美国爱达荷州的蜘蛛物种）由 `"Banded Garden Spider"` 和其他四种蜘蛛组成，总共五种蜘蛛：

```lean
def idahoSpiders : NonEmptyList String := {
  head := "Banded Garden Spider",
  tail := [
    "Long-legged Sac Spider",
    "Wolf Spider",
    "Hobo Spider",
    "Cat-faced Spider"
  ]
}
```

使用递归函数在此列表中查找特定索引处的值应考虑三种可能性：

1. 索引为 `0`，在这种情况下应返回列表的头部。
2. 索引为  且尾部为空，在这种情况下索引越界。
3. 索引为  且尾部不为空，在这种情况下可以对尾部和  递归调用该函数。

例如，一个返回 `Option` 的查找函数可以写成如下：

```lean
def NonEmptyList.get? : NonEmptyList α → Nat → Option α
  | xs, 0 => some xs.head
  | {head := _, tail := []}, _ + 1 => none
  | {head := _, tail := h :: t}, n + 1 => get? {head := h, tail := t} n
```

模式匹配中的每种情况都对应于上述可能性之一。 对 `get?` 的递归调用不需要 `NonEmptyList` 命名空间限定符，因为定义的正文隐式地位于定义的命名空间。 编写此函数的另一种方法是在索引大于零时使用列表查找`xs.tail[n]?` ：

```lean
def NonEmptyList.get? : NonEmptyList α → Nat → Option α
  | xs, 0 => some xs.head
  | xs, n + 1 => xs.tail[n]?
```

如果列表包含一个条目，则只有 `0` 是有效索引。 如果它包含两个条目，则 `0` 和 `1` 都是有效索引。 如果它包含三个条目，则 `0`、`1` 和 `2` 都是有效索引。 换句话说，非空列表的有效索引是严格小于列表长度的自然数，即小于或等于尾部长度。

“索引值没有出界”意味着什么的这个定义，应该被写成一个 `abbrev`。因为这个可以用来证明索引值未越界的策略（tactics）要在不知道 `NonEmptyList.inBounds` 这个方法的情况下解决数字之间的不等关系。(此处原文表意不明，按原文字面意思译出。原文大致意思应为 abbrev 比 def 对 tactic 的适应性更好)

```lean
abbrev NonEmptyList.inBounds (xs : NonEmptyList α) (i : Nat) : Prop :=
  i ≤ xs.tail.length
```

此函数返回一个可能为真或为假的命题。 例如，`2` 对于 `idahoSpiders` 未越界，而 `5` 越界了：

```lean
theorem atLeastThreeSpiders : idahoSpiders.inBounds 2 := by decide

theorem notSixSpiders : ¬idahoSpiders.inBounds 5 := by decide
```

逻辑非运算符的优先级非常低，这意味着 `¬idahoSpiders.inBounds 5` 等价于`¬(idahoSpiders.inBounds 5)` 。

这个事实可以用来编写一个查找函数，该函数需要索引有效的证据，因此不必返回`Option` ，方法是委托给在编译时检查证据的列表版本：

```lean
def NonEmptyList.get (xs : NonEmptyList α)
    (i : Nat) (ok : xs.inBounds i) : α :=
  match i with
  | 0 => xs.head
  | n + 1 => xs.tail[n]
```

当然，将这个函数写成直接用证据的形式也是可能的。但这需要会玩证明和命题的一些技术，这些内容会在本书后续内容中提到。

### 重载索引 {#overloading-indexing}

集合类型的索引表示法可以通过定义  类型类的实例来重载。 为了灵活性， 有四个参数：

- 集合的类型
- 索引的类型
- 集合中元素的类型
- 一个函数，用于确定什么是索引在边界内的证据

元素类型和证据函数都是输出参数。 `GetElem` 有一个方法，`getElem`，它接受一个集合值、一个索引值和索引在边界内的证据，并返回一个元素：

```lean
class GetElem
    (coll : Type)
    (idx : Type)
    (item : outParam Type)
    (inBounds : outParam (coll → idx → Prop)) where
  getElem : (c : coll) → (i : idx) → inBounds c i → item
```

在  的情况下，这些参数是：

- 集合是
- 索引的类型为
- 元素的类型为
- 索引如果小于等于列表尾那么就没有越界

实际上，`GetElem` 实例可以直接使用 `NonEmptyList.get` ：

```lean
instance : GetElem (NonEmptyList α) Nat α NonEmptyList.inBounds where
  getElem := NonEmptyList.get
```

有了这个实例，`NonEmptyList` 的使用就和 `List` 一样方便了。 计算 `idahoSpiders.head` 会得到`"Banded Garden Spider"` ，而 `idahoSpiders[9]` 会导致编译时错误：

> **Lean Error**
>
> ```text
> failed to prove index is valid, possible solutions:
>   - Use `have`-expressions to prove the index is valid
>   - Use `a[i]!` notation instead, runtime check is performed, and 'Panic' error message is produced if index is not valid
>   - Use `a[i]?` notation instead, result is an `Option` type
>   - Use `a[i]'h` notation instead, where `h` is a proof that index is valid
> ⊢ idahoSpiders.inBounds 9
> ```

因为集合类型和索引类型都是 `GetElem` 类型类的输入参数，所以新类型可以用于索引到现有集合中。 正数类型 `Pos` 是一个完全合理的 `List` 索引，但需要注意的是它不能指向第一个条目。 `GetElem` 的以下实例允许像使用 `Nat` 一样方便地使用 `Pos` 来查找列表条目：

```lean
instance : GetElem (List α) Pos α
    (fun list n => list.length > n.toNat) where
  getElem (xs : List α) (i : Pos) ok := xs[i.toNat]
```

索引对于非数字索引也可能很有意义。 例如，`Bool` 可用于在点的字段之间进行选择，其中 `false` 对应于`x` ，`true` 对应于`y` ：

```lean
instance : GetElem (PPoint α) Bool α (fun _ _ => True) where
  getElem (p : PPoint α) (i : Bool) _ :=
    if not i then p.x else p.y
```

在这种情况下，两个布尔值都是有效索引。 因为每个可能的 `Bool` 都在边界内，所以证据就是真命题`True` 。

## 标准类 {#standard-classes}

本节介绍在 Lean 中可以使用类型类重载的各种运算符和函数。每个运算符或函数都对应一个类型类的方法。 与 C++ 不同，Lean 中的中缀运算符被定义为命名函数的缩写；这意味着为新类型重载它们不是使用运算符本身，而是使用底层名称（例如`HAdd.hAdd` ）。

### 算术 {#arithmetic-classes}

多数算术运算符都是可以进行异质运算的。这意味着参数可能有不同的类型，并且输出参数决定了结果表达式的类型。 对于每个异质运算符，都有一个同质运算符与其对应。可以通过删除字母 `h` 来找到，比如  变为 。 下面的算术运算符都可以被重载：

| 表达式 | 脱糖后 | 类名 |
| --- | --- | --- |
| `x + y` | `HAdd.hAdd x y` | `HAdd` |
| `x - y` | `HSub.hSub x y` | `HSub` |
| `x * y` | `HMul.hMul x y` | `HMul` |
| `x / y` | `HDiv.hDiv x y` | `HDiv` |
| `x % y` | `HMod.hMod x y` | `HMod` |
| `x ^ y` | `HPow.hPow x y` | `HPow` |
| `- x` | `Neg.neg x` | `Neg` |

### 位运算符 {#bitwise-classes}

Lean 包含许多使用类型类重载的标准位运算符。 对于固定宽度的类型，例如`UInt8` 、`UInt16`、`UInt32`、`UInt64` 和`USize` ，都有实例。 后者是当前平台上的字长，通常为 32 或 64 位。 以下位运算符被重载：

| 表达式 | 脱糖后 | 类名 |
| --- | --- | --- |
| `x &&& y` | `HAnd.hAnd x y` | `HAnd` |
| `x \|\|\| y` | `HOr.hOr x y` | `HOr` |
| `x ^^^ y` | `HXor.hXor x y` | `HXor` |
| `~~~x` | `Complement.complement x` | `Complement` |
| `x >>> y` | `HShiftRight.hShiftRight x y` | `HShiftRight` |
| `x <<< y` | `HShiftLeft.hShiftLeft x y` | `HShiftLeft` |

因为名称 `And` 和 `Or` 已被用作逻辑连接词的名称，所以 `HAnd` 和 `HOr` 的同质版本称为 `AndOp` 和`OrOp` ，而不是 `And` 和`Or` 。

### 等价性与有序性 {#equality-and-ordering}

测试两个值的等价性通常使用  类，它是 Boolean equality（布尔等价）的缩写。 由于 Lean 用作定理证明器，因此 Lean 中实际上有两种等价运算符：

- ***布尔等价*** 和你能在其他编程语言中看到的等价是一样的。它是一个接受两个值并返回一个  的函数。布尔等价用两个等号书写，就像在 Python 和 C# 中一样。因为 Lean 是一种纯函数式语言，指针并不能被直接看到，所以地址和值等价并没有符号上的区别。
- ***命题等价*** 是两个事物等价的数学陈述。命题等价不是一个函数；相反，它是一个承认证明的数学陈述。它用一个等号书写。命题等价的陈述就像一个对这种等价性的证据进行分类的类型。

这两种等价都很重要，它们有不同的用处。布尔等价在程序中很有用，有时我们需要考察两个值是否是等价的。 例如，`"Octopus" ==  "Cuttlefish"` 的结果为`false` ，而 `"Octopodes" ==  "Octo".append "podes"` 的结果为`true` 。 某些值，例如函数，无法检查其等价性。例如，`(fun (x : Nat) => 1 + x) == (Nat.succ ·)` 会产生错误：

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   BEq (Nat → Nat)
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

正如该消息所示，`==` 是使用类型类重载的。 表达式 `x == y` 实际上是 `BEq.beq x y` 的简写。

命题等价性是一个数学陈述，而不是程序的调用。 因为命题就像描述某个陈述的证据的类型，所以命题等价性与像 `String` 和 `Nat → List Int` 这样的类型比与布尔等价性有更多的共同点。 这意味着它不能自动检查。然而，只要两个表达式具有相同的类型，就可以在 Lean 中陈述它们的等价性。 陈述 `(fun (x : Nat) => 1 + x) = (Nat.succ ·)` 是一个完全合理的陈述。 从数学的角度来看，如果两个函数将等价的输入映射到等价的输出，那么它们就是等价的，所以这个陈述甚至是正确的，尽管它需要一行证明。

一般来说，当使用 Lean 作为编程语言时，最好坚持使用布尔函数而不是命题。 然而，正如 `Bool` 的构造函数的名称 `true` 和 `false` 所暗示的那样，这种差异有时会变得模糊。 有些命题是**可判定的**，这意味着它们可以像布尔函数一样被检查。 检查命题是真还是假的函数称为**判定过程**，它返回命题真假的**证据**。 可判定命题的一些例子包括自然数的相等和不相等、字符串的相等，以及本身可判定的命题的“与”和“或”。

在 Lean 中，`if` 与可判定命题一起工作。 例如，`2 < 4` 是一个命题：

```lean
#check 2 < 4
```

> **Output**
>
> ```text
> 2 < 4 : Prop
> ```

尽管如此，将其写成 `if` 中的条件是完全可以接受的。 例如，`if 2 < 4 then 1 else 2` 的类型为`Nat` ，计算结果为 `1`。

并非所有命题都是可判定的。如果它们是，那么计算机只需运行判定过程就可以证明任何真实的命题，数学家就会失业。 更具体地说，可判定命题具有 `Decidable` 类型类的实例，该实例包含判定过程。 试图将不可判定的命题当作 `Bool` 来使用会导致找不到 `Decidable` 实例。 例如，`if (fun (x : Nat) => 1 + x) = (Nat.succ ·) then "yes" else "no"` 会导致：

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   Decidable ((fun x => 1 + x) = fun x => x.succ)
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

以下通常是可判定的命题，使用类型类进行重载：

| 表达式 | 脱糖后 | 类名 |
| --- | --- | --- |
| `x < y` | `LT.lt x y` | `LT` |
| `x ≤ y` | `LE.le x y` | `LE` |
| `x > y` | `LT.lt y x` | `LT` |
| `x ≥ y` | `LE.le y x` | `LE` |

因为尚未演示如何定义新命题，所以可能很难定义 `LT` 和 `LE` 的全新实例。 但是，它们可以根据现有实例来定义。 `Pos` 的 `LT` 和 `LE` 实例可以使用 `Nat` 的现有实例：

```lean
instance : LT Pos where
  lt x y := LT.lt x.toNat y.toNat
```

```lean
instance : LE Pos where
  le x y := LE.le x.toNat y.toNat
```

这些命题默认情况下是不可判定的，因为 Lean 在合成实例时不会展开命题的定义。 这可以使用  运算符来弥合，该运算符在存在时为给定类查找实例：

```lean
instance {x : Pos} {y : Pos} : Decidable (x < y) :=
  (inferInstance : Decidable (x.toNat < y.toNat))

instance {x : Pos} {y : Pos} : Decidable (x ≤ y) :=
  (inferInstance : Decidable (x.toNat ≤ y.toNat))
```

类型检查器确认命题的定义匹配。 混淆它们会导致错误：

```lean
instance {x : Pos} {y : Pos} : Decidable (x ≤ y) :=
  (inferInstance : Decidable (x.toNat < y.toNat))
```

> **Lean Error**
>
> ```text
> Type mismatch
>   inferInstance
> has type
>   Decidable (x.toNat < y.toNat)
> but is expected to have type
>   Decidable (x ≤ y)
> ```

使用 `<`、`==` 和 `>` 比较值可能效率低下。 首先检查一个值是否小于另一个值，然后检查它们是否相等，可能需要对大型数据结构进行两次遍历。 为了解决这个问题，Java 和 C# 分别有标准的 `compareTo` 和 `CompareTo` 方法，可以由类重写以同时实现所有三个操作。 如果接收者小于参数，这些方法返回一个负整数；如果它们相等，则返回零；如果接收者大于参数，则返回一个正整数。 Lean 没有重载整数的含义，而是有一个内置的归纳类型来描述这三种可能性：

```lean
inductive Ordering where
  | lt
  | eq
  | gt
```

`Ord` 类型类可以被重载以产生这些比较。对于`Pos` ，一个实现可以是：

```lean
def Pos.comp : Pos → Pos → Ordering
  | Pos.one, Pos.one => Ordering.eq
  | Pos.one, Pos.succ _ => Ordering.lt
  | Pos.succ _, Pos.one => Ordering.gt
  | Pos.succ n, Pos.succ k => comp n k

instance : Ord Pos where
  compare := Pos.comp
```

在 Java 中使用 `compareTo` 的情形，在 Lean 中使用 `Ord.compare`  就对了。

### 哈希 {#hashing}

Java 和 C# 分别有 `hashCode` 和 `GetHashCode` 方法，用于计算值的哈希值，以便在哈希表等数据结构中使用。 Lean 的等价物是一个名为 `Hashable` 的类型类：

```lean
class Hashable (α : Type) where
  hash : α → UInt64
```

如果根据其类型的 `BEq` 实例认为两个值相等，那么它们应该具有相同的哈希值。 换句话说，如果`x == y` ，那么`hash x == hash y` 。 如果`x ≠ y` ，那么 `hash x` 不一定与 `hash y` 不同（毕竟，`Nat` 值的数量比 `UInt64` 但是如果不一样的值有不一样的哈希值的话，那么建立在其上的数据结构会有更好的表现。这与 Java 和 C# 中对哈希的要求是一致的。

标准库包含一个类型为 `UInt64 → UInt64 → UInt64` 的函数`mixHash` ，可用于组合构造函数不同字段的哈希值。 可以通过为每个构造函数分配一个唯一的数字，然后将该数字与每个字段的哈希值混合来为归纳数据类型编写一个合理的哈希函数。 例如，可以为 `Pos` 编写一个 `Hashable` 实例：

```lean
def hashPos : Pos → UInt64
  | Pos.one => 0
  | Pos.succ n => mixHash 1 (hashPos n)

instance : Hashable Pos where
  hash := hashPos
```

多态类型的 `Hashable` 实例可以使用递归实例搜索。

只有当 `α` 可以被哈希时，才能对 `NonEmptyList α` 进行哈希：

```lean
instance [Hashable α] : Hashable (NonEmptyList α) where
  hash xs := mixHash (hash xs.head) (hash xs.tail)
```

二叉树在 `BEq` 和 `Hashable` 的实现中都使用了递归和递归实例搜索：

```lean
inductive BinTree (α : Type) where
  | leaf : BinTree α
  | branch : BinTree α → α → BinTree α → BinTree α

def eqBinTree [BEq α] : BinTree α → BinTree α → Bool
  | BinTree.leaf, BinTree.leaf =>
    true
  | BinTree.branch l x r, BinTree.branch l2 x2 r2 =>
    x == x2 && eqBinTree l l2 && eqBinTree r r2
  | _, _ =>
    false

instance [BEq α] : BEq (BinTree α) where
  beq := eqBinTree

def hashBinTree [Hashable α] : BinTree α → UInt64
  | BinTree.leaf =>
    0
  | BinTree.branch left x right =>
    mixHash 1
      (mixHash (hashBinTree left)
        (mixHash (hash x)
          (hashBinTree right)))

instance [Hashable α] : Hashable (BinTree α) where
  hash := hashBinTree
```

### 派生标准类 {#deriving-standard-classes}

像  和  这样的类的实例通常很难手动实现。 Lean 包含一个称为**实例派生**的功能，它允许编译器自动构造许多类型类的行为良好的实例。 实际上，在 多态性的第一部分 中  的定义中的  短语就是实例派生的一个例子。

派生实例的方法有两种。第一种在定义一个结构体或归纳类型时使用。 在这种情况下，在类型声明的末尾添加 `deriving`，后跟应为其派生实例的类的名称。 对于已经定义的类型，可以使用独立的 `deriving` 命令。 事后为类型 `T` 派生 `C1, C2, ...` 的实例，请编写 `deriving instance` `C1, C2, ...` `for` ` T`。

可以使用非常少的代码为 `Pos` 和 `NonEmptyList` 派生 `BEq` 和 `Hashable` 实例：

```lean
deriving instance BEq, Hashable for Pos
deriving instance BEq, Hashable for NonEmptyList
```

至少可以为以下类派生实例：

- `Inhabited`
- `BEq`
- `Repr`
- `Hashable`
- `Ord`

然而，在某些情况下，派生的 `Ord` 实例可能无法精确地产生应用程序中所需的排序。 在这种情况下，可以手动编写 `Ord` 实例。你如果对自己的 Lean 水平足够有自信的话，你也可以自己添加可以派生实例的类型类。

实例派生除了在开发效率和代码可读性上有很大的优势外，它也使得代码更易于维护，因为实例会随着类型定义的变化而更新。 对数据类型的一系列更新更易于阅读，因为不需要一行又一行地对相等性测试和哈希计算进行公式化的修改。

### Appending {#append-class}

许多数据类型都有某种连接运算符。 在 Lean 中，连接两个值是使用类型类 `HAppend` 重载的，它是一种类似于用于算术运算的异质操作：

```lean
class HAppend (α : Type) (β : Type) (γ : outParam Type) where
  hAppend : α → β → γ
```

语法 `xs ++ ys` 脱糖为`HAppend.hAppend xs ys` 。 对于同质情况，实现 `Append` 的实例就足够了，它遵循通常的模式：

```lean
instance : Append (NonEmptyList α) where
  append xs ys :=
    { head := xs.head, tail := xs.tail ++ ys.head :: ys.tail }
```

定义上述实例后，

```lean
#eval idahoSpiders ++ idahoSpiders
```

具有以下输出：

> **Output**
>
> ```text
> { head := "Banded Garden Spider",
>   tail := ["Long-legged Sac Spider",
>            "Wolf Spider",
>            "Hobo Spider",
>            "Cat-faced Spider",
>            "Banded Garden Spider",
>            "Long-legged Sac Spider",
>            "Wolf Spider",
>            "Hobo Spider",
>            "Cat-faced Spider"] }
> ```

同样，`HAppend` 的定义允许将非空列表连接到普通列表：

```lean
instance : HAppend (NonEmptyList α) (List α) (NonEmptyList α) where
  hAppend xs ys :=
    { head := xs.head, tail := xs.tail ++ ys }
```

有了这个实例，

```lean
#eval idahoSpiders ++ ["Trapdoor Spider"]
```

结果为

> **Output**
>
> ```text
> { head := "Banded Garden Spider",
>   tail := ["Long-legged Sac Spider", "Wolf Spider", "Hobo Spider", "Cat-faced Spider", "Trapdoor Spider"] }
> ```

### 函子 {#Functor}

如果一个多态类型重载了一个名为  的函数，该函数通过一个函数映射其中包含的每个元素，那么它就是一个 ***函子***。 虽然大多数语言都使用这个术语，但 C# 中与  等效的函数称为 `System.Linq.Enumerable.Select`。 例如，用一个函数对一个列表进行映射会产生一个新的列表，列表中的每个元素都是函数应用在原列表中元素的结果。 用函数  映射  会使  保持不变，并将  替换为 。

以下是一些函子以及它们的  实例如何重载  的示例：

-  结果为 `[6, 7, 8]`
-  结果为
-  结果为 `[[3, 2, 1], [6, 5, 4]]`。

 很常用，但名字有点长，所以 Lean 还提供了一个用于映射函数的中缀运算符，即 `<$>`。 前面的示例可以重写如下：

- `(· + 5) <$> [1, 2, 3]` 结果为 `[6, 7, 8]`
-  结果为
-  结果为 `[[3, 2, 1], [6, 5, 4]]`。

`NonEmptyList` 的 `Functor` 实例需要指定 `map` 函数。

```lean
instance : Functor NonEmptyList where
  map f xs := { head := f xs.head, tail := f <$> xs.tail }
```

在这里，`map` 使用 `List` 的 `Functor` 实例将函数映射到尾部。 此实例是为 `NonEmptyList` 定义的，而不是为 `NonEmptyList α` 定义的，因为参数类型 `α` 在解析类型类中不起作用。 无论条目的类型是什么，都可以用函数来映射 `NonEmptyList` 。 如果 `α` 是该类的参数，那么就可以创建仅适用于 `NonEmptyList Nat` 的 `Functor` 版本，但作为函子的一部分是 `map` 适用于任何条目类型。

以下是 `PPoint` 的 `Functor` 实例：

```lean
instance : Functor PPoint where
  map f p := { x := f p.x, y := f p.y }
```

在这种情况下，`f` 已应用于 `x` 和`y` 。

即使函子中包含的类型本身也是一个函子，映射一个函数也只下降一层。 也就是说，当在 `NonEmptyList (PPoint Nat)` 上使用 `map` 时，被映射的函数应将 `PPoint Nat` 作为其参数，而不是`Nat` 。

`Functor` 类的定义使用了另一个尚未讨论的语言特性：默认方法定义。 通常，一个类会指定一些有意义的可重载操作的最小集合，然后使用带有实例隐式参数的多态函数，这些函数建立在重载操作之上，以提供更大的功能库。 例如，函数 `concat` 可以连接任何其条目可连接的非空列表：

```lean
def concat [Append α] (xs : NonEmptyList α) : α :=
  let rec catList (start : α) : List α → α
    | [] => start
    | (z :: zs) => catList (start ++ z) zs
  catList xs.head xs.tail
```

然而，对于某些类，有些操作可以通过了解数据类型的内部结构来更有效地实现。

在这些情况下，可以提供默认方法定义。 默认方法定义根据其他方法提供方法的默认实现。 然而，实例实现者可以选择用更有效的方法覆盖此默认值。 默认方法定义在 `class` 定义中包含 `:=`。

在 `Functor` 的情况下，当被映射的函数忽略其参数时，某些类型具有更有效的方法来实现`map` 。 忽略其参数的函数称为**常量函数**，因为它们总是返回相同的值。 以下是 `Functor` 的定义，其中 `mapConst` 具有默认实现：

```lean
class Functor (f : Type → Type) where
  map : {α β : Type} → (α → β) → f α → f β

  mapConst {α β : Type} (x : α) (coll : f β) : f α :=
    map (fun _ => x) coll
```

就像不遵守  的  实例是有问题的一样，在映射函数时移动数据的  实例也是有问题的。 例如， 的一个有问题的  实例可能会丢弃其参数并始终返回空列表，或者它可能会反转列表。  的一个糟糕的  实例可能会将  放在  和  字段中，或者交换它们。 具体来说， 实例应遵循两条规则：

1. 映射恒等函数应产生原始参数。
2. 映射两个组合函数应与组合它们的映射具有相同的效果。

更正式地说，第一条规则说 `id <$> x` 等于`x` 。 第二条规则说 `map (fun y => f (g y)) x` 等于`map f (map g x)` 。 组合 `f ∘ g` 也可以写成`fun y => f (g y)` 。 这些规则阻止了移动数据或删除部分数据的 `map` 的实现。

### 您可能会遇到的消息 {#standard-classes-messages}

Lean 无法为所有类派生实例。 例如，代码

```lean
deriving instance ToString for NonEmptyList
```

导致以下错误：

> **Lean Error**
>
> ```text
> No deriving handlers have been implemented for class `ToString`
> ```

调用 `deriving instance` 会使 Lean 查阅类型类实例的代码生成器的内部表。 如果找到代码生成器，则会在提供的类型上调用它以创建实例。 然而，此消息意味着没有为 `ToString` 找到代码生成器。

### 练习 {#standard-classes-exercises}

- 编写一个  的实例并进行测试。
- 为二叉树数据类型实现一个  实例。

## 强制类型转换 {#coercions}

在数学中，用同一个符号来在不同的语境中代表数学对象的不同方面是很常见的。例如，如果在一个需要集合的语境中给出了一个环，那么理解为该环对应的集合也是很有道理的。在编程语言中，有一些规则自动地将一种类型转换为另一种类型也是很常见的。 Java 允许将 `byte` 自动提升为 `int`，Kotlin 也允许非空类型在可为空的语境中使用。

在 Lean 中，这两个目的都由一种称为 ***强制类型转换*** 的机制来服务。 当 Lean 遇到了在某语境中某表达式的类型与期望类型不一致时，Lean 在报错前会尝试进行强制转换。不像 Java，C，和 Kotlin，强制转换是通过定义类型类实例实现的，并且是可扩展的。

### 字符串和路径 {#string-path-coercion}

在 `feline` 的源代码 中，使用匿名构造器语法将  转换为 。 实际上，这没有必要：Lean 定义了从  到  的强制类型转换，因此字符串可以用在需要路径的位置。 尽管函数  的类型为 ，但 Lean 接受以下代码：

 从字符串中删除前导和尾随空格。 在  的最后一行，从  到  的强制类型转换会自动转换 ，因此不必编写 `IO.FS.readFile ⟨f⟩`。

### 正数 {#positive-number-coercion}

每个正数都对应一个自然数。 前面定义的函数 `Pos.toNat` 将 `Pos` 转换为相应的`Nat` ：

```lean
def Pos.toNat : Pos → Nat
  | Pos.one => 1
  | Pos.succ n => n.toNat + 1
```

函数 `List.drop` 的类型为`{α : Type} → Nat → List α → List α` ，它会删除列表的前缀。 然而，将 `List.drop` 应用于 `Pos` 会导致类型错误：

```lean
[1, 2, 3, 4].drop (2 : Pos)
```

> **Lean Error**
>
> ```text
> Application type mismatch: The argument
>   2
> has type
>   Pos
> but is expected to have type
>   Nat
> in the application
>   List.drop 2
> ```

因为 `List.drop` 的作者没有将其设为类型类的方法，所以无法通过定义新实例来覆盖它。

类型类 `Coe` 描述了从一种类型强制转换为另一种类型的重载方式：

```lean
class Coe (α : Type) (β : Type) where
  coe : α → β
```

`Coe Pos Nat` 的实例足以让前面的代码工作：

```lean
instance : Coe Pos Nat where
  coe x := x.toNat
```

```lean
#eval [1, 2, 3, 4].drop (2 : Pos)
```

> **Output**
>
> ```text
> [3, 4]
> ```

使用 `#check` 显示了幕后使用的实例搜索的结果：

```lean
#check [1, 2, 3, 4].drop (2 : Pos)
```

> **Output**
>
> ```text
> List.drop (Pos.toNat 2) [1, 2, 3, 4] : List Nat
> ```

### 链接强制类型转换 {#chaining-coercions}

在搜索强制类型转换时，Lean 会尝试从一系列较小的强制类型转换中组合出一个强制类型转换。 例如，已经存在从 `Nat` 到 `Int` 的强制类型转换。 由于该实例，再加上 `Coe Pos Nat` 实例，我们就可以写出下面的代码：

```lean
def oneInt : Int := Pos.one
```

此定义使用了两次强制类型转换：从 `Pos` 到`Nat` ，然后从 `Nat` 到`Int` 。

Lean 编译器在存在循环强制类型转换时不会卡住。 例如，即使两种类型 `A` 和 `B` 可以相互强制转换，它们的相互强制类型转换也可以用来寻找路径：

```lean
inductive A where
  | a

inductive B where
  | b

instance : Coe A B where
  coe _ := B.b

instance : Coe B A where
  coe _ := A.a

instance : Coe Unit A where
  coe _ := A.a

def coercedToB : B := ()
```

记住：双括号 `()` 是构造器 `Unit.unit` 的缩写。 在使用 `deriving instance Repr for B` 派生 `Repr B` 实例后，

```lean
#eval coercedToB
```

结果为：

> **Output**
>
> ```text
> B.b
> ```

`Option` 类型的使用方式与 C# 和 Kotlin 中的可空类型类似：`none` 构造器就代表了一个不存在的值。 Lean 标准库定义了从任何类型 `α` 到 `Option α` 的强制类型转换，它将值包装在 `some` 中。 这使得选项类型的使用方式与可空类型更加相似，因为可以省略`some` 。 例如，查找列表中最后一个条目的函数 `List.last?` 可以返回值 `x` 而无需加上 `some` ：

```lean
def List.last? : List α → Option α
  | [] => none
  | [x] => x
  | _ :: x :: xs => last? (x :: xs)
```

实例搜索找到强制类型转换，并插入对 `coe` 的调用，该调用将参数包装在 `some` 中。 这些强制类型转换可以是链式的，因此 `Option` 的嵌套使用不需要嵌套的 `some` 构造器：

```lean
def perhapsPerhapsPerhaps : Option (Option (Option String)) :=
  "Please don't tell me"
```

只有当 Lean 遇到推断类型与程序其余部分强加的类型不匹配时，才会自动激活强制类型转换。 在出现其他错误的情况下，不会激活强制类型转换。 例如，如果错误是缺少实例，则不会使用强制类型转换：

```lean
def perhapsPerhapsPerhapsNat : Option (Option (Option Nat)) :=
  392
```

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   OfNat (Option (Option (Option Nat))) 392
> numerals are polymorphic in Lean, but the numeral `392` cannot be used in a context where the expected type is
>   Option (Option (Option Nat))
> due to the absence of the instance above
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

这可以通过手动指示要用于 `OfNat` 的所需类型来解决：

```lean
def perhapsPerhapsPerhapsNat : Option (Option (Option Nat)) :=
  (392 : Nat)
```

此外，可以使用向上箭头手动插入强制类型转换：

```lean
def perhapsPerhapsPerhapsNat : Option (Option (Option Nat)) :=
  ↑(392 : Nat)
```

在某些情况下，这可以用来确保 Lean 找到正确的实例。 它还可以使程序员的意图更清晰。

### 非空列表和依赖强制类型转换 {#CoeDep}

当类型 `β` 的值可以表示类型 `α` 的每个值时，`Coe α β` 的实例才有意义。 从 `Nat` 强制转换为 `Int` 是有意义的，因为 `Int` 类型包含所有自然数，但从 `Int` 强制转换为 `Nat` 是一个坏主意，因为 `Nat` 不包含负数。 同样，从非空列表到普通列表的强制类型转换也是有意义的，因为 `List` 类型可以表示每个非空列表：

```lean
instance : Coe (NonEmptyList α) (List α) where
  coe
    | { head := x, tail := xs } => x :: xs
```

这允许将非空列表与整个 `List` API 一起使用。

另一方面，不可能编写 `Coe (List α) (NonEmptyList α)` 的实例，因为没有非空列表可以表示空列表。 这个限制可以通过使用另一种版本的强制类型转换来解决，即**依赖强制类型转换**。 当从一种类型强制转换为另一种类型的能力取决于正在强制转换的特定值时，可以使用依赖强制类型转换。 就像 `OfNat` 类型类将正在重载的特定 `Nat` 作为参数一样，依赖强制类型转换将正在强制转换的值作为参数：

```lean
class CoeDep (α : Type) (x : α) (β : Type) where
  coe : β
```

这是一个只选择某些值的机会，可以通过对值施加进一步的类型类约束或直接编写某些构造器来实现。 例如，任何实际上不为空的 `List` 都可以强制转换为`NonEmptyList` ：

```lean
instance : CoeDep (List α) (x :: xs) (NonEmptyList α) where
  coe := { head := x, tail := xs }
```

### 强制转换为类型 {#CoeSort}

在数学中，有一些概念由一个集合配备一些附加结构得来。 例如，一个幺半群是某个集合 \\(S\\)、\\(S\\) 的元素 \\(s\\) 以及 \\(S\\) 上的结合二元运算，使得 \\(s\\) 在运算符的左边和右边都是中性的。 \\(S\\) 被称为幺半群的“载体集”。 自然数集上的零和加法构成一个幺半群，因为加法是满足结合律的，并且为任何一个数字加零都是恒等的。 类似地，自然数上的一和乘法也构成一个幺半群。幺半群在函数式编程中的应用也很广泛：列表，空列表，和连接运算符构成一个幺半群。字符串，空字符串，和连接运算符也构成一个幺半群：

```lean
structure Monoid where
  Carrier : Type
  neutral : Carrier
  op : Carrier → Carrier → Carrier

def natMulMonoid : Monoid :=
  { Carrier := Nat, neutral := 1, op := (· * ·) }

def natAddMonoid : Monoid :=
  { Carrier := Nat, neutral := 0, op := (· + ·) }

def stringMonoid : Monoid :=
  { Carrier := String, neutral := "", op := String.append }

def listMonoid (α : Type) : Monoid :=
  { Carrier := List α, neutral := [], op := List.append }
```

给定一个幺半群，可以编写 `foldMap` 函数，该函数在一次遍历中将整个列表中的元素映射到载体集中，然后使用幺半群的运算符将它们组合起来。 由于幺半群有单位元，所以当列表为空时我们就可以返回这个值。又因为运算符是满足结合律的，这个函数的用户不需要关心函数结合元素的顺序到底是从左到右的还是从右到左的。

```lean
def foldMap (M : Monoid) (f : α → M.Carrier) (xs : List α) : M.Carrier :=
  let rec go (soFar : M.Carrier) : List α → M.Carrier
    | [] => soFar
    | y :: ys => go (M.op soFar (f y)) ys
  go M.neutral xs
```

尽管一个幺半群是由三部分信息组成的，但在提及它的载体集时使用幺半群的名字也是很常见的。 我们通常不说“设 A 是一个幺半群，设 *x* 和 *y* 是其载体集的元素”，而是说“设 *A* 是一个幺半群，设 *x* 和 *y* 是 *A* 的元素”。 这种做法可以通过定义一种新的强制类型转换（从幺半群到其载体集）在 Lean 中进行编码。

 类就像  类一样，只是强制类型转换的目标必须是 sort ，即 `Type` 或 `Prop`。 在 Lean 中， sort 一词指的是对其他类型进行分类的这些类型——`Type` 对本身对数据进行分类的类型进行分类，而 `Prop` 对本身对其真实性证据进行分类的命题进行分类。 就像在发生类型不匹配时检查  一样，当在需要 sort 的上下文中提供了 sort 以外的东西时，就会使用 。

> 译者注： sort 尚无标准译法。

从一个幺半群到它的载体集的强制转换会返回该载体集：

```lean
instance : CoeSort Monoid Type where
  coe m := m.Carrier
```

有了这个强制转换，类型签名变得不那么繁琐了：

```lean
def foldMap (M : Monoid) (f : α → M) (xs : List α) : M :=
  let rec go (soFar : M) : List α → M
    | [] => soFar
    | y :: ys => go (M.op soFar (f y)) ys
  go M.neutral xs
```

另一个有用的  的使用场景是它可以让 和 `Prop` 建立联系。 如 有序性和等价性那一节 所述，Lean 的 `if` 表达式期望条件是可判定的命题，而不是 。 然而，程序通常需要能够根据布尔值进行分支。 Lean 标准库没有两种 `if` 表达式，而是定义了从  到所讨论的  等于  的命题的强制类型转换，即该  值等于 ：

```lean
instance : CoeSort Bool Prop where
  coe b := b = true
```

在这种情况下，所讨论的 sort 是 `Prop` 而不是 `Type`。

### 强制转换为函数 {#CoeFun}

许多在编程中常见的数据类型都会有一个函数和一些额外的信息组成。例如，一个函数可能附带一个名称以在日志中显示，或附带一些配置数据。 此外，将类型放在结构体的字段中，类似于 `Monoid` 示例，在有多种方法可以实现操作并且需要比类型类允许的更多手动控制的情况下可能很有意义。 例如，JSON 序列化器生成的值的具体细节可能很重要，因为另一个应用程序期望特定的格式。有时，仅从配置数据就可以推导出函数本身。

名为 `CoeFun` 的类型类可以将非函数类型的值转换为函数类型。 `CoeFun` 有两个参数：第一个是需要被转变为函数的值的类型，第二个是一个输出参数，决定了到底应该转换为哪个函数类型。

```lean
class CoeFun (α : Type) (makeFunctionType : outParam (α → Type)) where
  coe : (x : α) → makeFunctionType x
```

第二个参数本身是一个可以计算类型的函数。在 Lean 中，类型是一等公民，可以作为函数参数被传递，也可以作为返回值，就像其他东西一样。

例如，一个将其参数加上一个常量值的函数可以表示为要加上的数量的包装器，而不是通过定义一个实际的函数：

```lean
structure Adder where
  howMuch : Nat
```

一个将其参数加 5 的函数在 `howMuch` 字段中有一个 `5`：

```lean
def add5 : Adder := ⟨5⟩
```

这个 `Adder` 类型不是一个函数，将其应用于参数会导致错误：

```lean
#eval add5 3
```

> **Lean Error**
>
> ```text
> Function expected at
>   add5
> but this term has type
>   Adder
>
> Note: Expected a function because this term is being applied to the argument
>   3
> ```

定义一个 `CoeFun` 实例会使 Lean 将加法器转换为类型为 `Nat → Nat` 的函数：

```lean
instance : CoeFun Adder (fun _ => Nat → Nat) where
  coe a := (· + a.howMuch)
```

```lean
#eval add5 3
```

> **Output**
>
> ```text
> 8
> ```

因为所有 `Adder` 都应转换为 `Nat → Nat` 函数，所以忽略了 `CoeFun` 的第二个参数的参数。

当需要值本身来确定正确的函数类型时，就不再忽略 `CoeFun` 的第二个参数。 例如，给定以下 JSON 值的表示：

```lean
inductive JSON where
  | true : JSON
  | false : JSON
  | null : JSON
  | string : String → JSON
  | number : Float → JSON
  | object : List (String × JSON) → JSON
  | array : List JSON → JSON
```

JSON 序列化器是一个结构，它跟踪它知道如何序列化的类型以及序列化代码本身：

```lean
structure Serializer where
  Contents : Type
  serialize : Contents → JSON
```

字符串的序列化器只需将提供的字符串包装在 `JSON.string` 构造器中：

```lean
def Str : Serializer :=
  { Contents := String,
    serialize := JSON.string
  }
```

将 JSON 序列化器视为序列化其参数的函数需要提取可序列化数据的内部类型：

```lean
instance : CoeFun Serializer (fun s => s.Contents → JSON) where
  coe s := s.serialize
```

有了这个实例，序列化器就可以直接应用于参数：

```lean
def buildResponse (title : String) (R : Serializer)
    (record : R.Contents) : JSON :=
  JSON.object [
    ("title", JSON.string title),
    ("status", JSON.number 200),
    ("record", R record)
  ]
```

序列化器可以直接传递给`buildResponse` ：

```lean
#eval buildResponse "Functional Programming in Lean" Str "Programming is fun!"
```

> **Output**
>
> ```text
> JSON.object
>   [("title", JSON.string "Functional Programming in Lean"),
>    ("status", JSON.number 200.000000),
>    ("record", JSON.string "Programming is fun!")]
> ```

#### 附注：作为字符串的 JSON {#json-string}

当编码为 Lean 对象时，理解 JSON 可能有点困难。 为了帮助确保序列化的响应符合预期，编写一个从 `JSON` 到 `String` 的简单转换器可能很方便。第一步是简化数字的显示。 `JSON` 不区分整数和浮点数，类型 `Float` 用于表示两者。 在 Lean 中，`Float.toString` 包含许多尾随零：

```lean
#eval (5 : Float).toString
```

> **Output**
>
> ```text
> "5.000000"
> ```

解决方案是编写一个小函数，通过删除所有尾随零，然后是尾随小数点来清理表示：

```lean
def dropDecimals (numString : String) : String :=
  if numString.contains '.' then
    let noTrailingZeros := numString.dropEndWhile (· == '0')
    (noTrailingZeros.dropEndWhile (· == '.')).copy
  else numString
```

通过这个定义，`dropDecimals (5 : Float).toString` 产生 `5`，而 `dropDecimals (5.2 : Float).toString` 产生 `5.2`。

下一步是定义一个辅助函数，用分隔符将字符串列表附加在一起：

```lean
def String.separate (sep : String) (strings : List String) : String :=
  match strings with
  | [] => ""
  | x :: xs => String.join (x :: xs.map (sep ++ ·))
```

此函数对于处理 JSON 数组和对象中以逗号分隔的元素很有用。 `", ".separate ["1", "2"]` 产生`"1, 2"` ，`", ".separate ["1"]` 产生`"1"` ，而 `", ".separate []` 产生`""` 。 在 Lean 标准库中，此函数称为`String.intercalate` 。

最后，需要一个用于 JSON 字符串的字符串转义过程，以便包含 `"Hello!"` 的 Lean 字符串可以输出为`"\"Hello!\""` 。 幸运的是，Lean 编译器已经包含一个用于转义 JSON 字符串的内部函数，称为`Lean.Json.escape` 。 要访问此函数，请在文件开头添加 `import Lean`。

从 `JSON` 值发出字符串的函数被声明为 `partial`，因为 Lean 看不到它会终止。 这是因为对 `asString` 的递归调用发生在由 `List.map` 应用的函数中，并且这种递归模式足够复杂，以至于 Lean 看不到递归调用实际上是在较小的值上执行的。 在一个只需要生成 JSON 字符串而不需要对过程进行数学推理的应用程序中，将函数设为 `partial` 不太可能导致问题。

```lean
partial def JSON.asString (val : JSON) : String :=
  match val with
  | true => "true"
  | false => "false"
  | null => "null"
  | string s => "\"" ++ Lean.Json.escape s ++ "\""
  | number n => dropDecimals n.toString
  | object members =>
    let memberToString mem :=
      "\"" ++ Lean.Json.escape mem.fst ++ "\": " ++ asString mem.snd
    "{" ++ ", ".separate (members.map memberToString) ++ "}"
  | array elements =>
    "[" ++ ", ".separate (elements.map asString) ++ "]"
```

通过这个定义，序列化的输出更容易阅读：

```lean
#eval (buildResponse "Functional Programming in Lean" Str "Programming is fun!").asString
```

> **Output**
>
> ```text
> "{\"title\": \"Functional Programming in Lean\", \"status\": 200, \"record\": \"Programming is fun!\"}"
> ```

### 您可能会遇到的消息 {#coercion-messages}

自然数字面量使用 `OfNat` 类型类进行重载。 因为强制类型转换在类型不匹配的情况下触发，而不是在缺少实例的情况下触发，所以缺少类型的 `OfNat` 实例不会导致应用从 `Nat` 的强制类型转换：

```lean
def perhapsPerhapsPerhapsNat : Option (Option (Option Nat)) :=
  392
```

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   OfNat (Option (Option (Option Nat))) 392
> numerals are polymorphic in Lean, but the numeral `392` cannot be used in a context where the expected type is
>   Option (Option (Option Nat))
> due to the absence of the instance above
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

### 设计原则 {#coercion-design-considerations}

强制转换是一个强大的工具，请负责任地使用它。一方面，它可以使 API 设计得更贴近领域内使用习惯。这是繁琐的手动转换函数和一个清晰的程序间的差别。 正如 Abelson 和 Sussman 在《计算机程序的构造和解释》 (*Structure and Interpretation of Computer Programs*, MIT Press, 1996) 的前言中所写：

> 写程序须以让人读明白为主，让计算机执行为辅。

明智地使用强制转换，可以使得代码更加易读——这是与领域内专家的交流的基础。然而，严重依赖强制转换的 API 会有许多限制。在你自己的代码中使用强制转换前，认真思考这些限制。

首先，强制转换只应该出现在类型信息充足，Lean 能够知道所有参与的类型的语境中。因为强制转换类型类中并没有输出参数这么一说。这意味着在函数上添加返回类型注释可以决定是类型错误还是成功应用强制转换。例如，从非空列表到列表的强制转换使以下程序得以运行：

```lean
def lastSpider : Option String :=
  List.getLast? idahoSpiders
```

另一方面，如果类型注释被省略了，那么结果的类型就是未知的，那么 Lean 就无法找到对应的强制转换。

```lean
def lastSpider :=
  List.getLast? idahoSpiders
```

> **Lean Error**
>
> ```text
> Application type mismatch: The argument
>   idahoSpiders
> has type
>   NonEmptyList String
> but is expected to have type
>   List ?m.3
> in the application
>   List.getLast? idahoSpiders
> ```

通常来讲，如果一个强制转换因为一些原因失败了，用户会收到原始的类型错误，这会使在强制转换链上定位错误变得十分困难。

最后，强制转换不会在字段访问符号的上下文中应用。这意味着需要强制转换的表达式与不需要强制转换的表达式之间仍然存在重要区别，而这个区别对用户来说是肉眼可见的。

## 其他便利功能 {#type-class-conveniences}

### 实例的构造函数语法 {#instance-constructor-syntax}

在幕后，类型类都是一些结构体类型，实例都是那些类型的值。唯一的区别是 Lean 存储关于类型类的额外信息，例如哪些参数是输出参数，和记录要被搜索的实例。 虽然具有结构类型的值通常使用 `⟨...⟩` 语法或大括号和字段来定义，而实例通常使用 `where` 来定义，但这两种语法都适用于这两种定义。

例如，一个林业应用程序可能会这样表示树木：

```lean
structure Tree : Type where
  latinName : String
  commonNames : List String

def oak : Tree :=
  ⟨"Quercus robur", ["common oak", "European oak"]⟩

def birch : Tree :=
  { latinName := "Betula pendula",
    commonNames := ["silver birch", "warty birch"]
  }

def sloe : Tree where
  latinName := "Prunus spinosa"
  commonNames := ["sloe", "blackthorn"]
```

所有三种语法都是等效的。

同样，类型类实例可以使用所有三种语法来定义：

```lean
class Display (α : Type) where
  displayName : α → String

instance : Display Tree :=
  ⟨Tree.latinName⟩

instance : Display Tree :=
  { displayName := Tree.latinName }

instance : Display Tree where
  displayName t := t.latinName
```

`where` 语法通常用于实例，而结构使用大括号语法或 `where` 语法。 当强调结构类型非常像一个元组，其中字段恰好被命名，但名称目前不重要时，`⟨...⟩` 语法可能很有用。 然而，有些情况用其他方式可能才是合理的。具体而言，一个库可能提供一个构建实例值的函数。 在实例声明中将对此函数的调用放在 `:=` 之后是使用此类函数的最简单方法。

### `example` {#example-command}

当用 Lean 代码做实验时，定义可能比 `#eval` 或 `#check` 命令更方便使用。 首先，定义不会产生任何输出，这可以让读者的注意力集中在最有趣的输出上。第二，从一个类型签名开始一个 Lean 程序是最简单的方式，这也会使 Lean 能够提供更多的协助和更好的错误信息。 另一方面，`#eval` 和 `#check` 在 Lean 能够从提供的表达式中确定类型的上下文中最好用。 第三，`#eval` 不能用于其类型没有 `ToString` 或 `Repr` 实例的表达式，例如函数。 最后，多步 `do` 块、`let`-表达式以及其他占用多行的语法形式在 `#eval` 或 `#check` 中有时候是一个需要多层括号区分优先级的长表达式，在这里面插入类型标注会很难读。

为了绕开这些问题，Lean 支持源码中例子的显式类型推断。一个例子就是一个无名的定义。 例如，可以这样写一个在哥本本哈根绿地中常见的鸟类的非空列表：

```lean
example : NonEmptyList String :=
  { head := "Sparrow",
    tail := ["Duck", "Swan", "Magpie", "Eurasian coot", "Crow"]
  }
```

示例可以通过接受参数来定义函数：

```lean
example (n : Nat) (k : Nat) : Bool :=
  n + k == k + n
```

这会在幕后创建一个函数，这个函数没有名字，也不能被调用。此外，这可以用来检查某库中的函数是否可以在任意的或一些类型的未知值上正常工作。 在源码中，`example` 声明很适合与解释概念的注释搭配使用。

## 总结 {#type-classes-summary}

### 类型类和重载 {#type-classes-and-overloading-summary}

类型类是 Lean 重载函数和运算符的机制。一个多态函数可以用于多种类型，但是不管是什么类型，它的行为都是一致的。例如，一个连接两个列表的多态函数在使用时不关心列表中元素的类型，但它也不可能根据具体的元素类型有不一样的行为。另一方面，一个用类型类重载的运算符，也可以用在多种类型上。然而，每个类型都需要自己的重载运算实现。这意味着可以根据不同的类型有不同的行为。

一个 **类型类** 有名称，参数，和一个包含了名称和类型的类体。名字是一种代指重载运算符的方式，参数决定了哪些方面的定义可以被重载，类体提供了可重载运算的名称和类型签名。每一个可重载运算都被称为类型类的一个 ***方法***。类型类可能会提供一些方法的默认实现，使得程序员从手动实现每个重载（只要实现可以被自动完成）中解放出来。

一个类型类的 ***实例***为给定参数提供方法的实现。实例可能是多态的，这种情况下它能接受多种参数，同时也可能在对于一些类型存在更高效的实现时提供更具体实现。

类型类参数要么是一个***输入参数***（input parameters）（默认情况下），或者是一个 ***输出参数***（通过  修饰）。在所有输出参数变为已知前，Lean 不会开始实例搜索。输出参数会在实例搜索过程中给出。类型类的参数不一定要是一个类型，它也可以是一个常规值。 类型类被用于重载自然数字面量，接受要被重载的  本身作为参数，这可以使实例限制允许的数字。

实例可能会被标注为 `@[default_instance]` 属性。当一个实例是默认实例时，那么就会作为 Lean 因存在元变量而无法找到实例的回退。

### 常用语法的类型类 {#type-classes-for-common-syntax}

Lean 中多数中缀运算符都是用类型类来重载的。例如，加法对应于 `Add` 类型类。多数运算符都有与之对应的异质运算，该运算的两个参数不需要是同一种类型。这些异质运算符使用前面加个 `H` 的类型类来重载，比如`HAdd` 。

索引语法使用 `GetElem` 类型类来重载，该类型类包含证明。`GetElem` 有两个输出参数，一个是要被从中提取出的元素的类型，另一个是用来证明索引值未越界的函数。这个证明是用命题来描述的，Lean 会在索引时尝试证明这个命题。当 Lean 在编译时不能检查列表或元组索引是否越界时，可以通过为索引操作添加 `?` 来让检查发生在运行时。

### 函子 {#functors-summary}

一个函子是一个支持映射运算的泛型。这个映射运算“在原地”映射所有的元素，不会改变其他结构。例如，列表是函子，所以列表上的映射不会删除，复制或混合列表中的元素。

如果定义了`map` ，那么这个类型就是一个函子。Lean 中的 `Functor` 类型类还包含了额外的默认方法，这些方法可以将映射常数函数到值，替换所有类型是由多态变量给出的值为一个相同的新值。对于一些函子，这比转换整个结构更高效。

### 派生实例 {#deriving-instances-summary}

许多类型类都有非常标准的实现。例如，布尔等价类型类 `BEq` 经常被实现为先检查参数是否有一样的构造器，然后检查他们的值是否相等。这些类型类的实例可以 **自动** 创建。

在定义归纳类型或结构时，声明末尾的 `deriving` 子句将导致自动创建实例。 此外，可以在数据类型定义之外使用 `deriving instance`﻿`...`﻿`for`﻿` ...` 命令来生成实例。 因为可以为其派生实例的每个类都需要特殊处理，所以并非所有类都是可派生的。

### 强制类型转换 {#coercions-summary}

强制转换允许 Lean 向一个正常来说应该出现编译错误的地方插入一个函数调用，该调用将转换数据的类型，从而从错误中恢复。例如，一个从任意类型 `α` 到类型 `Option α` 的强制转换使得值可以直接写出，而不是被包裹在 `some` 构造子中。这样 `Option` 就像是有空值类型的语言中的空值那样。

有许多不同的强制转换。他们可以从不同的错误类型中恢复，他们都是用自己的类型类来描述的。`Coe` 类型类用于从类型错误中恢复。当 Lean 有一个 `α` 类型的表达式，但却希望这里是一个 `β` 类型时，Lean 会首先尝试串起一个能将 `α` 强制转换为 `β` 的链，仅当它无法这么做的时候才会报错。`CoeDep` 类将被强制转换的具体值作为额外参数，这样可以对该值进行进一步的类型类搜索，或者在实例中使用构造函数来限制转换的范围。`CoeFun` 类在编译函数应用时会拦截“不是函数”的错误，并允许将函数位置的值转换为实际函数（如果可能的话）。
