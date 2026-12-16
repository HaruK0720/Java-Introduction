# 【Java入門】System.out.println()でHello Worldを出力する方法

## はじめに

Javaの学習を始めるとき、最初によく登場するのが「Hello World」という文字列を画面に表示するプログラムです。

Javaでは、たとえば`System.out.println("Hello World");`と書くと、文字列（文字の並び）を表示して改行できます。

この記事ではJava 17を使います。まず動かしてみたい方は、「Hello Worldを出力してみよう」の完成例を`Main.java`に保存してください。ここからは、そのプログラムを外側から順に見ていきましょう。

この記事では、以下の内容を解説します。

- Javaプログラムの基本的な構造
- `public class Main`と`main`メソッドの役割
- `System.out.println()`の基本的な使い方
- `print`と`println`の違い
- 初心者が間違えやすいポイント

<br><br>

## Javaプログラムの基本構造

Javaでプログラムを書くとき、まず登場するのが次のようなコードです。

```java
public class Main {

}
```

初めて見ると、何をしているのかわかりにくいかもしれません。

これは、**`Main`という名前のクラスを定義しているコード**です。

<br>

### クラスとは？

クラスとは、プログラムで扱うデータや処理をまとめるための仕組みです。

Javaでは、基本的にクラスの中にメソッドなどを定義してプログラムを作成します。
メソッドとは、名前を付けてひとまとまりにした処理のことです。

今回のような簡単なプログラムでは、まず「クラスはプログラムを構成するための基本的なまとまり」と理解しておけば十分です。

<br>

### public class Mainの意味

それぞれの要素には、次のような役割があります。

| 要素 | 意味 |
| --- | --- |
| `public` | このクラスを外部に公開する指定 |
| `class` | クラスを定義するためのキーワード |
| `Main` | 定義するクラスの名前 |
| `{ }` | クラスの中身を記述する範囲 |

`Main`という名前は特別な決まりではなく、別の名前にすることもできます。

ここでは、ほかのクラスなどの内側に入っていないクラス（トップレベルのクラス）を扱います。今回のように`public`を付け、開発用のコマンド`javac`でコンパイル（実行用の形式への変換）をするときは、**クラス名に`.java`を付けて保存します。**

今回の場合、ファイル名は`Main.java`になります。

<br>

### 波括弧 { } の役割

Javaでは、`{`と`}`を使って処理や定義の範囲を表します。

```java
public class Main {
    // この中にメソッドなどを定義する
}
```

`{`が範囲の始まり、`}`が範囲の終わりです。

最初の空のクラスも、コンパイルはできます。
ただし、`java Main`で起動するときに必要な`main`メソッドがまだないため、このままでは起動できません。

<br><br>

## mainメソッドとは？

Javaの基本的なプログラムでは、処理の開始地点として`main`メソッドを使用します。

```java
public class Main {
    public static void main(String[] args) {

    }
}
```

これで起動に必要なメソッドがそろいました。まだ`main`の中は空なので、実行しても何も表示されません。

それぞれの要素の意味を確認しましょう。

| 要素 | 意味 |
| --- | --- |
| `public` | ほかのクラスからアクセスできることを示す |
| `static` | このクラスのオブジェクトを作らずに呼び出せることを示す |
| `void` | 戻り値がないことを示す |
| `main` | プログラムの実行開始地点となるメソッド名 |
| `String[] args` | 起動時に渡した文字列をまとめて受け取る部分 |

「戻り値」とは、メソッドが処理結果として呼び出し元に返す値のことです。

ここでいうオブジェクトは、クラスをもとに作られる個々の実体のことです。
これらの詳しい仕組みは、今後のメソッドやオブジェクト指向の学習で扱います。

今は、**`main`メソッドの中に書いた処理が、プログラムを実行したときに呼び出される**という点を押さえておきましょう。

<br><br>

## System.out.println()とは？

`System.out.println("Hello World");`は、文字列を**標準出力に書き出して改行する文**です。

標準出力とは、プログラムが実行結果などを書き出すための出力先のことです。
通常は、ターミナルや開発環境のコンソールなどに表示されます。

基本的な書き方は次のとおりです。

```java
System.out.println("Hello World");
```

この文を`main`メソッドの中に記述して実行すると、次のように表示されます。

```text
Hello World
```

`println`に値を渡すと、**その値を出力してから改行**します。何も渡さずに`System.out.println();`と書くと、改行だけを行います。

<br>

### 構文の意味

先ほどの1行を分解してみましょう。

| 要素 | 役割 |
| --- | --- |
| `System` | Javaに標準で用意されているクラス |
| `out` | 標準出力を扱うためのフィールド |
| `println("Hello World")` | 渡された文字列を出力して改行するメソッドの呼び出し |
| `""` | 文字列を囲むダブルクォーテーション |
| `;` | この呼び出しの文を終えるセミコロン |

ここでのフィールドは、メソッドの外でクラスに直接宣言された変数（値に名前を付けて扱う仕組み）です。`System.out`は、標準出力に書き込むためのオブジェクトを指しています。

<br>

### 文字列と数値の違い

文字列をコードに直接書くときは、次のようにダブルクォーテーション（`"`）で囲みます。

```java
System.out.println("Java");
```

一方、整数の値を直接書くときはダブルクォーテーションで囲みません。

```java
System.out.println(100);
```

`"100"`は文字列、`100`は整数です。どちらを`println`に渡しても、表示は`100`になります。
表示だけでは、もとの値が文字列か整数かを見分けられないのです。

<br><br>

## Hello Worldを出力してみよう

ここまで学んだクラス、`main`メソッド、`System.out.println()`を組み合わせて、実際にプログラムを作成してみましょう。

<br>

### サンプルコード

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

<br>

### 出力結果

```text
Hello World
```

<br>

### コードの動作

プログラムの構造を整理すると、次のようになります。

1. `public class Main`でクラスを定義する。
2. クラスの中に`main`メソッドを定義する。
3. `main`メソッドの中に出力する処理を記述する。
4. プログラムを実行すると、`main`メソッドが呼び出される。
5. `System.out.println("Hello World");`によって文字列が出力され、改行される。

ここで重要なのは、**クラスとメソッドの波括弧がそれぞれ対応していること**です。

外側の`{ }`はクラスの範囲を、内側の`{ }`は`main`メソッドの範囲を表します。

<br>

### Javaプログラムを実行する方法

Javaの開発用ツール一式（JDK 17）を用意し、上のサンプルコードを`Main.java`に保存します。

ターミナル（コマンドを入力する画面）でファイルを保存した場所に移動し、次のコマンドを1行ずつ実行します。1行目でエラーが出たら、先に修正してください。

```text
javac Main.java
java Main
```

`javac Main.java`は、Javaのソースコードをコンパイルするコマンドです。

コンパイルとは、ソースコードをJava仮想マシンが実行できる形式に変換する処理です。

コンパイルに成功すると`Main.class`というファイルが生成され、`java Main`で実行できます。

<br><br>

## printとprintlnの違い

文字列を渡して、`print`と`println`の動きを比べます。

この2つの違いは、**出力後に自動で改行するかどうか**です。

| メソッド | 動作 |
| --- | --- |
| `print("Hello")` | `Hello`を出力し、改行を加えない |
| `println("Hello")` | `Hello`を出力し、最後に改行する |

`println`と違い、`print`には値が必要です。`System.out.print();`と書くとコンパイルエラーになります。

次の例は、先ほどの`Main.java`の中身と入れ替えて試せます。

```java
public class Main {
    public static void main(String[] args) {
        System.out.print("Hello ");
        System.out.println("World!");
        System.out.println("Java 17");
    }
}
```

<br>

### 出力結果

```text
Hello World!
Java 17
```

<br>

### なぜこの結果になるのか？

処理の流れを順番に確認します。

1. `print("Hello ")`で`Hello `を出力する。改行はしない。
2. `println("World!")`で、その続きに`World!`を出力して改行する。
3. `println("Java 17")`で、次の行に`Java 17`を出力する。

最初の`print("Hello ")`では改行されないため、次の`World!`が同じ行に表示されます。

なお、`Hello `の末尾には半角スペースが入っています。
このスペースがなければ、出力結果は`HelloWorld!`になります。

<br><br>

## 初心者が間違えやすいポイント

### ① 文字列をダブルクォーテーションで囲み忘れる

次の書き方は誤りです。

```java
System.out.println(Hello World);
```

`Hello World`をそのまま表示するには、次のようにダブルクォーテーションで囲みます。

```java
System.out.println("Hello World");
```

<br>

### ② セミコロンを忘れる

出力メソッドを呼び出す文は、次のようにセミコロン（`;`）で終えます。

```java
System.out.println("Hello World");
```

セミコロンを書き忘れると、コンパイルエラーになります。

<br>

### ③ 大文字と小文字を間違える

Javaでは、大文字と小文字が区別されます。

例えば、`System`を`system`と書いたり、`println`を`Println`と書いたりすると、正しく認識されません。

<br>

### ④ 波括弧の対応を間違える

クラスやメソッドの`{ }`が正しく対応していないと、コンパイルエラーになることがあります。

次のようにインデント（字下げ）を使用すると、構造を把握しやすくなります。

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

<br><br>

## 練習問題

今回学んだ`print`と`println`を使ってみましょう。

<br>

### 問題

以下の条件を満たすプログラムを作成してください。

- `"Good "`（末尾に半角スペース1個）と`"morning!"`を別々の文で出力する。
- 2つの文字列を同じ行に表示する。
- 次の行に`Let's learn Java.`と表示する。
- `Main`クラスと`main`メソッドも自分で記述する。

表示できたら、`"Good "`の末尾の空白を取ると、1行目がどう変わるか予想してみてください。

**期待する出力結果**

```text
Good morning!
Let's learn Java.
```

<details>
<summary>ヒントを見る</summary>

最初の文字列を`print`で出力すると、改行せずに次の文字列を続けて表示できます。

2つ目の文字列を出力したあとに改行するには、`println`を使用します。

</details>

<br>

### 解答例

```java
public class Main {
    public static void main(String[] args) {
        System.out.print("Good ");
        System.out.println("morning!");
        System.out.println("Let's learn Java.");
    }
}
```

<br>

### 解説

1文目の`print("Good ")`は改行を加えないので、2文目の`morning!`が同じ行に続きます。

2文目の`println("morning!")`で改行されるので、3文目の`Let's learn Java.`は次の行に表示されます。
空白を取ると1行目は`Goodmorning!`になります。`print`も`println`も、単語の間に空白を自動で入れることはありません。

また、今回の練習では`Main`クラスと`main`メソッドも自分で記述することで、Javaプログラムの基本構造を復習できます。

<br><br>

## まとめ

今回は、Javaプログラムの基本構造と、文字列を出力する方法を学びました。

- Javaでは、クラスの中にメソッドなどを定義する。
- `public class Main`は、`Main`というクラスの定義を表す。
- `main`メソッドは、基本的なJavaプログラムの実行開始地点になる。
- `System.out.println`に文字列や数値を渡すと、その値を出力して改行する。
- `print`は改行を加えない。値を渡さずに`println()`を呼ぶと、改行だけを行う。

今回学んだクラスと`main`メソッドの基本的な形は、今後のJava学習でも繰り返し登場します。

まずは自分でコードを書き、文字列を変更しながら出力結果を確認してみましょう。

<br><br>

## 参考資料

- [Oracle Java SE 17 API - PrintStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/PrintStream.html)
- [Dev.java - Creating Classes](https://dev.java/learn/language/oop/classes-objects/creating-classes/)
- [Dev.java - More on Classes](https://dev.java/learn/language/oop/classes-objects/more-on-classes/)
- [Oracle Java SE 17 API - System.out](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/System.html#out)
- [Java言語仕様 17 §12.1.4 - mainの呼び出し](https://docs.oracle.com/javase/specs/jls/se17/html/jls-12.html#jls-12.1.4)
