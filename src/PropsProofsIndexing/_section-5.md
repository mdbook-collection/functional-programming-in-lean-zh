## 无证据的索引 {#indexing-without-evidence}

在无法证明索引操作在边界内的情况下，还有其他选择。添加一个问号会产生一个`Option` ， 如果索引在边界内，结果为`some` ，否则为`none` 。例如：

```lean
def thirdOption (xs : List α) : Option α := xs[2]?
```

```lean
#eval thirdOption woodlandCritters
```

> **Output**
>
> ```text
> some "snail"
> ```

```lean
#eval thirdOption ["only", "two"]
```

> **Output**
>
> ```text
> none
> ```

还有一个版本，当索引超出边界时会使程序崩溃，而非返回一个`Option` ：

```lean
#eval woodlandCritters[1]!
```

> **Output**
>
> ```text
> "deer"
> ```
