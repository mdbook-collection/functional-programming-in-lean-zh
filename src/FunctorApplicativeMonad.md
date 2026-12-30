# 函子、应用函子和单子 {#functor-applicative-monad}

`Functor` 和 `Monad` 都描述了那些仍在等待类型参数的类型的操作。一种理解它们的方式是，`Functor` 描述了容器，其中容器内的数据可以被转换，而 `Monad` 描述了具有副作用的程序编码。然而，这种理解是不完整的。毕竟，`Option` 同时拥有 `Functor` 和 `Monad` 的实例，并且同时代表着一个可选值 **和** 一个可能无法返回值的计算。

从数据结构的角度来看，`Option` 有点像一个可为空的类型，或者像一个最多可以包含一个条目的列表。从控制结构的角度来看，`Option` 代表着一种可能会提前终止而没有结果的计算。通常，使用 `Functor` 实例的程序最容易被理解为将 `Option` 用作数据结构，而使用 `Monad` 实例的程序则更容易被理解为将 `Option` 用于支持早期失败，但熟练地掌握这两种视角对于精通函数式编程至关重要。

函子 (Functor) 和 单子 (Monad) 之间有一个更深层次的关系。事实证明，**每个单子都是一个函子**。换句话说，单子抽象 (Monad Abstraction) 比函子抽象 (Functor Abstraction) 更强大，因为不是每个函子都是单子。此外，还有一个额外的中间抽象，被称为**应用函子** (Applicative Functors)，它有足够的能力来编写许多有趣的程序，而且还适用于那些无法使用 `Monad` 接口的库。类型类 `Applicative` 提供了应用函子的可重载操作。每个单子都是一个应用函子，而每个应用函子也都是一个函子，但反之则不成立。

## 结构体和继承 {#structure-inheritance}

为了理解`Functor` 、`Applicative` 和 `Monad` 的完整定义，另一个 Lean 的特性必不可少：结构体继承 (Structure Inheritance)。 结构体继承允许一种结构体类型提供另一种结构体类型的接口，并添加额外的属性。 这在对具有明确分类关系的概念进行建模时非常有用。 例如，以神话生物 (Mythical Creature) 的模型为例。 其中有些很大型，有些很小型：

```lean
structure MythicalCreature where
  large : Bool
deriving Repr
```

在幕后，定义 `MythicalCreature` 结构体会创建一个具有名为 `mk` 的单一构造子的归纳类型：

```lean
#check MythicalCreature.mk
```

> **Output**
>
> ```text
> MythicalCreature.mk (large : Bool) : MythicalCreature
> ```

类似地，当一个函数 `MythicalCreature.large` 被创建，它实际上从构造子中提取了属性：

```lean
#check MythicalCreature.large
```

> **Output**
>
> ```text
> MythicalCreature.large (self : MythicalCreature) : Bool
> ```

在大多数古老的故事中，每个怪物都可以用某种方式被击败。 一只怪物 (Monster) 的描述应该包括以下信息，以及它是否庞大：

```lean
structure Monster extends MythicalCreature where
  vulnerability : String
deriving Repr
```

标题中的 `extends MythicalCreature` 表明每个怪物也都是神话生物。 要定义一个`Monster` ，其 `MythicalCreature` 的属性和 `Monster` 的属性应被同时提供。 巨魔 (Troll) 是一种对阳光敏感的大型怪物：

```lean
def troll : Monster where
  large := true
  vulnerability := "sunlight"
```

在幕后，继承是通过组合来实现的。 构造子 `Monster.mk` 将 `MythicalCreature` 作为其参数：

```lean
#check Monster.mk
```

> **Output**
>
> ```text
> Monster.mk (toMythicalCreature : MythicalCreature) (vulnerability : String) : Monster
> ```

除了定义函数来提取每个新属性的值之外，一个类型为 `Monster → MythicalCreature` 的函数 `Monster.toMythicalCreature` 也被定义了。 其可以被用于提取底层的生物。

在 Lean 的继承层级体系中逐级上升与面向对象语言中的向上转型（Upcasting）并不相同。 向上转型运算符会使派生类的值被视为父类的实例，但该值会保留其原有的特性和结构体。 然而，在 Lean 中，在继承层级体系内逐级上升实际上会擦除原有的底层信息。 要查看此操作，请看 `troll.toMythicalCreature` 的求值结果：

```lean
#eval troll.toMythicalCreature
```

> **Output**
>
> ```text
> { large := true }
> ```

只有 `MythicalCreature` 的属性被保留了。

如同 `where` 语法一样，使用属性名称的花括号表示法也适用于结构体继承：

```lean
def troll : Monster := {large := true, vulnerability := "sunlight"}
```

不过，委托给底层构造子的匿名尖括号表示法揭示了内部的细节：

```lean
def troll : Monster := ⟨true, "sunlight"⟩
```

> **Lean Error**
>
> ```text
> Application type mismatch: The argument
>   true
> has type
>   Bool
> but is expected to have type
>   MythicalCreature
> in the application
>   Monster.mk true
> ```

需要额外的一对尖括号，这将对 `true` 调用`MythicalCreature.mk` ：

```lean
def troll : Monster := ⟨⟨true⟩, "sunlight"⟩
```

Lean 的点表示法能够考虑继承。 换句话说，现有的 `MythicalCreature.large` 可以和 `Monster` 一起使用，并且 Lean 会在调用 `MythicalCreature.large` 之前自动插入对 `Monster.toMythicalCreature` 的调用。 不过，这仅在使用点表示法时发生，并且使用正常的函数调用语法来应用属性查找函数会致使一个类型错误的发生：

```lean
#eval MythicalCreature.large troll
```

> **Lean Error**
>
> ```text
> Application type mismatch: The argument
>   troll
> has type
>   Monster
> but is expected to have type
>   MythicalCreature
> in the application
>   MythicalCreature.large troll
> ```

对于用户定义函数 (User-Defined Function)，点表示法还可以考虑其继承关系。 小型生物是指那些不大的生物：

```lean
def MythicalCreature.small (c : MythicalCreature) : Bool := !c.large
```

对于 `troll.small` 的求值结果是`false` ，而尝试对 `MythicalCreature.small troll` 求值则会产生以下结果：

> **Lean Error**
>
> ```text
> Application type mismatch: The argument
>   troll
> has type
>   Monster
> but is expected to have type
>   MythicalCreature
> in the application
>   MythicalCreature.small troll
> ```

### 多重继承 {#multiple-structure-inheritance}

助手是一种神话生物，当给予适当的报酬时，它就可以提供帮助：

```lean
structure Helper extends MythicalCreature where
  assistance : String
  payment : String
deriving Repr
```

例如，*nisse* 是一种小精灵，众所周知，当给他提供美味的粥时，它就会帮忙打理家务：

```lean
def nisse : Helper where
  large := false
  assistance := "household tasks"
  payment := "porridge"
```

如果巨魔被驯化，它们便会成为出色的助手。 它们强壮到可以在一个晚上耕完整片田地，尽管它们需要模型山羊来让它们对自己的生活感到满意。 怪物助手是既是怪物又是助手：

```lean
structure MonstrousAssistant extends Monster, Helper where
deriving Repr
```

这种结构体类型的值必须由两个父结构体的所有属性进行填充：

```lean
def domesticatedTroll : MonstrousAssistant where
  large := true
  assistance := "heavy labor"
  payment := "toy goats"
  vulnerability := "sunlight"
```

这两种父结构体类型都扩展自`MythicalCreature` 。 如果多重继承被简单地实现，那么这可能会导致“菱形问题”，即在一个给定的 `MonstrousAssistant` 中，不清楚应该采用哪条路径来获取`large` 。 它应该从所包含的 `Monster` 还是 `Helper` 中去获取 `large` 呢？ 在 Lean 中，答案是采用第一条指定到祖先结构体的路径，并且其他父结构体的属性会被复制，而不是让新的结构体直接包含两个父结构体。

通过检验 `MonstrousAssistant` 的构造子的签名可以看到这一点：

```lean
#check MonstrousAssistant.mk
```

> **Output**
>
> ```text
> MonstrousAssistant.mk (toMonster : Monster) (assistance payment : String) : MonstrousAssistant
> ```

它接受一个 `Monster` 作为参数，以及 `Helper` 在 `MythicalCreature` 之上引入的两个属性。 类似地，虽然 `MonstrousAssistant.toMonster` 仅仅是从构造子中提取出`Monster` ，但 `MonstrousAssistant.toHelper` 并没有 `Helper` 可以提取。 `#print` 命令展现了其实现方式：

```lean
#print MonstrousAssistant.toHelper
```

> **Output**
>
> ```text
> @[reducible] def MonstrousAssistant.toHelper : MonstrousAssistant → Helper :=
> fun self => { toMythicalCreature := self.toMythicalCreature, assistance := self.assistance, payment := self.payment }
> ```

此函数从 `MonstrousAssistant` 的属性中构造了一个`Helper` 。 `@[reducible]` 属性的作用与编写 `abbrev` 相同。

#### 默认声明 {#inheritance-defaults}

当一个结构体继承自另一个结构体时，可以使用默认属性定义，即基于子结构体的属性去实例化父结构体的属性。 如果需要比生物是否庞大更具体的尺寸特征，则可以结合使用描述尺寸的专用数据类型和继承机制，以此产生一个结构体，其中 `large` 属性是根据 `size` 属性的内容计算得出的：

```lean
inductive Size where
  | small
  | medium
  | large
deriving BEq

structure SizedCreature extends MythicalCreature where
  size : Size
  large := size == Size.large
```

但是，这个默认定义只是一个默认定义。 与 C# 或 Scala 等语言中的属性继承不同，子结构体中的定义仅在没有提供 `large` 的具体值时才会使用，并且可能会出现无意义的结果：

```lean
def nonsenseCreature : SizedCreature where
  large := false
  size := .large
```

如果子结构体不应偏离父结构体，则有以下几种选择：

1. 记录其关系，如同 `BEq` 和 `Hashable` 所做的那样
2. 定义一个属性之间适当关联的命题，并设计 API 以在需要的地方要求提供命题为真的证据
3. 完全不使用继承

第二种选择可以如同这样：

```lean
abbrev SizesMatch (sc : SizedCreature) : Prop :=
  sc.large = (sc.size == Size.large)
```

请注意，单个等号用于表示等式 *命题* ，而双等号用于表示一个检查相等性并返回 `Bool` 的函数。 `SizesMatch` 被定义为 `abbrev`，因为它应该在证明中自动展开，以使得 `decide` 能看到需要被证明的等式。

*huldre* 是一种中等体型的神话生物——实际上，它们与人类的体型相同。 `huldre` 上的两个大小属性是相互匹配的：

```lean
def huldre : SizedCreature where
  size := .medium

example : SizesMatch huldre := by
  decide
```

#### 类型类继承 {#type-class-inheritance}

在幕后，类型类是结构体。 定义一个新的类型类会定义一个新的结构体，而定义一个实例会创建该结构体类型的一个值。 然后，它们被添加到 Lean 的内部表中，以便 Lean 可以根据请求找到实例。 这样做的结果是类型类能够继承其他类型类。

由于使用了完全相同的语言特性，类型类继承支持结构体继承的所有特性，包括多重继承、父类型方法的默认实现以及自动解决菱形继承问题。 这在许多情况下都很有用，就像 Java、C# 和 Kotlin 等语言中的多重接口继承。 通过精心设计类型类的继承层级体系，程序员可以兼得两方面的优势：一方面是得到一个可独立实现的抽象的精细集合，另一方面是从更大、更通用的抽象中自动构造出这些特定的抽象。

## 应用函子 {#applicative}

*应用函子 (Applicative Functor)* 是一种具有两个附加操作的函子：`pure` 和`seq` 。 `pure` 是 `Monad` 中使用的相同的运算符，因为 `Monad` 实际上继承自`Applicative` 。 `seq` 非常类似于`map` ：它允许使用一个函数来转换数据类型的内容。 然而，在使用 `seq` 时，函数本身也被包含在数据类型中：`f (α → β) → (Unit → f α) → f β`。 将函数置于类型 `f` 之下会允许 `Applicative` 的实例去控制函数被应用的方式，而 `Functor.map` 则无条件地应用函数。 第二个参数的类型以 `Unit →` 开头，以允许在函数永远不会被应用的情况下，定义 `seq` 时短路。

这种短路行为的价值可以在 `Applicative Option` 的实例中看到：

```lean
instance : Applicative Option where
  pure x := .some x
  seq f x :=
    match f with
    | none => none
    | some g => g <$> x ()
```

在这种情况下，如果没有函数供 `seq` 应用，那么就不需要计算其参数，因此 `x` 永远不会被调用。 同样的考虑也适用于 `Except` 的 `Applicative` 实例：

```lean
instance : Applicative (Except ε) where
  pure x := .ok x
  seq f x :=
    match f with
    | .error e => .error e
    | .ok g => g <$> x ()
```

这种短路行为仅依赖于包围着函数的 `Option` 或 `Except` 结构，而不是函数本身。

*单子 (Monad)* 可以被看作是一种将按顺序执行语句的概念引入纯函数式语言的方法。 一个语句的结果会影响接下来要执行的语句。 这可以从 `bind` 的类型中看出：`m α → (α → m β) → m β`。 第一个语句的结果值是作为一个函数的输入，该函数会计算下一个要执行的语句。 连续使用 `bind` 类似于命令式编程语言中的语句序列，而且 `bind` 足够强大，可以实现诸如条件语句和循环等控制结构。

按照这个类比，`Applicative` 捕获了在具有副作用的语言中函数的应用。 在像 Kotlin 或 C# 这样的语言中，函数的参数是从左到右进行求值的。 较早的参数所执行的副作用在较晚的参数执行的副作用之前发生。 然而，函数不足以实现依赖于参数特定 *值* 的自定义短路运算符。

通常情况下，不会直接调用`seq` 。 而是使用运算符 `<*>`。 这个运算符将其第二个参数包装在 `fun () => ...` 中，从而简化了调用位置。 换句话说，`E1 <*> E2` 是 `Seq.seq E1 (fun () => E2)` 的语法糖。

允许 `seq` 与多个参数一起使用的关键特性在于，在 Lean 中的多参数函数实际上是一个单参数函数，该函数会返回另一个正在等待其余参数的函数。 换句话说，如果 `seq` 的第一个参数正在等待多个参数，那么 `seq` 的输出结果将等待其余的参数。 例如，`some Plus.plus` 可以具有类型`Option (Nat → Nat → Nat)` 。 提供一个参数后，`some Plus.plus <*> some 4` 的类型将转变为`Option (Nat → Nat)` 。 这本身也可以与 `seq` 一起使用，因此 `some Plus.plus <*> some 4 <*> some 7` 的类型为`Option Nat` 。

不是每个函子都是应用函子。 `Pair` 类似于内置的乘积类型`Prod` ：

```lean
structure Pair (α β : Type) : Type where
  first : α
  second : β
```

如同`Except` ，`Pair` 的类型是 `Type → Type → Type`。 这意味着 `Pair α` 的类型是 `Type → Type`，因此可以有一个 `Functor` 实例：

```lean
instance : Functor (Pair α) where
  map f x := ⟨x.first, f x.second⟩
```

此实例遵循 `Functor` 契约。

要检查的两个属性是`id <$> Pair.mk x y` ` = ` `Pair.mk x y` 和`f <$> g <$> Pair.mk x y` ` = ` `(f ∘ g) <$> Pair.mk x y`。 第一个属性可以通过从左侧的逐步求值直到右侧来检查：

```lean
id <$> Pair.mk x y
===>
Pair.mk x (id y)
===>
Pair.mk x y
```

第二个属性可以通过逐步检查两侧来验证，并注意它们产生了相同的结果：

```lean
f <$> g <$> Pair.mk x y
===>
f <$> Pair.mk x (g y)
===>
Pair.mk x (f (g y))
```

```lean
(f ∘ g) <$> Pair.mk x y
===>
Pair.mk x ((f ∘ g) y)
===>
Pair.mk x (f (g y))
```

但是，尝试定义一个 `Applicative` 实例的效果并不理想。 它需要 `Pair.pure` 的定义：

```lean
def Pair.pure (x : β) : Pair α β := _
```

> **Lean Error**
>
> ```text
> don't know how to synthesize placeholder
> context:
> β α : Type
> x : β
> ⊢ Pair α β
> ```

在当前作用域内有一个类型为 `β` 的值（即`x` ），下划线处的错误信息表明了下一步是使用构造子`Pair.mk` ：

```lean
def Pair.pure (x : β) : Pair α β := Pair.mk _ x
```

> **Lean Error**
>
> ```text
> don't know how to synthesize placeholder for argument `first`
> context:
> β α : Type
> x : β
> ⊢ α
> ```

不幸的是，没有可用的`α` 。 因为 `Pair.pure` 需要适用于 *所有可能的类型`α`*  ，才能定义 `Applicative (Pair α)` 的实例，所以这是不可能的。 毕竟，调用者可以选择 `α` 为`Empty` ，而 `Empty` 根本没有任何值。

### 一个非单子的应用函子 {#validate}

在验证表单中的用户输入时，通常认为最好一次性提供多个错误，而不是一次提供一个错误。 这样，用户可以大致了解需要做什么才可以满足计算机的要求，而不是逐个对属性地纠正错误时感到烦恼。

理想情况下，验证用户输入将在执行验证的函数类型中可见。 它应该返回一个特定的数据类型——例如，检验包含数字的文本框是否返回一个实际的数字类型。 验证例程可能会在输入未通过验证时抛出 *异常 (Exception)*。 然而，异常有一个主要缺点：它们在第一个错误出现时终止程序，从而无法累积错误列表。

另一方面，累积错误列表并在列表非空时失效的常见设计模式也是有问题的。 一个用于验证输入数据的每个子部分的长嵌套 `if` 语句序列难以维护，而且很容易遗漏一两条错误信息。 理想情况下，可以使用一个 API 来执行验证，该 API 不仅可以返回一个新的值，还能自动跟踪和累积错误信息。

一个名为 `Validate` 的应用函子提供了一种实现这种风格的 API 的方法。 像 `Except` 单子一样，`Validate` 允许构造一个准确描述验证数据的新的值 与 `Except` 不同，它允许累积多个错误，而不必担心忘记检查列表是否为空。

#### 用户输入 {#user-input}

作为用户输入的示例，请考虑以下结构体：

```lean
structure RawInput where
  name : String
  birthYear : String
```

要实现的业务逻辑如下：

1. 姓名不能为空
2. 出生年份必须是数字且非负
3. 出生年份必须大于1900，并且小于或等于表单被验证的年份

将这些表示为数据类型将会需要一个新功能，称为 *子类型 (Subtype)*。 有了这个工具，可以编写一个使用应用函子来跟踪错误的验证框架，并且可以在框架中实现这些规则。

#### 子类型 {#subtypes}

表示这些条件最简单的方法就是使用 Lean 内一种额外的类型，称为`Subtype` ：

```lean
structure Subtype {α : Type} (p : α → Prop) where
  val : α
  property : p val
```

这个结构体有两个类型参数：一个是隐式参数，即数据类型 ，另一个是显式参数 ，它是关于  的谓词。 *谓词 (Predicate)* 是一个包含变量的逻辑语句，可以用值替换该变量以产生实际的语句，就像  的参数 描述了索引在查找范围内意味着什么一样。 在  的情况下，谓词切分出  中满足谓词的值的子集。 该结构体的两个字段分别是来自  的值和该值满足谓词  的证据。 Lean 对  有特殊的语法。 如果  的类型是 ，那么类型  也可以写成 ，或者当类型  可以自动推断时写成 。

将正数表示为归纳类型 清晰且易于编程。 然而，它有一个关键的缺点。 虽然从 Lean 程序的角度来看， 和  具有普通归纳类型的结构，但编译器会对它们进行特殊处理，并使用快速的任意精度数字库来实现它们。 对于其他用户定义的类型，情况并非如此。 但是，将  限制为非零数字的子类型允许新类型使用有效的表示形式，同时仍在编译时排除零：

```lean
def FastPos : Type := {x : Nat // x > 0}
```

最小的快速正数仍然是一。 现在，它不再是归纳类型的构造函数，而是用尖括号构造的结构体的实例。 第一个参数是底层的`Nat` ，第二个参数是证明该 `Nat` 大于零的证据：

```lean
def one : FastPos := ⟨1, by decide⟩
```

命题 `1 > 0` 是可判定的，因此 `decide` 策略会产生必要的证据。 `OfNat` 实例非常类似于 `Pos` 的实例，除了它使用简短的策略证明来提供 `n + 1 > 0` 的证据：

```lean
instance : OfNat FastPos (n + 1) where
  ofNat := ⟨n + 1, by simp⟩
```

这里需要 `simp`，因为 `decide` 需要具体的值，但讨论中的命题是`n + 1 > 0` 。

子类型是一把双刃剑。 它们允许有效地表示验证规则，但它们将维护这些规则的负担转移给了库的用户，用户必须 *证明* 他们没有违反重要的不变量。 通常，最好在库内部使用它们，向用户提供一个自动确保满足所有不变量的 API，任何必要的证明都在库内部进行。

检查类型  的值是否在子类型  中通常需要命题  是可判定的。 关于相等和排序类的部分 描述了如何将可判定命题与 `if` 一起使用。 当 `if` 与可判定命题一起使用时，可以提供一个名称。 在 `then` 分支中，该名称绑定到命题为真的证据，而在 `else` 分支中，它绑定到命题为假的证据。 这在检查给定的  是否为正数时派上用场：

```lean
def Nat.asFastPos? (n : Nat) : Option FastPos :=
  if h : n > 0 then
    some ⟨n, h⟩
  else none
```

在 `then` 分支中，`h` 绑定到 `n > 0` 的证据，该证据可以用作 `Subtype` 构造函数的第二个参数。

#### 验证后的输入 {#validated-input}

验证后的用户输入是一个使用多种技术表达业务逻辑的结构体：

- 结构体类型本身编码了检查有效性的年份，因此  与  不是同一类型
- 出生年份表示为  而不是
- 子类型用于约束姓名和出生年份字段中的允许值

```lean
structure CheckedInput (thisYear : Nat) : Type where
  name : {n : String // n ≠ ""}
  birthYear : {y : Nat // y > 1900 ∧ y ≤ thisYear}
```

输入验证器应将当前年份和 `RawInput` 作为参数，返回已检查的输入或至少一个验证失败。 这由 `Validate` 类型表示：

```lean
inductive Validate (ε α : Type) : Type where
  | ok : α → Validate ε α
  | errors : NonEmptyList ε → Validate ε α
```

它看起来非常像`Except` 。 唯一的区别是 `errors` 构造函数可能包含多个失败。

`Validate` 是一个函子。 在其上映射函数会转换可能存在的任何成功值，就像 `Except` 的 `Functor` 实例一样：

```lean
instance : Functor (Validate ε) where
  map f
   | .ok x => .ok (f x)
   | .errors errs => .errors errs
```

`Validate` 的 `Applicative` 实例与 `Except` 的实例有一个重要的区别：虽然 `Except` 的实例在遇到第一个错误时终止，但 `Validate` 的实例会小心地累积来自 *函数* 和 *参数* 分支的所有错误：

```lean
instance : Applicative (Validate ε) where
  pure := .ok
  seq f x :=
    match f with
    | .ok g => g <$> (x ())
    | .errors errs =>
      match x () with
      | .ok _ => .errors errs
      | .errors errs' => .errors (errs ++ errs')
```

将 `.errors` 与 `NonEmptyList` 的构造函数一起使用有点冗长。 像 `reportError` 这样的辅助函数使代码更具可读性。 在此应用程序中，错误报告将由字段名称与消息配对组成：

```lean
def Field := String
```

```lean
def reportError (f : Field) (msg : String) : Validate (Field × String) α :=
  .errors { head := (f, msg), tail := [] }
```

`Validate` 的 `Applicative` 实例允许独立编写每个字段的检查过程，然后进行组合。 检查姓名包括确保字符串非空，然后以 `Subtype` 的形式返回此事实的证据。 这使用了 `if` 的证据绑定版本：

```lean
def checkName (name : String) :
    Validate (Field × String) {n : String // n ≠ ""} :=
  if h : name = "" then
    reportError "name" "Required"
  else pure ⟨name, h⟩
```

在 `then` 分支中，`h` 绑定到 `name = ""` 的证据，而在 `else` 分支中，它绑定到 `¬name = ""` 的证据。

确实，某些验证错误使其他检查变得不可能。 例如，如果一个困惑的用户写了单词 `"syzygy"` 而不是数字，那么检查出生年份字段是否大于 1900 就没有意义了。 只有在确保字段实际上包含数字之后，检查数字的允许范围才有意义。 这可以使用函数 `Validate.andThen` 来表达：

```lean
def Validate.andThen (val : Validate ε α)
    (next : α → Validate ε β) : Validate ε β :=
  match val with
  | .errors errs => .errors errs
  | .ok x => next x
```

虽然此函数的类型签名使其适合用作 `Monad` 实例中的 ，但有充分的理由不这样做。 它们在 描述  契约的部分 中进行了描述。

为了检查出生年份是否为数字，内置函数  很有用。 最用户友好的做法是首先使用  消除前导和尾随空格：

```lean
def checkYearIsNat (year : String) : Validate (Field × String) Nat :=
  match year.trimAscii.toNat? with
  | none => reportError "birth year" "Must be digits"
  | some n => pure n
```

为了检查提供的年份是否在预期范围内，需要嵌套使用提供证据的 `if` 形式：

```lean
def checkBirthYear (thisYear year : Nat) :
    Validate (Field × String) {y : Nat // y > 1900 ∧ y ≤ thisYear} :=
  if h : year > 1900 then
    if h' : year ≤ thisYear then
      pure ⟨year, by simp [*]⟩
    else reportError "birth year" s!"Must be no later than {thisYear}"
  else reportError "birth year" "Must be after 1900"
```

最后，这三个组件可以使用 `<*>` 组合起来：

```lean
def checkInput (year : Nat) (input : RawInput) :
    Validate (Field × String) (CheckedInput year) :=
  pure CheckedInput.mk <*>
    checkName input.name <*>
    (checkYearIsNat input.birthYear).andThen fun birthYearAsNat =>
      checkBirthYear year birthYearAsNat
```

测试 `checkInput` 表明它确实可以返回多条反馈：

```lean
#eval checkInput 2023 {name := "David", birthYear := "1984"}
```

> **Output**
>
> ```text
> Validate.ok { name := "David", birthYear := 1984 }
> ```

```lean
#eval checkInput 2023 {name := "", birthYear := "2045"}
```

> **Output**
>
> ```text
> Validate.errors { head := ("name", "Required"), tail := [("birth year", "Must be no later than 2023")] }
> ```

```lean
#eval checkInput 2023 {name := "David", birthYear := "syzygy"}
```

> **Output**
>
> ```text
> Validate.errors { head := ("birth year", "Must be digits"), tail := [] }
> ```

使用 `checkInput` 进行表单验证说明了 `Applicative` 相比 `Monad` 的一个关键优势。 因为 `>>=` 提供了足够的能力，可以根据第一步的值来修改程序其余部分的执行，所以它 *必须* 接收第一步的值才能继续传递。

如果没有接收到值（例如，因为发生了错误），那么 `>>=` 就无法执行程序的其余部分。 `Validate` 证明了为什么无论如何运行程序的其余部分是有用的：在不需要早期数据的情况下，运行程序的其余部分可以产生有用的信息（在这种情况下，是更多的验证错误）。 `Applicative` 的 `<*>` 可以在重新组合结果之前运行其两个参数。 同样，`>>=` 强制顺序执行。 每个步骤必须在下一个步骤运行之前完成。 这通常很有用，但它使得无法进行不同线程的并行执行，而这种并行执行是从程序的实际数据依赖关系中自然产生的。 像 `Monad` 这样更强大的抽象增加了 API 消费者可用的灵活性，但它减少了 API 实现者可用的灵活性。

## 应用函子的契约 {#applicative-laws}

就像`Functor` 、`Monad` 以及实现了 `BEq` 和 `Hashable` 的类型一样，`Applicative` 也有一套所有实例都应遵守的规则。

应用函子应该遵循四条规则：

1. 应遵循同一律，即
2. 应遵循函数复合律，即
3. 对纯操作进行排序应等同于无操作，即 `=`
4. 纯操作的顺序不应影响结果，即

要检验对于 `Applicative Option` 实例的这些规则，首先将 `pure` 展开为`some` 。

第一条规则表明`some id <*> v = v` 。 `Option` 的 `seq` 定义指明，这与 `id <$> v = v` 相同，这是已被检查过的 `Functor` 规则之一。

第二条规则指出`some (· ∘ ·) <*> u <*> v <*> w = u <*> (v <*> w)` 。 如果`u` 、`v` 或 `w` 中有任何一个是`none` ，则两边均为`none` ，因此该属性成立。 假设 `u` 是`some f` ，`v` 是`some g` ，`w` 是`some x` ，那么这等价于声明`some (· ∘ ·) <*> some f <*> some g <*> some x = some f <*> (some g <*> some x)` 。 对两边求值得到相同的结果：

```lean
some (· ∘ ·) <*> some f <*> some g <*> some x
===>
some (f ∘ ·) <*> some g <*> some x
===>
some (f ∘ g) <*> some x
===>
some ((f ∘ g) x)
===>
some (f (g x))
```

```lean
some f <*> (some g <*> some x)
===>
some f <*> (some (g x))
===>
some (f (g x))
```

第三条规则直接源于 `seq` 的定义：

```lean
some f <*> some x
===>
f <$> some x
===>
some (f x)
```

在第四种情况下，假设 `u` 是`some f` ，因为如果它是`none` ，则等式的两边都是`none` 。 `some f <*> some x` 的求值结果直接为`some (f x)` ，正如 `some (fun g => g x) <*> some f` 也是如此。

### 所有的应用函子都是函子 {#applicatives-are-functors}

`Applicative` 的两个运算符足以定义`map` ：

```lean
def map [Applicative f] (g : α → β) (x : f α) : f β :=
  pure g <*> x
```

然而，只有当 `Applicative` 的契约保证了 `Functor` 的契约时，这才能用于实现`Functor` 。 `Functor` 的第一条规则是`id <$> x = x` ，这直接源于 `Applicative` 的第一条规则。 `Functor` 的第二条规则是`map (f ∘ g) x = map f (map g x)` 。 这里展开 `map` 的定义得到`pure (f ∘ g) <*> x = pure f <*> (pure g <*> x)` 。 利用纯操作排序等同于无操作的规则，左边可以重写为`pure (· ∘ ·) <*> pure f <*> pure g <*> x` 。 这是应用函子遵循函数复合律规则的一个实例。

这证明了 `Applicative` 扩展 `Functor` 的定义是合理的，其中 `map` 的默认定义是根据 `pure` 和 `seq` 给出的：

```lean
class Applicative (f : Type → Type) extends Functor f where
  pure : α → f α
  seq : f (α → β) → (Unit → f α) → f β
  map g x := seq (pure g) (fun () => x)
```

### 所有的单子都是应用函子 {#monads-are-applicative}

`Monad` 的实例已经需要 `pure` 的实现。 结合`bind` ，这足以定义`seq` ：

```lean
def seq [Monad m] (f : m (α → β)) (x : Unit → m α) : m β := do
  let g ← f
  let y ← x ()
  pure (g y)
```

再次检查 `Monad` 契约是否蕴含 `Applicative` 契约，如果 `Monad` 扩展了`Applicative` ，这将允许将其用作 `seq` 的默认定义。

本节的其余部分包含一个论证，即这个基于  的  实现实际上满足  契约。 函数式编程的美妙之处之一在于，这种论证可以用纸笔推导出来，使用的就是 关于求值表达式的初始章节 中的求值规则。 在阅读这些论证时思考操作的含义有时会有助于理解。

将 `do` 记法替换为显式使用 `>>=` 可以更容易地应用 `Monad` 规则：

```lean
def seq [Monad m] (f : m (α → β)) (x : Unit → m α) : m β :=
  f >>= fun g =>
  x () >>= fun y =>
  pure (g y)
```

要检查此定义是否遵循同一律，请检查`seq (pure id) (fun () => v) = v` 。 左侧等价于`pure id >>= fun g => (fun () => v) () >>= fun y => pure (g y)` 。 中间的 unit 函数可以立即消除，得到`pure id >>= fun g => v >>= fun y => pure (g y)` 。 利用 `pure` 是 `>>=` 的左单位元这一事实，这等同于`v >>= fun y => pure (id y)` ，即`v >>= fun y => pure y` 。 因为 `fun x => f x` 与 `f` 相同，这等同于`v >>= pure` ，并且利用 `pure` 是 `>>=` 的右单位元这一事实，可以得到`v` 。

这种非正式的推理可以通过一些重新格式化使其更易于阅读。 在下表中，将 “`EXPR1 ={ REASON }= EXPR2`” 读作 “`EXPR1` 与 `EXPR2` 相同，因为 `REASON`”：

 is a left identity of `>>=`

Reduce the call to

 is the same as

 is a right identity of `>>=`

要检查它是否遵循函数复合律，请检查`pure (· ∘ ·) <*> u <*> v <*> w = u <*> (v <*> w)` 。 第一步是用 `seq` 的这个定义替换 `<*>`。 之后，使用 `Monad` 契约中的同一律和结合律规则进行一系列（有点长）步骤，足以从一个推导到另一个：

Definition of

 is a left identity of `>>=`

Insertion of parentheses for clarity

Associativity of `>>=`

 is a left identity of `>>=`

Associativity of `>>=`

 is a left identity of `>>=`

Definition of function composition

Time to start moving backwards!  is a left identity of `>>=`

Associativity of `>>=`

Associativity of `>>=`

This includes the definition of

This also includes the definition of

要检查对纯操作进行排序是否等同于无操作：

Replacing  with its definition

 is a left identity of `>>=`

 is a left identity of `>>=`

最后，要检查纯操作的顺序是否不影响结果：

Definition of

 is a left identity of `>>=`

Clever replacement of one expression by an equivalent one that makes the rule match

 is a left identity of `>>=`

Definition of

这证明了 `Monad` 扩展 `Applicative` 的定义是合理的，其中 `seq` 的默认定义如下：

```lean
class Monad (m : Type → Type) extends Applicative m where
  bind : m α → (α → m β) → m β
  seq f x :=
    bind f fun g =>
    bind (x ()) fun y =>
    pure (g y)
```

`Applicative` 自己的 `map` 默认定义意味着每个 `Monad` 实例也会自动生成 `Applicative` 和 `Functor` 实例。

### 附加规定 {#additional-stipulations}

除了遵守与每个类型类相关的单独契约外，`Functor`、`Applicative` 和 `Monad` 的组合实现应该与这些默认实现等效地工作。 换句话说，同时提供 `Applicative` 和 `Monad` 实例的类型，其 `seq` 实现不应与 `Monad` 实例生成的默认实现版本有不同的工作方式。 这一点很重要，因为多态函数可能会被重构，用等效的 `<*>` 替换 `>>=` 的使用，或者用等效的 `>>=` 替换 `<*>` 的使用。 这种重构不应改变使用此代码的程序的含义。

这条规则解释了为什么不应使用 `Validate.andThen` 在 `Monad` 实例中实现`bind` 。 就其本身而言，它遵守单子契约。 然而，当它被用来实现 `seq` 时，其行为与 `seq` 本身并不等效。 为了看看它们的区别，以两个都返回错误的计算为例。 首先看一个应该返回两个错误的例子，一个来自验证函数（这也可能源于函数的先前参数），另一个来自验证参数：

```lean
def notFun : Validate String (Nat → String) :=
  .errors { head := "First error", tail := [] }

def notArg : Validate String Nat :=
  .errors { head := "Second error", tail := [] }
```

将它们与 `Validate` 的 `Applicative` 实例中的 `<*>` 版本结合使用，会导致两个错误都报告给用户：

```lean
notFun <*> notArg
===>
match notFun with
| .ok g => g <$> notArg
| .errors errs =>
  match notArg with
  | .ok _ => .errors errs
  | .errors errs' => .errors (errs ++ errs')
===>
match notArg with
| .ok _ =>
  .errors { head := "First error", tail := [] }
| .errors errs' =>
  .errors ({ head := "First error", tail := [] } ++ errs')
===>
.errors
  ({ head := "First error", tail := [] } ++
   { head := "Second error", tail := []})
===>
.errors {
  head := "First error",
  tail := ["Second error"]
}
```

使用 `>>=` 实现的 `seq` 版本（这里重写为`andThen` ），结果只有第一个错误可用：

```lean
seq notFun (fun () => notArg)
===>
notFun.andThen fun g =>
notArg.andThen fun y =>
pure (g y)
===>
match notFun with
| .errors errs => .errors errs
| .ok val =>
  (fun g =>
    notArg.andThen fun y =>
    pure (g y)) val
===>
.errors { head := "First error", tail := [] }
```

## 选择子 {#alternative}

### 从失败中恢复 {#alternative-recovery}

`Validate` 还可以用于当输入有多种可接受方式的情况。 对于输入表单`RawInput` ，实现来自遗留系统的约定的替代业务规则集合可能如下：

1. 所有人类用户必须提供四位数的出生年份。
2. 由于旧记录不完整，1970年以前出生的用户不需要提供姓名。
3. 1970年以后出生的用户必须提供姓名。
4. 公司应输入 `"FIRM"` 作为其出生年份并提供公司名称。

对于出生于1970年的用户，没有做出特别的规定。 预计他们要么放弃，要么谎报出生年份，要么打电话咨询。 公司认为这是可以接受的经营成本。

以下归纳类型捕获了可以从这些既定规则中生成的值：

```lean
abbrev NonEmptyString := {s : String // s ≠ ""}

inductive LegacyCheckedInput where
  | humanBefore1970 :
    (birthYear : {y : Nat // y > 999 ∧ y < 1970}) →
    String →
    LegacyCheckedInput
  | humanAfter1970 :
    (birthYear : {y : Nat // y > 1970}) →
    NonEmptyString →
    LegacyCheckedInput
  | company :
    NonEmptyString →
    LegacyCheckedInput
deriving Repr
```

然而，一个针对这些规则的验证器会更复杂，因为它必须处理所有三种情况。 虽然可以将其写成一系列嵌套的 `if` 表达式，但更容易的方式是独立设计这三种情况，然后再将它们组合起来。 这需要一种在保留错误信息的同时从失败中恢复的方法：

```lean
def Validate.orElse
    (a : Validate ε α)
    (b : Unit → Validate ε α) :
    Validate ε α :=
  match a with
  | .ok x => .ok x
  | .errors errs1 =>
    match b () with
    | .ok x => .ok x
    | .errors errs2 => .errors (errs1 ++ errs2)
```

这种从失败中恢复的模式非常常见，以至于 Lean 为此内置了一种语法，并将其附加到了一个名为 `OrElse` 的类型类上：

```lean
class OrElse (α : Type) where
  orElse : α → (Unit → α) → α
```

表达式 `E1 <|> E2` 是 `OrElse.orElse E1 (fun () => E2)` 的简写形式。 `Validate` 的 `OrElse` 实例允许使用这种语法去进行错误恢复：

```lean
instance : OrElse (Validate ε α) where
  orElse := Validate.orElse
```

`LegacyCheckedInput` 的验证器可以由每个构造子的验证器构建而成。 对于公司的规则，规定了其出生年份应为字符串`"FIRM"` ，且名称应为非空。 然而，构造子 `LegacyCheckedInput.company` 根本没有出生年份的表示，因此无法通过 `<*>` 去轻松执行此操作。 关键是使用一个带有 `<*>` 的函数，该函数忽略其参数。

检查布尔条件成立而不将此事实的任何证据记录在类型中，可以通过 `checkThat` 来完成：

```lean
def checkThat (condition : Bool)
    (field : Field) (msg : String) :
    Validate (Field × String) Unit :=
  if condition then pure () else reportError field msg
```

`checkCompany` 的这个定义使用了`checkThat` ，然后丢弃了结果中的 `Unit` 值：

```lean
def checkCompany (input : RawInput) :
    Validate (Field × String) LegacyCheckedInput :=
  pure (fun () name => .company name) <*>
    checkThat (input.birthYear == "FIRM")
      "birth year" "FIRM if a company" <*>
    checkName input.name
```

然而，这个定义相当嘈杂。 它可以通过两种方式简化。 第一种是将第一次使用的 `<*>` 替换为一个专门的版本，该版本会自动忽略第一个参数返回的值，称为 `*>`。 这个运算符也由一个名为 `SeqRight` 的类型类控制，`E1 *> E2` 是 `SeqRight.seqRight E1 (fun () => E2)` 的语法糖：

```lean
class SeqRight (f : Type → Type) where
  seqRight : f α → (Unit → f β) → f β
```

`seqRight` 有一个基于 `seq` 的默认实现：`seqRight (a : f α) (b : Unit → f β) : f β := pure (fun _ x => x) <*> a <*> b ()`。

使用`seqRight` ，`checkCompany` 变得更简单：

```lean
def checkCompany (input : RawInput) :
    Validate (Field × String) LegacyCheckedInput :=
  checkThat (input.birthYear == "FIRM")
    "birth year" "FIRM if a company" *>
  pure .company <*> checkName input.name
```

还有一种简化是可能的。 对于每个`Applicative` ，`pure f <*> E` 等价于`f <$> E` 。 换句话说，使用 `seq` 来应用一个通过 `pure` 放入 `Applicative` 类型的函数是大材小用，该函数本可以直接使用 `Functor.map` 来应用。 这种简化产生：

```lean
def checkCompany (input : RawInput) :
    Validate (Field × String) LegacyCheckedInput :=
  checkThat (input.birthYear == "FIRM")
    "birth year" "FIRM if a company" *>
  .company <$> checkName input.name
```

`LegacyCheckedInput` 的其余两个构造子对其字段使用子类型。 一个用于检查子类型的通用工具将使这些更容易阅读：

```lean
def checkSubtype {α : Type} (v : α) (p : α → Prop) [Decidable (p v)]
    (err : ε) : Validate ε {x : α // p x} :=
  if h : p v then
    pure ⟨v, h⟩
  else
    .errors { head := err, tail := [] }
```

在函数的参数列表中，类型类 `[Decidable (p v)]` 出现在参数 `v` 和 `p` 的规范之后是很重要的。 否则，它将引用一组额外的自动隐式参数，而不是手动提供的值。 `Decidable` 实例允许使用 `if` 检查命题`p v` 。

两种人类情况不需要任何额外的工具：

```lean
def checkHumanBefore1970 (input : RawInput) :
    Validate (Field × String) LegacyCheckedInput :=
  (checkYearIsNat input.birthYear).andThen fun y =>
    .humanBefore1970 <$>
      checkSubtype y (fun x => x > 999 ∧ x < 1970)
        ("birth year", "less than 1970") <*>
      pure input.name
```

```lean
def checkHumanAfter1970 (input : RawInput) :
    Validate (Field × String) LegacyCheckedInput :=
  (checkYearIsNat input.birthYear).andThen fun y =>
    .humanAfter1970 <$>
      checkSubtype y (· > 1970)
        ("birth year", "greater than 1970") <*>
      checkName input.name
```

三种情况的验证器可以使用 `<|>` 组合：

```lean
def checkLegacyInput (input : RawInput) :
    Validate (Field × String) LegacyCheckedInput :=
  checkCompany input <|>
  checkHumanBefore1970 input <|>
  checkHumanAfter1970 input
```

成功的情况返回 `LegacyCheckedInput` 的构造子，正如预期的那样：

```lean
#eval checkLegacyInput ⟨"Johnny's Troll Groomers", "FIRM"⟩
```

> **Output**
>
> ```text
> Validate.ok (LegacyCheckedInput.company "Johnny's Troll Groomers")
> ```

```lean
#eval checkLegacyInput ⟨"Johnny", "1963"⟩
```

> **Output**
>
> ```text
> Validate.ok (LegacyCheckedInput.humanBefore1970 1963 "Johnny")
> ```

```lean
#eval checkLegacyInput ⟨"", "1963"⟩
```

> **Output**
>
> ```text
> Validate.ok (LegacyCheckedInput.humanBefore1970 1963 "")
> ```

最糟糕的输入返回所有可能的失败：

```lean
#eval checkLegacyInput ⟨"", "1970"⟩
```

> **Output**
>
> ```text
> Validate.errors
>   { head := ("birth year", "FIRM if a company"),
>     tail := [("name", "Required"),
>              ("birth year", "less than 1970"),
>              ("birth year", "greater than 1970"),
>              ("name", "Required")] }
> ```

### Alternative 类 {#Alternative}

许多类型支持失败和恢复的概念。 来自 在各种单子中求值算术表达式 一节中的  单子就是这样一种类型， 也是。 两者都支持失败而不提供原因（不像  和 ，它们需要一些关于出了什么问题的指示）。

`Alternative` 类描述了具有用于失败和恢复的额外运算符的应用函子：

```lean
class Alternative (f : Type → Type) extends Applicative f where
  failure : f α
  orElse : f α → (Unit → f α) → f α
```

就像 `Add α` 的实现者免费获得 `HAdd α α α` 实例一样，`Alternative` 的实现者免费获得 `OrElse` 实例：

```lean
instance [Alternative f] : OrElse (f α) where
  orElse := Alternative.orElse
```

`Option` 的 `Alternative` 实现保留第一个非 `none` 参数：

```lean
instance : Alternative Option where
  failure := none
  orElse
    | some x, _ => some x
    | none, y => y ()
```

同样，`Many` 的实现遵循 `Many.union` 的一般结构，由于导致惰性的 `Unit` 参数放置位置不同而略有差异：

```lean
def Many.orElse : Many α → (Unit → Many α) → Many α
  | .none, ys => ys ()
  | .more x xs, ys => .more x (fun () => orElse (xs ()) ys)

instance : Alternative Many where
  failure := .none
  orElse := Many.orElse
```

像其他类型类一样，`Alternative` 能够定义适用于实现 `Alternative` 的 *任何* 应用函子的各种操作。 其中最重要的是`guard` ，当可判定命题为假时，它会导致`failure` ：

```lean
def guard [Alternative f] (p : Prop) [Decidable p] : f Unit :=
  if p then
    pure ()
  else failure
```

在单子程序中提前终止执行非常有用。 在 `Many` 中，它可以用来过滤掉搜索的整个分支，如下面的程序计算自然数的所有偶数除数：

```lean
def Many.countdown : Nat → Many Nat
  | 0 => .none
  | n + 1 => .more n (fun () => countdown n)

def evenDivisors (n : Nat) : Many Nat := do
  let k ← Many.countdown (n + 1)
  guard (k % 2 = 0)
  guard (n % k = 0)
  pure k
```

在 `20` 上运行它会产生预期的结果：

```lean
#eval (evenDivisors 20).takeAll
```

> **Output**
>
> ```text
> [20, 10, 4, 2]
> ```

### 练习 {#Alternative-exercises}

#### 提高验证友好性 {#improve-validation-friendliness}

使用 `<|>` 的 `Validate` 程序返回的错误可能难以阅读，因为包含在错误列表中仅仅意味着可以通过 *某些* 代码路径到达该错误。 可以使用更结构化的错误报告来更准确地指导用户完成该过程：

- 将  中的  替换为裸类型变量，然后更新  和  实例的定义，仅要求有一个可用的  实例。
- 定义一个函数 ，它转换验证运行中的所有错误。
- 使用数据类型  来表示错误，重写遗留验证系统以跟踪其通过三个备选方案的路径。
- 编写一个函数 ，输出  累积的警告和错误的对用户友好的视图。

```lean
inductive TreeError where
  | field : Field → String → TreeError
  | path : String → TreeError → TreeError
  | both : TreeError → TreeError → TreeError

instance : Append TreeError where
  append := .both
```

## 宇宙 {#universe-levels}

为了简化，本书到目前为止略去了 Lean 的一个重要特性：*宇宙 (Universes)*。 宇宙是一种对其他类型进行分类的类型。 其中两个是我们熟悉的：`Type` 和 `Prop`。 `Type` 分类了普通类型，例如`Nat` 、`String`、`Int → String × Char` 和`IO Unit` 。 `Prop` 分类了可能为真或假的命题，例如 `"nisse" = "elf"` 或 `3 > 2`。 `Prop` 的类型是 `Type`：

```lean
#check Prop
```

> **Output**
>
> ```text
> Prop : Type
> ```

出于技术原因，我们需要比这两个更多的宇宙。 具体而言，`Type` 本身不能是一个 `Type`。 这会导致逻辑悖论的产生，并削弱 Lean 作为定理证明器的实用性。

对此的正式论证被称为 *吉拉德悖论 (Girard's Paradox)*。 它与一个更著名的悖论有关，称为 *罗素悖论 (Russell's Paradox)*，该悖论用于展示早期版本的集合论是不一致的。 在这些集合论中，一个集合可以通过一个属性来定义。 例如，所有红色事物的集合，所有水果的集合，所有自然数的集合，甚至所有集合的集合。 给定一个集合，可以询问一个给定的元素是否被包含在其中。 例如，一只蓝色的鸟不会被包含在所有红色事物的集合中，但所有红色事物的集合被包含在所有集合的集合中。 实际上，所有集合的集合甚至包含其自身。

那么，所有不包含自身的集合的集合呢？ 它包含所有红色事物的集合，因为所有红色事物的集合本身并不是红色的。 它不包含所有集合的集合，因为所有集合的集合包含自身。 但它是否包含自身呢？ 如果它包含自身，那么它就不能包含自身。 但如果它不包含自身，那么它就必须包含自身。

这是一个矛盾，表明了初始的假设存在问题。 具体而言，允许通过提供任意属性来构造集合的做法过于强大。 集合论的后续版本限制了集合的构造以消除这种悖论。

在那些可以将类型 `Type` 分配给 `Type` 的依赖类型理论的版本中，可以构建一个相关的悖论。 为了确保 Lean 具有自洽的逻辑基础并且能够被用作数学工具，`Type` 需要有其他类型。 这个类型称为 `Type 1`：

```lean
#check Type
```

> **Output**
>
> ```text
> Type : Type 1
> ```

类似地，`Type 1` 是一个 `Type 2`， `Type 2` 是一个 `Type 3`， `Type 3` 是一个 `Type 4`，等等。

函数类型占据了可以同时包含参数类型和返回类型的最小宇宙。 这意味着  是一个 `Type`，`Type → Type` 是一个 `Type 1`，而 `Type 3` 是一个 `Type 1 → Type 2`。

这个规则有一个例外。 如果一个函数的返回类型是 `Prop`，那么即使参数在更大的宇宙中，例如 `Type` 或甚至 `Type 1`，整个函数类型也在 `Prop` 中。 具体而言，这意味着具有普通类型的值的谓词在 `Prop` 中。 例如，类型 `(n : Nat) → n = n + 0` 表示了从一个 `Nat` 到它等于自身加零的证据的函数。 尽管 `Nat` 在 `Type` 中，根据这个规则，这个函数类型在 `Prop` 中。 同样，尽管 `Type` 在 `Type 1` 中，函数类型 `Type → 2 + 2 = 4` 仍在 `Prop` 中。

### 用户定义类型 {#inductive-type-universes}

结构体和归纳数据类型可以声明为存在于特定的宇宙中。 Lean 随后会检查每个数据类型是否通过位于足够大的宇宙中来避免悖论，从而防止它包含其自身的类型。 例如，在以下声明中，`MyList` 被声明为驻留在 `Type` 中，而它的类型参数 `α` 也是如此：

```lean
inductive MyList (α : Type) : Type where
  | nil : MyList α
  | cons : α → MyList α → MyList α
```

`MyList` 本身是一个 `Type → Type`。 这意味着它不能用于包含实际类型，因为那样的话它的参数将会是 `Type`，也就是一个 `Type 1`：

```lean
def myListOfNat : MyList Type :=
  .cons Nat .nil
```

> **Lean Error**
>
> ```text
> Application type mismatch: The argument
>   Type
> has type
>   Type 1
> of sort `Type 2` but is expected to have type
>   Type
> of sort `Type 1` in the application
>   MyList Type
> ```

更新 `MyList` 使其参数为一个 `Type 1`，这会导致该定义被 Lean 拒绝：

```lean
inductive MyList (α : Type 1) : Type where
  | nil : MyList α
  | cons : α → MyList α → MyList α
```

> **Lean Error**
>
> ```text
> Invalid universe level in constructor `MyList.cons`: Parameter has type
>   α
> at universe level
>   2
> which is not less than or equal to the inductive type's resulting universe level
>   1
> ```

发生此错误的原因是，类型为 `α` 的 `cons` 的参数来自一个比 `MyList` 更大的宇宙。 将 `MyList` 本身置于 `Type 1` 中可以解决这个问题，但代价是 `MyList` 本身在需要 `Type` 的内容中变得不便使用。

决定某种数据类型是否被允许的具体规则有些复杂。 通常来说，最简单的方法是，从其最大的参数所属的宇宙与自身所属的宇宙相同的数据类型开始。 然后，如果 Lean 拒绝了该定义，那就将其层级增加一级，这通常会奏效。

### 宇宙多态 {#universe-polymorphism}

在特定的宇宙中定义一个数据类型可能会导致代码重复。 将 `MyList` 置于 `Type → Type` 中意味着它不能被用于实际的类型列表。 将它放在 `Type 1 → Type 1` 内意味着它不能用于类型列表的列表。 与其复制粘贴数据类型以在 `Type`、`Type 1`、`Type 2` 等中创建不同版本，不如使用一种称为 *宇宙多态* 的特性来编写单个可以在任意这些宇宙中实例化的定义。

普通的多态类型在定义中使用变量来表示类型。 这使得 Lean 可以以不同的方式填充这些变量，从而使这些定义可以与各种类型一起使用。 同样，宇宙多态性允许变量在定义中表示宇宙，使得 Lean 可以以不同的方式去填充它们，以便可以用于各种宇宙。 正如类型参数通常用希腊字母命名一样，宇宙参数通常命名为 `u`、`v` 和 `w`。

`MyList` 的这个定义没有指定特定的宇宙层级，而是使用变量 `u` 来表示任意层级。 如果最终的数据类型与 `Type` 一起使用，那么 `u` 是 `0`；如果与 `Type 3` 一起使用，那么 `u` 是 `3`：

```lean
inductive MyList (α : Type u) : Type u where
  | nil : MyList α
  | cons : α → MyList α → MyList α
```

通过这个定义，`MyList` 的相同定义可以用于包含实际的自然数以及自然数类型本身：

```lean
def myListOfNumbers : MyList Nat :=
  .cons 0 (.cons 1 .nil)

def myListOfNat : MyList Type :=
  .cons Nat .nil
```

它甚至可以包含其自身：

```lean
def myListOfList : MyList (Type → Type) :=
  .cons MyList .nil
```

这似乎使得写出一个逻辑悖论成为可能。 毕竟，宇宙系统的全部意义在于排除自指类型。 然而，在幕后，每次出现 `MyList` 时都会提供一个宇宙层级的参数。 本质上，`MyList` 的宇宙多态定义在每个层级创建了数据类型的一个 *副本*，层级参数选择要使用哪个副本。 这些层级参数使用一个点和大括号书写，例如`MyList.{0} : Type → Type` ，`MyList.{1} : Type 1 → Type 1`，和`MyList.{2} : Type 2 → Type 2` 。

明确地写出所有层次，之前的例子变成了：

```lean
def myListOfNumbers : MyList.{0} Nat :=
  .cons 0 (.cons 1 .nil)

def myListOfNat : MyList.{1} Type :=
  .cons Nat .nil

def myListOfList : MyList.{1} (Type → Type) :=
  .cons MyList.{0} .nil
```

当一个宇宙多态定义接受了多个类型作为参数时，最好给每个参数赋予其自己的层级变量，以实现最大的灵活性。 例如，一个带有单个层级参数的 `Sum` 版本可以写成如下形式：

```lean
inductive Sum (α : Type u) (β : Type u) : Type u where
  | inl : α → Sum α β
  | inr : β → Sum α β
```

这个定义可以在多个层级上使用：

```lean
def stringOrNat : Sum String Nat := .inl "hello"

def typeOrType : Sum Type Type := .inr Nat
```

但是，它要求两个参数位于同一个宇宙内：

```lean
def stringOrType : Sum String Type := .inr Nat
```

> **Lean Error**
>
> ```text
> Application type mismatch: The argument
>   Type
> has type
>   Type 1
> of sort `Type 2` but is expected to have type
>   Type
> of sort `Type 1` in the application
>   Sum String Type
> ```

通过为两个类型参数的宇宙层级使用不同的变量，并声明生成的数据类型是两者中最大的层级，这可以使该数据类型更加灵活：

```lean
inductive Sum (α : Type u) (β : Type v) : Type (max u v) where
  | inl : α → Sum α β
  | inr : β → Sum α β
```

这使得 `Sum` 可以与来自不同宇宙的参数一起使用：

```lean
def stringOrType : Sum String Type := .inr Nat
```

在 Lean 需要宇宙层级的位置，以下任意一种都是被允许的：

- 具体的层级，如 `0` 或 `1`
- 代表层级的变量，如 `u` 或 `v`
- 两个层级的最大值，写作 `max` 应用于这些层级
- 层级增加，写作 `+ 1`

#### 编写宇宙多态定义 {#writing-universe-polymorphic-definitions}

到目前为止，本书中定义的每种数据类型都在 `Type` 中，即最小的数据宇宙。 在展示 Lean 标准库中的多态数据类型时，例如 `List` 和`Sum` ，本书创建了它们的非宇宙多态的版本。 实际的版本使用了宇宙多态性来实现类型层级和非类型层级程序之间的代码复用。

在编写宇宙多态类型时，有一些通用的指导准则需要遵守。 首先，独立的类型参数应具有不同的宇宙变量，这使得多态定义能够与更多种类的参数一起使用，从而增加代码复用的可能性。 其次，整个类型本身通常要么位于所有宇宙变量的最大值，要么位于比这个最大值大一的层级。 先尝试使用两者中较小的那个。 最后，最好将新类型放在一个尽可能小的宇宙中，这使得它在其他内容中可以更灵活地使用。 非多态类型，如 `Nat` 和`String` ，可以直接放在 `Type 0` 中。

#### `Prop` 和多态 {#prop-and-polymorphism}

就像 `Type`、`Type 1` 等描述了对程序和数据进行分类的类型一样，`Prop` 则用于对逻辑命题进行分类。 `Prop` 中的类型描述了什么可以作为令人信服的证据以证明一个陈述的真。 命题在许多方面与普通类型相似：它们可以被归纳地声明，它们可以有构造子，并且函数也可以将命题作为参数。 然而，与数据类型不同的是，通常来说，为证明陈述的真实性所提供的 *那个* 证据的具体内容并不重要，重要的是提供了 *那个* 证据。 另一方面，程序不仅要返回一个`Nat` ，而且要返回 *正确的`Nat`* ，这一点非常重要。

`Prop` 位于宇宙层级体系的底部，且 `Prop` 的类型是 `Type`。 这意味着 `Prop` 适合作为 `List` 的一个参数，原因和 `Nat` 一样。 命题列表的类型是`List Prop` ：

```lean
def someTruePropositions : List Prop := [
  1 + 1 = 2,
  "Hello, " ++ "world!" = "Hello, world!"
]
```

显式地填写宇宙参数表明了 `Prop` 是一个 `Type`：

```lean
def someTruePropositions : List.{0} Prop := [
  1 + 1 = 2,
  "Hello, " ++ "world!" = "Hello, world!"
]
```

在幕后，`Prop` 和 `Type` 被统一到一个称为 `Sort` 的层级体系中。 `Prop` 与 `Sort 0` 相同，`Type 0` 是 `Sort 1`，`Type 1` 是 `Sort 2`，依此类推。 实际上，`Type u` 就是 `Sort (u+1)`。 在使用 Lean 编写程序时，这通常并不相关，但它可能有时会出现在错误消息中，并解释 `CoeSort` 类的名称。 此外，将 `Prop` 作为 `Sort 0` 可以使得一个额外的宇宙运算符变得有用。 宇宙级别 `imax u v` 在 `v` 为 `0` 时为 `0`，否则为 `u` 或 `v` 中较大的那个。 结合 `Sort`，这使得在编写代码时可以使用一个特殊规则，该规则允许返回 `Prop` 的函数在 `Prop` 和 `Type` 宇宙之间尽可能地具有可移植性。

### 多态的实际应用 {#polymorphism-in-practice}

在本书的其余部分，多态数据类型、结构体和类的定义将使用宇宙多态性，以便与 Lean 的标准库保持一致。 这将使`Functor` 、`Applicative` 和 `Monad` 类的完整展示与它们的实际定义完全一致。

## 完整定义 {#complete-definitions}

现在所有相关的语言特性都已介绍完毕，本节将讲述 Lean 的标准库中`Functor` 、`Applicative` 和 `Monad` 的完整、准确的定义。 为了便于理解，没有任何细节会被省略。

### 函子 {#complete-functor-definition}

`Functor` 类的完整定义使用了宇宙多态性和默认方法实现：

```lean
class Functor (f : Type u → Type v) : Type (max (u+1) v) where
  map : {α β : Type u} → (α → β) → f α → f β
  mapConst : {α β : Type u} → α → f β → f α :=
    Function.comp map (Function.const _)
```

在这个定义中，`Function.comp` 是函数复合，通常用 `∘` 运算符表示。 `Function.const` 是 *常量函数*，它是一个忽略第二个参数的二元函数。 将该函数应用于仅一个参数上时，会生成一个总是返回相同值的函数，这在 API 需要一个函数但程序不需要根据不同参数去计算不同结果时非常有用。 一个简单版本的 `Function.const` 可以编写如下：

```lean
def simpleConst  (x : α) (_ : β) : α := x
```

将其与一个参数一起使用作为 `List.map` 的函数参数可以演示它的实用性：

```lean
#eval [1, 2, 3].map (simpleConst "same")
```

> **Output**
>
> ```text
> ["same", "same", "same"]
> ```

实际的函数具有以下签名：

> **Output**
>
> ```text
> Function.const.{u, v} {α : Sort u} (β : Sort v) (a : α) : β → α
> ```

这里，类型参数 `β` 是一个显式参数，因此 `mapConst` 的默认定义提供了一个 `_` 参数，这个参数指示着 Lean 去找到一个唯一的类型来传递给`Function.const` ，以使程序通过类型检查。 `Function.comp map (Function.const _)` 等价于`fun (x : α) (y : f β) => map (fun _ => x) y` 。

`Functor` 类型类所处的宇宙是 `u+1` 和 `v` 中较大的一个。 这里，`u` 是作为 `f` 所接受的参数的宇宙层级，而 `v` 是 `f` 返回的宇宙。 要理解实现了 `Functor` 类型类的结构为何必须处于比 `u` 更大的宇宙中，请从该类的简化定义开始：

```lean
class Functor (f : Type u → Type v) : Type (max (u+1) v) where
  map : {α β : Type u} → (α → β) → f α → f β
```

该类型类的结构类型等同于以下的归纳类型：

```lean
inductive Functor (f : Type u → Type v) : Type (max (u+1) v) where
  | mk : ({α β : Type u} → (α → β) → f α → f β) → Functor f
```

作为参数传递给 `mk` 的 `map` 方法的实现包含着一个函数，该函数将 `Type u` 中的两个类型作为参数。 这意味着函数本身的类型在 `Type (u+1)` 中，因此 `Functor` 也必须至少处于 `u+1` 层级。 类似地，函数的其他参数的类型是通过应用 `f` 构建的，所以它们也必须至少在 `v` 级别。 本节中的所有类型类都具有这一属性。

### 应用类型类 {#complete-applicative-definition}

`Applicative` 类型类实际上是由多个较小的类构成的，其中每个较小的类都包含着一些相关的方法。 首先是 `Pure` 和`Seq` ，它们分别包含着 `pure` 和 `seq` 方法：

```lean
class Pure (f : Type u → Type v) : Type (max (u+1) v) where
  pure {α : Type u} : α → f α
```

```lean
class Seq (f : Type u → Type v) : Type (max (u+1) v) where
  seq : {α β : Type u} → f (α → β) → (Unit → f α) → f β
```

除了这些之外，`Applicative` 还依赖于 `SeqRight` 以及一个类似的 `SeqLeft` 类：

```lean
class SeqRight (f : Type u → Type v) : Type (max (u+1) v) where
  seqRight : {α β : Type u} → f α → (Unit → f β) → f β
```

```lean
class SeqLeft (f : Type u → Type v) : Type (max (u+1) v) where
  seqLeft : {α β : Type u} → f α → (Unit → f β) → f α
```

 函数在关于选择子和验证的小节中介绍过，从作用的角度来看，它是最容易理解的。 ，其去除语法糖后的形式为 ，可以理解为先执行 ，然后执行 ，最终仅保留  的结果。  的作用可能导致  未被执行，或被多次运行。 实际上，如果  有一个  实例，那么  等价于 `do let _ ← E1; E2`，但  可以与像  这样不是单子的类型一起使用。

它的近亲 `seqLeft` 非常相似，只不过其返回的是最左边的表达式的值。 `E1 <* E2` 被去除语法糖后的形式为`SeqLeft.seqLeft E1 (fun () => E2)` 。 `SeqLeft.seqLeft` 的类型是`f α → (Unit → f β) → f α` ，与 `seqRight` 的类型相同，只是它返回`f α` 。 `E1 <* E2` 可以理解为一个先执行`E1` ，然后执行`E2` ，最后返回 `E1` 的原始结果的程序。 如果 `f` 有一个 `Monad` 实例，那么 `E1 <* E2` 等价于 `do let x ← E1; _ ← E2; pure x`。 通常来说，`seqLeft` 在验证或类似解析器的工作流程中，可用于为一个值指定的额外条件而不改变该值本身。

`Applicative` 的定义扩展自所有这些类，以及`Functor` ：

```lean
class Applicative (f : Type u → Type v)
    extends Functor f, Pure f, Seq f, SeqLeft f, SeqRight f where
  map      := fun x y => Seq.seq (pure x) fun _ => y
  seqLeft  := fun a b => Seq.seq (Functor.map (Function.const _) a) b
  seqRight := fun a b => Seq.seq (Functor.map (Function.const _ id) a) b
```

完整定义 `Applicative` 只需要 `pure` 和 `seq` 的定义。 这是因为`Functor` 、`SeqLeft` 和 `SeqRight` 的所有方法都有默认定义。 `Functor` 的 `mapConst` 方法有一个基于 `Functor.map` 的自己的默认实现。 这些默认实现只应被行为上等价但更高效的新函数覆盖。 默认实现应被视为正确性的规范以及自动创建的代码。

`seqLeft` 的默认实现非常简洁。 将其中一些名称替换为它们的语法糖或它们的定义可以提供另一种视角，因此：

```lean
Seq.seq (Functor.map (Function.const _) a) b
```

变成了

```lean
fun a b => Seq.seq ((fun x _ => x) <$> a) b
```

`(fun x _ => x) <$> a` 应该如何理解？ 这里，`a` 的类型是`f α` ，且 `f` 是一个函子。 如果 `f` 是`List` ，那么 `(fun x _ => x) <$> [1, 2, 3]` 的求值结果为 `[fun _ => 1, fun _ => 2, fun _ => 3`。 如果 `f` 是`Option` ，那么 `(fun x _ => x) <$> some "hello"` 的求值结果为`some (fun _ => "hello")` 。 在每种情况下，函子中的值都被替换为忽略其参数并返回原始值的函数。 当与 `seq` 组合时，该函数会舍弃 `seq` 的第二个参数的值。

`seqRight` 的默认实现非常相似，只不过 `Function.const` 有一个额外的参数`id` 。 这个定义可以类似地理解，首先引入一些标准的语法糖，然后用它们的定义替换一些名称：

```lean
fun a b => Seq.seq (Functor.map (Function.const _ id) a) b
===>
fun a b => Seq.seq ((fun _ => id) <$> a) b
===>
fun a b => Seq.seq ((fun _ => fun x => x) <$> a) b
===>
fun a b => Seq.seq ((fun _ x => x) <$> a) b
```

`(fun _ x => x) <$> a` 应该如何理解？ 同样地，例子很有用。 `fun _ x => x) <$> [1, 2, 3]` 等价于`[fun x => x, fun x => x, fun x => x]` ，而 `(fun _ x => x) <$> some "hello"` 等价于`some (fun x => x)` 。 换句话说，`(fun _ x => x) <$> a` 保留了 `a` 的整体形状，但每个值都被恒等函数替换。 从作用的角度来看，`a` 的副作用发生了，但是当它与 `seq` 一起使用时，其值会被丢弃。

### 单子 {#complete-monad-definition}

正如 `Applicative` 的组成操作被分成各自的类型类一样，`Bind` 也有它自己的类型类：

```lean
class Bind (m : Type u → Type v) where
  bind : {α β : Type u} → m α → (α → m β) → m β
```

`Monad` 扩展自`Applicative` ，以及`Bind` ：

```lean
class Monad (m : Type u → Type v) : Type (max (u+1) v)
    extends Applicative m, Bind m where
  map      f x := bind x (Function.comp pure f)
  seq      f x := bind f fun y => Functor.map y (x ())
  seqLeft  x y := bind x fun a => bind (y ()) (fun _ => pure a)
  seqRight x y := bind x fun _ => y ()
```

从整个层级结构中追踪继承的方法和默认方法的集合可以看出，一个 `Monad` 实例只需要实现 `bind` 和`pure` 。 换句话说，`Monad` 实例会自动生成`seq` 、`seqLeft`、`seqRight`、`map` 和 `mapConst` 的实现。 从 API 边界的角度来看，任何具有 `Monad` 实例的类型都会获得`Bind` 、`Pure`、`Seq`、`Functor`、`SeqLeft` 和 `SeqRight` 的实例。

### 练习 {#complete-functor-applicative-monad-exercises}

1. 通过研究诸如 `Option` 和 `Except` 等例子来理解 `Monad` 中`map` 、`seq`、`seqLeft` 和 `seqRight` 的默认实现。换句话说，将它们对 `bind` 和 `pure` 的定义去替换默认定义，并简化它们以恢复手写版本的`map` 、`seq`、`seqLeft` 和`seqRight` 。
2. 在纸上或文本文件中，向自己证明 `map` 和 `seq` 的默认实现满足 `Functor` 和 `Applicative` 的契约。在这个论证中，你允许使用 `Monad` 契约中的规则以及普通的表达式求值。

## 总结 {#structure-applicative-monad-summary}

### 类型类与结构体 {#type-classes-and-structures}

在幕后，类型类由结构体表示。 定义一个类就是定义一个结构体，并额外创建一个空的实例表。 定义一个实例会创建一个值，该值要么具有该结构体作为其类型，要么是一个可以返回该结构体的函数，并另外在表中添加一个条目。 实例搜索包括通过查询实例表来构建一个实例。 结构体和类都可以为属性提供默认值（即方法的默认实现）。

### 结构体和继承 {#structures-and-inheritance}

结构体可以继承自其他结构体。 在幕后，继承自另一个结构体的结构体将原始结构体的实例作为一个属性。 换句话说，继承是通过复合实现的。 当使用多重继承时，只有附加父结构体中的唯一属性会被使用以避免菱形问题，并且通常用来提取父值的函数则被组织起来构造一个函数。 记录点表示法会考虑结构体继承。

因为类型类只是应用了一些额外自动化的结构体，所以所有这些功能都可以在类型类中使用。 结合默认方法，这可以用来创建一个精细的接口层次结构，但不会给用户带来很大的负担，因为大型类所继承自的小型类可以自动实现。

### 应用函子 {#applicative-functors}

应用函子是具有两个附加操作的函子：

- ，与  中的运算符相同
- ，允许在函子中应用一个函数

虽然单子可以表示具有控制流的任意程序，但应用函子只能从左到右运行函数参数。 由于它们的功能较弱，因此它们对针对于接口所编写的程序提供的控制较少，而方法的实现者则有更大的自由度。 一些有用的类型可以实现`Applicative` ，但无法实现`Monad` 。

实际上，类型类`Functor` 、`Applicative` 和 `Monad` 形成了一个能力层级体系。 在这个层级体系中，从 `Functor` 向 `Monad` 逐级上升，可以编写更强大的程序，但实现更强大类的类型会更少。 多态程序应尽可能使用较弱的抽象，而数据类型应赋予尽可能强大的实例。 这样可以最大限度地提高代码的复用率。 更强大的类型类扩展自较弱的类型类，这意味着 `Monad` 的实现会免费提供 `Functor` 和 `Applicative` 的实现。

每个类都有一组要实现的方法和一个相应的契约，该契约指定了方法的附加规则。 针对这些接口编写的程序期望遵循这些附加规则，如果不遵循，可能会出现错误。 `Functor` 的方法基于 `Applicative` 的默认实现，以及 `Applicative` 的方法基于 `Monad` 的默认实现，都将遵守这些规则。

### 宇宙 {#universes}

为了允许 Lean 既用作编程语言又用作定理证明器，对语言进行一些限制是必要的。 这包括对递归函数的限制，确保它们要么终止，要么被标记为 `partial` 并编写为返回非空类型。 此外，必须不可能将某些类型的逻辑悖论表示为类型。

排除某些悖论的限制之一是每个类型都被分配到一个 *宇宙（Universe）* 中。 宇宙是诸如 `Prop`、`Type`、`Type 1`、`Type 2` 等类型。 这些类型描述了其他类型——就像 `0` 和 `17` 由 `Nat` 描述一样，`Nat` 本身由 `Type` 描述，而 `Type` 由 `Type 1` 描述。 将类型作为参数的函数类型必须是比参数的宇宙更大的宇宙。

因为每个声明的数据类型都有一个宇宙，编写像数据一样使用类型的代码很快就会变得烦人，需要复制粘贴每个多态类型以从 `Type 1` 获取参数。 一种称为 *宇宙多态性（Universe Polymorphism）* 的特性允许 Lean 程序和数据类型将宇宙级别作为参数，就像普通多态性允许程序将类型作为参数一样。 一般来说，Lean 库在实现多态操作库时应使用宇宙多态性。
