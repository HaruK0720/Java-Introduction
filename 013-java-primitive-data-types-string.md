# 【Java入門】データ型の種類と使い分け｜8つのプリミティブ型とStringを理解する

## はじめに

Javaでは、年齢や身長、名前、合格したかどうかなど、さまざまな種類のデータを扱います。これらの値を変数に保存する際に重要なのが**データ型**です。

この記事ではJava 17を基準に、8種類の基本データ型（プリミティブ型）と、文字列を扱う`String`の特徴や使い分けを解説します。

ファイル名のないコードは、`main`メソッドの中で1例ずつ試す抜粋です。

<br><br>

## データ型とは？

データ型とは、変数が扱える値の種類や範囲、利用できる演算などを定めるものです。

```java
int age = 19;
double height = 170.5;
String name = "Aoi";
```

例えば、`int`型の変数には整数を、`double`型の変数には小数を含む数値を保存できます。型に合わない代入は、コンパイルエラーの原因になります。

Javaの型は、大きく**プリミティブ型**と**参照型**に分けられます。

- プリミティブ型：数値や真偽値などの値そのものを扱う型
- 参照型：文字列や配列などのオブジェクトを指す値（参照）や、何も指さない値（`null`）を扱う型

<br><br>

## 8種類のプリミティブ型一覧

| 分類 | 型 | ビット数 | 代入できる値の例 |
| --- | --- | --- | --- |
| 整数 | `byte` | 8 | `100` |
| 整数 | `short` | 16 | `30000` |
| 整数 | `int` | 32 | `19` |
| 整数 | `long` | 64 | `3000000000L` |
| 浮動小数点数 | `float` | 32 | `36.5F` |
| 浮動小数点数 | `double` | 64 | `170.5` |
| 文字 | `char` | 16 | `'A'` |
| 真偽値 | `boolean` | 仕様上の固定サイズなし | `true`、`false` |

ビットは情報を表す最小単位です。表のビット数は型の値の表現に関するもので、実際のメモリ使用量を示すものではありません。

<br>

### ① 整数型：`byte`・`short`・`int`・`long`

この4種類は正負の整数と0を扱い、表現できる範囲が異なります。表で「文字」に分けた`char`も、Javaの仕様では整数型の一つです。

| 型 | 値の範囲 |
| --- | --- |
| `byte` | -128 ～ 127 |
| `short` | -32,768 ～ 32,767 |
| `int` | -2,147,483,648 ～ 2,147,483,647 |
| `long` | -9,223,372,036,854,775,808 ～ 9,223,372,036,854,775,807 |

通常の個数や年齢には`int`、より大きな整数には`long`を使います。`byte`はバイナリデータ、`short`は16ビット整数を必要とする処理などで使われます。

整数リテラル（コードに直接書いた整数）は通常`int`型です。`long`型のリテラルには末尾に`L`を付けます。小文字の`l`も使えますが、数字の`1`と見分けやすい大文字の`L`がおすすめです。

それでは、なぜ`byte level = 100;`と書けるのでしょうか。`100`はコンパイル時に値が決まる`int`型の定数式で、`byte`の範囲内なので代入できます。通常の`int`変数に入れた値は、たとえ100でもそのまま`byte`には代入できません。

<br>

### ② 浮動小数点型：`float`・`double`

小数を含む数値を扱う型です。`float`は有効数字がおよそ7桁、`double`はおよそ15～16桁で、`double`の方が一般に高い精度で表現できます。

```java
float temperature = 36.5F;
double height = 170.5;
```

小数のリテラルは通常`double`型になるため、`float`型のリテラルには末尾に`F`（または`f`）を付けます。通常の小数計算では`double`がよく使われます。

<br>

#### 浮動小数点とは？「浮動」の意味

**浮動小数点**（floating-point）とは、数値を有効数字に相当する部分（仮数部）と、桁の位置を調整する部分（指数部）などで表現する方式です。

まずは10進数を使って考えてみましょう。

| 数値 | 指数を使った表現 |
| --- | --- |
| 1250 | 1.25 × 10³ |
| 12.5 | 1.25 × 10¹ |
| 1.25 | 1.25 × 10⁰ |
| 0.00125 | 1.25 × 10⁻³ |

どれも`1.25`という共通の部分を持ち、指数を変えることで数値の大きさが変わります。正の指数なら小数点を右へ、負の指数なら左へ移動させた数値に相当します。

このように、**小数点の位置が固定されず、指数によって変わること**が「浮動」と呼ばれる理由です。限られた桁数でも、非常に大きな数や小さな数を表現できます。

<br>

Javaでは、`e`を使って10の累乗を含む数値を記述できます。

```java
double large = 1.25e3;
double small = 1.25e-3;

System.out.println(large);
System.out.println(small);
```

**実行結果**

```text
1250.0
0.00125
```

なお、ここでは理解しやすいように10進数で説明しましたが、Javaの`float`と`double`は内部ではIEEE 754という規格に基づき、2進数で表現します。そのため、10進数の`0.1`は2進数では無限に続く小数になり、`float`や`double`では近い値で表します。

<br>

#### 固定小数点との違い

浮動小数点に対して、**固定小数点**は小数点の位置をあらかじめ固定して数値を扱う方式です。

例えば、小数点以下を2桁に固定すると決めて、整数の`1234`を`12.34`として扱う方法です。

| 表現方式 | 小数点の位置 | 特徴 |
| --- | --- | --- |
| 固定小数点 | あらかじめ固定する | 決められた小数桁を一定の刻みで扱える |
| 浮動小数点 | 指数によって変わる | 幅広い大きさの数値を扱えるが、精度には限界がある |

Javaには専用の固定小数点プリミティブ型はありませんが、整数と決められた倍率を組み合わせることで固定小数点方式を利用できます。

<br>

### ③ 文字型：`char`

`char`は、英字や多くの日本語の文字などを扱えます。値はシングルクォーテーション（`'`）で囲みます。

```java
char grade = 'A';
char symbol = 'あ';
```

厳密には、`char`は0～65,535の値を持つUTF-16のコード単位です。絵文字など、1つの`char`では表せない文字もあります。

<br>

### ④ 真偽値型：`boolean`

`boolean`が扱える値は`true`（真）と`false`（偽）の2つだけです。条件分岐などで使います。数値の`1`や`0`をそのまま代入することはできません。

```java
boolean isPassed = true;
boolean isCompleted = false;
```

<br><br>

## 文字列を扱うStringは参照型

`String`は文字列を扱うクラスであり、8種類のプリミティブ型には含まれません。文字列はダブルクォーテーション（`"`）で囲みます。

```java
char letter = 'A';
String text = "A";
String name = "Aoi";
String empty = "";
```

`'A'`は`char`型、`"A"`は`String`型です。見た目が同じでも型は異なります。`String`なら複数の文字や空文字列も扱えます。

<br><br>

## サンプルコード：9種類の型を使ってみる

**ファイル名：`DataTypeExample.java`**

```java
public class DataTypeExample {
    public static void main(String[] args) {
        byte level = 100;
        short score = 30000;
        int age = 19;
        long population = 3_000_000_000L;
        float temperature = 36.5F;
        double height = 170.5;
        char grade = 'A';
        boolean isPassed = true;
        String name = "Aoi";

        System.out.println(level);
        System.out.println(score);
        System.out.println(age);
        System.out.println(population);
        System.out.println(temperature);
        System.out.println(height);
        System.out.println(grade);
        System.out.println(isPassed);
        System.out.println(name);
    }
}
```

**実行結果**

```text
100
30000
19
3000000000
36.5
170.5
A
true
Aoi
```

数値の途中の`_`は桁を読みやすくする区切りで、値には影響しません。`L`や`F`も型を指定する記号であり、表示結果には含まれません。

<br><br>

## よくある間違い

次の行はいずれも、コメントを外すとコンパイルエラーになります。

```java
// byte count = 128;             // byteの範囲外
// long number = 3000000000;     // intリテラルの範囲外
// float rate = 1.5;             // doubleからfloatへそのまま代入できない
// char grade = "A";             // Stringとcharは異なる型
// boolean isReady = 1;          // booleanにはtrueかfalseを使う
```

また、`float`や`double`ではすべての小数を正確に表せるわけではありません。例えば`System.out.println(0.1 + 0.2);`は`0.30000000000000004`と表示します。金額を正確に足す場合は、1円単位の整数で管理する方法や、十進数を扱う`BigDecimal`を検討します。

<br><br>

## 練習問題

### 問題

次の会員情報を適切な型の変数に保存し、表示してください。

- 会員番号：00123（先頭の0も残す）
- 利用回数：12回
- 平均利用時間：1.5時間
- 会員区分：G（1文字）
- 有効な会員か：true

**期待する実行結果**

```text
会員番号: 00123
利用回数: 12
平均利用時間: 1.5
会員区分: G
有効: true
```

ヒント：数字だけで構成されていても、計算に使わず表記を保持したい番号には文字列が適しています。

<br>

### 解答例

**ファイル名：`MemberPractice.java`**

```java
public class MemberPractice {
    public static void main(String[] args) {
        String memberId = "00123";
        int visitCount = 12;
        double averageHours = 1.5;
        char rank = 'G';
        boolean isActive = true;

        System.out.println("会員番号: " + memberId);
        System.out.println("利用回数: " + visitCount);
        System.out.println("平均利用時間: " + averageHours);
        System.out.println("会員区分: " + rank);
        System.out.println("有効: " + isActive);
    }
}
```

会員番号を`"00123"`と書くと、先頭の0まで残ります。引用符を外した`00123`は、先頭が0のため8進数の整数として読み取られます。表示すると`1 × 8² + 2 × 8 + 3`の結果である`83`になります。

回数は数え上げるので`int`、平均時間は小数を含むので`double`、区分の`G`は`char`、有効かどうかは`boolean`を選びました。**そのデータを何に使うか**を考えて型を選びましょう。

<br><br>

## まとめ

- Javaには8種類のプリミティブ型があります。
- 通常の整数には`int`、大きな整数には`long`、小数には`double`がよく使われます。浮動小数点では、指数によって小数点の位置を調整します。
- `char`は文字のコード単位、`boolean`は真偽値を扱います。
- `String`は文字列を扱う参照型で、プリミティブ型ではありません。
- データの用途・値の範囲・必要な精度に応じて型を選びます。

<br><br>

## 参考資料

- [Java SE 17 言語仕様 - 4.2 Primitive Types and Values](https://docs.oracle.com/javase/specs/jls/se17/html/jls-4.html#jls-4.2)
- [Java SE 17 言語仕様 - 4.3 Reference Types and Values](https://docs.oracle.com/javase/specs/jls/se17/html/jls-4.html#jls-4.3)
- [Java SE 17 言語仕様 - 3.10 Literals](https://docs.oracle.com/javase/specs/jls/se17/html/jls-3.html#jls-3.10)
- [Java SE 17 言語仕様 - 5.2 Assignment Contexts（代入時の型変換）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-5.html#jls-5.2)
- [Java SE 17 API - BigDecimal（十進数と0.1の例）](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/math/BigDecimal.html)
