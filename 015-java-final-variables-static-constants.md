# 【Java入門】finalとstatic finalの使い分け｜定数の書き方と再代入のルール

## はじめに

合格点が60点の試験で、採点ミスが見つかり、ある生徒の得点を58点から63点に訂正することになりました。

このとき、変更したいのは得点だけです。合格点までうっかり書き換えてしまうのを防ぐには、どうすればよいでしょうか。

この記事ではJava 17を基準に、`final`で再代入を防ぐ方法と、`static final`でクラスに定数を定義する方法を解説します。あわせて、`final`を付けた配列の要素を変更できる理由も確認します。

<br><br>

## finalを付けると何が変わる？

変数に最初の値を設定することを**初期化**、すでに値が入っている変数にもう一度値を代入することを**再代入**といいます。

型の前に`final`を付けると、**一度値を設定した変数に再代入できなくなります。**

| 宣言の例 | 役割 | 再代入 |
| --- | --- | --- |
| `int score = 58;` | 訂正することがある得点 | できる |
| `final int passingScore = 60;` | 固定しておきたい合格点 | できない |

<br>

### 得点だけを訂正してみる

**ファイル名**　`ScoreExample.java`

```java
public class ScoreExample {
    public static void main(String[] args) {
        final int passingScore = 60;
        int score = 58;

        System.out.println("訂正前の得点は" + score + "点です。");
        score = score + 5;
        // passingScore = 65;

        System.out.println("訂正後の得点は" + score + "点です。");
        System.out.println("合格点は" + passingScore + "点です。");
    }
}
```

**実行結果**

```text
訂正前の得点は58点です。
訂正後の得点は63点です。
合格点は60点です。
```

<br>

`score = score + 5;`では、58に5を足した結果を`score`に再代入しています。

一方、`//`を外して`passingScore = 65;`を有効にすると、コンパイルエラーになります。たとえ`passingScore = 60;`と**同じ値を代入してもエラー**です。`final`は代入する値に関係なく、2回目の代入を禁止するためです。

<br>

### 宣言と同時に初期化しないといけない？

メソッドの中で宣言する変数を**ローカル変数**といいます。`final`を付けたローカル変数でも、宣言と最初の代入を分けられます。

先ほどの合格点も、次のように書けます。

```java
final int passingScore;
passingScore = 60;
```

この場合、2行目が最初の代入です。`passingScore`を表示する処理は、この代入の後に書きます。代入前に値を読み出すと、通常のローカル変数と同じくコンパイルエラーになります。

<br><br>

## static finalでクラスに定数を定義する

合格点のように、プログラムの中で固定して使う値に名前を付けたものを**定数**と呼びます。合格点を使うたびに`60`と書くと、後で基準を見直したときに修正漏れが起こりやすくなります。

クラス内で複数のメソッドから同じ定数を使えるように、`static final`を付けて**フィールド**として宣言してみましょう。フィールドとは、次の例のようにクラスの中でメソッドの外に宣言する変数です。

<br>

**ファイル名**　`Exam.java`

```java
public class Exam {
    private static final int PASSING_SCORE = 60;

    public static void main(String[] args) {
        int score = 58;
        System.out.println("合格点は" + PASSING_SCORE + "点です。");
        System.out.println("あと" + (PASSING_SCORE - score) + "点で合格です。");
    }
}
```

**実行結果**

```text
合格点は60点です。
あと2点で合格です。
```

<br>

合格点の表示と、合格までに必要な点数の計算で、同じ`PASSING_SCORE`を使っています。合格点が変わった場合は、宣言行の`60`を修正して再コンパイルすれば、両方に反映されます。

ここでは合格点に届いていない人を想定しています。先ほどの訂正後の63点を使うと、差は`60 - 63`で負になります。合格した人も扱うときは、得点に応じて表示を分けましょう。

| キーワード | この例での役割 |
| --- | --- |
| `private` | `Exam`クラス内で使えるようにし、外部からの直接アクセスを制限します。 |
| `static` | `Exam`のオブジェクトを作らずに使える、クラスに共通のフィールドにします。 |
| `final` | 初期化後の再代入を禁止します。 |

<br>

`static`だけでは再代入を防げません。また、`main`メソッドの中でローカル変数を宣言するときは、`static`を付けられません。

<br>

### 定数の名前はどう付ける？

`PASSING_SCORE`のようなクラスの定数は、**英字をすべて大文字にし、単語の間をアンダースコア（`_`）で区切る**のが一般的です。

| 定数名 | 意味 |
| --- | --- |
| `PASSING_SCORE` | 合格点 |
| `MAX_ATTEMPTS` | 最大受験回数 |
| `TIME_LIMIT_MINUTES` | 制限時間（分） |

これは読みやすくするための慣習です。最初の例の`passingScore`のように、`final`を付けたローカル変数には通常の変数と同じ命名方法も使えます。

<br><br>

## finalを付けた配列の要素は変更できる？

配列は、複数の値をまとめて扱うオブジェクトです。`int[]`のような**参照型**の変数には、どの配列を指しているかを表す「参照」が入ります。

次の例では、2人分の得点を配列に入れ、先頭の要素である`scores[0]`を訂正します。

<br>

**ファイル名**　`FinalArrayExample.java`

```java
public class FinalArrayExample {
    public static void main(String[] args) {
        final int[] scores = {58, 75};
        final int originalScore = scores[0];

        scores[0] = 63;
        // scores = new int[] {63, 75};

        System.out.println("訂正前は" + originalScore + "点です。");
        System.out.println("訂正後は" + scores[0] + "点です。");
    }
}
```

**実行結果**

```text
訂正前は58点です。
訂正後は63点です。
```

<br>

ポイントは、**代入先が変数そのものか、配列の要素か**です。

| 代入先 | 操作 | 結果 |
| --- | --- | --- |
| `scores[0]` | 同じ配列の先頭の要素を書き換える | 変更できる |
| `scores` | 新しく作った配列への参照を代入する | コンパイルエラー |

`final`が付いているのは`scores`です。参照先の配列は同じままでも、その中の得点は変更できます。

また、`originalScore`には訂正前の整数値`58`がコピーされています。その後に`scores[0]`を変更しても、`originalScore`は`58`のままです。

<br>

### finalが付いた変数はすべて定数？

Javaの言語仕様では、`final`を付けた`int`などのプリミティブ型や`String`型の変数のうち、`60`や`5 * 12`のようにコンパイル時に値が決まる式（定数式）で初期化したものを「定数変数」と呼びます。

クラスの`PASSING_SCORE`と、最初の例の`final int passingScore = 60;`は、どちらも定数変数です。`static`は条件に含まれません。

一方、`final int passingScore;`と宣言して後から`60`を代入した場合、宣言時の初期化がないため、定数変数には該当しません。配列の`scores`は型が条件に合わず、`originalScore`は配列から読み取った値で初期化しているため、どちらも定数変数ではありません。

<br><br>

## 練習問題

### 問題

1問正解するごとに5点が入るクイズで、正解数を7問から8問に訂正します。訂正前と訂正後の得点を表示してください。

- 1問あたりの配点は、`static final`を使って`POINTS_PER_QUESTION`という名前で定義してください。
- 正解数は通常の変数で管理し、再代入で訂正してください。
- 訂正前の得点は`final`を付けた変数に保存してください。

**期待する実行結果**

```text
訂正前は35点です。
訂正後は40点です。
```

<br>

### 解答例

**ファイル名**　`QuizScore.java`

```java
public class QuizScore {
    private static final int POINTS_PER_QUESTION = 5;

    public static void main(String[] args) {
        int correctCount = 7;
        final int originalScore = correctCount * POINTS_PER_QUESTION;

        correctCount = 8;
        int updatedScore = correctCount * POINTS_PER_QUESTION;

        System.out.println("訂正前は" + originalScore + "点です。");
        System.out.println("訂正後は" + updatedScore + "点です。");
    }
}
```

`originalScore`に保存されるのは、最初に`7 × 5`を計算した結果の`35`です。正解数を8に訂正しても、以前の計算が自動でやり直されることはありません。

訂正後の得点は、更新した正解数を使って改めて計算するため、`8 × 5`で`40`になります。

<br><br>

## まとめ

- `final`を付けた変数には、同じ値でも再代入できません。
- `final`を付けたローカル変数は、宣言と最初の代入を分けられます。
- クラスで共通の定数を定義するときは`static final`を使い、`PASSING_SCORE`のように名前を付けるのが一般的です。
- 参照型の変数に`final`を付けても、参照先のオブジェクトの状態は変更できる場合があります。

<br><br>

## 参考資料

- [Java SE 17 言語仕様 - 4.12.4. final Variables](https://docs.oracle.com/javase/specs/jls/se17/html/jls-4.html#jls-4.12.4)
- [Java SE 17 言語仕様 - 8.3.1.1. static Fields](https://docs.oracle.com/javase/specs/jls/se17/html/jls-8.html#jls-8.3.1.1)
- [Java SE 17 言語仕様 - 6.1. Declarations（定数の命名規則）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-6.html#jls-6.1)
- [Java SE 17 言語仕様 - 16. Definite Assignment](https://docs.oracle.com/javase/specs/jls/se17/html/jls-16.html)
- [Java SE 17 言語仕様 - 15.29. Constant Expressions（定数式）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.29)
