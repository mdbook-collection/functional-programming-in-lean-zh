## 练习 {#tactics-induction-proofs-exercises}

- 使用 `induction` ` ...` `with` 策略证明 。
- 重写  的证明，使用 `<;>` 并写成一行。
- 使用列表归纳证明列表追加是结合的：

   ```lean
   theorem List.append_assoc (xs ys zs : List α) :
       xs ++ (ys ++ zs) = (xs ++ ys) ++ zs
   ```
