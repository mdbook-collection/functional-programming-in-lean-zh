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
