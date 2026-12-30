## 连词 {#connectives}

逻辑的基本构建块，例如「与」、「或」、「真」、「假」和「非」，称为 ***逻辑连词（Logical Connective）***。 每个连词定义了什么算作其真值的证据。例如，要证明一个陈述「*A* 与 *B*」，必须证明 *A* 和 *B*。 这意味着「*A* 与 *B*」的证据是一对，其中包含 *A* 的证据和 *B* 的证据。 类似地，「*A* 或 *B*」的证据由 *A* 的证据或 *B* 的证据组成。

特别是，大多数这些连词都像数据类型一样定义，并且它们有构造子。若 `A` 和 `B` 是命题， 则「`A` 与`B` 」（写作`A ∧ B` ）也是一个命题。 `A ∧ B` 的证据由构造子 `And.intro` 组成， 其类型为`A → B → A ∧ B` 。用具体命题替换 `A` 和`B` ， 可以用 `And.intro rfl rfl` 证明`1 + 1 = 2 ∧ "Str".append "ing" = "String"` 。 当然，`decide` 也足够强大到可以找到这个证明：

```lean
theorem addAndAppend : 1 + 1 = 2 ∧ "Str".append "ing" = "String" := by
  decide
```

与此类似，「`A` 或`B` 」（写作`A ∨ B` ）有两个构造子， 因为「`A` 或`B` 」的证明仅要求两个底层命题中的一个为真。它有两个构造子：`Or.inl` ， 类型为`A → A ∨ B` ； 以及`Or.inr` ， 类型为`B → A ∨ B` 。

蕴含（若 `A` 则`B` ）使用函数表示。特别是，将 `A` 的证据转换为 `B` 的证据的函数本身就是 `A` 蕴涵 `B` 的证据。这与蕴含的通常描述不同， 其中 `A → B` 是 `¬A ∨ B` 的简写，但这两个式子是等价的。

由于「与」的证据是一个构造子，所以它可以与模式匹配一起使用。 例如，证明 `A` 且 `B` 蕴涵 `A` 或 `B` 的证明是一个函数， 它从 `A` 和 `B` 的证据中提取`A` （或`B` ）的证据，然后使用此证据来生成 `A` 或 `B` 的证据：

```lean
theorem andImpliesOr : A ∧ B → A ∨ B :=
  fun andEvidence =>
    match andEvidence with
    | And.intro a b => Or.inl a
```

| 连词 | Lean 语法 | 证据 |
| --- | --- | --- |
| 真 | `True` | `True.intro : True` |
| 假 | `False` | 无证据 |
| `A` 与 `B` | `A ∧ B` | `And.intro : A → B → A ∧ B` |
| `A` 或 `B` | `A ∨ B` | Either `Or.inl : A → A ∨ B` or `Or.inr : B → A ∨ B` |
| `A` 蕴含 `B` | `A → B` | 将 `A` 的证据转换到 `B` 的证据的函数 |
| 非 `A` | `¬A` | 将 `A` 的证据转换到 `False` 的证据的函数 |

`decide` 策略可以证明使用了这些连接词的定理。例如：

```lean
theorem onePlusOneOrLessThan : 1 + 1 = 2 ∨ 3 < 5 := by decide
theorem notTwoEqualFive : ¬(1 + 1 = 5) := by decide
theorem trueIsTrue : True := by decide
theorem trueOrFalse : True ∨ False := by decide
theorem falseImpliesTrue : False → True := by decide
```
