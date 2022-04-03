# Tisp

## Task内部で待ちたいとき

Thread.sleepだと、処理が止まってしまうので、Task.sleepを使う

```
try await Task.sleep(nanoseconds: sec * 1_000_000_000)
```