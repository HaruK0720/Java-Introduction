# 【Java入門】intとIntegerは何が違う？プリミティブ型・参照型・ラッパークラスの仕組み

## はじめに

試験で0点だった人と、まだ採点していない人を区別したいとします。どちらも`0`を入れてしまうと、後から見分けられません。ここで役立つのが、整数を扱う`int`と`Integer`の違いです。

この記事ではJava 17を基準に、**プリミティブ型と参照型の違い**、ラッパークラス、自動的な型変換、`null`の注意点を解説します。ファイル名のないコードは、それぞれ`main`メソッド内の抜粋です。

<br><br>

## プリミティブ型と参照型の違い

Javaの型は大きく2種類に分けられます。

| 比較項目 | プリミティブ型 | 参照型 |
| --- | --- | --- |
| 変数が保持するもの | 値そのもの | オブジェクトへの参照、または`null` |
| 型の例 | `int`、`double`、`boolean` | `Integer`、`String`、配列の型 |
| インスタンスメソッドの呼び出し | できない | 参照先に対してできる |
| `null`の代入 | できない | できる |

**参照**とは、どのオブジェクトを指しているかを表す値です。`null`は何も指していないことを表します。参照先のオブジェクトに対して呼び出す処理を、インスタンスメソッドといいます。

```java
int number = 19;
Integer wrapped = 19;
String name = "Aoi";
```

これを概念図にすると、次のようになります。

```text
プリミティブ型
number  [19]

参照型
wrapped [参照] ──→ Integerオブジェクト（19）
name    [参照] ──→ Stringオブジェクト（"Aoi"）
```

この図は値と参照の関係を示すもので、実際のメモリ配置を表すものではありません。

<br>

### 代入すると何がコピーされる？

プリミティブ型では値がコピーされます。参照型では参照がコピーされ、2つの変数が同じオブジェクトを指すことがあります。

**ファイル名：`ReferenceExample.java`**

```java
public class ReferenceExample {
    public static void main(String[] args) {
        int a = 10;
        int b = a;
        b = 20;
        System.out.println(a);

        int[] first = {10};
        int[] second = first;
        second[0] = 20;
        System.out.println(first[0]);
    }
}
```

**実行結果**

```text
10
20
```

`int[]`は整数の配列を扱う参照型です。`second = first`では配列自体はコピーされず、同じ配列への参照がコピーされます。そのため、`second[0]`（先頭の要素）を変更すると、`first[0]`からも変更後の値が読み取れます。

では、`second[0] = 20;`を`second = new int[] {20};`に置き換えたらどうでしょうか。`second`だけが新しい配列を指し、元の配列にある`first[0]`は`10`のままです。

<br><br>

## intとIntegerの違い：ラッパークラスとは？

`int`は整数値を直接扱うプリミティブ型です。一方、`Integer`は`int`の値をオブジェクトとして扱うためのクラスです。

このようにプリミティブ型の値を包む（wrapする）クラスを**ラッパークラス**と呼びます。

| プリミティブ型 | 対応するラッパークラス |
| --- | --- |
| `byte` | `Byte` |
| `short` | `Short` |
| `int` | `Integer` |
| `long` | `Long` |
| `float` | `Float` |
| `double` | `Double` |
| `char` | `Character` |
| `boolean` | `Boolean` |

`Integer`には`intValue()`などのメソッドがあり、整数を取り出すことができます。ラッパークラスのオブジェクトは不変（イミュータブル）で、保持している値自体を変更することはできません。

<br>

### なぜラッパークラスが必要なのか

例えば、複数の値を管理する`ArrayList`では、`< >`の中に要素の型を指定します。Java 17ではここにプリミティブ型を直接指定できないため、整数を扱う場合は`Integer`を指定します。

```java
// ArrayList<int> numbers; // コンパイルエラー
ArrayList<Integer> numbers = new ArrayList<>();
numbers.add(10);
```

試すときは、ファイルの先頭でクラス宣言の前に`import java.util.ArrayList;`を書きます。`add(10)`で整数をリストに追加するときの変換は、後ほど説明します。

通常の整数計算には`int`、オブジェクトとして扱う必要がある場合や、値が未設定であることを`null`で表したい場合には`Integer`を選びます。

<br><br>

## Stringクラスと文字列リテラルの関係

`String`は文字列を表すクラス（参照型）です。コードに直接書いた`"Java"`などの文字列リテラルは、そのクラスのインスタンス（オブジェクト）を指します。

```java
String language = "Java";
System.out.println(language.length());
```

**実行結果**

```text
4
```

`length()`は文字列の長さを`char`の単位で返します。`"Java"`は4単位です。`new`を書かなくても文字列リテラルを使えるのは、Javaが文字列を特別に扱う構文を備えているためです。

なお、`String`はラッパークラスではありません。`char`に対応するラッパークラスは`Character`です。`String`も不変なので、文字列を結合しても元のオブジェクトの内容が変化するわけではありません。

<br><br>

## オートボクシングとアンボクシング

Javaでは、対応するプリミティブ型とラッパークラスの間で、必要に応じて自動的に変換が行われます。

| 変換 | 方向 | 例 |
| --- | --- | --- |
| オートボクシング | `int` → `Integer` | `Integer boxed = 10;` |
| アンボクシング（自動） | `Integer` → `int` | `int value = boxed;` |

「ボクシング」は値を箱に包むイメージ、「アンボクシング」は箱から取り出すイメージです。

```text
intの値 ── ボクシング ──→ Integerへの参照
intの値 ←─ アンボクシング ── Integerへの参照
```

<br>

**ファイル名：`BoxingExample.java`**

```java
public class BoxingExample {
    public static void main(String[] args) {
        int number = 10;
        Integer boxed = number;
        int unboxed = boxed;

        System.out.println(boxed);
        System.out.println(unboxed + 5);
    }
}
```

**実行結果**

```text
10
15
```

`Integer boxed = number;`は`Integer.valueOf(number)`を使う場合と同様の変換です。`int unboxed = boxed;`では`boxed.intValue()`に相当する処理で整数値を取り出します。

なお、ボクシングのたびに新しいオブジェクトが作られるとは限りません。既存のオブジェクトが再利用される場合もあります。先ほどの`numbers.add(10);`でも、`int`の`10`が`Integer`に変換されます。

<br><br>

## nullとは？未設定の状態を表す

`null`は、参照先のオブジェクトが存在しないことを表す特別な値です。数値の`0`や空文字列`""`とは異なります。

```java
Integer score = null; // 点数が未入力
String name = null;   // 名前が未設定
// int count = null;  // コンパイルエラー
```

例えば、試験の点数を管理する場合、`0`は「0点」、`null`は「まだ採点されていない」と区別できます。

<br>

### nullのアンボクシングに注意

```java
Integer score = null;
int value = score; // 実行時にNullPointerException
```

`null`には取り出せる整数値がありません。そのため、アンボクシング時に`NullPointerException`（参照先がない状態で操作したときなどに発生する例外）が発生します。

`String`などでも、`null`の変数に対して`length()`のようなインスタンスメソッドを呼び出すと同じ例外が発生します。

未設定かもしれない値は、先に`null`かどうかを確かめます。条件分岐の`if (条件) { 処理 }`は、条件が成り立つときだけ中の処理を実行します。`score == null`なら未採点、`score != null`なら点数が入っています。

なお、メソッド内のローカル変数は宣言しただけでは自動的に`null`や`0`が入るわけではありません。

<br><br>

## 注意：==とequals()の違い

`int`同士の`==`は数値を比較します。`Integer`同士や`String`同士の`==`は、両方が`null`のとき、または同じオブジェクトを指すときに`true`になります。

```java
String a = new String("Java");
String b = new String("Java");
System.out.println(a == b);
System.out.println(a.equals(b));
```

**実行結果**

```text
false
true
```

ここでは`new String("Java")`で別々のオブジェクトを作ったため、`a == b`は`false`です。文字列の内容は同じなので、`a.equals(b)`は`true`になります。通常の文字列作成にこの書き方は不要です。

`Integer`同士の値を比べるときも`equals()`を使います。例えば`Integer x = 10;`と`Integer y = 10;`では同じオブジェクトが使われ、`x == y`は`true`です。他の数でもいつもそうなるとは限りません。

一方、`Integer`と`int`を`==`で比べるときは、アンボクシングして数値を比較します。`score`が`null`なら、`score == null`は`true`ですが、`score == 0`は`NullPointerException`になります。

`null`の可能性がある参照同士を比較する場合は、`java.util.Objects.equals(a, b)`も利用できます。

<br><br>

## 練習問題

### 問題

未採点の試験を表す`Integer`型の変数`score`を用意し、初期値を`null`にしてください。未採点なら「未採点」と表示し、その後85点を代入して、`null`でないことを確認してから`int`型の変数へ変換して表示してください。

**期待する実行結果**

```text
未採点
点数: 85点
```

<br>

### 解答例

**ファイル名：`ScorePractice.java`**

```java
public class ScorePractice {
    public static void main(String[] args) {
        Integer score = null;
        if (score == null) {
            System.out.println("未採点");
        }

        score = 85;
        if (score != null) {
            int value = score;
            System.out.println("点数: " + value + "点");
        }
    }
}
```

`score = 85;`でオートボクシングが行われ、`int value = score;`でアンボクシングが行われます。先に`null`でないことを確認することで、未採点の値を整数に変換してしまうことを防げます。

<br><br>

## まとめ

- プリミティブ型は値そのもの、参照型はオブジェクトへの参照または`null`を保持します。
- ラッパークラスはプリミティブ型の値をオブジェクトとして扱うためのクラスです。
- `String`は参照型ですが、ラッパークラスではありません。
- ボクシング・アンボクシングにより、対応する型の間で変換できます。`null`のアンボクシングには注意が必要です。
- `Integer`や`String`同士の内容の比較には`equals()`などを使います。

<br><br>

## 参考資料

- [Java SE 17 言語仕様 - Types, Values, and Variables](https://docs.oracle.com/javase/specs/jls/se17/html/jls-4.html)
- [Java SE 17 言語仕様 - 5.1.7 Boxing Conversion](https://docs.oracle.com/javase/specs/jls/se17/html/jls-5.html#jls-5.1.7)
- [Java SE 17 言語仕様 - Equality Operators](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.21)
- [Java SE 17 API - Integer](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Integer.html)
- [Java SE 17 API - String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)
- [Java SE 17 API - ArrayList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/ArrayList.html)
- [Java SE 17 API - Objects](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Objects.html)
- [Java SE 17 言語仕様 - 5.1.8 Unboxing Conversion](https://docs.oracle.com/javase/specs/jls/se17/html/jls-5.html#jls-5.1.8)
- [Java SE 17 言語仕様 - 14.9 The if Statement](https://docs.oracle.com/javase/specs/jls/se17/html/jls-14.html#jls-14.9)
