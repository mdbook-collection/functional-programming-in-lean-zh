## 排版约定 {#typographical-conventions}

作为 **输入** 提供给 Lean 的代码示例格式如下：

```lean
def add1 (n : Nat) : Nat := n + 1
```

```lean
#eval add1 7
```

上面最后一行（以 `#eval` 开头）是指示 Lean 计算答案的命令。Lean 的回复格式如下：

> **Output**
>
> ```text
> 8
> ```

Lean 返回的错误消息格式如下：

> **Lean Error**
>
> ```text
> Application type mismatch: The argument
>   "seven"
> has type
>   String
> but is expected to have type
>   Nat
> in the application
>   add1 "seven"
> ```

警告格式如下：

> **Lean Warning**
>
> ```text
> declaration uses 'sorry'
> ```
