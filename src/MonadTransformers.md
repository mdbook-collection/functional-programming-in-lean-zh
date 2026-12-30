# 单子转换器 {#monad-transformers}

单子是一种在纯语言中编码某些副作用的方式。不同的单子可以编码不同的副作用，例如状态和错误处理。很多单子甚至会提供在大多数语言中不可用的有用作用，例如非确定性搜索、读取器，甚至续体。

一个典型的应用程序有一组易于测试的不包含单子的核心函数，并配对了一个使用单子来编码必要应用逻辑的外部封装。这些单子是由常见的组件构建的。

比如：

- 可变状态通过具有相同类型的函数参数和返回值来编码
- 错误处理通过具有类似于  的返回类型来编码，该类型具有用于表示成功和失败的构造函数
- 通过将返回值与日志配对，对日志进行编码

然而，手动编写每个单子是繁琐的，需要定义各种类型类的样板代码。每个组件也都可以提取到一个定义中，该定义修改某个其他单子以添加额外的作用。这种定义称为**单子转换器**（Monad Transformer）。一个具体的单子可以从一组单子转换器构建，从而实现更多代码的重用。

## 组合 IO 与 Reader {#io-reader}

当应用程序存在类似“当前配置”的数据需要通过多次递归调用传递时，读取器单子（Reader Monad）就会派上用场。 这种程序有一个例子是 `tree`，它递归地打印当前目录及其子目录中的文件，并用字符表示它们的树形结构。 本章中的 `tree` 版本名为 `doug` ，取自北美西海岸的道格拉斯冷杉，在显示目录结构时，它提供了 Unicode 框画字符或其 ASCII 对应字符选项。

例如，以下命令将在名为 `doug-demo` 的目录中创建一个目录结构和一些空文件：

运行 `doug` 的结果如下：

### 实现 {#reader-io-implementation}

在内部，`doug` 在递归遍历目录结构时会向下传递一个配置值。 该配置包含两个字段： `useASCII` 决定是否使用 Unicode 框画字符或 ASCII 垂直线和破折号字符来表示结构，而 `currentPrefix` 字段包含了一个字符串，用于在每行输出前添加。 随着当前目录的深入，前缀字符串会不断积累目录中的指标。 配置是一个结构体：

```lean
structure Config where
  useASCII : Bool := false
  currentPrefix : String := ""
```

该结构体的两个字段都有默认定义。 默认的 `Config` 使用 Unicode 显示，不带前缀。

调用 `doug` 的用户需要提供命令行参数。 用法如下：

```lean
def usage : String :=
  "Usage: doug [--ascii]
Options:
\t--ascii\tUse ASCII characters to display the directory structure"
```

据此，可以通过查看命令行参数列表来构建配置：

```lean
def configFromArgs : List String → Option Config
  | [] => some {} -- both fields default
  | ["--ascii"] => some {useASCII := true}
  | _ => none
```

`main` 函数是一个名为 `dirTree` 的内部函数的包装，它根据一个配置来显示目录的内容。 在调用 `dirTree` 之前，`main` 需要处理命令行参数。 它还必须向操作系统返回适当的退出状态码：

```lean
def main (args : List String) : IO UInt32 := do
  match configFromArgs args with
  | some config =>
    dirTree config (← IO.currentDir)
    pure 0
  | none =>
    IO.eprintln s!"Didn't understand argument(s) {" ".separate args}\n"
    IO.eprintln usage
    pure 1
```

`IO.eprintln` 是 `IO.println` 的一个版本，它输出到标准错误。

并非所有路径都应显示在目录树中。 特别是名为 `.` 或 `..` 的文件，因为它们实际上是用于导航的特殊标记，而不是文件本身。 应该显示的文件有两种：普通文件和目录：

```lean
inductive Entry where
  | file : String → Entry
  | dir : String → Entry
```

为了确定是否要显示某个文件以及它是哪种条目，`doug` 依赖 `toEntry` 函数 ：

```lean
def toEntry (path : System.FilePath) : IO (Option Entry) := do
  match path.components.getLast? with
  | none => pure (some (.dir ""))
  | some "." | some ".." => pure none
  | some name =>
    pure (some (if (← path.isDir) then .dir name else .file name))
```

`System.FilePath.components` 在目录分隔符处分割路径名，并将路径转换为路径组件的列表。 如果没有最后一个组件，那么该路径就是根目录。 如果最后一个组件是一个特殊的导航文件（`.` 或 `..`），则应排除该文件。 否则，目录和文件将被包装在相应的构造函数中。

Lean 的逻辑无法确定目录树是否有限。 事实上，有些系统允许构建循环目录结构。 因此，`dirTree` 函数必须被声明为 `partial`：

```lean
partial def dirTree (cfg : Config) (path : System.FilePath) : IO Unit := do
  match ← toEntry path with
  | none => pure ()
  | some (.file name) => showFileName cfg name
  | some (.dir name) =>
    showDirName cfg name
    let contents ← path.readDir
    let newConfig := cfg.inDirectory
    doList (contents.qsort dirLT).toList fun d =>
      dirTree newConfig d.path
```

对  的调用是一个 嵌套操作 —— 在箭头没有其他含义的位置，如 `match`，括号是可以省略的。 当文件名与树中的条目不对应时（例如，因为它是 `..`）， 什么也不做。 当文件名指向一个普通文件时， 会调用一个辅助函数，以当前配置来显示该文件。 当文件名指向一个目录时，将通过一个辅助函数来显示该目录，然后其内容将递归地显示在一个新的配置中，其中的前缀已被扩写，以说明它位于一个新的目录中。 目录的内容按顺序排序，以便使输出具有确定性，比较依据是 。

```lean
def dirLT (e1 : IO.FS.DirEntry) (e2 : IO.FS.DirEntry) : Bool :=
  e1.fileName < e2.fileName
```

文件和目录的名称通过 `showFileName` 和 `showDirName` 函数来显示：

```lean
def showFileName (cfg : Config) (file : String) : IO Unit := do
  IO.println (cfg.fileName file)

def showDirName (cfg : Config) (dir : String) : IO Unit := do
  IO.println (cfg.dirName dir)
```

这两个辅助函数都委托给了将 ASCII 与 Unicode 设置考虑在内的 `Config` 上的函数：

```lean
def Config.preFile (cfg : Config) :=
  if cfg.useASCII then "|--" else "├──"

def Config.preDir (cfg : Config) :=
  if cfg.useASCII then "|  " else "│  "

def Config.fileName (cfg : Config) (file : String) : String :=
  s!"{cfg.currentPrefix}{cfg.preFile} {file}"

def Config.dirName (cfg : Config) (dir : String) : String :=
  s!"{cfg.currentPrefix}{cfg.preFile} {dir}/"
```

同样，`Config.inDirectory` 用目录标记扩写了前缀：

```lean
def Config.inDirectory (cfg : Config) : Config :=
  {cfg with currentPrefix := cfg.preDir ++ " " ++ cfg.currentPrefix}
```

`doList` 函数可以在目录内容的列表中迭代 IO 操作。 由于 `doList` 只执行列表中的所有操作，并不根据任何操作返回的值来决定控制流，因此不需要使用 `Monad` 的全部功能，它适用于任何 `Applicative` 应用程序：

```lean
def doList [Applicative f] : List α → (α → f Unit) → f Unit
  | [], _ => pure ()
  | x :: xs, action =>
    action x *>
    doList xs action
```

### 使用自定义单子 {#reader-io-custom-monad}

虽然这种 `doug` 实现可以正常工作，但手动传递配置不仅费事还容易出错。 例如，类型系统无法捕获向下传递的错误配置。 读取器作用不仅可以确保在所有递归调用中都传递相同的配置，而且有助于优化冗长的代码。

要创建一个同时也是  读取器的  ，首先要按照求值器示例中的方法定义类型及其  实例：

```lean
def ConfigIO (α : Type) : Type :=
  Config → IO α

instance : Monad ConfigIO where
  pure x := fun _ => pure x
  bind result next := fun cfg => do
    let v ← result cfg
    next v cfg
```

这个 `Monad` 实例与 `Reader` 实例的区别在于，它使用 `IO` 单子中的 `do` 标记 作为 `bind` 返回函数的主体，而不是直接将 `next` 应用于 `result` 返回的值。 由 `result` 执行的任何 `IO` 作用都必须在调用 `next` 之前发生，这一点由 `IO` 单子的 `bind` 操作符来保证。 `ConfigIO` 不是宇宙多态的，因为底层的 `IO` 类型也不是宇宙多态的。

运行 `ConfigIO` 操作需要向其提供一个配置，从而将其转换为 `IO` 操作：

```lean
def ConfigIO.run (action : ConfigIO α) (cfg : Config) : IO α :=
  action cfg
```

这个函数其实并无必要，因为调用者只需直接提供配置即可。 不过，给操作命名可以让我们更容易看出代码的各部分会在哪个单子中运行。

下一步是定义访问当前配置的方法，作为 `ConfigIO` 的一部分：

```lean
def currentConfig : ConfigIO Config :=
  fun cfg => pure cfg
```

这与求值器示例中的  相同，只是它使用了  的  来返回其值，而不是直接返回。 因为进入一个目录会修改递归调用范围内的当前配置，因此有必要提供一种修改配置的方法：

```lean
def locally (change : Config → Config) (action : ConfigIO α) : ConfigIO α :=
  fun cfg => action (change cfg)
```

`doug` 中的大部分代码都不需要配置，因此 `doug` 会从标准库中调用普通的 Lean `IO` 操作，这些操作当然也不需要`Config` 。 普通的 `IO` 操作可以使用 `runIO` 运行，它会忽略配置参数：

```lean
def runIO (action : IO α) : ConfigIO α :=
  fun _ => action
```

有了这些组件， 和  可以修改为使用  单子来隐式获取配置参数。 它们使用 嵌套动作 来获取配置，并使用  来实际执行对  的调用：

```lean
def showFileName (file : String) : ConfigIO Unit := do
  runIO (IO.println ((← currentConfig).fileName file))

def showDirName (dir : String) : ConfigIO Unit := do
  runIO (IO.println ((← currentConfig).dirName dir))
```

在新版的 `dirTree` 中，对 `toEntry` 和 `readDir` 的调用被封装在 `runIO` 中。 此外，它不再构建一个新的配置，然后要求程序员跟踪将哪个配置传递给递归调用，而是使用 `locally` 自然地将修改后的配置限定在程序的一小块区域内，在该区域内，它是 *唯一* 有效的配置：

```lean
partial def dirTree (path : System.FilePath) : ConfigIO Unit := do
  match ← runIO (toEntry path) with
    | none => pure ()
    | some (.file name) => showFileName name
    | some (.dir name) =>
      showDirName name
      let contents ← runIO path.readDir
      locally (·.inDirectory)
        (doList (contents.qsort dirLT).toList fun d =>
          dirTree d.path)
```

新版本的 `main` 使用 `ConfigIO.run` 来调用带有初始配置的`dirTree` ：

```lean
def main (args : List String) : IO UInt32 := do
    match configFromArgs args with
    | some config =>
      (dirTree (← IO.currentDir)).run config
      pure 0
    | none =>
      IO.eprintln s!"Didn't understand argument(s) {" ".separate args}\n"
      IO.eprintln usage
      pure 1
```

与手动传递配置相比，这种自定义单子有很多优点：

1. 能更容易确保配置被原封不动地向下传递，除非需要更改
2. 传递配置与打印目录内容之间的关系更加清晰
3. 随着程序的增长，除了传播配置外，将有越来越多的中间层无需对配置进行处理，这些层并不需要随着配置逻辑的变化而重写。

不过，也有一些明显的缺点：

1. 随着程序的发展和单子需要更多功能，比如 `locally` 和 `currentConfig` 等基本算子都需要更新。
2. 将普通的 `IO` 操作封装在 `runIO` 中会产生语法噪音，影响程序的流畅性
3. 手写单子实例是重复性的工作，而且向另一个单子添加读取器作用的技术是一种依赖文档和交流开销的设计模式

使用一种名为 *单子转换器* 的技术，可以解决所有这些弊端。 单子转换器以一个单子作为参数，并返回一个新的单子。 单子转换器包括：

1. 转换器本身的定义，通常是一个从类型到类型的函数
2. 假定内部类型已经是一个单子的  实例
3. 从内部单子“提升”一个操作到转换后的单元的操作符，类似于 .

### 将读取器添加到任意单子 {#ReaderT}

在`ConfigIO` 中，通过将 `IO α` 包装成一个函数类型，为 `IO` 添加了读取器作用。 Lean 的标准库有一个函数，可以对 *任意* 多态类型执行此操作，称为`ReaderT` ：

```lean
def ReaderT (ρ : Type u) (m : Type u → Type v) (α : Type u) :
    Type (max u v) :=
  ρ → m α
```

它的参数如下:

-  是读取器可以访问的环境
-  是被转换的单子，例如
-  是单子计算返回值的类型  和  都在同一个宇宙中，因为在单子中检索环境的算子将具有  类型。

有了`ReaderT` ，`ConfigIO` 就变成了:

```lean
abbrev ConfigIO (α : Type) : Type := ReaderT Config IO α
```

它是一个 `abbrev`，因为在标准库中定义了许多关于 `ReaderT` 的有用功能，而不可归约的定义会隐藏这些功能。 与其让 `ConfigIO` 直接使用这些功能，不如让 `ConfigIO` 的行为与 `ReaderT Config IO` 保持一致。

手动编写的 `currentConfig` 从读取器中获取了环境。 这种作用可以以通用形式定义，适用于 `ReaderT` 的所有用途，名为`read` ：

```lean
def read [Monad m] : ReaderT ρ m ρ :=
   fun env => pure env
```

然而，并不是每个提供读取器作用的单子都是用 `ReaderT` 构建的。 类型类 `MonadReader` 允许任何单子提供 `read` 操作符：

```lean
class MonadReader (ρ : outParam (Type u)) (m : Type u → Type v) :
    Type (max (u + 1) v) where
  read : m ρ

instance [Monad m] : MonadReader ρ (ReaderT ρ m) where
  read := fun env => pure env

export MonadReader (read)
```

类型 `ρ` 是一个输出参数，因为任何给定的单子通常只通过读取器提供单一类型的环境，所以在已知单子时自动选择它可以使程序编写更方便。

`ReaderT` 的 `Monad` 实例与 `ConfigIO` 的 `Monad` 实例基本相同，只是 `IO` 被某个表示任意单子的参数 `m` 所取代:

```lean
instance [Monad m] : Monad (ReaderT ρ m) where
  pure x := fun _ => pure x
  bind result next := fun env => do
    let v ← result env
    next v env
```

下一步是消除对 `runIO` 的使用。 当 Lean 遇到单子类型不匹配时，它会自动尝试使用名为 `MonadLift` 的类型类，将实际的单子转换为预期单子。 这一过程与使用强制转换相似。 `MonadLift` 的定义如下：

```lean
class MonadLift (m : Type u → Type v) (n : Type u → Type w) where
  monadLift : {α : Type u} → m α → n α
```

方法 `monadLift` 可以将单子 `m` 转换为单子`n` 。 这个过程被称为“提升”，因为它将嵌入到单子中的动作转换成周围单子中的动作。 在本例中，它将用于把 `IO` “提升”到`ReaderT Config IO` ，尽管该实例适用于 *任何* 内部单子`m` ：

```lean
instance : MonadLift m (ReaderT ρ m) where
  monadLift action := fun _ => action
```

`monadLift` 的实现与 `runIO` 非常相似。 事实上，只需定义 `showFileName` 和 `showDirName` 即可，无需使用`runIO` ：

```lean
def showFileName (file : String) : ConfigIO Unit := do
  IO.println s!"{(← read).currentPrefix} {file}"

def showDirName (dir : String) : ConfigIO Unit := do
  IO.println s!"{(← read).currentPrefix} {dir}/"
```

原版 `ConfigIO` 中的最后一个操作还需要翻译成 `ReaderT` 的形式：`locally`。 该定义可以直接翻译为`ReaderT` ，但 Lean 标准库提供了一个更通用的版本。 标准版本被称为`withReader` ，它是名为 `MonadWithReader` 的类型类的一部分：

```lean
class MonadWithReader (ρ : outParam (Type u)) (m : Type u → Type v) where
  withReader {α : Type u} : (ρ → ρ) → m α → m α
```

正如在 `MonadReader` 中一样，环境 `ρ` 是一个`outParam` 。 `withReader` 操作是被导出的，所以在编写时不需要在前面加上类型类名：

```lean
export MonadWithReader (withReader)
```

`ReaderT` 的实例与 `locally` 的定义基本相同：

```lean
instance : MonadWithReader ρ (ReaderT ρ m) where
  withReader change action :=
    fun cfg => action (change cfg)
```

有了这些定义,我们便可以定义新版本的`dirTree` :

```lean
partial def dirTree (path : System.FilePath) : ConfigIO Unit := do
  match ← toEntry path with
    | none => pure ()
    | some (.file name) => showFileName name
    | some (.dir name) =>
      showDirName name
      let contents ← path.readDir
      withReader (·.inDirectory)
        (doList (contents.qsort dirLT).toList fun d =>
          dirTree d.path)
```

除了用 `withReader` 替换 `locally` 外，其他内容保持不变。

在本节中，用 `ReaderT` 代替自定义的 `ConfigIO` 类型并没有节省大量代码行数。 不过，使用标准库中的组件重写代码确实有长远的好处。 首先，了解 `ReaderT` 的读者不需要花时间去理解 `ConfigIO` 的 `Monad` 实例，也不需要逆向理解单子本身的含义。 相反，他们可以沿用自己的初步理解。 接下来，给单子添加更多的作用（例如计算每个目录中的文件并在最后显示计数的状态作用）所需的代码改动要少得多，因为库中提供的单子转换器和 `MonadLift` 实例配合得很好。 最后，使用标准库中包含的一组类型类，多态代码的编写方式可以使其适用于各种单子，而无需关心单子转换器的应用顺序等细节。 正如某些函数可以在任何单子中工作一样，另一些函数也可以在任何提供特定类型状态或特定类型异常的单子中工作，而不必特别描述特定的具体单子提供状态或异常的 *方式*。

### 练习 {#reader-io-exercises}

#### 控制点文件的显示 {#controlling-dotfiles}

文件名以点字符 (`'.'`) 开头的文件通常代表隐藏文件，如源代码管理的元数据和配置文件。 修改 `doug` 并加入一个选项，以显示或隐藏以点开头的文件名。 应使用命令行选项 `-a` 来控制该选项。

#### 起始目录作为参数 {#starting-directory}

修改 `doug` ，使其可以将起始目录作为额外的命令行参数。

## 单子构建工具包 {#construction-kit}

 并不是唯一有用的单子转换器。 本节将介绍一些额外的转换器。 每个单子转换器都由以下部分组成：

1. 一个以单子为参数定义或数据类型 。     它的类型应类似于 `(Type u → Type v) → Type u → Type v`，尽管它可以接受单子之前的其他参数。
2.  的  实例依赖于  实例。这使得转换后的单子也可以作为单子使用。
3. 一个  实例，可将任意单子  的  类型的操作转换为  类型的操作。这使得底层单子中的操作可以在转换后的单子中使用。

此外，转换器的 `Monad` 实例也应该遵守 `Monad` 的约定，至少在底层的 `Monad` 实例遵守的情况下。 另外，`monadLift (pure x : m α)` 应该等价于转换后的单子中的 `pure x` ，而且 `monadLift` 应对于 `bind` 可分配，这样 `monadLift (x >>= f : m α)` 就等同于 `(monadLift x : m α) >>= fun y => monadLift (f y)` 。

许多单子转换器还定义了 `MonadReader` 风格的类型类，用于描述单子中可用的实际作用。 这可以提供更大的灵活性：它允许编写只依赖接口的程序，而不限制底层单子必须由给定的转换器实现。 类型类是程序表达其需求的一种方式，而单子转换器则是满足这些需求的一种便捷方式。

### 使用 `OptionT` 失败 {#OptionT}

由 `Option` 单子表示的失败和由 `Except` 单子表示的异常都有相应的转换器。 对于 `Option` 单子，可以通过让单子包含 `Option α` 类型的值来为单子添加失败，否则单子将包含 `α` 类型的值。 例如，`IO (Option α)` 表示并不总是返回 `α` 类型值的 `IO` 操作。 这就需要定义单子转换器`OptionT` ：

```lean
def OptionT (m : Type u → Type v) (α : Type u) : Type v :=
  m (Option α)
```

我们以一个向用户提问的程序为例来说明 `OptionT` 的作用。 函数 `getSomeInput` 要求输入一行内容，并删除两端的空白。 如果修剪后的输入是非空的，就会返回，但如果没有非空格字符，函数就会失败：

```lean
def getSomeInput : OptionT IO String := do
  let input ← (← IO.getStdin).getLine
  let trimmed := input.trimAscii
  if trimmed.isEmpty then
    failure
  else pure trimmed.copy
```

这个应用软件可以追踪用户的姓名和他们最喜欢的甲虫种类：

```lean
structure UserInfo where
  name : String
  favoriteBeetle : String
```

询问用户输入并不比只使用 `IO` 的函数更冗长：

```lean
def getUserInfo : OptionT IO UserInfo := do
  IO.println "What is your name?"
  let name ← getSomeInput
  IO.println "What is your favorite species of beetle?"
  let beetle ← getSomeInput
  pure ⟨name, beetle⟩
```

然而，由于函数是在 `OptionT IO` 上下文中运行的，而不仅仅是在 `IO` 中，因此第一次调用 `getSomeInput` 失败会导致整个 `getUserInfo` 失败，控制权永远不会到达关于甲虫的问题。 主函数 `interact` 在纯的 `IO` 上下文中调用`getUserInfo` ，这样就可以通过匹配内部的 `Option` 来检查调用成功还是失败：

```lean
def interact : IO Unit := do
  match ← getUserInfo with
  | none =>
    IO.eprintln "Missing info"
  | some ⟨name, beetle⟩ =>
    IO.println s!"Hello {name}, whose favorite beetle is {beetle}."
```

#### 单子实例 {#OptionT-monad-instance}

在编写单子实例发现了一个难题。 根据类型，`pure` 应该使用底层单子 `m` 中的 `pure` 和`some` 。 正如 `Option` 的 `bind` 在第一个参数上分支，然后传播`none` ，`OptionT` 的 `bind` 应该运行构成第一个参数的单子操作，在结果上分支，然后传播`none` 。 按照这个框架可以得到 Lean 不接受的如下定义：

```lean
instance [Monad m] : Monad (OptionT m) where
  pure x := pure (some x)
  bind action next := do
    match (← action) with
    | none => pure none
    | some v => next v
```

错误信息显示了一个隐含的类型不匹配：

> **Lean Error**
>
> ```text
> Application type mismatch: The argument
>   some x
> has type
>   Option α✝
> but is expected to have type
>   α✝
> in the application
>   pure (some x)
> ```

这里的问题是 Lean 为周围的 `pure` 使用选择了错误的 `Monad` 实例。 类似的错误也发生在 `bind` 的定义中。 一种解决方案是使用类型标注来引导 Lean 选择正确的 `Monad` 实例：

```lean
instance [Monad m] : Monad (OptionT m) where
  pure x := (pure (some x) : m (Option _))
  bind action next := (do
    match (← action) with
    | none => pure none
    | some v => next v : m (Option _))
```

虽然这种解决方案可行，但它不够优雅，代码也变得有点啰嗦。

另一种解决方案是定义函数，由函数的类型签名引导 Lean 找到正确的实例。 事实上，`OptionT` 自身可以定义为一个结构：

```lean
structure OptionT (m : Type u → Type v) (α : Type u) : Type v where
  run : m (Option α)
```

这可以解决这个问题，因为构造函数 `OptionT.mk` 和字段访问函数 `OptionT.run` 将引导类型类推理到正确的实例。 但这样做的缺点是，生成的代码会更复杂，而且这些结构会使阅读证明更加困难。 我们可以通过定义与构造函数 `OptionT.mk` 和字段 `OptionT.run` 具有相同作用的函数来实现两全其美的效果，但这些函数要与直接定义一起使用：

```lean
def OptionT.mk (x : m (Option α)) : OptionT m α := x

def OptionT.run (x : OptionT m α) : m (Option α) := x
```

这两个函数直接返回的其原输入，但它们指明了旨在呈现 `OptionT` 接口的代码与旨在呈现底层单子 `m` 接口的代码之间的边界。 使用这些辅助函数，`Monad` 实例变得更加可读：

```lean
instance [Monad m] : Monad (OptionT m) where
  pure x := OptionT.mk (pure (some x))
  bind action next := OptionT.mk do
    match ← action with
    | none => pure none
    | some v => next v
```

在这里，使用 `OptionT.mk` 表示其参数应被视为使用 `m` 接口的代码，它允许 Lean 选择正确的 `Monad` 实例。

定义完单子实例后，最好检查一下单子约定是否满足。 第一步是证明 `bind (pure v) f` 与 `f v` 相同。 步骤如下：

Unfolding the definitions of  and

Desugaring nested action syntax

Desugaring `do`-notation

Using the first monad rule for `m`

Reduce `match`

Definition of

第二条规则指出，`bind w pure` 与 `w` 相同。 为了证明这一点，展开 `bind` 和 `pure` 的定义，得出：

```lean
OptionT.mk do
    match ← w with
    | none => pure none
    | some v => pure (some v)
```

在这个模式匹配中，两种情况的结果都与被匹配的模式相同，只是在其周围加上了`pure` 。 换句话说，它等同于`w >>= fun y => pure y` ，这是 `m` 的第二个单子规则的一个实例。

最后一条规则指出 `bind (bind v f) g` 与 `bind v (fun x => bind (f x) g)` 相同。 通过扩展 `bind` 和 `pure` 的定义，然后将其委托给底层单子`m` ，可以用同样的方法对其进行检查。

#### 一个 `Alternative` 实例 {#OptionT-Alternative-instance}

一种使用 `OptionT` 的便捷方法是通过 `Alternative` 类型类。 成功返回已经由 `pure` 表示，而 `Alternative` 的 `failure` 和 `orElse` 方法提供了一种编写程序的方式，可以从多个子程序中返回第一个成功的结果：

```lean
instance [Monad m] : Alternative (OptionT m) where
  failure := OptionT.mk (pure none)
  orElse x y := OptionT.mk do
    match ← x with
    | some result => pure (some result)
    | none => y ()
```

#### 提升 {#OptionT-lifting}

将一个操作从 `m` 移植到 `OptionT m` 只需要用 `some` 包装计算结果：

```lean
instance [Monad m] : MonadLift m (OptionT m) where
  monadLift action := OptionT.mk do
    pure (some (← action))
```

### 异常 {#exceptions}

单子转换器版本的 `Except` 与单子转换器版本的 `Option` 非常相似。 向`m` ` ` `α` 类型的单子动作添加 `ε` 类型的异常，可以通过向 `α` 添加异常来实现，从而产生`m (Except ε α)` ：

```lean
def ExceptT (ε : Type u) (m : Type u → Type v) (α : Type u) : Type v :=
  m (Except ε α)
```

`OptionT` 提供了 `OptionT.mk` 和 `OptionT.run` 函数来引导类型检查器找到正确的 `Monad` 实例。 这个技巧对 `ExceptT` 也很有用：

```lean
  def ExceptT.mk {ε α : Type u} (x : m (Except ε α)) : ExceptT ε m α := x

  def ExceptT.run {ε α : Type u} (x : ExceptT ε m α) : m (Except ε α) := x
```

用于 `ExceptT` 的 `Monad` 实例与用于 `OptionT` 的实例也非常相似。 唯一不同的是，它传播的是一个特定的错误值，而不是`none` ：

```lean
instance {ε : Type u} {m : Type u → Type v} [Monad m] :
    Monad (ExceptT ε m) where
  pure x := ExceptT.mk (pure (Except.ok x))
  bind result next := ExceptT.mk do
    match ← result with
    | .error e => pure (.error e)
    | .ok x => next x
```

`ExceptT.mk` 和 `ExceptT.run` 的类型签名包含一个微妙的细节：它们明确地注释了 `α` 和 `ε` 的宇宙层级。 如果它们没有被明确注释，那么 Lean 会生成一个更通用的类型签名，其中它们拥有不同的多态宇宙变量。 然而， `ExceptT` 的定义希望它们在同一个宇宙中，因为它们都可以作为参数提供给`m` 。 这会导致 `Monad` 实例出现问题，即宇宙层级求解器无法找到有效的解决方案：

```lean
def ExceptT.mk (x : m (Except ε α)) : ExceptT ε m α := x
```

```lean
instance {ε : Type u} {m : Type u → Type v} [Monad m] :
    Monad (ExceptT ε m) where
  pure x := ExceptT.mk (pure (Except.ok x))
  bind result next := ExceptT.mk do
    match (← result) with
    | .error e => pure (.error e)
    | .ok x => next x
```

> **Lean Error**
>
> ```text
> stuck at solving universe constraint
>   max ?u.10439 ?u.10440 =?= u
> while trying to unify
>   ExceptT ε m β✝ : Type v
> with
>   ExceptT.{max ?u.10440 ?u.10439, v} ε m β✝ : Type v
> ```

这种错误信息通常是由欠约束的宇宙变量引起的。 诊断起来可能很棘手，但第一步可以查找某些定义中重复使用的宇宙变量，而其他定义中没有重复使用的宇宙变量。

与 `Option` 不同，`Except` 数据类型通常不作为数据结构使用。 它总是作为控制结构与其 `Monad` 实例一起使用。 这意味着将 `Except ε` 操作提升到 `ExceptT ε m` 以及对底层单子 `m` 的操作都是合理的。 通过用 `m` 的 `pure` 对 `Except` 操作进行包装，可以将其提升为 `ExceptT` 操作，因为一个只有异常作用的动作不可能有来自单子 `m` 的任何作用：

```lean
instance [Monad m] : MonadLift (Except ε) (ExceptT ε m) where
  monadLift action := ExceptT.mk (pure action)
```

由于 `m` 中的操作不包含任何异常，因此它们的值应该用 `Except.ok` 封装。 这可以利用 `Functor` 是 `Monad` 的超类这一事实来实现，因此可以使用`Functor.map` ，将函数应用于任何单子计算的结果：

```lean
instance [Monad m] : MonadLift m (ExceptT ε m) where
  monadLift action := ExceptT.mk (.ok <$> action)
```

#### 异常的类型类 {#exceptions-type-classes}

异常处理从根本上说包括两种操作：抛出异常的能力和恢复异常的能力。 到目前为止，我们分别使用 `Except` 的构造函数和模式匹配来实现这一点。 然而，这将使用异常的程序与异常处理作用的特定编码联系在一起。 使用类型类来捕获这些操作，可以让使用异常的程序在 *任何* 支持抛出和捕获的单子中使用。

抛出异常应该以异常作为参数，而且应该允许在任何要求执行单子动作的上下文中抛出异常。 规范中 “任何上下文” 的部分可以写成一种类型，即 `m α` ——— 因为没有办法产生任意类型的值，所以 `throw` 操作必须能使控制权离开程序的这一部分。 捕获异常应该接受任何单子操作和处理程序，处理程序应该解释如何从异常返回到操作的类型：

```lean
class MonadExcept (ε : outParam (Type u)) (m : Type v → Type w) where
  throw : ε → m α
  tryCatch : m α → (ε → m α) → m α
```

`MonadExcept` 的宇宙层级与 `ExceptT` 不同。 在 `ExceptT` 中，`ε` 和 `α` 具有相同的层级，而 `MonadExcept` 则没有这种限制。 这是因为 `MonadExcept` 从不将异常值置于 `m` 内。 在这个定义中，最通用的宇宙签名承认 `ε` 和 `α` 是完全独立的。 更通用意味着类型类可以为更多类型实例化。

下面是一个简单的除法服务，作为使用 `MonadExcept` 的一个示例程序。 程序分为两部分：前端提供基于字符串的用户界面，用于处理错误；后端实际执行除法操作。 前后端都可以抛出异常，前者用于处理格式错误的输入，后者用于处理除数为零的错误。 定义异常为一种归纳类型：

```lean
inductive Err where
  | divByZero
  | notANumber : String → Err
```

后端检查是否为零，如果为零，则进行除法：

```lean
def divBackend [Monad m] [MonadExcept Err m] (n k : Int) : m Int :=
  if k == 0 then
    throw .divByZero
  else pure (n / k)
```

如果传入的字符串不是数字，前端的辅助函数 `asNumber` 会抛出异常。 整个前端会将输入转换为 `Int` 并调用后端，通过返回友好的错误字符串来处理异常：

```lean
def asNumber [Monad m] [MonadExcept Err m] (s : String) : m Int :=
  match s.toInt? with
  | none => throw (.notANumber s)
  | some i => pure i
```

```lean
def divFrontend [Monad m] [MonadExcept Err m] (n k : String) : m String :=
  tryCatch (do pure (toString (← divBackend (← asNumber n) (← asNumber k))))
    fun
      | .divByZero => pure "Division by zero!"
      | .notANumber s => pure s!"Not a number: \"{s}\""
```

抛出和捕获异常非常常见，因此 Lean 提供了使用 `MonadExcept` 的特殊语法。 正如 `+` 是 `HAdd.hAdd` 的缩写，`try` 和 `catch` 可以作为 `tryCatch` 方法的缩写：

```lean
def divFrontend [Monad m] [MonadExcept Err m] (n k : String) : m String :=
  try
    pure (toString (← divBackend (← asNumber n) (← asNumber k)))
  catch
    | .divByZero => pure "Division by zero!"
    | .notANumber s => pure s!"Not a number: \"{s}\""
```

除了 `Except` 和 `ExceptT` 之外，还有一些有用的 `MonadExcept` 实例，用于处理其他类型的异常，这些异常乍看起来可能不像是异常。 例如，`Option` 导致的失败可以被看作是抛出了一个不包含任何数据的异常，因此有一个实例 `MonadExcept Unit Option` 允许将 `try` ` ...` `catch` ` ...` 语法与 `Option` 一起使用。

### 状态 {#state-monad}

通过让单子动作接受一个起始状态作为参数，并返回一个最终状态及其结果，就可以在单子中加入对可变状态的模拟。 状态单子的绑定操作符将一个动作的最终状态作为下一个动作的参数，从而将状态贯穿整个程序。 这种模式也可以用单子转换器来表示：

```lean
def StateT (σ : Type u)
    (m : Type u → Type v) (α : Type u) : Type (max u v) :=
  σ → m (α × σ)
```

同样，该单子实例与 `State` 非常相似。 唯一不同的是，输入和输出状态是在底层单子中传递和返回的，而不是纯代码：

```lean
instance [Monad m] : Monad (StateT σ m) where
  pure x := fun s => pure (x, s)
  bind result next := fun s => do
    let (v, s') ← result s
    next v s'
```

相应的类型类有 `get` 和 `set` 方法。 `get` 和 `set` 的一个缺点是，在更新状态时很容易 `set` 错误的状态。 这是因为检索状态、更新状态并保存更新后的状态是编写某些程序的一种很自然的方式。 例如，下面的程序会计算一串字母中不含音素的英语元音和辅音的数量：

```lean
structure LetterCounts where
  vowels : Nat
  consonants : Nat
deriving Repr

inductive Err where
  | notALetter : Char → Err
deriving Repr

def vowels :=
  let lowerVowels := "aeiuoy"
  lowerVowels ++ lowerVowels.map (·.toUpper)

def consonants :=
  let lowerConsonants := "bcdfghjklmnpqrstvwxz"
  lowerConsonants ++ lowerConsonants.map (·.toUpper )

def countLetters (str : String) : StateT LetterCounts (Except Err) Unit :=
  let rec loop (chars : List Char) := do
    match chars with
    | [] => pure ()
    | c :: cs =>
      let st ← get
      let st' ←
        if c.isAlpha then
          if vowels.contains c then
            pure {st with vowels := st.vowels + 1}
          else if consonants.contains c then
            pure {st with consonants := st.consonants + 1}
          else -- modified or non-English letter
            pure st
        else throw (.notALetter c)
      set st'
      loop cs
  loop str.toList
```

非常容易将 `set st` 误写成 `set st'` 。 在大型程序中，这种错误会导致难以诊断的 bug。

虽然使用嵌套操作来调用 `get` 可以解决这个问题，但它不能解决所有此类问题。 例如，一个函数可能会根据另外两个字段的值来更新结构体上的一个字段。 这就需要对 `get` 进行两次单独的嵌套操作调用。 由于 Lean 编译器包含的优化功能只有在对值进行单个引用时才有效，因此重复引用状态可能会导致代码速度大大降低。 使用`modify` （即使用函数转换状态）可以解决潜在的性能问题和 bug：

```lean
def countLetters (str : String) : StateT LetterCounts (Except Err) Unit :=
  let rec loop (chars : List Char) := do
    match chars with
    | [] => pure ()
    | c :: cs =>
      if c.isAlpha then
        if vowels.contains c then
          modify fun st => {st with vowels := st.vowels + 1}
        else if consonants.contains c then
          modify fun st => {st with consonants := st.consonants + 1}
        else -- modified or non-English letter
          pure ()
      else throw (.notALetter c)
      loop cs
  loop str.toList
```

类型类包含一个类似于 `modify` 的函数，称为`modifyGet` ，它允许函数在一个步骤中同时计算返回值和转换旧状态。 该函数返回一个二元组，其中第一个元素是返回值，第二个元素是新状态；`modify` 只是将 `Unit` 的构造函数添加到 `modifyGet` 中使用的二元组中：

```lean
def modify [MonadState σ m] (f : σ → σ) : m Unit :=
  modifyGet fun s => ((), f s)
```

`MonadState` 的定义如下：

```lean
class MonadState (σ : outParam (Type u)) (m : Type u → Type v) :
    Type (max (u+1) v) where
  get : m σ
  set : σ → m PUnit
  modifyGet : (σ → α × σ) → m α
```

`PUnit` 是 `Unit` 类型的一个版本，它具有宇宙多态性，允许以 `Type u` 代替 `Type`。 虽然可以用 `get` 和 `set` 来提供 `modifyGet` 的默认实现，但这样就无法进行使 `modifyGet` 有用的优化，从而使该方法变得无用。

### `Of` 类和 `The` 函数 {#of-and-the}

到目前为止，每个需要额外信息的单子类型类，如 `MonadExcept` 的异常类型或 `MonadState` 的状态类型，都有这类额外信息作为输出参数。 对于简单的程序来说，这通常很方便，因为结合使用了`StateT` 、`ReaderT` 和 `ExceptT` 的单子只有单一的状态类型、环境类型和异常类型。 然而，随着单子的复杂性增加，它们可能会涉及多个状态或错误类型。 在这种情况下，输出参数的使用使得无法在同一个 `do` 块中同时针对两种状态。

应对这些情况，还有一些额外的类型类，其中的额外信息不是输出参数。 这些版本的类型类在名称中使用了 `Of` 字样。 例如，`MonadStateOf` 与 `MonadState` 类似，但没有 `outParam` 修饰符。

这些类使用 `semiOutParam` 来表示各自的状态、环境或异常类型，而不是`outParam` 。 与 `outParam` 一样，`semiOutParam` 也不需要在 Lean 开始搜索实例之前就知道。 但是，有一个重要的区别：`outParam` 在搜索实例时会被忽略，因此它们是真正的输出。 如果在搜索之前就知道了一个`outParam` ，那么 Lean 只会检查搜索结果是否与已知结果相同。 另一方面，如果在搜索开始前就知道了一个`semiOutParam` ，那么它就可以像输入参数一样用来缩小候选范围。

当状态单子的状态类型是 `outParam` 时，每个单子最多只能有一种状态类型。 这很方便，因为它改进了类型推断：可以在更多情况下推断出状态类型。 但这也很不方便，因为由多次使用 `StateT` 构建的单子无法提供有用的 `MonadState` 实例。 然而，使用 `MonadStateOf` 会让 Lean 在选择使用哪个实例时考虑状态类型，因此一个单子可以提供多种类型的状态。 这样做的缺点是，如果状态类型没有被明确指定，得到的实例可能不是预期的实例，从而导致令人困惑的错误信息。

同样，也有一些版本的类型类方法接受额外信息的类型作为 *显式* 参数，而不是隐式参数。 对于`MonadStateOf` ，有`getThe` ，类型为

```lean
(σ : Type u) → {m : Type u → Type v} → [MonadStateOf σ m] → m σ
```

以及`modifyThe` ，类型为

```lean
(σ : Type u) → {m : Type u → Type v} → [MonadStateOf σ m] → (σ → σ) → m PUnit
```

没有 `setThe` 函数，因为新状态的类型足以决定使用哪个状态单子转换器。

在 Lean 标准库中，有非 `Of` 版本的类型类实例是根据带 `Of` 版本的类型类实例定义的。 换句话说，实现 `Of` 版本可以同时实现这两个版本。 一般来说，实现 `Of` 版本是个好主意，然后开始使用类的非 `Of` 版本编写程序，如果输出参数变得不方便，就过渡到 `Of` 版本。

### 转换器和 `Id` {#transformers-and-Id}

恒等单子 `Id` 是没有任何作用的单子，可用于上下文因某种原因需要单子，但实际上不需要的情况。 `Id` 的另一个用途是作为单子转换器栈的底层。 例如，`StateT σ Id` 的作用与 `State σ` 相同。

### 练习 {#monad-transformer-exercises}

#### 单子约定 {#monad-contract-exercise}

用纸笔检查本节中每个单子转换器是否符合单子转换器的规则。

#### 日志转换器 {#logging-transformer-exercise}

定义 `WithLog` 的单子转换器版本。 同时定义相应的类型类 `MonadWithLog`，并编写一个结合日志和异常的程序。

#### 文件计数 {#counting-files-exercise}

用 `StateT` 来修改 `doug` 的单子，使它能统计所看到的目录和文件的数量。 在执行结束时，它应该显示如下报告：

```text
  Viewed 38 files in 5 directories.

```

## 对单子转换器排序 {#monad-transformer-order}

在使用单子转换器栈组成单子时，必须注意单子转换器的分层顺序。 同一组转换器的不同排列顺序会产生不同的单子。

这个版本的 `countLetters` 和之前的版本一样，只是它使用类型类来描述可用的作用集，而不是提供一个具体的单子：

```lean
def countLetters [Monad m] [MonadState LetterCounts m] [MonadExcept Err m]
    (str : String) : m Unit :=
  let rec loop (chars : List Char) := do
    match chars with
    | [] => pure ()
    | c :: cs =>
      if c.isAlpha then
        if vowels.contains c then
          modify fun st => {st with vowels := st.vowels + 1}
        else if consonants.contains c then
          modify fun st => {st with consonants := st.consonants + 1}
        else -- modified or non-English letter
          pure ()
      else throw (.notALetter c)
      loop cs
  loop str.toList
```

状态和异常单子转换器可以两种不同的顺序组合，每种组合都会产生一个同时拥有这两种类型实例的单子：

```lean
abbrev M1 := StateT LetterCounts (ExceptT Err Id)
abbrev M2 := ExceptT Err (StateT LetterCounts Id)
```

当程序运行接受没有抛出异常的输入时，这两个单子都会产生类似的结果：

```lean
#eval countLetters (m := M1) "hello" ⟨0, 0⟩
```

> **Output**
>
> ```text
> Except.ok ((), { vowels := 2, consonants := 3 })
> ```

```lean
#eval countLetters (m := M2) "hello" ⟨0, 0⟩
```

> **Output**
>
> ```text
> (Except.ok (), { vowels := 2, consonants := 3 })
> ```

然而，这些返回值之间有一个微妙的区别。 对于`M1` ，最外层的构造函数是`Except.ok` ，它包含单元构造函数与最终状态的元组。 对于`M2` ，最外层的构造函数是一个元组，其中包含只应用于单元构造函数的`Except.ok` 。 最终状态在 `Except.ok` 之外。 在这两种情况下，程序都会返回元音和辅音的数目。

另一方面，当字符串导致抛出异常时，只有一个单子会产生元音和辅音的计数。 使用`M1` ，只会返回一个异常值：

```lean
#eval countLetters (m := M1) "hello!" ⟨0, 0⟩
```

> **Output**
>
> ```text
> Except.error (StEx.Err.notALetter '!')
> ```

使用 `M2` 时，异常值与抛出异常时的状态配对：

```lean
#eval countLetters (m := M2) "hello!" ⟨0, 0⟩
```

> **Output**
>
> ```text
> (Except.error (StEx.Err.notALetter '!'), { vowels := 2, consonants := 3 })
> ```

我们可能会认为 `M2` 比 `M1` 更优越，因为它提供了更多在调试时可能有用的信息。 同样的程序在 `M1` 中计算出的答案可能与在 `M2` 中计算出的答案 *不同* ，没有原则性的理由说其中一个答案一定比另一个好。 在程序中增加一个处理异常的步骤，就可以看到这一点：

```lean
def countWithFallback
    [Monad m] [MonadState LetterCounts m] [MonadExcept Err m]
    (str : String) : m Unit :=
  try
    countLetters str
  catch _ =>
    countLetters "Fallback"
```

该程序总会成功，但成功的结果可能不同。 如果没有抛出异常，则结果与 `countLetters` 相同：

```lean
#eval countWithFallback (m := M1) "hello" ⟨0, 0⟩
```

> **Output**
>
> ```text
> Except.ok ((), { vowels := 2, consonants := 3 })
> ```

```lean
#eval countWithFallback (m := M2) "hello" ⟨0, 0⟩
```

> **Output**
>
> ```text
> (Except.ok (), { vowels := 2, consonants := 3 })
> ```

但是，如果异常被抛出并捕获，那么最终状态就会截然不同。 对于`M1` ，最终状态只包含来自 `"Fallback"` 的字母计数：

```lean
#eval countWithFallback (m := M1) "hello!" ⟨0, 0⟩
```

> **Output**
>
> ```text
> Except.ok ((), { vowels := 2, consonants := 6 })
> ```

对于`M2` ，最终状态包含来自 `"hello!"` 和 `"Fallback"` 二者的字母计数，这与是命令式语言的结果相似：

```lean
#eval countWithFallback (m := M2) "hello!" ⟨0, 0⟩
```

> **Output**
>
> ```text
> (Except.ok (), { vowels := 4, consonants := 9 })
> ```

在 `M1` 中，抛出异常会将状态 “回滚” 到捕获异常的位置。 而在 `M2` 中，对状态的修改会在抛出和捕获异常时持续存在。 通过展开 `M1` 和 `M2` 的定义，我们可以看到这种区别。 `M1 α` 展开为`LetterCounts → Except Err (α × LetterCounts)` ，而 `M2 α` 展开为`LetterCounts → Except Err α × LetterCounts` 。 也就是说，`M1 α` 描述的函数获取初始字母计数，返回错误或与更新计数配对的`α` 。 当 `M1` 中抛出异常时，没有最终状态。 `M2 α` 描述的是获取初始字母计数并返回新字母计数的函数，同时返回错误或`α` 。 当 `M2` 中抛出异常时，会伴随一个状态。

### 交换单子 {#commuting-monads}

在函数式编程的行话中，如果两个单子转换器可以重新排序而不改变程序的意义，那么这两个单子转换器就被称为 *可交换*。 当 `StateT` 和 `ExceptT` 被重新排序时，程序的结果可能会不同，这意味着状态和异常并不可交换。 一般来说，单子转换器不应该可交换。

尽管并非所有的单子转换器都可交换，但有些单子转换器还是可交换的的。 例如，`StateT` 的两种用法可以重新排序。 对 `StateT σ (StateT σ' Id) α` 中的定义进行扩展，可以得到 `σ → σ' → ((α × σ) × σ')` 类型。 而 `StateT σ' (StateT σ Id) α` 则生成 `σ' → σ → ((α × σ') × σ)` 类型。 换句话说，它们的区别在于将 `σ` 和 `σ'` 类型嵌套到了返回类型的不同位置，而且接受参数的顺序也不同。 客户端代码仍需提供相同的输入，并接收相同的输出。

大多数既有可变状态又有异常的编程语言的工作方式类似于`M2` 。 在这些语言中，当异常抛出时应该回滚的状态是很难表达的，通常需要用像 `M1` 中那样传递显式状态值的方式来模拟。 单子转换器允许自由选择适合当前问题的作用序的解释，两种选择都同样易于编程。 然而，在选择转换器的序时也需要小心谨慎。 有强大的表达能力，我们也有责任检查所表达的是否是我们想要的，而 `countWithFallback` 的类型签名可能比它应有的多态性更强。

### 练习 {#monad-transformer-order-exercises}

- 通过扩展  和  的定义并推理得到的类型，检查  和  是否可交换。
-  和  是否可交换？通过扩展它们的定义和推理得到的类型来检验你的答案。
- 根据  的定义，用一个合适的  实例构造一个单子转换器 `ManyT`。检查它是否满足  约定。
- `ManyT` 是否与  交换？如果是，通过扩展定义和推理得到的类型来检查答案。如果不是，请写一个 `ManyT (StateT σ Id)` 的程序和一个 `StateT σ (ManyT Id)` 的程序。每个程序都应该是比给定的单子转换器排序更合理的程序。

## 更多 do 的特性 {#more-do-features}

Lean 的 `do`-标记为使用单子编写程序提供了一种类似命令式编程语言的语法。 除了为使用单子的程序提供方便的语法外，`do`-标记还提供了使用某些单子转换器的语法。

### 单分支 `if` {#single-branched-if}

在单子中工作时，一种常见的模式是只有当某些条件为真时才执行副作用。 例如，`countLetters` 包含对元音或辅音的检查，而两者都不是的字母对状态没有影响。 通过将 `else` 分支设置为`pure ()` ，可以达成这一目的，因为它不会产生任何影响：

```lean
def countLetters (str : String) : StateT LetterCounts (Except Err) Unit :=
  let rec loop (chars : List Char) := do
    match chars with
    | [] => pure ()
    | c :: cs =>
      if c.isAlpha then
        if vowels.contains c then
          modify fun st => {st with vowels := st.vowels + 1}
        else if consonants.contains c then
          modify fun st => {st with consonants := st.consonants + 1}
        else -- modified or non-English letter
          pure ()
      else throw (.notALetter c)
      loop cs
  loop str.toList
```

如果 `if` 是一个 `do` 块中的语句，而不是一个表达式，那么 `else pure ()` 可以直接省略，Lean 会自动插入它。 下面的 `countLetters` 定义完全等价：

```lean
def countLetters (str : String) : StateT LetterCounts (Except Err) Unit :=
  let rec loop (chars : List Char) := do
    match chars with
    | [] => pure ()
    | c :: cs =>
      if c.isAlpha then
        if vowels.contains c then
          modify fun st => {st with vowels := st.vowels + 1}
        else if consonants.contains c then
          modify fun st => {st with consonants := st.consonants + 1}
      else throw (.notALetter c)
      loop cs
  loop str.toList
```

使用状态单子计算列表中满足某种单子检查的条目的程序，可以写成下面这样：

```lean
def count [Monad m] [MonadState Nat m] (p : α → m Bool) : List α → m Unit
  | [] => pure ()
  | x :: xs => do
    if ← p x then
      modify (· + 1)
    count p xs
```

同样，`if not E1 then STMT...` 可以写成 `unless E1 do STMT...` 。 `count` 的相反（计算不满足单子检查的条目），的可以用 `unless` 代替 `if`：

```lean
def countNot [Monad m] [MonadState Nat m] (p : α → m Bool) : List α → m Unit
  | [] => pure ()
  | x :: xs => do
    unless ← p x do
      modify (· + 1)
    countNot p xs
```

理解单分支的 `if` 和 `unless` 不需要考虑单子转换器。 它们只需用 `pure ()` 替换缺失的分支。 然而，本节中的其余扩展要求 Lean 自动重写 `do` 块，以便在写入 `do` 块的单子上添加一个局部转换器。

### 提前返回 {#early-return}

标准库中有一个函数`List.find?` ，用于返回列表中满足某些检查条件的第一个条目。 一个简单的实现并没有利用 `Option` 是一个单子的事实，而是使用一个递归函数在列表中循环，并使用 `if` 在找到所需条目时停止循环：

```lean
def List.find? (p : α → Bool) : List α → Option α
  | [] => none
  | x :: xs =>
    if p x then
      some x
    else
      find? p xs
```

命令式语言通常会使用 `return` 关键字来终止函数的执行，并立即将某个值返回给调用者。 在 Lean 中，这个关键字在 `do`-标记中可用，`return` 停止了一个 `do` 块的执行，且 `return` 的参数是从单子返回的值。 换句话说，`List.find?` 可以这样写：

```lean
def List.find? (p : α → Bool) : List α → Option α
  | [] => failure
  | x :: xs => do
    if p x then return x
    find? p xs
```

在命令式语言中，提前返回有点像异常，只能导致当前堆栈帧被释放。 提前返回和异常都会终止代码块的执行，实际上是用抛出的值替换周围的代码。 在幕后，Lean 中的提前返回是使用 `ExceptT` 的一个版本实现的。 每个使用提前返回的 `do` 块都被包裹在一个异常处理程序中（在函数 `tryCatch` 的意义上）。 提前返回被转换为将值作为异常抛出，处理程序捕获抛出的值并立即返回。 换句话说，`do` 块的原始返回值类型也被用作异常类型。

具体来说，当异常类型和返回类型相同时，辅助函数 `runCatch` 会从单子转换器堆栈的顶部剥离一层`ExceptT` ：

```lean
def runCatch [Monad m] (action : ExceptT α m α) : m α := do
  match ← action with
  | Except.ok x => pure x
  | Except.error x => pure x
```

`List.find?` 中使用提前返回的 `do` 块被转换为不使用提前返回的 `do` 块，方法是将其包裹在 `runCatch` 的使用中，并用 `throw` 替换提前返回：

```lean
def List.find? (p : α → Bool) : List α → Option α
  | [] => failure
  | x :: xs =>
    runCatch do
      if p x then throw x else pure ()
      monadLift (find? p xs)
```

另一种提前返回很有用的情况是命令行应用程序，如果参数或输入不正确，程序会提前终止。 许多程序在进入程序主体之前，都会先验证参数和输入。 下面这个版本的 问候程序 `hello-name` 检查是否提供了命令行参数：

```lean
def main (argv : List String) : IO UInt32 := do
  let stdin ← IO.getStdin
  let stdout ← IO.getStdout
  let stderr ← IO.getStderr

  unless argv == [] do
    stderr.putStrLn s!"Expected no arguments, but got {argv.length}"
    return 1

  stdout.putStrLn "How would you like to be addressed?"
  stdout.flush

  let name := (← stdin.getLine).trimAscii
  if name.isEmpty then
    stderr.putStrLn s!"No name provided"
    return 1

  stdout.putStrLn s!"Hello, {name}!"

  return 0
```

不带参数运行它并输入名字 `David` 会产生与前一个版本相同的结果：

将名字作为命令行参数而不是回答提供会导致错误：

不提供名字会导致另一个错误：

使用提前返回的程序避免了嵌套控制流，而不使用提前返回的版本则需要这样做：

```lean
def main (argv : List String) : IO UInt32 := do
  let stdin ← IO.getStdin
  let stdout ← IO.getStdout
  let stderr ← IO.getStderr

  if argv != [] then
    stderr.putStrLn s!"Expected no arguments, but got {argv.length}"
    pure 1
  else
    stdout.putStrLn "How would you like to be addressed?"
    stdout.flush

    let name := (← stdin.getLine).trimAscii
    if name.isEmpty then
      stderr.putStrLn s!"No name provided"
      pure 1
    else
      stdout.putStrLn s!"Hello, {name}!"
      pure 0
```

Lean 中的提前返回与命令式语言中的提前返回的一个重要区别是，Lean 的提前返回仅适用于当前的 `do` 块。 当函数的整个定义都在同一个 `do` 块中时，这种区别并不重要。 但是，如果 `do` 出现在其他结构之下，那么这种区别就会变得很明显。 例如，给定以下 `greet` 的定义：

```lean
def greet (name : String) : String :=
  "Hello, " ++ Id.run do return name
```

表达式 `greet "David"` 的求值结果为`"Hello, David"` ，而不仅仅是`"David"` 。

### 循环 {#loops}

就像每个具有可变状态的程序都可以重写为将状态作为参数传递的程序一样，每个循环都可以重写为递归函数。 从一个角度来看，`List.find?` 作为递归函数最为清晰。 毕竟，它的定义反映了列表的结构：如果头部通过检查，则应将其返回；否则在尾部查找。 当没有更多条目时，答案是`none` 。 从另一个角度来看，`List.find?` 作为循环最为清晰。 毕竟，程序按顺序查询条目，直到找到满意的条目，此时它终止。 如果循环终止而没有返回，则答案是`none` 。

#### 使用 ForM 循环 {#looping-with-forM}

Lean 包含一个类型类，用于描述在某个单子中循环遍历容器类型。 这个类称为 ：

这个类非常通用。 参数  是具有某些所需效果的单子， 是要循环遍历的集合， 是集合中元素的类型。 通常， 可以是任何单子，但也可能存在例如仅支持在  中循环的数据结构。 方法  接受一个集合和一个单子操作，该操作将针对集合中的每个元素运行以产生效果，然后负责运行这些操作。

`List` 的实例允许 `m` 是任何单子，它将 `γ` 设置为`List α` ，并将类的 `α` 设置为列表中找到的相同`α` ：

```lean
def List.forM [Monad m] : List α → (α → m PUnit) → m PUnit
  | [], _ => pure ()
  | x :: xs, action => do
    action x
    forM xs action

instance [Monad m] : ForM m (List α) α where
  forM := List.forM
```

`doug` 中的函数  是列表的 。 因为  旨在用于 `do` 块中，所以它使用  而不是 。  可用于使  更短：

```lean
def countLetters (str : String) : StateT LetterCounts (Except Err) Unit :=
  forM str.toList fun c => do
    if c.isAlpha then
      if vowels.contains c then
        modify fun st => {st with vowels := st.vowels + 1}
      else if consonants.contains c then
        modify fun st => {st with consonants := st.consonants + 1}
    else throw (.notALetter c)
```

`Many` 的实例非常相似：

```lean
def Many.forM [Monad m] : Many α → (α → m PUnit) → m PUnit
  | Many.none, _ => pure ()
  | Many.more first rest, action => do
    action first
    forM (rest ()) action

instance [Monad m] : ForM m (Many α) α where
  forM := Many.forM
```

因为 `γ` 可以是任何类型，所以 `ForM` 可以支持非多态集合。 一个非常简单的集合是小于某个给定数字的自然数，按相反顺序排列：

```lean
structure AllLessThan where
  num : Nat
```

它的 `ForM` 运算符将提供的操作应用于每个较小的`Nat` ：

```lean
def AllLessThan.forM [Monad m]
    (coll : AllLessThan) (action : Nat → m Unit) :
    m Unit :=
  let rec countdown : Nat → m Unit
    | 0 => pure ()
    | n + 1 => do
      action n
      countdown n
  countdown coll.num

instance [Monad m] : ForM m AllLessThan Nat where
  forM := AllLessThan.forM
```

使用 `ForM` 可以对小于 5 的每个数字运行`IO.println` ：

```lean
#eval forM { num := 5 : AllLessThan } IO.println
```

> **Output**
>
> ```text
> 4
> 3
> 2
> 1
> 0
> ```

仅在特定单子中工作的 `ForM` 实例的一个示例是循环遍历从 IO 流（例如标准输入）读取的行：

```lean
structure LinesOf where
  stream : IO.FS.Stream

partial def LinesOf.forM
    (readFrom : LinesOf) (action : String → IO Unit) :
    IO Unit := do
  let line ← readFrom.stream.getLine
  if line == "" then return ()
  action line
  forM readFrom action

instance : ForM IO LinesOf String where
  forM := LinesOf.forM
```

 的定义被标记为 `partial`，因为不能保证流是有限的。 在这种情况下， 仅在  单子中工作，因此不能使用其他单子进行循环。

此示例程序使用此循环结构过滤掉不包含字母的行：

```lean
def main (argv : List String) : IO UInt32 := do
  if argv != [] then
    IO.eprintln "Unexpected arguments"
    return 1

  forM (LinesOf.mk (← IO.getStdin)) fun line => do
    if line.any (·.isAlpha) then
      IO.print line

  return 0
```

文件 `test-data` 包含：

```text
Hello!
!!!!!
12345
abc123

Ok

```

调用此程序（存储在 `ForMIO.lean` 中）会产生以下输出：

#### 停止迭代 {#break}

使用 `ForM` 很难提前终止循环。 编写一个函数，在 `AllLessThan` 中的 `Nat` 上迭代，直到达到 `3`，这需要一种中途停止循环的方法。 实现这一点的一种方法是将 `ForM` 与 `OptionT` 单子转换器一起使用。 第一步是定义`OptionT.exec` ，它会丢弃有关返回值以及转换后的计算是否成功的信息：

```lean
def OptionT.exec [Applicative m] (action : OptionT m α) : m Unit :=
  action *> pure ()
```

然后，可以使用 `Alternative` 的 `OptionT` 实例中的 failure 来提前终止循环：

```lean
def countToThree (n : Nat) : IO Unit :=
  let nums : AllLessThan := ⟨n⟩
  OptionT.exec (forM nums fun i => do
    if i < 3 then failure else IO.println i)
```

一个快速测试表明该解决方案有效：

```lean
#eval countToThree 7
```

> **Output**
>
> ```text
> 6
> 5
> 4
> 3
> ```

然而，这段代码并不容易阅读。 提前终止循环是一项常见任务，Lean 提供了更多的语法糖来简化此操作。 同一个函数也可以写成如下形式：

```lean
def countToThree (n : Nat) : IO Unit := do
  let nums : AllLessThan := ⟨n⟩
  for i in nums do
    if i < 3 then break
    IO.println i
```

测试表明它的工作方式与之前的版本完全相同：

```lean
#eval countToThree 7
```

> **Output**
>
> ```text
> 6
> 5
> 4
> 3
> ```

`for` ` ...` `in` ` ...` `do` ` ...` 语法脱糖为使用名为  的类型类，它是  的一个稍微复杂一点的版本，用于跟踪状态和提前终止。 标准库提供了一个适配器，可以将  实例转换为  实例，称为 。 要启用基于  实例的 `for` 循环，请添加类似以下内容，并适当替换  和 ：

但是请注意，此适配器仅适用于保持单子不受约束的  实例，大多数实例都是如此。 这是因为适配器使用  和 ，而不是底层单子。

```lean
instance [Monad m] : ForIn m AllLessThan Nat where
  forIn := ForM.forIn
```

`for` 循环支持提前返回。 将带有提前返回的 `do` 块转换为使用异常单子转换器，同样适用于 `ForM` 之下，就像前面使用 `OptionT` 停止迭代一样。 此版本的 `List.find?` 同时使用了这两者：

```lean
def List.find? (p : α → Bool) (xs : List α) : Option α := do
  for x in xs do
    if p x then return x
  failure
```

除了 `break` 之外，`for` 循环还支持 `continue` 以跳过迭代中循环体的其余部分。 `List.find?` 的另一种（但令人困惑的）表述跳过了不满足检查的元素：

```lean
def List.find? (p : α → Bool) (xs : List α) : Option α := do
  for x in xs do
    if not (p x) then continue
    return x
  failure
```

 是一个由起始数字、结束数字和步长组成的结构。 它们表示一系列自然数，从起始数字到结束数字，每次增加步长。 Lean 具有构造范围的特殊语法，由方括号、数字和冒号组成，有四种变体。 必须始终提供停止点，而起始点和步长是可选的，分别默认为 `0` 和 `1`：

| Expression | Start | Stop | Step | As List |
| --- | --- | --- | --- | --- |
| `[:10]` | `0` | `10` | `1` | `[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]` |
| `[2:10]` | `2` | `10` | `1` | `[2, 3, 4, 5, 6, 7, 8, 9]` |
| `[:10:3]` | `0` | `10` | `3` | `[0, 3, 6, 9]` |
| `[2:10:3]` | `2` | `10` | `3` | `[2, 5, 8]` |

请注意，起始数字 *包含* 在范围内，而停止数字不包含。 所有三个参数都是 ，这意味着范围不能倒数——起始数字大于或等于停止数字的范围根本不包含任何数字。

范围可以与 `for` 循环一起使用，以从范围中提取数字。 此程序计算从 4 到 8 的偶数：

运行它会产生：

> **Output**
>
> ```text
> 4
> 6
> 8
> ```

最后，`for` 循环支持通过用逗号分隔 `in` 子句来并行迭代多个集合。 当第一个集合用完元素时，循环停止，因此声明：

产生三行输出：

```lean
#eval parallelLoop
```

> **Output**
>
> ```text
> (currant, a)
> (gooseberry, b)
> (rowan, c)
> ```

许多数据结构实现了 `ForIn` 类型类的增强版本，该版本向循环体添加了元素是从集合中提取的证据。 可以通过在元素名称之前提供证据名称来使用这些证据。 此函数打印数组的所有元素及其索引，并且编译器能够确定数组查找都是安全的，因为有证据`h` ：

```lean
def printArray [ToString α] (xs : Array α) : IO Unit := do
  for h : i in 0...xs.size do
    IO.println s!"{i}:\t{xs[i]}"
```

在此示例中， 是 `i ∈ [0:xs.size]` 的证据，并且检查  是否安全的策略能够将其转换为 `i < xs.size` 的证据。

### 可变变量 {#let-mut}

除了提前 `return`、无 `else` 的 `if` 和 `for` 循环之外，Lean 还支持 `do` 块内的局部可变变量。 在幕后，这些可变变量脱糖为等效于 `StateT` 的代码，而不是由真正的可变变量实现。 再一次，函数式编程被用来模拟命令式编程。

局部可变变量是用 `let mut` 而不是普通的 `let` 引入的。 定义  使用恒等单子  来启用 `do` 语法而不引入任何效果，它计数到 `2`：

```lean
def two : Nat := Id.run do
  let mut x := 0
  x := x + 1
  x := x + 1
  return x
```

此代码等效于使用 `StateT` 将 `1` 加两次的定义：

```lean
def two : Nat :=
  let block : StateT Nat Id Nat := do
    modify (· + 1)
    modify (· + 1)
    return (← get)
  let (result, _finalState) := block 0
  result
```

局部可变变量与 `do`-标记的所有其他特性配合良好，这些特性为单子转换器提供了方便的语法。 定义 `three` 计算三条目列表中的条目数：

```lean
def three : Nat := Id.run do
  let mut x := 0
  for _ in [1, 2, 3] do
    x := x + 1
  return x
```

同样，`six` 将列表中的条目相加：

```lean
def six : Nat := Id.run do
  let mut x := 0
  for y in [1, 2, 3] do
    x := x + y
  return x
```

`List.count` 计算列表中满足某些检查的条目数：

```lean
def List.count (p : α → Bool) (xs : List α) : Nat := Id.run do
  let mut found := 0
  for x in xs do
    if p x then found := found + 1
  return found
```

局部可变变量比显式局部使用 `StateT` 使用起来更方便，也更容易阅读。 但是，它们没有命令式语言中不受限制的可变变量的全部功能。 特别是，它们只能在引入它们的 `do` 块中进行修改。 这意味着，例如，`for` 循环不能被其他等效的递归辅助函数替换。 此版本的`List.count` ：

```lean
def List.count (p : α → Bool) (xs : List α) : Nat := Id.run do
  let mut found := 0
  let rec go : List α → Id Unit
    | [] => pure ()
    | y :: ys => do
      if p y then found := found + 1
      go ys
  return found
```

在尝试修改 `found` 时产生以下错误：

> **Lean Error**
>
> ```text
> `found` cannot be mutated, only variables declared using `let mut` can be mutated. If you did not intend to mutate but define `found`, consider using `let found` instead
> ```

这是因为递归函数是用恒等单子编写的，只有引入变量的 `do` 块的单子才会用 `StateT` 进行转换。

### 什么是 `do` 块？ {#do-block-boundaries}

`do`-标记的许多特性仅适用于单个 `do` 块。 提前返回终止当前块，可变变量只能在定义它们的块中进行修改。 为了有效地使用它们，了解什么算作“同一个块”非常重要。

一般来说，`do` 关键字后面的缩进块算作一个块，其下方的直接语句序列是该块的一部分。 独立块中的语句虽然包含在一个块中，但不被视为该块的一部分。 但是，控制什么算作同一个块的规则稍微有些微妙，因此需要举一些例子。 可以通过设置一个带有可变变量的程序并查看允许修改的位置来测试规则的确切性质。 此程序的修改显然与可变变量在同一个块中：

```lean
example : Id Unit := do
  let mut x := 0
  x := x + 1
```

当修改发生在作为使用 `:=` 定义名称的 `let` 语句的一部分的 `do` 块中时，它不被视为该块的一部分：

```lean
example : Id Unit := do
  let mut x := 0
  let other := do
    x := x + 1
  other
```

> **Lean Error**
>
> ```text
> Variable `x` cannot be mutated. Only variables declared using `let mut` can be mutated.
>       If you did not intend to mutate but define `x`, consider using `let x` instead
> ```

但是，出现在使用 `←` 定义名称的 `let` 语句下的 `do` 块被视为周围块的一部分。 以下程序被接受：

```lean
example : Id Unit := do
  let mut x := 0
  let other ← do
    x := x + 1
  pure other
```

同样，作为函数参数出现的 `do` 块独立于其周围的块。 -- The following program is not accepted:

以下程序不被接受：

```lean
example : Id Unit := do
  let mut x := 0
  let addFour (y : Id Nat) := Id.run y + 4
  addFour do
    x := 5
```

> **Lean Error**
>
> ```text
> Variable `x` cannot be mutated. Only variables declared using `let mut` can be mutated.
>       If you did not intend to mutate but define `x`, consider using `let x` instead
> ```

如果 `do` 关键字完全是多余的，那么它不会引入新的块。 此程序被接受，并且等效于本节中的第一个程序：

```lean
example : Id Unit := do
  let mut x := 0
  do x := x + 1
```

`do` 下的分支内容（例如由 `match` 或 `if` 引入的内容）被视为周围块的一部分，无论是否添加了多余的 `do`。 以下程序都被接受：

```lean
example : Id Unit := do
  let mut x := 0
  if x > 2 then
    x := x + 1
```

```lean
example : Id Unit := do
  let mut x := 0
  if x > 2 then do
    x := x + 1
```

```lean
example : Id Unit := do
  let mut x := 0
  match true with
  | true => x := x + 1
  | false => x := 17
```

```lean
example : Id Unit := do
  let mut x := 0
  match true with
  | true => do
    x := x + 1
  | false => do
    x := 17
```

同样，作为 `for` 和 `unless` 语法的一部分出现的 `do` 只是其语法的一部分，不会引入新的 `do` 块。 这些程序也被接受：

```lean
example : Id Unit := do
  let mut x := 0
  for y in 1...5 do
   x := x + y
```

```lean
example : Id Unit := do
  let mut x := 0
  unless 1 < 5 do
    x := x + 1
```

### 命令式还是函数式编程？ {#imperative-or-functional}

Lean 的 `do`-标记提供的命令式特性使得许多程序非常类似于 Rust、Java 或 C# 等语言中的对应程序。 这种相似性在将命令式算法转换为 Lean 时非常方便，而且有些任务最自然地被认为是命令式的。 单子和单子转换器的引入使得命令式程序可以用纯函数式语言编写，而 `do`-标记作为单子（可能经过局部转换）的专用语法，允许函数式程序员两全其美：不可变性提供的强大推理原则和通过类型系统对可用效果的严格控制，与允许使用效果的程序看起来熟悉且易于阅读的语法和库相结合。 单子和单子转换器使得函数式编程与命令式编程成为一个视角问题。

### 练习 {#monad-transformer-do-exercises}

- 重写 `doug` 以使用 `for` 而不是  函数。
- 是否还有其他机会使用本节介绍的特性来改进代码？如果有，请使用它们！

## 其他便利功能 {#monad-transformer-conveniences}

### 管道操作符 {#pipe-operators}

函数通常写在参数之前。 当从左往右阅读程序时，这种做法会让人觉得函数的 *输出* 是最重要的 —— 函数有一个要实现的目标（也就是要计算的值），在这个过程中，函数会得到参数的支持。 但有些程序更容易理解，通过想象不断完善输入来产生输出。 针对这些情况，Lean 提供了与 F# 类似的 *管道* 操作符。 管道操作符在与 Clojure 的线程宏相同的情况下非常有用。

管道 `E₁ |> E₂` 是 `E₂ E₁` 的缩写。 举个例子，求值：

```lean
#eval some 5 |> toString
```

可得：

> **Output**
>
> ```text
> "(some 5)"
> ```

虽然这种侧重点的变化可以使某些程序的阅读更加方便，但当管道包含许多组件时，才是它真正派上用场的时刻。

有如下定义：

```lean
def times3 (n : Nat) : Nat := n * 3
```

下面的管道：

```lean
#eval 5 |> times3 |> toString |> ("It is " ++ ·)
```

会产生：

> **Output**
>
> ```text
> "It is 15"
> ```

更一般地说，一系列管道 `E₁ |> E₂ |> E₃ |> E₄` 是嵌套函数应用 `E₄ (E₃ (E₂ E₁))` 的简称。

管道也可以反过来写。 在这种情况下，它们并不优先考虑数据转换这个主旨；而是在许多嵌套括号给读者带来困难的情况下，给出明确应用的步骤。 前面的例子可以这样写成等价形式：

```lean
#eval ("It is " ++ ·) <| toString <| times3 <| 5
```

是下面代码的缩写：

```lean
#eval ("It is " ++ ·) (toString (times3 5))
```

Lean 的方法点符号（Dot notation）使用点前的类型名称来解析点后操作符的命名空间，其作用与管道类似。 即使没有管道操作符，我们也可以写出 `[1, 2, 3].reverse` 而不是 `List.reverse [1, 2, 3]` 。 不过，管道运算符也适用于使用多个带点函数的情况。 `([1, 2, 3].reverse.drop 1).reverse` 也可以写成 `[1, 2, 3] |> List.reverse |> List.drop 1 |> List.reverse` 。 该版本避免了表达式因接受参数而必须使用括号的麻烦，和 Kotlin 或 C# 等语言中方法调用链一样简便。 不过，它仍然需要手动提供命名空间。 作为最后一种便利功能，Lean 提供了“管道点”（Pipeline dot）操作符，它像管道一样对函数进行分组，但使用类型名称来解析命名空间。 使用“管道点”，可以将示例改写为 `[1, 2, 3] |>.reverse |>.drop 1 |>.reverse` 。

### 无限循环 {#infinite-loops}

在一个 `do` 块中，`repeat` 关键字会引入一个无限循环。 例如，一个发送垃圾邮件字符串 `"Spam!"` 的程序可用它完成：

```lean
def spam : IO Unit := do
  repeat IO.println "Spam!"
```

`repeat` 循环还支持和 `break` 和 `continue`，和 `for` 循环一样。

`feline`实现 中的函数  使用递归函数来永远运行：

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

利用 `repeat` 可将这个函数大大缩短：

```lean
def dump (stream : IO.FS.Stream) : IO Unit := do
  let stdout ← IO.getStdout
  repeat do
    let buf ← stream.read bufsize
    if buf.isEmpty then break
    stdout.write buf
```

无论是 `spam` 还是 `dump` 都不需要声明为 `partial` 类型，因为它们本身并不是无限递归的。 相反，`repeat` 使用了一个类型，该类型的 `ForM` 实例是 `partial`。 部分性不会“感染”函数调用者。

### While 循环 {#while-loops}

在使用局部可变性编程时，`while` 循环可以方便地替代带有 `if` 修饰的 `break` 的 `repeat` 循环：

```lean
def dump (stream : IO.FS.Stream) : IO Unit := do
  let stdout ← IO.getStdout
  let mut buf ← stream.read bufsize
  while not buf.isEmpty do
    stdout.write buf
    buf ← stream.read bufsize
```

在后端， `while` 只是 `repeat` 的一个更简单的标记。

## 总结 {#monad-transformer-summary}

### 组合单子 {#combining-monads}

在从头开始编写单子时，有一些设计模式倾向于描述将每种作用添加到单子中的方式。 读取器作用是通过让单子的类型成为读取器环境中的一个函数来添加的，状态作用是通过包含一个从初始状态到与最终状态配对的值的函数来添加的，失败或异常是通过在返回类型中包含一个和类型来添加的，日志或其他输出是通过在返回类型中包含一个积类型来添加的。 现有的单子也可以成为返回类型的一部分，从而将其作用包含在新的单子中。

这些设计模式通过定义 *单子转换器（Monad transformers）*，将某种作用添加到某个基本单子中，从而形成一个可重复使用的软件组件库。 单子转换器以较简单的单子类型为参数，返回增强的单子类型。 单子转换器至少应提供以下实例：

1. 假定内部类型已经是一个单子的  实例
2. 一个  实例，用于将作用从内部单子转换到转换后的单子中

单子转换器可以多态结构或归纳数据类型的形式实现，但最常见的形式是从底层单子类型到增强单子类型的函数。

### 作用的类型类 {#type-classes-for-effects}

一种常见的设计模式是，通过定义一个具有特定作用的单子、一个将作用添加到另一个单子的单子转换器，以及一个为作用提供通用接口的类型类，来实现特定的作用。 这样编写的程序只需指定所需的作用，因此调用者可以提供任何具有合适作用的单子。

有时，辅助类型信息（如提供状态的单子中的状态类型，或提供异常的单子中的异常类型）是输出参数，有时则不是。 输出参数对于每种作用只使用一次的简单程序最有用，但当给定程序中使用同一作用的多个实例时，类型检查器有可能过早提交错误的类型。 因此，通常会提供两种版本，普通参数版本的类型类名称以 `-Of` 结尾。

### 单子转换器不可交换 {#monad-transformers-dont-commute}

需要注意的是，改变单子中转换器的顺序会改变使用该单子的程序的含义。 例如，对 `StateT` 和 `ExceptT` 重新排序可能导致程序在抛出异常时丢失状态修改，也可能导致程序保持变化。 虽然大多数命令式语言只提供了后者，但单子转换器所提供的更大灵活性要求我们深思熟虑，为手头的任务选择正确的转换器。

### 单子转换器的 `do`-标记 {#do-notation-for-monad-transformers}

Lean 的 `do` 代码块支持提前返回（代码块以某个值结束）、局部可变变量、带有 `break` 和 `continue` 的 `for` 循环，以及单分支的 `if` 语句。 虽然这看似引入了命令式特性，会妨碍使用 Lean 编写证明，但实际上它只不过是为单子转换器的某些常见用法提供了一种更方便的语法。 在幕后，`do` 代码块所使用的单子会通过适当使用 `ExceptT` 和 `StateT` 进行转换，以支持这些附加作用。
