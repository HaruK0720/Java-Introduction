# 【Java入門】mainメソッドの仕組みを解説｜argsの使い方と起動するクラスの指定方法

## はじめに

Javaのプログラムでよく見かける`public static void main(String[] args)`。実行開始地点として使われることは知っていても、それぞれの単語や`args`の意味はわかりにくいかもしれません。

この記事ではJava 17を前提に、`main`メソッドの宣言、通常のメソッドとの違い、複数クラスの起動方法、コマンドライン引数の受け取り方を解説します。

<br><br>

## mainメソッドの宣言を分解する

ここではターミナルから`java クラス名`で起動します。Java 17でこの方法を使う場合、起動するクラスに次のようなメソッドを用意します。以下はメソッドだけの抜粋です。

```java
public static void main(String[] args) {
    // ここに処理を書く
}
```

それぞれの意味は次のとおりです。

| 要素 | 意味 |
| --- | --- |
| `public` | クラスの外部からアクセスできる |
| `static` | このクラスのオブジェクト（クラスをもとに作る実体）を作らずに呼び出せる |
| `void` | 呼び出し元に値を返さない |
| `main` | 起動時に呼び出されるメソッド名 |
| `String[]` | 文字列を複数格納できる配列型 |
| `args` | 受け取った配列を参照する引数名 |

配列は、複数の値を順番に並べ、番号で取り出せるようにしたものです。`String[] args`は「文字列の配列を`args`という名前で受け取る」という意味です。`args`の部分は`values`などの別の名前にもできます。

Java 17の通常の起動方法では、`main`の名前と`public`・`static`・`void`、文字列配列を受け取る形式が重要です。

Java 25では、条件を満たせば引数のない`main`や`static`のない`main`も起動できます。ここで使う宣言は、Java 17でも25でも使えます。

<br><br>

## mainメソッドと通常のメソッドの違い

`main`もJavaのメソッドの一つですが、プログラムの**実行開始地点**（エントリーポイント）として特別な役割を持っています。

| 比較 | `main`メソッド | 通常のメソッド |
| --- | --- | --- |
| 呼び出され方 | `java`コマンドによる起動時に呼ばれる | ほかの処理から呼び出す |
| 名前 | 起動用には`main`とする | 用途に応じて決められる |
| 引数 | 起動用には`String`配列を受け取る | 必要に応じて決められる |
| 戻り値 | 起動用には`void` | `void`以外も指定できる |

例えば、次のようなメソッドは`main`とは別の通常のメソッドです。

```java
public static void printMessage(String name, String subject) {
    System.out.println(name + "さんの学習科目: " + subject);
}
```

このメソッドは、受け取った名前と科目を表示します。文字列同士の`+`は、その前後の文字列をつなぎます。`static`を付けるだけで実行開始地点になるわけではありません。

<br><br>

## String[] argsでコマンドライン引数を受け取る

**コマンドライン引数**は、プログラムを起動するときに指定する値です。Javaでは、クラス名の後ろに書いた値が`args`に入ります。

### サンプルコード

**ファイル名：`MessageApp.java`**

```java
public class MessageApp {
    public static void main(String[] args) {
        System.out.println("受け取った引数: " + args.length + "個");

        if (args.length < 2) {
            System.out.println("使い方: java MessageApp 名前 科目");
            return;
        }

        printMessage(args[0], args[1]);
    }

    public static void printMessage(String name, String subject) {
        System.out.println(name + "さんの学習科目: " + subject);
    }
}
```

UTF-8で保存し、同じフォルダで1行目のコンパイルに成功したら、2行目で引数を指定して実行します。

```bash
javac -encoding UTF-8 MessageApp.java
java MessageApp Taro Java
```

**実行結果**

```text
受け取った引数: 2個
Taroさんの学習科目: Java
```

<br>

### 引数が渡される仕組み

`java MessageApp Taro Java`の場合、`MessageApp`は起動するクラス名であり、`args`には入りません。

- `args.length`：引数の個数（この例では`2`）
- `args[0]`：最初の引数（`"Taro"`）
- `args[1]`：2番目の引数（`"Java"`）

配列の位置は**0から数える**ことに注意しましょう。受け取った文字列は、`printMessage(args[0], args[1]);`によって通常のメソッドに渡されます。

`if (args.length < 2)`は「引数が2個未満なら」という条件分岐で、`return;`はそこで`main`の処理を終了する命令です。3個以上渡した場合も、表示に使うのは個数と先頭の2個の値だけです。

<br>

### 引数を渡さなかった場合

```bash
java MessageApp
```

```text
受け取った引数: 0個
使い方: java MessageApp 名前 科目
```

引数がないとき、起動時の`args`は要素数0の配列です。`args[0]`などをそのまま参照すると実行時エラーになるため、`args.length`で個数を確認しています。

たとえばPowerShellやbashでは、`java MessageApp "Taro Yamada" Java`のように引用符で囲むと、空白を含む名前を1つの引数として渡せます。`100`のように見える引数も、`args`で受け取る時点では文字列です。

<br><br>

## 複数のクラスがあるときは、起動するクラスを選ぶ

Javaでは、複数のクラスを作成できます。また、**複数のクラスがそれぞれ`main`メソッドを持つことも可能**です。

先ほどの`MessageApp.java`に加えて、次のファイルを用意します。

**ファイル名：`HelpApp.java`**

```java
public class HelpApp {
    public static void main(String[] args) {
        System.out.println("使い方: java MessageApp 名前 科目");
    }
}
```

同じフォルダに2つのファイルを保存したら、次のようにコンパイルできます。

```bash
javac -encoding UTF-8 MessageApp.java HelpApp.java
```

起動したいクラス名を`java`コマンドで指定します。

```bash
java HelpApp
```

**実行結果**

```text
使い方: java MessageApp 名前 科目
```

一方、`java MessageApp Taro Java`なら`MessageApp`の`main`が実行されます。**すべてのクラスの`main`が順番に実行されるわけではありません。**

補助的な役割のクラスには`main`がなくても構いません。その場合は、通常、そのクラスを直接起動するのではなく、起動されたクラスから機能を利用します。

<br><br>

## よくある間違い

### ① 引数の範囲外を参照する

引数が1個なら使えるのは`args[0]`だけです。`args[1]`を参照すると、配列の範囲を外れたことを表す例外（`ArrayIndexOutOfBoundsException`）が発生します。上の例では、その前に`return;`で処理を終えています。

### ② argsを必ず決まった名前だと思う

`args`は慣習的な名前であり、名前そのものは変更可能です。ただし、メソッド内で参照する名前も合わせる必要があります。

### ③ クラス名に.javaや.classを付ける

コンパイル済みのクラスを実行する場合は、`java MessageApp`のようにクラス名を指定します。

`java MessageApp.java`は、Java 11以降の**ソースファイルを直接起動する方法**です。コンパイルした`MessageApp.class`の動作を確かめたいときは、拡張子を付けずに起動してください。

<br><br>

## 練習問題

### 問題

`ReverseArgs.java`を作成し、コマンドライン引数の**先頭の2つの単語を逆の順番で表示**してください。3個目以降は使いません。引数が2個未満なら、`2つの単語を指定してください`と1行だけ表示して終了させます。

UTF-8で保存し、次の順にコンパイル・実行します。

```bash
javac -encoding UTF-8 ReverseArgs.java
java ReverseArgs red blue
```

**期待する実行結果**

```text
2番目: blue
1番目: red
```

続けて`java ReverseArgs red`でも、案内だけが出るか試しましょう。

ヒント　`args[0]`が最初の単語、`args[1]`が次の単語です。

<br>

### 解答例

```java
public class ReverseArgs {
    public static void main(String[] args) {
        if (args.length < 2) {
            System.out.println("2つの単語を指定してください");
            return;
        }

        System.out.println("2番目: " + args[1]);
        System.out.println("1番目: " + args[0]);
    }
}
```

`args[1]`を先に、`args[0]`を後に表示することで、入力順とは逆の並びになります。

`red`だけなら`args.length`は1です。案内を表示した直後に`return;`で終わるため、存在しない`args[1]`には進みません。引数が0個のときも同じ案内が出ます。

<br><br>

## まとめ

- `main`は、Java 17の基本的なアプリケーションの実行開始地点となるメソッドです。
- `public static void main(String[] args)`の各部分には、アクセス範囲・呼び出し方・戻り値・引数の指定という役割があります。
- `args`は起動時に渡された文字列の配列で、`args[0]`から順番に取り出せます。
- 複数のクラスがあっても、`java クラス名`で起動対象を選びます。
- 引数を参照する前に、`args.length`で個数を確認すると安全です。

<br><br>

## 参考資料

- [Oracle Java SE 17 - javaコマンド](https://docs.oracle.com/javase/jp/17/docs/specs/man/java.html)
- [Java言語仕様 Java SE 17 - Chapter 12. Execution](https://docs.oracle.com/javase/specs/jls/se17/html/jls-12.html)
- [Dev.java - Defining Methods](https://dev.java/learn/language/oop/classes-objects/defining-methods/)
- [Java言語仕様 17 §10.4 - 配列の範囲と例外](https://docs.oracle.com/javase/specs/jls/se17/html/jls-10.html#jls-10.4)
- [Java言語仕様 25 §12.1.4 - 起動できるmainの形式](https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html#jls-12.1.4)
