# 【Java入門】よくある間違い7選｜コンパイルエラー・起動失敗・出力のずれの直し方

## はじめに

Javaを学び始めたばかりの頃は、コードを書いてもエラーが発生して、プログラムが動かないことがあります。

例えば、セミコロン（`;`）を忘れたり、大文字と小文字を間違えたりするだけでも、正しく動作しなくなる場合があります。

この記事では、**Java初心者がよく遭遇する7つの間違いと、その原因・修正方法**を解説します。

- コンパイルエラーとその他の間違いの違い
- Javaでよくある7つの間違い
- エラーメッセージの確認方法
- 間違ったコードを修正する練習問題

<br><br>

## Javaのエラーとは？

Java 17の開発用ツール（JDK 17）を使います。次のコードを`Main.java`に保存し、そのフォルダで`javac Main.java`が成功したら、`java Main`で起動します。

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

このプログラムは、`Hello World`という文字列を画面に表示します。

```text
Hello World
```

`javac`は、人が書いたソースコードを実行用の形式に変換する**コンパイル**を行うツール（コンパイラ）です。
文法に誤りがあると、コンパイラがその箇所を探す手掛かりを表示します。

また、コンパイルに成功しても、プログラムの起動時や実行中に問題が発生することがあります。

<br>

### 間違いの種類

初心者が遭遇する問題は、大きく次のように整理できます。

| 種類 | 内容 |
| --- | --- |
| コンパイルエラー | 文法などの問題でコンパイルできない |
| 起動時のエラー | `java Main`と入力しても起動用の`main`が見つからない、など |
| 実行中のエラー | `main`が始まった後、処理の途中で問題が起きる |
| 論理的な間違い | プログラムは動くが、期待する結果にならない |

**エラーが出ないからといって、必ずしも正しいプログラムとは限りません。**

ここからは、コンパイル時の問題を5例、起動時の問題と出力のずれを1例ずつ見ていきます。1行や2行だけのコードは、最初の例の`main`の中に入れて試してください。

<br><br>

## Javaプログラムのよくある間違い7選

### ① セミコロン（;）を忘れる

今回のようにメソッドを呼び出す文の終わりには、セミコロン（`;`）が必要です。

**間違った例（mainメソッド内の抜粋）**

```java
System.out.println("Hello World")
```

このコードでは、文の最後にセミコロンがありません。

そのため、コンパイルエラーが発生します。

**正しい例**

```java
System.out.println("Hello World");
```

なお、クラスやメソッドを定義する波括弧（`{ }`）の後には、通常セミコロンは必要ありません。

<br>

### ② 文字列をダブルクォーテーションで囲まない

`Hello`という文字列をコードに直接書く場合は、ダブルクォーテーション（`"`）で囲みます。

**間違った例**

```java
System.out.println(Hello);
```

このコードでは`Hello`を名前として解釈し、対応する変数（値に名前を付けたもの）を探します。

`Hello`という変数などが定義されていなければ、コンパイルエラーになります。

**正しい例**

```java
System.out.println("Hello");
```

たとえば`Hello`という変数に別の文字列が入っている場合、`println(Hello)`はその値を、`println("Hello")`は文字列`Hello`を表示します。

<br>

### ③ 大文字と小文字を間違える

Javaでは、**大文字と小文字が区別されます。**

例えば、次のコードは誤りです。

```java
system.out.println("Hello");
```

正しくは次のように記述します。

```java
System.out.println("Hello");
```

`System`と`system`は、Javaでは異なる名前として扱われます。

同様に、`println`を`Println`と書いても正しく動作しません。

クラス名やメソッド名は、大文字と小文字を含めて正確に記述する必要があります。

<br>

### ④ 波括弧 { } の対応を間違える

Javaでは、クラスやメソッドの範囲を波括弧（`{ }`）で表します。

**間違った例**

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello");
}
```

このコードでは、クラスを閉じるための`}`が不足しています。

**正しい例**

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
```

外側の波括弧はクラスの範囲、内側の波括弧は`main`メソッドの範囲を表します。

インデント（字下げ）をそろえると、対応関係がわかりやすくなります。

<br>

### ⑤ mainメソッドの名前を間違える

Javaの基本的なプログラムでは、`main`メソッドが処理の開始地点になります。

**間違った例**

```java
public class Main {
    public static void Main(String[] args) {
        System.out.println("Hello");
    }
}
```

このコードでは、メソッド名が`Main`になっています。

Javaでは`main`と`Main`は異なる名前です。

このコード自体はコンパイルできますが、通常の`java Main`という起動方法では、必要な`main`メソッドが見つからず、起動できません。

**正しい例**

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
```

`public static void main(String[] args)`という基本的な形を覚えておきましょう。

<br>

### ⑥ クラス名とファイル名が一致していない

`javac`でコンパイルする場合、`public`を付けたトップレベルのクラス（ほかのクラスなどの中に入っていないクラス）は、クラス名に`.java`を付けたファイルに保存します。

例えば、次のコードを`Main.java`というファイルに保存したとします。

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
```

この場合、クラス名が`Hello`なのに、ファイル名が`Main.java`になっているため、コンパイルエラーになります。

修正方法は、次のいずれかです。

- ファイル名を`Hello.java`に変更し、`javac Hello.java`の後に`java Hello`で起動する。
- クラス名を`Main`に変更し、`javac Main.java`の後に`java Main`で起動する。

クラス名とファイル名を変更するときは、大文字と小文字にも注意しましょう。

<br>

### ⑦ 空白や改行を入れ忘れる

最後は、コンパイルエラーにはならないものの、期待と異なる結果になる例です。

`Hello`と`Java`の間に半角スペースを1個入れ、`Hello Java`と表示したいとします。

```java
public class Main {
    public static void main(String[] args) {
        System.out.print("Hello");
        System.out.println("Java");
    }
}
```

出力結果は次のとおりです。

```text
HelloJava
```

`print("Hello")`は末尾に空白も改行も加えません。続く`println("Java")`は`Java`の後で改行するので、2語がくっつきます。

同じ行で2語を区切るには、1語目の末尾に半角スペースを入れます。

```java
System.out.print("Hello ");
System.out.println("Java");
```

**出力結果**

```text
Hello Java
```

1語目を`System.out.println("Hello");`にすると、今度は2行に分かれます。コンパイルに成功した後も、空白や改行を含めて出力を見比べましょう。

<br><br>

## エラーが発生したときの対処方法

エラーが発生した場合は、表示されたメッセージを確認することが重要です。

例えば、`Main.java`をコンパイルする場合、次のコマンドを使用できます。

```text
javac Main.java
```

コンパイル時に問題が見つかると、エラーメッセージが表示されます。

<br>

### エラーメッセージの見方

例えば、セミコロンを忘れた場合、次のようなメッセージが表示されることがあります。

```text
error: ';' expected
```

これは、セミコロンが必要な場所にないことを示しています。

表示内容はJDKのバージョンや言語設定によって変わります。指摘された位置はエラーを検出した場所なので、その前の行も見てください。

<br>

### エラーを修正する手順

1. **エラーメッセージを確認する**：何が問題なのかを調べる。
2. **指摘された行とその周辺を見る**：セミコロンや波括弧の不足などを確認する。
3. **コードを修正する**：原因と思われる部分を書き直す。
4. **再度コンパイルする**。成功したら起動し、出力を確認する。

コンパイルに失敗しても、以前の`Main.class`が残っている場合があります。その状態で`java Main`を実行すると、古い結果を今回の結果と取り違えかねません。

エラーが複数表示されても、必ずしもすべてが別々の原因とは限りません。

まずは最初のエラーから確認し、修正するたびに結果を確かめると原因を特定しやすくなります。

<br><br>

## 練習問題

これまで学んだ内容を使って、間違ったJavaプログラムを修正してみましょう。

<br>

### 問題

次のコードには、**4か所の間違い**があります。

ファイル名を`Main.java`として、正しく実行できるように修正してください。

```java
public class Main {
    public static void Main(String[] args) {
        system.out.println("Hello Java")
        System.out.println(Java);
    }
}
```

**期待する出力結果**

```text
Hello Java
Java
```

<details>
<summary>ヒントを見る</summary>

以下の4点を確認してみましょう。

- メソッド名の大文字と小文字
- `System`の書き方
- 文の終わり
- 文字列の囲み方

</details>

<br>

### 解答例

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello Java");
        System.out.println("Java");
    }
}
```

<br>

### 解答の解説

修正したのは次の4か所です。

| 間違い | 修正 |
| --- | --- |
| `Main`メソッド | `main`に変更 |
| `system` | `System`に変更 |
| セミコロンの不足 | `;`を追加 |
| `Java` | `"Java"`に変更 |

4か所すべてがコンパイル時に見つかるわけではありません。`system`、`;`、`Java`の3か所だけを直すと、コンパイルは通りますが、`java Main`で起動用の`main`が見つかりません。

メソッド名も小文字の`main`に直して再コンパイルすると、期待した2行が表示されます。クラス名の`Main`は大文字のままで構いません。

<br><br>

## まとめ

今回は、Javaプログラムでよくある間違いと、その対処方法を学びました。

- メソッドを呼び出す文の最後にセミコロンを付ける。
- 文字列を直接書くときはダブルクォーテーションで囲む。
- 大文字と小文字、波括弧の対応に注意する。
- `main`メソッドやクラス名・ファイル名を正しく記述する。
- エラーがなくても、出力結果が正しいか確認する。

エラーが発生したときは、表示されたメッセージを読み、原因を一つずつ確認することが大切です。

間違いを修正する経験を重ねることで、Javaの構文への理解も深まっていきます。

<br><br>

## 参考資料

- [Dev.java - Getting Started with Java](https://dev.java/learn/first-steps/first-java-code/getting-started/)（コンパイルの仕組みとエラー例。リンク先の実行手順はソースファイルを直接起動する方式です）
- [Oracle Java SE 17 - javacコマンド](https://docs.oracle.com/en/java/javase/17/docs/specs/man/javac.html)
- [Oracle Java SE 17 - javaコマンド](https://docs.oracle.com/en/java/javase/17/docs/specs/man/java.html)
- [Oracle Java SE 17 API - PrintStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/PrintStream.html)
- [Java言語仕様 17 §7.6 - トップレベルのクラスとファイル名](https://docs.oracle.com/javase/specs/jls/se17/html/jls-7.html#jls-7.6)
