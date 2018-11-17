## コメント文

//で行をコメントアウト

/**/で囲むことで複数行コメントアウトできる

/**/はネスト可能

## Int32型だけ==演算子を実装

```
func = 4==5;
```
## if式
if式はその名の通り式である。
elseは省略できない。

```
func = if 7==7 {4} else{0};
```
## Bool型
```
func1 = true;
func2 = true;
```
## 同名の関数を定義できてしまうバグを修正

エラーメッセージを出力し、停止するようにした。
```
func= 4;
func =5; // compile error ! Duplicate function
```

```
func::()->();
func::()->(); // compile error ! Duplicate function declare
```