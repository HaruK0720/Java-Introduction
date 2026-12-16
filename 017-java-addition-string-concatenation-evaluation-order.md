# 【Java入門】なぜ足し算の結果が「8015」になる？ +による数値の計算と文字列連結の違い

## はじめに

80点にボーナスの15点を加えて、合計95点と表示したいとします。

ところが、次のように書くと、予想とは異なる結果になります。

```java
int baseScore = 80;
int bonus = 15;

System.out.println("合計" + baseScore + bonus + "点");
```

**実行結果**

```text
合計8015点
```

80と15を足したはずなのに、なぜ8015と表示されるのでしょうか。

その理由は、Javaの`+`演算子には、**数値を足し合わせる役割と、文字列を連結する役割**があるためです。

この記事ではJava 17を基準に、変数を使った計算方法や、数値と文字列を組み合わせたときの動作、括弧による計算順序の違いを解説します。

<br><br><br>

## 変数を使って計算する

Javaでは、変数に保存した数値を使って、足し算や引き算などの計算ができます。

<br>

### ① 変数と数値の演算

例えば、1問正解するごとに10点が加算されるクイズで、8問正解した場合の得点を計算してみましょう。

```java
int correctCount = 8;
int baseScore = correctCount * 10;
```

`correctCount`には`8`が入っているため、`correctCount * 10`は`8 * 10`という計算になります。

計算結果の`80`が、`baseScore`に保存されます。

<br>

### ② 変数同士の演算

変数同士でも同じように計算できます。

```java
int baseScore = 80;
int bonus = 15;

int totalScore = baseScore + bonus;
```

それぞれの変数に保存されている値を使って、`80 + 15`が計算されます。

| 変数名 | 保存されている値 |
| --- | --- |
| `baseScore` | 80 |
| `bonus` | 15 |
| `totalScore` | 95 |

変数を使うことで、それぞれの数値が何を表しているのかもわかりやすくなります。

<br><br>

## +演算子には2つの役割がある

Javaの`+`演算子は、組み合わせる値の型によって動作が変わります。

| 式 | 結果 | 処理内容 |
| --- | --- | --- |
| `80 + 15` | `95` | 数値の加算 |
| `"80" + "15"` | `"8015"` | 文字列の連結 |
| `"80" + 15` | `"8015"` | 文字列と数値の連結 |
| `80 + "15"` | `"8015"` | 数値と文字列の連結 |

<br>

`80`は整数ですが、ダブルクォーテーションで囲んだ`"80"`は文字列です。

`+`の左右のどちらかが`String`型の場合、もう一方の値も文字列として扱われ、文字列の連結が行われます。

このときの`+`を**文字列連結演算子**と呼びます。

<br>

### 数値の計算結果をメッセージに組み込む

**ファイル名**　`ScoreMessage.java`

```java
public class ScoreMessage {
    public static void main(String[] args) {
        int correctCount = 8;
        int baseScore = correctCount * 10;
        int bonus = 15;
        int totalScore = baseScore + bonus;

        String message = "合計" + totalScore + "点";
        System.out.println(message);
    }
}
```

**実行結果**

```text
合計95点
```

<br>

このプログラムでは、`+`が2つの異なる役割で使われています。

```java
int totalScore = baseScore + bonus;
```

ここでは、整数同士の足し算が行われます。

<br>

```java
String message = "合計" + totalScore + "点";
```

ここでは、文字列と数値が連結され、`"合計95点"`という文字列が作られます。

なお、文字列の連結に使用しても、`totalScore`自体は`int`型のままです。その後も数値として計算に利用できます。

<br><br><br>

## +が複数ある場合はどの順番で処理される？

次のプログラムでは、同じ変数を使用して、式の書き方だけを変更しています。

**ファイル名**　`PlusOrder.java`

```java
public class PlusOrder {
    public static void main(String[] args) {
        int baseScore = 80;
        int bonus = 15;

        System.out.println("合計" + baseScore + bonus + "点");
        System.out.println("合計" + (baseScore + bonus) + "点");
        System.out.println(baseScore + bonus + "点");
    }
}
```

**実行結果**

```text
合計8015点
合計95点
95点
```

<br>

式を計算したり、値を取り出したりして、その結果を求めることを**評価**といいます。

`+`が括弧なしで連続している場合、式は左から順にまとまります。この性質を**左結合**といいます。

それぞれの式がどのように評価されるのか、順番に確認してみましょう。

<br>

### ① 文字列から始まる場合

```java
"合計" + baseScore + bonus + "点"
```

| 順番 | 評価する式 | 結果 |
| --- | --- | --- |
| 1 | `"合計" + 80` | `"合計80"` |
| 2 | `"合計80" + 15` | `"合計8015"` |
| 3 | `"合計8015" + "点"` | `"合計8015点"` |

最初の`+`で文字列が作られるため、次の`+`でも文字列の連結が行われます。

そのため、80と15の足し算は行われません。

<br>

### ② 数値の計算を括弧で囲んだ場合

```java
"合計" + (baseScore + bonus) + "点"
```

| 順番 | 評価する式 | 結果 |
| --- | --- | --- |
| 1 | `80 + 15` | `95` |
| 2 | `"合計" + 95` | `"合計95"` |
| 3 | `"合計95" + "点"` | `"合計95点"` |

括弧で囲むことで、数値同士の足し算が先に行われます。

その計算結果である`95`が文字列と連結されるため、期待した表示になります。

<br>

### ③ 数値から始まる場合

```java
baseScore + bonus + "点"
```

| 順番 | 評価する式 | 結果 |
| --- | --- | --- |
| 1 | `80 + 15` | `95` |
| 2 | `95 + "点"` | `"95点"` |

最初の`+`では、左右がどちらも整数なので足し算が行われます。

次の`+`では、右側に文字列の`"点"`があるため、文字列の連結が行われます。

このように、**式全体に文字列が含まれていても、すべての`+`が文字列の連結になるわけではありません。**

それぞれの`+`について、左右の値の型を確認することが大切です。

<br><br>

## ほかの算術演算子と組み合わせる場合

### 掛け算は文字列連結よりも優先される

次のコードでは、計算部分を括弧で囲んでいません。

```java
int correctCount = 8;

System.out.println("基本点" + correctCount * 10 + "点");
```

**実行結果**

```text
基本点80点
```

`*`は`+`よりも優先順位が高いため、`correctCount * 10`が先に計算されます。

計算部分を明確にしたい場合は、次のように括弧を付けても同じ結果になります。

```java
System.out.println("基本点" + (correctCount * 10) + "点");
```

<br>

### 引き算ではコンパイルエラーになることがある

80点から15点を減点する場合を考えてみましょう。

```java
int baseScore = 80;
int penalty = 15;

// コンパイルエラー
System.out.println("合計" + baseScore - penalty + "点");
```

`+`と`-`は同じ優先順位なので、左から順に式がまとまります。

最初に`"合計" + baseScore`が評価され、`"合計80"`という文字列になります。

すると、次のように文字列から整数を引く処理が必要になります。

```java
"合計80" - 15
```

Javaでは文字列に対して引き算を行えないため、コンパイルエラーになります。

<br>

**修正例**

```java
System.out.println("合計" + (baseScore - penalty) + "点");
```

**実行結果**

```text
合計65点
```

括弧を使って数値同士の引き算を先に行うことで、正しく表示できます。

<br><br>

## 計算と文字列の連結を分けて書く

簡単な計算であれば、括弧を使って1行にまとめることができます。

```java
System.out.println("合計" + (baseScore + bonus) + "点");
```

一方、計算が複雑になる場合や、計算結果を別の処理でも利用する場合は、変数に保存しておくと便利です。

```java
int totalScore = baseScore + bonus;
String message = "合計" + totalScore + "点";

System.out.println(message);
```

このように処理を分けると、次の3つの役割が明確になります。

1. 数値を計算する
2. 表示する文字列を作る
3. 文字列を出力する

計算結果に誤りがあった場合も、どの処理を確認すればよいのかがわかりやすくなります。

<br><br><br>

## 練習問題

### 問題

1個120円の商品を3個購入します。送料は50円です。

商品の単価、購入個数、送料をそれぞれ変数に保存し、商品代と送料、支払う合計金額を表示してください。

商品代と合計金額は、プログラム内で計算して求めてください。

**期待する実行結果**

```text
商品代360円＋送料50円
合計410円
```

**ヒント**　商品代を求めるには掛け算を使い、合計金額を求めるには足し算を使います。

<br>

### 解答例

**ファイル名**　`OrderSummary.java`

```java
public class OrderSummary {
    public static void main(String[] args) {
        int unitPrice = 120;
        int quantity = 3;
        int shippingFee = 50;

        int subtotal = unitPrice * quantity;
        int total = subtotal + shippingFee;

        System.out.println("商品代" + subtotal + "円＋送料" + shippingFee + "円");
        System.out.println("合計" + total + "円");
    }
}
```

<br>

### 解答の解説

最初に、商品の単価と購入個数を掛け合わせます。

```java
int subtotal = unitPrice * quantity;
```

`120 * 3`の計算結果である`360`が、`subtotal`に保存されます。

続いて、商品代に送料を加えます。

```java
int total = subtotal + shippingFee;
```

`360 + 50`の計算結果は`410`です。

最後に、それぞれの変数を文字列と連結して表示します。

なお、出力に使用した`"円＋送料"`の中にある`＋`は、画面に表示するための文字です。ダブルクォーテーションの中に書かれているため、足し算は行われません。

<br><br>

## まとめ

- 変数と数値、変数同士を組み合わせて計算できます。
- `+`は数値同士の場合は加算を行い、どちらかが`String`型の場合は文字列を連結します。
- `+`が連続する式は左から順にまとまるため、文字列の位置によって結果が変わります。
- 数値の計算を先に行いたい場合は、計算部分を括弧で囲みます。
- 計算結果を変数に保存してから文字列と連結すると、処理の目的がわかりやすくなります。

<br><br>

## 参考資料

- [Java SE 17 言語仕様 - 15.7.1. Evaluate Left-Hand Operand First（左辺の評価）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.7.1)
- [Java SE 17 言語仕様 - 15.17. Multiplicative Operators（乗算・除算・剰余）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.17)
- [Java SE 17 言語仕様 - 15.18. Additive Operators（加算・減算）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.18)
- [Java SE 17 言語仕様 - 15.18.1. String Concatenation Operator +（文字列連結演算子）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.18.1)
