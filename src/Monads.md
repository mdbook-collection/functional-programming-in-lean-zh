# 单子 {#monads}

在C#和Kotlin中，`?.`运算符是一种在可能为null的值上查找属性或调用方法的方式。如果接收到`null`，则整个表达式为null。否则，该非`null`值会被用于调用。多个`?.`可以链接起来，在这种情况下，第一个`null`结果将终止查找链。像这样链接null检查比编写和维护深层嵌套的`if`方便得多。

类似地，异常机制比手动检查和传递错误码方便得多。同时，通过使用专用日志记录框架（而不是让每个函数同时返回其日志结果和返回值）可以轻松地完成日志记录。链接的空检查和异常通常要求语言设计者预料到这种用法，而日志记录框架通常利用副作用将记录日志的代码与日志的累积解耦。

## 一个API，多种应用 {#monad-api-examples}

所有这些功能以及更多功能都可以作为通用 API ——  的实例在库代码中实现。Lean 提供了专门的语法，使此 API 易于使用，但也会妨碍理解幕后发生的事情。本章从手动嵌套空检查的细节介绍开始，并由此构建到方便、通用的 API。在此期间，请暂时搁置你的怀疑。

### 检查`none`：避免重复代码 {#example-option-monad}

在Lean中，模式匹配可用于链接空检查。 从列表中获取第一个项可通过可选的索引记号：

结果必须是，因为空列表没有第一个项。 提取第一个和第三个项需要检查每个项都不为：

类似地，提取第一个、第三个和第五个项需要更多检查，以确保这些值不是：

而将第七个项添加到此序列中则开始变得相当难以管理：

这段代码有两个问题：提取数字和检查它们是否全部存在，但第二个问题是通过复制粘贴处理情况的代码来解决的。 通常鼓励将重复的片段提取到辅助函数中：

该辅助函数类似于C#和Kotlin中的`?.`，用于处理值。 它接受两个参数：一个可选值和一个在该值非时应用的函数。 如果第一个参数是，则辅助函数返回。 如果第一个参数不是，则该函数将应用于构造器的内容。

现在，可以使用重写：

在Lean中，作为参数传递时，函数不需要用括号括起来。 以下等价定义使用了更多括号并缩进了函数体：

辅助函数提供了一种让值流过的“管道”，具有特殊缩进的版本更能说明这一事实。 改进的语法可以使其更容易阅读和理解。

#### 中缀运算符 {#defining-infix-operators}

在 Lean 中，可以使用`infix`、`infixl`和`infixr`命令声明中缀运算符，分别用于非结合、左结合和右结合的情况。 当连续多次使用时，**左结合**运算符会将（开）括号堆叠在表达式的左侧。 加法运算符`+`是左结合的，因此等价于。 指数运算符`^`是右结合的，因此等价于。 比较运算符（如`<`）是非结合的，因此`x < y < z`是一个语法错误，需要手动添加括号。

以下声明将声明为中缀运算符：

冒号后面的数字声明了新中缀运算符的**优先级**。 在一般的数学记号中，等价于，即使`+`和`*`都是左结合的。 在 Lean 中，`+`的优先级为 65，`*`的优先级为 70。 优先级更高的运算符应用于优先级较低的运算符之前。 根据`~~>`的声明，`+`和`*`都具有更高的优先级，因此会被首先计算。 通常来说，找出最适合一组运算符的优先级需要一些实验和大量的示例。

在新的中缀运算符后面是一个双箭头`=>`，指定中缀运算符使用的命名的函数。 Lean的标准库使用此功能将`+`和`*`定义为指向和的中缀运算符，从而允许将类型类用于重载中缀运算符。 不过这里的只是一个普通函数。

通过为定义一个中缀运算符，可以被改写成一种，显化检查的“管道”风格的方式：

这种风格在编写较长的函数时更加精炼：

### 错误消息的传递 {#example-except-monad}

像Lean这样的纯函数式语言并没有用于错误处理的内置异常机制，因为抛出或捕获异常超出了表达式逐步求值模型考虑的范围。 然而函数式程序肯定需要处理错误。 在的情况下，用户很可能需要知道列表有多长以及查找失败发生的位置。

这通常通过定义一个——错误或结果——的数据类型，并让带有异常的函数返回此类型来实现：

类型变量表示函数可能产生的错误类型。 调用者需要处理错误和成功两种情况，因此类型变量有点类似Java中需要检查的异常列表。

类似于，可用于指示在列表中找不到项的情况。 此时，错误的类型为：

查找没有越界的值会得到：

> **Output**
>
> ```text
> Except.ok "sea buckthorn"
> ```

查找越界的值将产生：

> **Output**
>
> ```text
> Except.error "Index 4 not found (maximum is 3)"
> ```

单个列表查找可以方便地返回一个值或错误：

然而，连续的两次列表查找则需要处理可能发生的失败情况：

向函数中添加另一个列表查找需要额外的错误处理：

再继续添加一个列表查找则开始变得相当难以管理：

同样，一个通用的模式可以提取为一个辅助函数。 函数中的每一步都会检查错误，并只有在成功的情况下才进行之后的计算。 可以为定义的新版本：

与一样，该允许更简洁地定义：

在和情况下，都有两个重复的模式：每一步都有对中间结果的检查，并已提取为；有最终的成功结果，分别是或。 为了方便起见，成功的情况可提取为辅助函数：

类似地，失败的情况可提取为辅助函数：

和使得可读性更好：

在为添加中缀运算符后，可以和返回的版本一样简洁：

该技术同样适用于更长的函数：

### 日志记录 {#logging}

当一个数字除以2时没有余数则称它为偶数：

函数计算列表所有元素的加和，同时记录沿途遇到的偶数：

此函数是一个常见模式的简化示例。 许多程序需要遍历一次数据结构，计算一个主要结果的同时累积某种额外的结果。 一个例子是日志记录：一个类型为的程序会将日志输出到磁盘上的文件中，但是由于磁盘在 Lean 函数的数学世界之外，因此对基于的日志相关的证明变得十分困难。 另一个例子是同时计算树的中序遍历和所有节点的加和的函数，它必须记录每个访问的节点：

和都具有共同的重复结构。 计算的每一步都返回一个对(pair)，由由数据列表和主要结果组成。 在下一步中列表会被附加新的元素，计算新的主要结果并与附加的列表再次配对。 通过对稍微改写，保存偶数和计算加和的关注点则更加清晰地分离，共同的结构变得更加明显：

为了清晰起见，可以给由累积结果和值组成的对(pair)起一个专有的名字：

同样，保存累积结果列表的同时传递一个值到下一步的过程，可以提取为一个辅助函数，再次命名为：

在可能发生错误的语境下，表示一个总是成功的操作。然而在这里，它仅简单地返回一个值而不产生任何日志：

正如提供作为一种可能性，应该允许将项添加到日志中。 它不需要返回任何有意义的结果，所以返回类型为：

、、和可以将两个程序中的，日志记录与求和问题分开：

同样地，中缀运算符有助于专注于正确的过程：

### 对树节点编号 {#numbering-tree-nodes}

树的每个节点的**中序编号**指的是：在中序遍历中被访问的次序。例如，考虑如下：

它的中序编号为：

> **Output**
>
> ```text
> BinTree.branch
>   (BinTree.branch
>     (BinTree.branch (BinTree.leaf) (0, "a") (BinTree.branch (BinTree.leaf) (1, "b") (BinTree.leaf)))
>     (2, "c")
>     (BinTree.leaf))
>   (3, "d")
>   (BinTree.branch (BinTree.leaf) (4, "e") (BinTree.leaf))
> ```

树用递归函数来处理最为自然，但树的常见的递归模式并不适合计算中序编号。 这是因为左子树中分配的最大编号将用于确定当前节点的编号，然后用于确定右子树编号的起点。 在命令式语言中，可以使用持有下一个被分配编号的可变变量来解决此问题。 以下Python程序使用可变变量计算中序编号：

```text
class Branch:
    def __init__(self, value, left=None, right=None):
        self.left = left
        self.value = value
        self.right = right
    def __repr__(self):
        return f'Branch({self.value!r}, left={self.left!r}, right={self.right!r})'

def number(tree):
    num = 0
    def helper(t):
        nonlocal num
        if t is None:
            return None
        else:
            new_left = helper(t.left)
            new_value = (num, t.value)
            num += 1
            new_right = helper(t.right)
            return Branch(left=new_left, value=new_value, right=new_right)

    return helper(tree)

```

在Python中等价定义是：

```text
a_tree = Branch("d",
                left=Branch("c",
                            left=Branch("a", left=None, right=Branch("b")),
                            right=None),
                right=Branch("e"))

```

并且它的编号是：

```bash
$ number(a_tree)
```

```text
number(a_tree)
```

```text
Branch((3, 'd'), left=Branch((2, 'c'), left=Branch((0, 'a'), left=None, right=Branch((1, 'b'), left=None, right=None)), right=None), right=Branch((4, 'e'), left=None, right=None))

```

尽管Lean没有可变变量，但有另外一种解决方法。 可变变量可以认为具有两个相关方面：函数调用时的值和函数返回时的值。 换句话说，使用可变变量的函数可以看作：将变量的起始值作为参数、返回变量的最终值和结果构成的元组的函数。 然后可以将此最终值作为参数传递给下一步。

正如Python示例中定义可变变量的外部函数和更改变量的内部辅助函数一样，Lean版本使用：提供变量初值并明确返回结果的外部函数，以及计算编号树的同时传递变量值的内部辅助函数：

此代码与传递的代码、传递的代码、以及累积日志的代码一样，混杂了两个问题：传递计数器的值，以及实际遍历树以查找结果。 与那些情况一样，可以定义一个辅助函数，将状态在计算的步骤之间传递。 第一步是为以下模式命名：将输入状态作为参数并返回输出状态和值：

在的情况下，函数原封不动地传递输入状态、以及输入的值：

在使用可变变量时，有两个基本操作：读取和新值替换旧值。 读取当前值意味着——记录输入状态、将其放入输出状态，然后直接返回记录的输入状态：

写入新值意味着——忽略输入状态，并将提供的新值直接放入输出状态：

最后，可以将 first 函数的输出状态和返回值传递到 next 函数中，以此实现这两个函数的先后调用：

通过和它的辅助函数，可以模拟局部可变状态：

因为只模拟一个局部变量，所以和不需要任何特定的变量名。

### 单子：一种函数式设计模式 {#monad-as-design-pattern}

以上的每个示例都包含下述结构：

- 一个多态类型，例如、、或
- 一个运算符`andThen`，用来处理连续、重复、具有此类型的程序序列
- 一个运算符`ok`，它（在某种意义上）是使用该类型最无聊的方式
- 一系列其他操作，例如、、和，指出了使用对应类型的方式

这种风格的API统称为**单子**(Monad)。 虽然单子的思想源自于一门称为范畴论的数学分支，但为了将它们用于编程，并不需要理解范畴论。 单子的关键思想是，每个单子都使用纯函数式语言Lean提供的工具对特定类型的副作用进行编码。 例如表示可能通过返回而失败的程序，表示可能抛出异常的程序，表示在运行过程中累积日志的程序，表示具有单个可变变量的程序。

## Monad类型类 {#monad-type-class}

无需为每个单子都实现 `ok` 或 `andThen` 这样的运算符，Lean标准库包含一个类型类， 允许它们被重载，以便相同的运算符可用于 **任何** 单子。 单子有两个操作，分别相当于 `ok` 和 `andThen`：

```lean
class Monad (m : Type → Type) where
  pure : α → m α
  bind : m α → (α → m β) → m β
```

这个定义略微简化了。 Lean 标准库中的实际定义更复杂一些，稍后会介绍。

`Option` 和 `Except ε` 的 `Monad` 实例，可以通过调整它们各自的 `andThen` 操作的定义来创建：

```lean
instance : Monad Option where
  pure x := some x
  bind opt next :=
    match opt with
    | none => none
    | some x => next x

instance : Monad (Except ε) where
  pure x := Except.ok x
  bind attempt next :=
    match attempt with
    | Except.error e => Except.error e
    | Except.ok x => next x
```

例如 `firstThirdFifthSeventh` 原本对 `Option α` 和 `Except String α` 类型分别定义。 现在，它可以被定义为对 **任何** 单子都有效的多态函数。 但是，它需要接受一个参数作为查找函数，因为不同的单子可能以不同的方式找不到结果。 `bind` 的中缀运算符是 `>>=`, 它扮演与示例中 `~~>` 相同的角色。

```lean
def firstThirdFifthSeventh [Monad m] (lookup : List α → Nat → m α)
    (xs : List α) : m (α × α × α × α) :=
  lookup xs 0 >>= fun first =>
  lookup xs 2 >>= fun third =>
  lookup xs 4 >>= fun fifth =>
  lookup xs 6 >>= fun seventh =>
  pure (first, third, fifth, seventh)
```

给定作为示例的slowMammals和fastBirds列表，该 `firstThirdFifthSeventh` 实现可与 `Option` 一起使用：

```lean
def slowMammals : List String :=
  ["Three-toed sloth", "Slow loris"]

def fastBirds : List String := [
  "Peregrine falcon",
  "Saker falcon",
  "Golden eagle",
  "Gray-headed albatross",
  "Spur-winged goose",
  "Swift",
  "Anna's hummingbird"
]
```

```lean
#eval firstThirdFifthSeventh (fun xs i => xs[i]?) slowMammals
```

> **Output**
>
> ```text
> none
> ```

```lean
#eval firstThirdFifthSeventh (fun xs i => xs[i]?) fastBirds
```

> **Output**
>
> ```text
> some ("Peregrine falcon", "Golden eagle", "Spur-winged goose", "Anna's hummingbird")
> ```

在将 `Except` 的查找函数 `get` 重命名为更具体的形式后， 完全相同的 `firstThirdFifthSeventh` 实现也可以与 `Except` 一起使用：

```lean
def getOrExcept (xs : List α) (i : Nat) : Except String α :=
  match xs[i]? with
  | none =>
    Except.error s!"Index {i} not found (maximum is {xs.length - 1})"
  | some x =>
    Except.ok x
```

```lean
#eval firstThirdFifthSeventh getOrExcept slowMammals
```

> **Output**
>
> ```text
> Except.error "Index 2 not found (maximum is 1)"
> ```

```lean
#eval firstThirdFifthSeventh getOrExcept fastBirds
```

> **Output**
>
> ```text
> Except.ok ("Peregrine falcon", "Golden eagle", "Spur-winged goose", "Anna's hummingbird")
> ```

`m` 必须有 `Monad` 实例，这一事实这意味着可以使用 `>>=` 和 `pure` 运算符。

### 通用的单子运算符 {#monad-class-polymorphism}

由于许多不同类型都是单子，因此对 **任何** 单子多态的函数非常强大。 例如，函数 `mapM` 是 `Functor.map` 的另一个版本，它使用 `Monad` 将函数调用的结果按顺序连接起来：

```lean
def mapM [Monad m] (f : α → m β) : List α → m (List β)
  | [] => pure []
  | x :: xs =>
    f x >>= fun hd =>
    mapM f xs >>= fun tl =>
    pure (hd :: tl)
```

函数参数 `f` 的返回类型决定了将使用哪个 `Monad` 实例。 换句话说，`mapM`可用于生成日志的函数、可能失败的函数、或使用可变状态的函数。 由于 `f` 的类型直接决定了可用的效应(Effects)，因此API设计人员可以对其进行严格控制。 **译者注：效应(Effects)是函数式编程中与 Monad 密切相关的主题，** **实际上对效应的控制比此处原文所述更复杂一些，但超出了本文的内容。** **另外副作用(Side Effects)也是一种效应。**

如[本章简介](Monads.md#numbering-tree-nodes)所介绍的，表示使用类型为  的可变变量，并返回类型为  的值的程序。 这些程序实际上是从起始状态到值和最终状态构成的对(pair)的函数。 类型类要求：类型参数期望另一个类型参数，即它应该是`Type → Type`。 这意味着  的实例应提及状态类型，使它成为实例的参数：

```lean
instance : Monad (State σ) where
  pure x := fun s => (s, x)
  bind first next :=
    fun s =>
      let (s', x) := first s
      next x s'
```

这意味着在使用 `bind` 对 `get` 和 `set` 排序时，状态的类型不能更改，这是具有状态的计算的合理规则。运算符 `increment` 将保存的状态加上一定量，并返回原值：

```lean
def increment (howMuch : Int) : State Int Int :=
  get >>= fun i =>
  set (i + howMuch) >>= fun () =>
  pure i
```

将 `mapM` 和 `increment` 一起使用会得到一个：计算列表元素加和的程序。 更具体地说，可变变量包含到目前为止的和，而作为结果的列表包含各个步骤前状态变量的值。 换句话说，`mapM increment`的类型为`List Int → State Int (List Int)`，展开 `State` 的定义得到`List Int → Int → (Int× List Int)`。 它将初始值作为参数，应为`0`：

```lean
#eval mapM increment [1, 2, 3, 4, 5] 0
```

> **Output**
>
> ```text
> (15, [0, 1, 3, 6, 10])
> ```

可以使用  表示[日志记录效应](Monads.md#logging)。 就和  一样，它的  实例对于被记录数据的类型也是多态的：

```lean
instance : Monad (WithLog logged) where
  pure x := {log := [], val := x}
  bind result next :=
    let {log := thisOut, val := thisRes} := result
    let {log := nextOut, val := nextRes} := next thisRes
    {log := thisOut ++ nextOut, val := nextRes}
```

`saveIfEven`函数记录偶数，但将参数原封不动返回：

```lean
def saveIfEven (i : Int) : WithLog Int Int :=
  (if isEven i then
    save i
   else pure ()) >>= fun () =>
  pure i
```

将 `mapM` 和该函数一起使用，会生成一个记录偶数的日志、和未更改的输入列表：

```lean
#eval mapM saveIfEven [1, 2, 3, 4, 5]
```

> **Output**
>
> ```text
> { log := [2, 4], val := [1, 2, 3, 4, 5] }
> ```

### 恒等单子 {#Id-monad}

单子将具有效应(Effects)的程序（例如失败、异常或日志记录）编码为数据和函数的显式表示。 有时API会使用单子来提高灵活性，但API的使用方可能不需要任何效应。 **恒等单子** (Identity Monad)是一个没有任何效应的单子，允许将纯(pure)代码与monadic API一起使用：

```lean
def Id (t : Type) : Type := t

instance : Monad Id where
  pure x := x
  bind x f := f x
```

的类型应为 ，但 **归约** 为 。类似地， 的类型应为。 由于这 **归约** 为 ，因此可以将第二个参数应用于第一个参数得到结果。

> 译者注：此处 **归约** 一词原文为reduces to，实际含义为beta-reduction，请见类型论相关资料。

使用恒等单子时，`mapM`等同于`Functor.map`。但是要以这种方式调用它，Lean需要额外的提示来表明目标单子是`Id` ：

```lean
def numbers := mapM (m := Id) (do return · + 1) [1, 2, 3, 4, 5]
```

省略提示则会导致错误：

导致错误的原因是：一个元变量应用于另一个元变量，使得Lean不会反向运行类型计算。 函数的返回类型应该是应用于其他类型参数的单子。 类似地，将  和未提供任何特定单子类型信息的函数一起使用，会导致 “instance problem stuck” 错误：

```lean
def numbers := mapM (do return · + 1) [1, 2, 3, 4, 5]
```

> **Lean Error**
>
> ```text
> typeclass instance problem is stuck
>   Pure ?m.6
>
> Note: Lean will not try to resolve this typeclass instance problem because the type argument to `Pure` is a metavariable. This argument must be fully determined before Lean will try to resolve the typeclass.
>
> Hint: Adding type annotations and supplying implicit arguments to functions can give Lean more information for typeclass resolution. For example, if you have a variable `x` that you intend to be a `Nat`, but Lean reports it as having an unresolved type like `?m`, replacing `x` with `(x : Nat)` can get typeclass resolution un-stuck.
> ```

### 单子约定 {#monad-contract}

正如 `BEq` 和 `Hashable` 的每一对实例都应该确保任何两个相等的值具有相同的哈希值，有一些是固有的约定是每个 `Monad` 的实例都应遵守的。 首先，`pure`应为 `bind` 的左单位元，即 `bind (pure v) f` 应与 `f v` 等价。 其次，`pure`应为 `bind` 的右单位元，即 `bind v pure` 应与 `v` 等价。 最后，`bind`应满足结合律，即 `bind (bind v f) g` 应与 `bind v (fun x => bind (f x) g)` 等价。

这些约定保证了具有效应的程序的预期属性。 由于 `pure` 不导致效应，因此用 `bind` 将其与其他效应接连执行不应改变结果。`bind` 满足的结合律则意味着先计算哪一部分无关紧要，只要保证效应的顺序不变即可。

### 练习 {#monad-class-exercises}

#### 映射一棵树 {#tree-mapM}

定义函数`BinTree.mapM`。 通过类比列表的`mapM`，此函数应将单子函数应用于树中的每个节点，作为前序遍历。 类型签名应为：

```lean
def BinTree.mapM [Monad m] (f : α → m β) : BinTree α → m (BinTree β)
```

#### Option单子的约定 {#option-monad-contract}

首先充分论证 `Option` 的 `Monad` 实例满足单子约定。 然后，考虑以下实例：

```lean
instance : Monad Option where
  pure x := some x
  bind opt next := none
```

这两个方法都有正确的类型。 但这个实例却违反了单子约定，为什么？

## 例子：利用单子实现算术表达式求值 {#monads-arithmetic-example}

单子是一种将具有副作用的程序编入没有副作用的语言中的范式。 但很容易将此误解为：承认纯函数式编程缺少一些重要的东西，程序员要越过这些障碍才能编写一个普通的程序。 虽然使用  API 确实给程序带来了语法上的成本，但它带来了两个重要的优点：

1. 程序必须在类型中诚实地告知它们使用的作用。因此看一眼类型签名就可以知道程序能做的所有事情，而不只是知道它接受什么和返回什么。
2. 并非每种语言都提供相同的作用。例如只有某些语言有异常。其他语言具有独特的新奇作用，例如 [Icon's searching over multiple values](https://www2.cs.arizona.edu/icon/) 以及 Scheme 或 Ruby 的 continuations。由于单子可以编码 *任何* 作用，因此程序员可以选择最适合给定应用的作用，而不是局限于语言开发者提供的作用。

对许多单子都有意义的一个例子是算术表达式的求值器。

### 算术表达式 {#monads-arithmetic-example-expr}

一条算术表达式要么是一个字面量整数，要么是应用于两个表达式的原始二元运算符。运算符包括加法、减法、乘法和除法：

```lean
inductive Expr (op : Type) where
  | const : Int → Expr op
  | prim : op → Expr op → Expr op → Expr op


inductive Arith where
  | plus
  | minus
  | times
  | div
```

表达式 `2 + 3` 表示为：

```lean
open Expr in
open Arith in
def twoPlusThree : Expr Arith :=
  prim plus (const 2) (const 3)
```

而 `14 / (45 - 5 * 9)` 表示为：

```lean
open Expr in
open Arith in
def fourteenDivided : Expr Arith :=
  prim div (const 14)
    (prim minus (const 45)
      (prim times (const 5)
        (const 9)))
```

### 表达式求值 {#monads-arithmetic-example-eval}

由于表达式包含除法，而除以零是未定义的，因此求值可能会失败。 表示失败的一种方法是使用`Option` ：

```lean
def evaluateOption : Expr Arith → Option Int
  | Expr.const i => pure i
  | Expr.prim p e1 e2 =>
    evaluateOption e1 >>= fun v1 =>
    evaluateOption e2 >>= fun v2 =>
    match p with
    | Arith.plus => pure (v1 + v2)
    | Arith.minus => pure (v1 - v2)
    | Arith.times => pure (v1 * v2)
    | Arith.div => if v2 == 0 then none else pure (v1 / v2)
```

此定义使用 `Monad Option` 实例来传播从二元运算符的两个分支求值产生的失败。 然而该函数混合了两个问题：对子表达式的求值和对运算符的计算。 可以将其拆分为两个函数：

```lean
def applyPrim : Arith → Int → Int → Option Int
  | Arith.plus, x, y => pure (x + y)
  | Arith.minus, x, y => pure (x - y)
  | Arith.times, x, y => pure (x * y)
  | Arith.div, x, y => if y == 0 then none else pure (x / y)

def evaluateOption : Expr Arith → Option Int
  | Expr.const i => pure i
  | Expr.prim p e1 e2 =>
    evaluateOption e1 >>= fun v1 =>
    evaluateOption e2 >>= fun v2 =>
    applyPrim p v1 v2
```

运行 `#eval evaluateOption fourteenDivided` 产生`none` ，与预期一样，但这个报错信息却并不十分有用。 由于代码使用 `>>=` 而非显式处理 `none` 构造子，所以只需少量修改即可在失败时提供错误消息：

```lean
def applyPrim : Arith → Int → Int → Except String Int
  | Arith.plus, x, y => pure (x + y)
  | Arith.minus, x, y => pure (x - y)
  | Arith.times, x, y => pure (x * y)
  | Arith.div, x, y =>
    if y == 0 then
      Except.error s!"Tried to divide {x} by zero"
    else pure (x / y)

def evaluateExcept : Expr Arith → Except String Int
  | Expr.const i => pure i
  | Expr.prim p e1 e2 =>
    evaluateExcept e1 >>= fun v1 =>
    evaluateExcept e2 >>= fun v2 =>
    applyPrim p v1 v2
```

唯一区别是：类型签名提到的是 `Except String` 而非`Option` ，并且失败时使用 `Except.error` 而不是`none` 。 通过让求值器对单子多态，并将 `applyPrim` 作为参数传递，单个求值器就足够以两种形式报告错误：

```lean
def applyPrimOption : Arith → Int → Int → Option Int
  | Arith.plus, x, y => pure (x + y)
  | Arith.minus, x, y => pure (x - y)
  | Arith.times, x, y => pure (x * y)
  | Arith.div, x, y =>
    if y == 0 then
      none
    else pure (x / y)

def applyPrimExcept : Arith → Int → Int → Except String Int
  | Arith.plus, x, y => pure (x + y)
  | Arith.minus, x, y => pure (x - y)
  | Arith.times, x, y => pure (x * y)
  | Arith.div, x, y =>
    if y == 0 then
      Except.error s!"Tried to divide {x} by zero"
    else pure (x / y)

def evaluateM [Monad m]
    (applyPrim : Arith → Int → Int → m Int) :
    Expr Arith → m Int
  | Expr.const i => pure i
  | Expr.prim p e1 e2 =>
    evaluateM applyPrim e1 >>= fun v1 =>
    evaluateM applyPrim e2 >>= fun v2 =>
    applyPrim p v1 v2
```

将其与 `applyPrimOption` 一起使用作用就和最初的求值器一样：

```lean
#eval evaluateM applyPrimOption fourteenDivided
```

> **Output**
>
> ```text
> none
> ```

类似地，和 `applyPrimExcept` 函数一起使用时作用与带有错误消息的版本相同：

```lean
#eval evaluateM applyPrimExcept fourteenDivided
```

> **Output**
>
> ```text
> Except.error "Tried to divide 14 by zero"
> ```

代码仍有改进空间。 `applyPrimOption` 和 `applyPrimExcept` 函数仅在除法处理上有所不同，因此可以将它提取到另一个参数中：

```lean
def applyDivOption (x : Int) (y : Int) : Option Int :=
    if y == 0 then
      none
    else pure (x / y)

def applyDivExcept (x : Int) (y : Int) : Except String Int :=
    if y == 0 then
      Except.error s!"Tried to divide {x} by zero"
    else pure (x / y)

def applyPrim [Monad m]
    (applyDiv : Int → Int → m Int) :
    Arith → Int → Int → m Int
  | Arith.plus, x, y => pure (x + y)
  | Arith.minus, x, y => pure (x - y)
  | Arith.times, x, y => pure (x * y)
  | Arith.div, x, y => applyDiv x y

def evaluateM [Monad m]
    (applyDiv : Int → Int → m Int) :
    Expr Arith → m Int
  | Expr.const i => pure i
  | Expr.prim p e1 e2 =>
    evaluateM applyDiv e1 >>= fun v1 =>
    evaluateM applyDiv e2 >>= fun v2 =>
    applyPrim applyDiv p v1 v2
```

在重构后的代码中，两条路径仅在对失败情况的处理上有所不同，这一事实显而易见。

### 额外的作用 {#monads-arithmetic-example-effects}

在考虑求值器时，失败和异常并不是唯一值得在意的作用。虽然除法的唯一副作用是失败，但若要增加其他运算符的支持，则可能需要表达对应的作用。

第一步是重构，从原始数据类型中提取除法：

```lean
inductive Prim (special : Type) where
  | plus
  | minus
  | times
  | other : special → Prim special

inductive CanFail where
  | div
```

名称 `CanFail` 表明被除法引入的作用是可能发生的失败。

第二步是将除法处理器的参数扩展到`evaluateM` ，以便它可以处理任何特殊运算符：

```lean
def divOption : CanFail → Int → Int → Option Int
  | CanFail.div, x, y => if y == 0 then none else pure (x / y)

def divExcept : CanFail → Int → Int → Except String Int
  | CanFail.div, x, y =>
    if y == 0 then
      Except.error s!"Tried to divide {x} by zero"
    else pure (x / y)

def applyPrim [Monad m]
    (applySpecial : special → Int → Int → m Int) :
    Prim special → Int → Int → m Int
  | Prim.plus, x, y => pure (x + y)
  | Prim.minus, x, y => pure (x - y)
  | Prim.times, x, y => pure (x * y)
  | Prim.other op, x, y => applySpecial op x y

def evaluateM [Monad m]
    (applySpecial : special → Int → Int → m Int) :
    Expr (Prim special) → m Int
  | Expr.const i => pure i
  | Expr.prim p e1 e2 =>
    evaluateM applySpecial e1 >>= fun v1 =>
    evaluateM applySpecial e2 >>= fun v2 =>
    applyPrim applySpecial p v1 v2
```

#### 无作用 {#monads-arithmetic-example-no-effects}

类型 `Empty` 没有构造子，因此没有任何取值，就像Scala或Kotlin中的 `Nothing` 类型。 在Scala和Kotlin中，`Nothing` 可以表示永不返回结果的计算，例如导致程序崩溃、或引发异常、或陷入无限循环的函数。 参数类型为 `Nothing` 表示函数是死代码，因为我们永远无法构造出合适的参数值来调用它。 Lean 不支持无限循环和异常，但 `Empty` 仍然可作为向类型系统说明函数不可被调用的标志。 当 `E` 是一条表达式，但它的类型没有任何取值时，使用语法 `nomatch E` 向Lean说明当前表达式不返回结果，因为它永远不会被调用。

将 `Empty` 用作 `Prim` 的参数，表示除了`Prim.plus` 、`Prim.minus` 和 `Prim.times` 之外没有其他情况，因为不可能找到一个类型为 `Empty` 的值来放在 `Prim.other` 构造子中。 由于类型为 `Empty` 的运算符应用于两个整数的函数永远不会被调用，所以它不需要返回结果。 因此，它可以在 *任何* 单子中使用：

```lean
def applyEmpty [Monad m] (op : Empty) (_ : Int) (_ : Int) : m Int :=
  nomatch op
```

这可以与恒等单子 `Id` 一起使用，用来计算没有任何副作用的表达式：

```lean
open Expr Prim in
#eval evaluateM (m := Id) applyEmpty (prim plus (const 5) (const (-14)))
```

> **Output**
>
> ```text
> -9
> ```

#### 非确定性搜索 {#nondeterministic-search}

遇到除以零时，除了直接失败并结束之外，还可以回溯并尝试不同的输入。 给定适当的单子，同一个 `evaluateM` 可以对不致失败的答案 *集合* 执行非确定性搜索。 这要求除了除法之外，还需要指定选择结果的方式。 一种方法是在表达式的语言中添加一个函数 `choose`，告诉求值器在搜索非失败结果时选择其中一个参数。

求值结果现在变成一个多重集合，而不是一个单一值。 求值到多重集合的规则如下：

- 常量 \\(n\\) 求值为单元素集合 \\(\\{n\\}\\)。
- 除法以外的算术运算符作用于两个参数的笛卡尔积中的每一对，所以 \\(X + Y\\) 求值为 \\(\\{ x + y \\mid x ∈ X, y ∈ Y \\}\\)。
- 除法 \\(X / Y\\) 求值为 \\(\\{ x / y \\mid x ∈ X, y ∈ Y, y ≠ 0\\}\\)。换句话说，所有 \\(Y\\) 中的 \\(0\\) 都被丢弃。
- 选择 \\(\\mathrm{choose}(x, y)\\) 求值为 \\(\\{ x, y \\}\\)。

例如，\\(1 + \\mathrm{choose}(2, 5)\\) 求值为 \\(\\{ 3, 6 \\}\\)，\\(1 + 2 / 0\\) 求值为 \\(\\{\\}\\)，并且 \\(90 / (\\mathrm{choose}(-5, 5) + 5)\\) 求值为 \\(\\{ 9 \\}\\)。 使用多重集合而非集合，是为了避免处理元素重复的情况而使代码过于复杂。

表示这种非确定性作用的单子必须能够处理没有答案的情况，以及至少有一个答案和其他答案的情况：

```lean
inductive Many (α : Type) where
  | none : Many α
  | more : α → (Unit → Many α) → Many α
```

该数据类型看起来非常像`List` 。 不同之处在于，`List.cons` 存储列表的其余部分，而 `more` 存储一个函数，该函数应计算剩余的值。 这意味着 `Many` 的使用者可以在找到一定数量的结果后停止搜索。

单个结果由 `more` 构造子表示，该构造子不返回任何进一步的结果：

```lean
def Many.one (x : α) : Many α := Many.more x (fun () => Many.none)
```

两个作为结果的多重集合的并集，可以通过检查第一个是否为空来计算。 如果第一个为空则第二个多重集合就是并集。 如果非空，则并集由第一个多重集合的第一个元素，紧跟着其余部分与第二个多重集的并集：

```lean
def Many.union : Many α → Many α → Many α
  | Many.none, ys => ys
  | Many.more x xs, ys => Many.more x (fun () => union (xs ()) ys)
```

对值列表搜索会比手动构造多重集合更方便。 `Many.fromList` 将列表转换为结果的多重集合：

```lean
def Many.fromList : List α → Many α
  | [] => Many.none
  | x :: xs => Many.more x (fun () => fromList xs)
```

类似地，一旦搜索已经确定，就可以方便地提取固定数量的值或所有值：

```lean
def Many.take : Nat → Many α → List α
  | 0, _ => []
  | _ + 1, Many.none => []
  | n + 1, Many.more x xs => x :: (xs ()).take n

def Many.takeAll : Many α → List α
  | Many.none => []
  | Many.more x xs => x :: (xs ()).takeAll
```

`Monad Many` 实例需要一个 `bind` 运算符。 在非确定性搜索中，对两个操作进行排序包括：从第一步中获取所有可能性，并对每种可能性都运行程序的其余部分，取结果的并集。 换句话说，如果第一步返回三个可能的答案，则需要对这三个答案分别尝试第二步。 由于第二步为每个输入都可以返回任意数量的答案，因此取它们的并集表示整个搜索空间。

```lean
def Many.bind : Many α → (α → Many β) → Many β
  | Many.none, _ =>
    Many.none
  | Many.more x xs, f =>
    (f x).union (bind (xs ()) f)
```

`Many.one` 和 `Many.bind` 遵循单子约定。 要检查 `Many.bind (Many.one v) f` 是否与 `f v` 相同，首先应最大限度地计算表达式：

```lean
Many.bind (Many.one v) f
===>
Many.bind (Many.more v (fun () => Many.none)) f
===>
(f v).union (Many.bind Many.none f)
===>
(f v).union Many.none
```

空集是  的右单位元，因此答案等同于 。 要检查  是否与  相同，需要考虑  取  应用于  的每个元素的并集。 换句话说，如果  的形式为 ，则  是 ，即 。

最后，要检查  是否满足结合律，需要检查  是否与  相同。 如果  的形式为 ，则：

```lean
Many.bind v f
===>
f v₁ ∪ f v₂ ∪ f v₃ ∪ … ∪ f vₙ
```

which means that

Similarly,

```lean
Many.bind v (fun x => Many.bind (f x) g)
===>
(fun x => Many.bind (f x) g) v₁ ∪
(fun x => Many.bind (f x) g) v₂ ∪
(fun x => Many.bind (f x) g) v₃ ∪
… ∪
(fun x => Many.bind (f x) g) vₙ
===>
Many.bind (f v₁) g ∪
Many.bind (f v₂) g ∪
Many.bind (f v₃) g ∪
… ∪
Many.bind (f vₙ) g
```

因此两边相等，所以 `Many.bind` 满足结合律。

由此得到的单子实例为：

```lean
instance : Monad Many where
  pure := Many.one
  bind := Many.bind
```

利用此单子，下例可找到列表中所有加起来等于15的数字组合：

```lean
def addsTo (goal : Nat) : List Nat → Many (List Nat)
  | [] =>
    if goal == 0 then
      pure []
    else
      Many.none
  | x :: xs =>
    if x > goal then
      addsTo goal xs
    else
      (addsTo goal xs).union
        (addsTo (goal - x) xs >>= fun answer =>
         pure (x :: answer))
```

对列表进行递归搜索。 当列表为空且目标为 `0` 时，返回空列表表示成功；否则，返回失败。 当列表非空时，有两种可能性：要么列表的头部大于目标，在这种情况下它不能参与任何成功的搜索，要么它不大于，在这种情况下可以参与。 如果列表的头部 *不是* 候选者，则对列表的尾部进行递归搜索。 如果头部是候选者，则有两种用 `Many.union` 合并起来的可能性：找到的解含有头部，或者不含有。 不含头部的解通过递归调用尾部找到，而含有头部的解通过从目标中减去头部，然后将头部附加到递归调用的解中得到。

辅助函数 `printList` 确保每行显示一个结果：

```lean
def printList [ToString α] : List α → IO Unit
  | [] => pure ()
  | x :: xs => do
    IO.println x
    printList xs
```

```lean
#eval printList (addsTo 15 [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]).takeAll
```

> **Output**
>
> ```text
> [7, 8]
> [6, 9]
> [5, 10]
> [4, 5, 6]
> [3, 5, 7]
> [3, 4, 8]
> [2, 6, 7]
> [2, 5, 8]
> [2, 4, 9]
> [2, 3, 10]
> [2, 3, 4, 6]
> [1, 6, 8]
> [1, 5, 9]
> [1, 4, 10]
> [1, 3, 5, 6]
> [1, 3, 4, 7]
> [1, 2, 5, 7]
> [1, 2, 4, 8]
> [1, 2, 3, 9]
> [1, 2, 3, 4, 5]
> ```

让我们回到产生多重集合的算术求值器，`choose` 运算符可以用来非确定性地选择一个值，除以零会使之前的选择失效：

```lean
inductive NeedsSearch
  | div
  | choose

def applySearch : NeedsSearch → Int → Int → Many Int
  | NeedsSearch.choose, x, y =>
    Many.fromList [x, y]
  | NeedsSearch.div, x, y =>
    if y == 0 then
      Many.none
    else Many.one (x / y)
```

可以用这些运算符对前面的示例求值：

```lean
open Expr Prim NeedsSearch
```

```lean
#eval
  (evaluateM applySearch
    (prim plus (const 1)
      (prim (other choose) (const 2)
        (const 5)))).takeAll
```

> **Output**
>
> ```text
> [3, 6]
> ```

```lean
#eval
  (evaluateM applySearch
    (prim plus (const 1)
      (prim (other div) (const 2)
        (const 0)))).takeAll
```

> **Output**
>
> ```text
> []
> ```

```lean
#eval
  (evaluateM applySearch
    (prim (other div) (const 90)
      (prim plus (prim (other choose) (const (-5)) (const 5))
        (const 5)))).takeAll
```

> **Output**
>
> ```text
> [9]
> ```

#### 自定义环境 {#custom-environments}

可以通过允许将字符串当作运算符，然后提供从字符串到它们的实现函数之间的映射，使求值器可由用户扩展。 例如，用户可以用余数运算或最大值运算来扩展求值器。 从函数名称到函数实现的映射称为 *环境*。

环境需要在每层递归调用之间传递。 因此一开始 `evaluateM` 看起来需要一个额外的参数来保存环境，并且该参数需要在每次递归调用时传递。 然而，像这样传递参数是单子的另一种形式，因此一个适当的 `Monad` 实例允许求值器本身保持不变。

将函数当作单子，这通常称为 *reader* 单子。 在reader单子中对表达式求值使用以下规则：

- 常量 \\(n\\) 求值为常量函数 \\(λ e . n\\)，
- 算术运算符求值为将参数各自传递然后计算的函数，因此 \\(f + g\\) 求值为 \\(λ e . f(e) + g(e)\\)，并且
- 自定义运算符求值为将自定义运算符应用于参数的结果，因此 \\(f \\ \\mathrm{OP}\\ g\\) 求值为
  \\[ λ e . \\begin{cases} h(f(e), g(e)) & \\mathrm{if}\\ e\\ \\mathrm{contains}\\ (\\mathrm{OP}, h) \\\\ 0 & \\mathrm{otherwise} \\end{cases} \\]
  其中 \\(0\\) 用于运算符未知的情况。

要在Lean中定义reader单子，第一步是定义 `Reader` 类型，和用户获取环境的作用：

```lean
def Reader (ρ : Type) (α : Type) : Type := ρ → α

def read : Reader ρ ρ := fun env => env
```

按照惯例，希腊字母`ρ` （发音为“rho”）用于表示环境。

算术表达式中的常量映射为常量函数这一事实表明，`Reader` 的 `pure` 的适当定义是一个常量函数：

```lean
def Reader.pure (x : α) : Reader ρ α := fun _ => x
```

另一方面，`bind` 则有点棘手。 它的类型是`Reader ρ α → (α → Reader ρ β) → Reader ρ β` 。 通过展开 `Reader` 的定义，可以更容易地理解此类型，从而产生`(ρ → α) → (α → ρ → β) → (ρ → β)` 。 它将读取环境的函数作为第一个参数，而第二个参数将第一个参数的结果转换为另一个读取环境的函数。 组合这些结果本身就是一个读取环境的函数。

可以交互式地使用Lean，获得编写该函数的帮助。 为了获得尽可能多的帮助，第一步是非常明确地写下参数的类型和返回的类型，用下划线表示定义的主体：

```lean
def Reader.bind {ρ : Type} {α : Type} {β : Type}
  (result : ρ → α) (next : α → ρ → β) : ρ → β :=
  _
```

Lean提供的消息描述了哪些变量在作用域内可用，以及结果的预期类型。 `⊢` 符号，由于它类似于地铁入口而被称为 *turnstile*，将局部变量与所需类型分开，在此消息中为`ρ → β` ：

> **Lean Error**
>
> ```text
> don't know how to synthesize placeholder
> context:
> ρ α β : Type
> result : ρ → α
> next : α → ρ → β
> ⊢ ρ → β
> ```

因为返回类型是一个函数，所以第一步最好在下划线外套一层 `fun`：

```lean
def Reader.bind {ρ : Type} {α : Type} {β : Type}
  (result : ρ → α) (next : α → ρ → β) : ρ → β :=
  fun env => _
```

产生的消息说明现在函数的参数已经成为一个局部变量：

> **Lean Error**
>
> ```text
> don't know how to synthesize placeholder
> context:
> ρ α β : Type
> result : ρ → α
> next : α → ρ → β
> env : ρ
> ⊢ β
> ```

上下文中唯一可以产生 `β` 的是`next` ， 并且它需要两个参数。 每个参数都可以用下划线表示：

```lean
def Reader.bind {ρ : Type} {α : Type} {β : Type}
  (result : ρ → α) (next : α → ρ → β) : ρ → β :=
  fun env => next _ _
```

这两个下划线分别有如下的消息：

> **Lean Error**
>
> ```text
> don't know how to synthesize placeholder
> context:
> ρ α β : Type
> result : ρ → α
> next : α → ρ → β
> env : ρ
> ⊢ α
> ```

> **Lean Error**
>
> ```text
> don't know how to synthesize placeholder
> context:
> ρ α β : Type
> result : ρ → α
> next : α → ρ → β
> env : ρ
> ⊢ ρ
> ```

先处理第一条下划线，注意到上下文中只有一个东西可以产生`α` ，即`result` ：

```lean
def Reader.bind {ρ : Type} {α : Type} {β : Type}
  (result : ρ → α) (next : α → ρ → β) : ρ → β :=
  fun env => next (result _) _
```

现在两条下划线都有一样的报错了：

> **Lean Error**
>
> ```text
> don't know how to synthesize placeholder
> context:
> ρ α β : Type
> result : ρ → α
> next : α → ρ → β
> env : ρ
> ⊢ ρ
> ```

值得高兴的是，两条下划线都可以被 `env` 替换，得到：

```lean
def Reader.bind {ρ : Type} {α : Type} {β : Type}
  (result : ρ → α) (next : α → ρ → β) : ρ → β :=
  fun env => next (result env) env
```

要得到最后的版本，只需要把我们前面对 `Reader` 的展开撤销，并且去掉过于明确的细节：

```lean
def Reader.bind
    (result : Reader ρ α)
    (next : α → Reader ρ β) : Reader ρ β :=
  fun env => next (result env) env
```

仅仅跟着类型信息走并不总是能写出正确的函数，并且有未能完全理解产生的程序的风险。 然而理解一个已经写出的程序比理解还没写出的要简单，而且逐步填充下划线的内容也可以提供思路。 这张情况下，`Reader.bind` 和 `Id` 的 `bind` 很像，唯一区别在于它接受一个额外的参数并传递到其他参数中。这个直觉可以帮助理解它的原理。

`Reader.pure`（生成常量函数）和 `Reader.bind` 遵循单子约定。 要检查 `Reader.bind (Reader.pure v) f` 与 `f v` 等价, 只需要不断地展开定义即可：

```lean
Reader.bind (Reader.pure v) f
===>
fun env => f ((Reader.pure v) env) env
===>
fun env => f ((fun _ => v) env) env
===>
fun env => f v env
===>
f v
```

对任意函数 `f` 来说，`fun x => f x` 和 `f` 是等价的，所以约定的第一部分已经满足。 要检查 `Reader.bind r Reader.pure` 与 `r` 等价，只需要相似的技巧：

```lean
Reader.bind r Reader.pure
===>
fun env => Reader.pure (r env) env
===>
fun env => (fun _ => (r env)) env
===>
fun env => r env
```

因为 reader actions `r` 本身是函数，所以这和 `r` 也是等价的。 要检查结合律，只需要对 `Reader.bind (Reader.bind r f) g` 和 `Reader.bind r (fun x => Reader.bind (f x) g)` 重复同样的步骤：

```lean
Reader.bind (Reader.bind r f) g
===>
fun env => g ((Reader.bind r f) env) env
===>
fun env => g ((fun env' => f (r env') env') env) env
===>
fun env => g (f (r env) env) env
```

`Reader.bind r (fun x => Reader.bind (f x) g)` 展开为同样的表达式：

```lean
Reader.bind r (fun x => Reader.bind (f x) g)
===>
Reader.bind r (fun x => fun env => g (f x env) env)
===>
fun env => (fun x => fun env' => g (f x env') env') (r env) env
===>
fun env => (fun env' => g (f (r env) env') env') env
===>
fun env => g (f (r env) env) env
```

至此，`Monad (Reader ρ)` 实例已经得到了充分验证：

```lean
instance : Monad (Reader ρ) where
  pure x := fun _ => x
  bind x f := fun env => f (x env) env
```

要被传递给表达式求值器的环境可以用键值对的列表来表示：

```lean
abbrev Env : Type := List (String × (Int → Int → Int))
```

例如，`exampleEnv` 包含最大值和模函数：

```lean
def exampleEnv : Env := [("max", max), ("mod", (· % ·))]
```

Lean已提供函数 `List.lookup` 用来在键值对的列表中根据键寻找对应的值，所以 `applyPrimReader` 只需要确认自定义函数是否存在于环境中即可。如果不存在则返回 `0`：

```lean
def applyPrimReader (op : String) (x : Int) (y : Int) : Reader Env Int :=
  read >>= fun env =>
  match env.lookup op with
  | none => pure 0
  | some f => pure (f x y)
```

将`evaluateM` 、`applyPrimReader`、和一条表达式一起使用，即得到一个接受环境的函数。 而我们前面已经准备好了`exampleEnv` ：

```lean
open Expr Prim in
#eval
  evaluateM applyPrimReader
    (prim (other "max") (prim plus (const 5) (const 4))
      (prim times (const 3)
        (const 2)))
    exampleEnv
```

> **Output**
>
> ```text
> 9
> ```

与 `Many` 一样，`Reader` 是难以在大多数语言中编码的作用，但类型类和单子使其与任何其他作用一样方便。 Common Lisp、Clojure和Emacs Lisp中的动态或特殊变量可以用作`Reader` 。 类似地，Scheme和Racket的参数对象是一个与 `Reader` 完全对应的作用。 Kotlin的上下文对象可以解决类似的问题，但根本上是一种自动传递函数参数的方式，因此更像是作为reader单子的编码，而不是语言中实现的作用。

#### 练习 {#monads-arithmetic-example-exercises}

练习

##### 检查约定 {#monads-arithmetic-example-checking-contracts}

检查 `State σ` 和 `Except ε` 满足单子约定。

##### 允许Reader失败 {#monads-arithmetic-example-readers-with-failure}

调整例子中的reader单子，使得它可以在自定义的运算符不存在时提供错误信息而不是直接返回0。 换句话说，给定这些定义：

```lean
def ReaderOption (ρ : Type) (α : Type) : Type := ρ → Option α

def ReaderExcept (ε : Type) (ρ : Type) (α : Type) : Type := ρ → Except ε α
```

要做的是：

1. 实现恰当的 `pure` 和 `bind` 函数
2. 验证这些函数满足 `Monad` 约定
3. 为 `ReaderOption` 和 `ReaderExcept` 实现 `Monad` 实例
4. 为它们定义恰当的 `applyPrim` 运算符，并且将它们和 `evaluateM` 一起测试一些例子

##### 带有跟踪信息的求值器 {#monads-arithmetic-example-exercise-trace}

`WithLog` 类型可以和求值器一起使用，来实现对某些运算的跟踪。 特别地，可以使用 `ToTrace` 类型来追踪某个给定的运算符：

```lean
inductive ToTrace (α : Type) : Type where
  | trace : α → ToTrace α
```

对于带有跟踪信息的求值器，表达式应该具有类型`Expr (Prim (ToTrace (Prim Empty)))` 。 这说明表达式中的运算符由附加参数的加、减、乘运算组成。最内层的参数是`Empty` ，说明在 `trace` 内部没有特殊运算符，只有三种基本运算。

要做的是：

1. 实现 `Monad (WithLog logged)` 实例
2. 写一个 `applyTraced` 来将被追踪的运算符应用到参数，将运算符和参数记录到日志，类型为：`ToTrace (Prim Empty) → Int → Int → WithLog (Prim Empty × Int × Int) Int`

如果练习已经正确实现，那么

```lean
open Expr Prim ToTrace in
#eval
  evaluateM applyTraced
    (prim (other (trace times))
      (prim (other (trace plus)) (const 1)
        (const 2))
      (prim (other (trace minus)) (const 3)
        (const 4)))
```

将有如下结果

> **Output**
>
> ```text
> { log := [(Prim.plus, 1, 2), (Prim.minus, 3, 4), (Prim.times, 3, -1)], val := -3 }
> ```

提示：类型为 `Prim Empty` 的值会出现在日志中。为了让它们能被 `#eval` 输出，需要下面几个实例：

```lean
deriving instance Repr for WithLog
deriving instance Repr for Empty
deriving instance Repr for Prim
```

## 单子的 `do`-记法 {#monad-do-notation}

基于单子的 API 非常强大，但显式使用 `>>=` 和匿名函数仍然有些繁琐。 正如使用中缀运算符代替显式调用 `HAdd.hAdd` 一样，Lean 提供了一种称为 **`do`-记法** 的单子语法，它可以使使用单子的程序更易于阅读和编写。 这与用于编写 `IO` 程序的 `do`-记法完全相同，而 `IO` 也是一个单子。

在 Hello, World! 中，`do` 语法用于组合  活动，但这些程序的含义是直接解释的。理解如何运用单子进行编程意味着现在可以用 `do` 来解释它如何转换为对底层单子运算符的使用。

当 `do` 中的唯一语句是单个表达式 `E` 时，会使用 `do` 的第一种翻译。 在这种情况下，`do` 被删除，因此

```lean
do E
```

会被翻译为

```lean
E
```

当 `do` 的第一个语句是带有箭头的 `let` 绑定一个局部变量时，则使用第二种翻译。 它会翻译为使用 `>>=` 以及绑定同一变量的函数，因此

```lean
 do let x ← E₁
    Stmt
    …
    Eₙ
```

会被翻译为

```lean
E₁ >>= fun x =>
  do Stmt
     …
     Eₙ
```

当 `do` 块的第一个语句是一个表达式时，它会被认为是一个返回 `Unit` 的单子操作，因此该函数匹配 `Unit` 构造子，而

```lean
  do E₁
     Stmt
     …
     Eₙ
```

会被翻译为

```lean
E₁ >>= fun () =>
  do Stmt
     …
     Eₙ
```

最后，当 `do` 块的第一个语句是使用 `:=` 的 `let` 时，翻译后的形式是一个普通的 let 表达式，因此

```lean
do let x := E₁
   Stmt
   …
   Eₙ
```

会被翻译为

```lean
let x := E₁
do Stmt
   …
   Eₙ
```

使用 `Monad` 类的 `firstThirdFifthSeventh` 的定义如下：

```lean
def firstThirdFifthSeventh [Monad m] (lookup : List α → Nat → m α)
    (xs : List α) : m (α × α × α × α) :=
  lookup xs 0 >>= fun first =>
  lookup xs 2 >>= fun third =>
  lookup xs 4 >>= fun fifth =>
  lookup xs 6 >>= fun seventh =>
  pure (first, third, fifth, seventh)
```

使用 `do`-记法，它会变得更加易读：

```lean
def firstThirdFifthSeventh [Monad m] (lookup : List α → Nat → m α)
    (xs : List α) : m (α × α × α × α) := do
  let first ← lookup xs 0
  let third ← lookup xs 2
  let fifth ← lookup xs 4
  let seventh ← lookup xs 6
  pure (first, third, fifth, seventh)
```

若没有 `Monad` 类型类，则对树的节点进行编号的函数 `number` 写作如下形式：

```lean
def number (t : BinTree α) : BinTree (Nat × α) :=
  let rec helper : BinTree α → State Nat (BinTree (Nat × α))
    | BinTree.leaf => ok BinTree.leaf
    | BinTree.branch left x right =>
      helper left ~~> fun numberedLeft =>
      get ~~> fun n =>
      set (n + 1) ~~> fun () =>
      helper right ~~> fun numberedRight =>
      ok (BinTree.branch numberedLeft (n, x) numberedRight)
  (helper t 0).snd
```

有了 `Monad` 和 `do`，其定义就简洁多了：

```lean
def number (t : BinTree α) : BinTree (Nat × α) :=
  let rec helper : BinTree α → State Nat (BinTree (Nat × α))
    | BinTree.leaf => pure BinTree.leaf
    | BinTree.branch left x right => do
      let numberedLeft ← helper left
      let n ← get
      set (n + 1)
      let numberedRight ← helper right
      ok (BinTree.branch numberedLeft (n, x) numberedRight)
  (helper t 0).snd
```

使用 `do` 与 `IO` 的所有便利性在使用其他单子时也可用。 例如，嵌套操作也适用于任何单子。`mapM` 的原始定义为：

```lean
def mapM [Monad m] (f : α → m β) : List α → m (List β)
  | [] => pure []
  | x :: xs =>
    f x >>= fun hd =>
    mapM f xs >>= fun tl =>
    pure (hd :: tl)
```

使用 `do`-记法，可以写成：

```lean
def mapM [Monad m] (f : α → m β) : List α → m (List β)
  | [] => pure []
  | x :: xs => do
    let hd ← f x
    let tl ← mapM f xs
    pure (hd :: tl)
```

使用嵌套操作会让它与原始非单子 `map` 一样简洁：

```lean
def mapM [Monad m] (f : α → m β) : List α → m (List β)
  | [] => pure []
  | x :: xs => do
    pure ((← f x) :: (← mapM f xs))
```

使用嵌套操作，`number` 可以变得更加简洁：

```lean
def increment : State Nat Nat := do
  let n ← get
  set (n + 1)
  pure n

def number (t : BinTree α) : BinTree (Nat × α) :=
  let rec helper : BinTree α → State Nat (BinTree (Nat × α))
    | BinTree.leaf => pure BinTree.leaf
    | BinTree.branch left x right => do
      pure
        (BinTree.branch
          (← helper left)
          ((← increment), x)
          (← helper right))
  (helper t 0).snd
```

### 练习 {#monad-do-notation-exercises}

- 使用 `do`-记法而非显式调用 `>>=` 重写 、辅助函数以及不同的特定用例。
- 使用嵌套操作重写 。

## IO 单子 {#io-monad}

 作为单子可以从两个角度理解，这在 运行程序 一节中进行了描述。 每个角度都可以帮助理解  的  和  的含义。

从第一个视角看，`IO` 活动是 Lean 运行时系统的指令。 例如，指令可能是 “从该文件描述符读取字符串，然后使用该字符串重新调用纯 Lean 代码”。 这是一种 **外部** 的视角，即从操作系统的视角看待程序。 在这种情况下，`pure` 是一个不请求 RTS 产生任何作用的 `IO` 活动， 而 `bind` 指示 RTS 首先执行一个产生潜在作用的操作，然后使用结果值调用程序的其余部分。

从第二个视角看，`IO` 活动会变换整个世界。`IO` 活动实际上是纯（Pure）的， 因为它接受一个唯一的世界作为参数，然后返回改变后的世界。 这是一种 **内部** 的视角，它对应了 `IO` 在 Lean 中的表示方式。 世界在 Lean 中表示为一个标记，而 `IO` 单子的结构化可以确保标记刚好使用一次。

为了了解其工作原理，逐层解析它的定义会很有帮助。 `#print` 命令揭示了 Lean 数据类型和定义的内部结构。例如：

```lean
#print Nat
```

的结果为

> **Output**
>
> ```text
> inductive Nat : Type
> number of parameters: 0
> constructors:
> Nat.zero : Nat
> Nat.succ : Nat → Nat
> ```

而

```lean
#print String.toLower
```

的结果为

> **Output**
>
> ```text
> def String.toLower : String → String :=
> fun s => String.map Char.toLower s
> ```

有时，`#print` 的输出包含了本书中尚未展示的 Lean 特性。例如：

```lean
#print List.head?
```

会产生

> **Output**
>
> ```text
> def List.head?.{u} : {α : Type u} → List α → Option α :=
> fun {α} x =>
>   match x with
>   | [] => none
>   | a :: tail => some a
> ```

它在定义名的后面包含了一个 `.{u}`，并将类型标注为 `Type u` 而非只是 `Type`。 目前可以安全地忽略它。

打印 `IO` 的定义表明它是根据更简单的结构定义的：

```lean
#print IO
```

> **Output**
>
> ```text
> @[reducible] def IO : Type → Type :=
> EIO IO.Error
> ```

`IO.Error` 表示 `IO` 活动可能抛出的所有错误：

```lean
#print IO.Error
```

> **Output**
>
> ```text
> inductive IO.Error : Type
> number of parameters: 0
> constructors:
> IO.Error.alreadyExists : Option String → UInt32 → String → IO.Error
> IO.Error.otherError : UInt32 → String → IO.Error
> IO.Error.resourceBusy : UInt32 → String → IO.Error
> IO.Error.resourceVanished : UInt32 → String → IO.Error
> IO.Error.unsupportedOperation : UInt32 → String → IO.Error
> IO.Error.hardwareFault : UInt32 → String → IO.Error
> IO.Error.unsatisfiedConstraints : UInt32 → String → IO.Error
> IO.Error.illegalOperation : UInt32 → String → IO.Error
> IO.Error.protocolError : UInt32 → String → IO.Error
> IO.Error.timeExpired : UInt32 → String → IO.Error
> IO.Error.interrupted : String → UInt32 → String → IO.Error
> IO.Error.noFileOrDirectory : String → UInt32 → String → IO.Error
> IO.Error.invalidArgument : Option String → UInt32 → String → IO.Error
> IO.Error.permissionDenied : Option String → UInt32 → String → IO.Error
> IO.Error.resourceExhausted : Option String → UInt32 → String → IO.Error
> IO.Error.inappropriateType : Option String → UInt32 → String → IO.Error
> IO.Error.noSuchThing : Option String → UInt32 → String → IO.Error
> IO.Error.unexpectedEof : IO.Error
> IO.Error.userError : String → IO.Error
> ```

`EIO ε α` 表示一个 `IO` 活动，它将以类型为 `ε` 的错误表示终止，或者以类型为 `α` 的值表示成功。 这意味着，与 `Except ε` 单子一样，`IO` 单子也包括定义错误处理和异常的能力。

剥离另一层，`EIO` 本身又是根据更简单的结构定义的：

```lean
#print EIO
```

> **Output**
>
> ```text
> def EIO : Type → Type → Type :=
> fun ε α => EST ε IO.RealWorld α
> ```

 单子同时包括错误和状态——它是  和  的组合。 它使用另一个类型  定义：

换句话说，类型为  的程序是一个函数， 它接受类型为  的初始状态并返回一个 。

 与  的定义非常相似，一个构造子表示成功终止， 另一个构造子表示错误：

就像  一样， 构造子包含类型为  的结果，  构造子包含类型为  的异常。与  不同， 这两个构造子都有一个附加的状态字段，其中包含计算的最终状态。

 的  实例需要  和 。 与  一样， 的  实现接受一个初始状态并将其返回而不改变， 并且与  一样，它在  构造子中返回其参数：

`protected` 意味着即使打开了  命名空间，也需要完整的名称 。

类似地， 的  将初始状态作为参数。它将此初始状态传递给其第一个操作。 与  的  一样，它然后检查结果是否为错误。如果是，则错误将保持不变， 并且  的第二个参数保持未使用。如果结果成功，则将第二个参数应用于返回值和结果状态。

```lean
#print EST.bind
```

> **Output**
>
> ```text
> protected def EST.bind : {ε σ α β : Type} → EST ε σ α → (α → EST ε σ β) → EST ε σ β :=
> fun {ε σ α β} x f s =>
>   match x s with
>   | EST.Out.ok a s => f a s
>   | EST.Out.error e s => EST.Out.error e s
> ```

综上所述，`IO` 是同时跟踪状态和错误的单子。可用错误的集合由数据类型 `IO.Error` 给出， 该数据类型具有描述程序中可能出错的许多情况的构造子。状态是一种表示现实世界的类型， 称为 `IO.RealWorld`。每个基本的 `IO` 活动都会接收这个现实世界并返回另一个，与错误或结果配对。 在 `IO` 中，`pure` 返回未更改的世界，而 `bind` 将修改后的世界从一个活动传递到下一个活动。

由于计算机内存无法容纳整个宇宙，因此传递的世界仅仅是一种表示。 只要不重复使用世界标记，该表示就是安全的。这意味着世界标记根本不需要包含任何数据：

## 其他便利功能 {#monads-conveniences}

### 共享参数类型 {#shared-argument-types}

定义具有相同类型的多个参数时，可以把它们写在同一个冒号之前。 例如：

```lean
def equal? [BEq α] (x : α) (y : α) : Option α :=
  if x == y then
    some x
  else
    none
```

可以写成

```lean
def equal? [BEq α] (x y : α) : Option α :=
  if x == y then
    some x
  else
    none
```

这在类型签名很长的时候特别有用。

### 开头的点号 {#leading-dot-notation}

一个归纳类型的所有构造子都存在于一个命名空间中。 因此允许不同的归纳类型有同名构造子，但是这也会导致程序变得啰嗦。 当问题中的归纳类型已知时，可以命名空间可以省略，只需要在构造子前保留点号，Lean可以根据该处期望的类型来决定如何选择构造子。 例如将二叉树镜像的函数：

```lean
def BinTree.mirror : BinTree α → BinTree α
  | BinTree.leaf => BinTree.leaf
  | BinTree.branch l x r => BinTree.branch (mirror r) x (mirror l)
```

省略命名空间使代码显著变短，但代价是在没有Lean编译器，例如code review时，代码会变得难以阅读：

```lean
def BinTree.mirror : BinTree α → BinTree α
  | .leaf => .leaf
  | .branch l x r => .branch (mirror r) x (mirror l)
```

通过期望的类型来消除命名空间的歧义，同样可以应用于构造子之外的名称。 例如`BinTree.empty`定义为一种创建`BinTree`的方式，那么它也可以和点号一起使用：

```lean
def BinTree.empty : BinTree α := .leaf
```

```lean
#check (.empty : BinTree Nat)
```

> **Output**
>
> ```text
> BinTree.empty : BinTree Nat
> ```

### 或-模式 {#or-patterns}

当有多个模式匹配的分支时，例如`match`表达式，那么不同的模式可以共享同一个结果表达式。 表示一周的每一天的类型`Weekday`：

```lean
inductive Weekday where
  | monday
  | tuesday
  | wednesday
  | thursday
  | friday
  | saturday
  | sunday
deriving Repr
```

可以用模式匹配检查某一天是否是周末：

```lean
def Weekday.isWeekend (day : Weekday) : Bool :=
  match day with
  | Weekday.saturday => true
  | Weekday.sunday => true
  | _ => false
```

首先可以用点号来简化：

```lean
def Weekday.isWeekend (day : Weekday) : Bool :=
  match day with
  | .saturday => true
  | .sunday => true
  | _ => false
```

因为周末的两天都有相同的结果`true`，所以可以精简成：

```lean
def Weekday.isWeekend (day : Weekday) : Bool :=
  match day with
  | .saturday | .sunday => true
  | _ => false
```

进一步可以简化成没有参数名称的函数：

```lean
def Weekday.isWeekend : Weekday → Bool
  | .saturday | .sunday => true
  | _ => false
```

实际上结果表达式只是简单地被复制。所以模式也可以绑定变量，这个例子在和类型(Sum Type)两边具有相同类型时，将`inl`和`inr`构造子去除：

```lean
def condense : α ⊕ α → α
  | .inl x | .inr x => x
```

但是因为结果表达式只是被复制，所以模式绑定的变量也可以具有不同类型。 重载的函数可以让同一个结果表达式用于多个绑定不同类型的变量的模式：

```lean
def stringy : Nat ⊕ Weekday → String
  | .inl x | .inr x => s!"It is {repr x}"
```

实践中，只有在所有模式都存在的变量才可以在结果表达式中引用，因为这条表达式必须对所有分支都有意义。`getTheNat` 中只有`n`可以被访问，使用`x`或`y`将会导致错误。

```lean
def getTheNat : (Nat × α) ⊕ (Nat × β) → Nat
  | .inl (n, x) | .inr (n, y) => n
```

这种类似的情况中访问`x`同样会导致错误，因为`x`在第二个模式中不存在：

```lean
def getTheAlpha : (Nat × α) ⊕ (Nat × α) → α
  | .inl (n, x) | .inr (n, y) => x
```

> **Lean Error**
>
> ```text
> Unknown identifier `x`
> ```

简单地对结果表达式进行复制，会导致某些令人惊讶的行为。 例如，下列定义是合法的，因为`inr`分支实际上引用的是全局定义`str`：

```lean
def str := "Some string"

def getTheString : (Nat × String) ⊕ (Nat × β) → String
  | .inl (n, str) | .inr (n, y) => str
```

在不同分支上调用该函数会让人困惑。 第一种情况中，需要提供类型标记告诉Lean类型`β`是什么：

```lean
#eval getTheString (.inl (20, "twenty") : (Nat × String) ⊕ (Nat × String))
```

> **Output**
>
> ```text
> "twenty"
> ```

第二种情况被使用的是全局定义：

```lean
#eval getTheString (.inr (20, "twenty"))
```

> **Output**
>
> ```text
> "Some string"
> ```

使用或-模式可以极大简化某些定义，让它们更加清晰，例如`Weekday.isWeekend`。 但因为存在可能导致困惑的行为，需要十分小心地使用，特别是涉及不同类型的变量，或不相交的变量集合时。

## 总结 {#monads-summary}

### 编码副作用 {#encoding-side-effects}

Lean 是一种纯函数式语言。这意味着它不包含副作用，例如可变变量、日志记录或异常。 但是，大多数副作用都可以使用函数和归纳类型或结构体的组合进行**编码**。 例如，可变状态可以编码为从初始状态到一对最终状态和结果的函数， 异常可以编码为具有成功终止构造子和错误构造子的归纳类型。

每组编码的作用都是一种类型。因此，如果程序使用这些编码作用，那么这在它的类型中是显而易见的。 函数式编程并不意味着程序不能使用作用，它只是要求它们 **诚实地** 说明它们使用的作用。 Lean 类型签名不仅描述了函数期望的参数类型和它返回的结果类型，还描述了它可能使用的作用。

### 单子类型类 {#monad-type-class-summary}

在允许在任何地方使用作用的语言中编写纯函数式程序是可能的。 例如，`2 + 3` 是一个有效的 Python 程序，它没有任何作用。 类似地，组合具有作用的程序需要一种方法来说明作用必须发生的顺序。 毕竟，异常是在修改变量之前还是之后抛出是有区别的。

类型类 `Monad` 刻画了这两个重要属性。它有两个方法：`pure` 表示没有副作用的程序， `bind` 顺序执行有副作用的程序。`Monad` 实例的约束确保了 `bind` 和 `pure` 实际上刻画了纯计算和顺序执行。

### 单子的 `do`-记法 {#do-notation-summary}

`do` 符号不仅限于`IO` ，它也适用于任何单子。 它允许使用单子的程序以类似于面向语句的语言的风格编写，语句一个接一个地顺序执行。 此外，`do`-记法还支持许多其他方便的简写，例如嵌套动作。 使用 `do` 编写的程序在幕后会被翻译为 `>>=` 的应用。

### 定制单子 {#custom-monads-summary}

不同的语言提供不同的副作用集。虽然大多数语言都具有可变变量和文件 I/O， 但并非所有语言都具有异常等特性。其他语言提供罕见或独特的副作用， 例如 Icon 基于搜索的程序执行、Scheme 和 Ruby 的续体以及 Common Lisp 的可恢复异常。 用单子对副作用进行编码的一个优点是，程序不受语言提供的副作用集的限制。 由于 Lean 被设计为能方便地使用任何单子进行编程， 因此程序员可以自由选择最适合任何给定应用的副作用集。

### `IO` 单子 {#io-monad-summary}

可以在现实世界中产生影响的程序在 Lean 中被写作 `IO` 活动。 `IO` 是众多单子中的一个。`IO` 单子对状态和异常进行编码，其中状态用于跟踪世界的状态， 异常则对失败和恢复进行建模。
