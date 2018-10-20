# インストールガイド

## [Linux]

```
apt-get install llvm-6.0
apt-get install g++
LLVM_SYS_60_PREFIX=/usr/lib/llvm-6.0 cargo run
```

## [Windows]
めんどくさい。書く気になれん。

## 使い方

test.rscというサンプルソースファイルがあるのでそれを使ってみる。

```
cargo run -- -build test.rsc
```

実行するとcompiled.outが生成されます。

ファイル名をまだ指定できないんだ。本当に‬申し訳ない😢‬