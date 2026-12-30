# 插曲：命题、证明与索引 {#props-proofs-indexing}

与许多语言一样，Lean 使用方括号对数组和列表进行索引。 例如，若 `woodlandCritters` 定义如下：

```lean
def woodlandCritters : List String :=
  ["hedgehog", "deer", "snail"]
```

则可以提取各个组件：

```lean
def hedgehog := woodlandCritters[0]
def deer := woodlandCritters[1]
def snail := woodlandCritters[2]
```

然而，试图提取第四个元素会导致编译时错误，而非运行时错误：

```lean
def oops := woodlandCritters[3]
```

> **Lean Error**
>
> ```text
> failed to prove index is valid, possible solutions:
>   - Use `have`-expressions to prove the index is valid
>   - Use `a[i]!` notation instead, runtime check is performed, and 'Panic' error message is produced if index is not valid
>   - Use `a[i]?` notation instead, result is an `Option` type
>   - Use `a[i]'h` notation instead, where `h` is a proof that index is valid
> ⊢ 3 < woodlandCritters.length
> ```

此错误消息表明 Lean 尝试自动数学证明`3 < woodlandCritters.length` （即`3 < List.length woodlandCritters` ）， 这意味着查找是安全的，但它无法做到。越界错误是一类常见的错误，而 Lean 会利用其作为编程语言和定理证明器的双重特性来排除尽可能多的错误。

要理解它是如何工作的，需要理解三个关键概念：命题、证明与策略。

{{#include PropsProofsIndexing/_section.md}}

{{#include PropsProofsIndexing/_section-2.md}}

{{#include PropsProofsIndexing/_section-3.md}}

{{#include PropsProofsIndexing/_section-4.md}}

{{#include PropsProofsIndexing/_section-5.md}}

{{#include PropsProofsIndexing/_section-6.md}}
