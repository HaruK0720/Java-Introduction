## はじめに

音楽アプリでプレイリストを作成する場面を考えてみましょう。

最初は3曲だけ登録する予定だったとしても、後からお気に入りの曲が増えて、10曲、20曲と追加したくなるかもしれません。

このように、あらかじめデータの個数が決まっていない場合や、後からデータを追加したい場合に便利なのが`ArrayList`です。

この記事ではJava 17を基準に、配列と`ArrayList`の違い、変数の宣言方法、インスタンスの生成、要素の追加や取得方法について解説します。

<br><br>

## ArrayListとは？

`ArrayList`（アレイリスト）とは、複数のデータを順番に並べて管理できる、Javaの標準ライブラリに用意されているクラスです。

このように、複数のデータをまとめて管理するための仕組みを**コレクション（Collection）**といいます。

また、複数のデータを順序付きで管理するものを**リスト（List）**といい、`ArrayList`はその一種です。

<br>

例えば、プレイリストに次の3曲が登録されているとします。

| 順番 | 曲名 |
| --- | --- |
| 1曲目 | 朝の海 |
| 2曲目 | 帰り道 |
| 3曲目 | 星空 |

リストに格納されている一つひとつのデータを**要素（element）**と呼びます。

この場合、「朝の海」「帰り道」「星空」がそれぞれ要素にあたり、要素数は3です。

`ArrayList`では、後から新しい要素を追加したり、不要になった要素を削除したりすることができます。

<br><br>

## 配列とArrayListの違い

Javaには、複数のデータをまとめて管理する仕組みとして、**配列（array）**も用意されています。

配列と`ArrayList`の大きな違いは、作成した後に要素数を変更できるかどうかです。

<br>

### ① 配列の場合

例えば、3曲分の曲名を管理する配列は、次のように作成できます。

以下は`main`メソッド内の抜粋です。

```java
String[] songs = new String[3];

songs[0] = "朝の海";
songs[1] = "帰り道";
songs[2] = "星空";
```

`new String[3]`によって、3つの要素を持つ配列が生成されます。

配列は、一度生成すると、その配列自体の長さを変更することができません。

そのため、4曲目を追加したい場合は、より長い配列を新しく生成し、必要なデータをコピーするなどの対応が必要になります。

<br>

### ② ArrayListの場合

同じ処理を`ArrayList`で記述すると、次のようになります。

ここでは、後ほど説明する`import`文を記述しているものとします。

```java
ArrayList<String> songs = new ArrayList<>();

songs.add("朝の海");
songs.add("帰り道");
songs.add("星空");
```

`ArrayList`では、あらかじめ要素数を指定する必要がありません。

4曲目を追加したくなった場合も、次の処理を追加するだけです。

```java
songs.add("春の風");
```

`ArrayList`は内部で配列を使用しており、要素の追加に応じて必要な容量を自動的に確保してくれます。

<br>

### 配列とArrayListの比較

| 比較項目 | 配列 | ArrayList |
| --- | --- | --- |
| 要素数 | 固定 | 変更可能 |
| 要素の追加 | 配列自体の長さは変更できない | `add()` |
| 要素の取得 | `songs[0]` | `songs.get(0)` |
| 要素数の取得 | `songs.length` | `songs.size()` |
| プリミティブ型の指定 | 可能 | 型引数には指定できない |
| 使用例 | 1週間の曜日 | プレイリスト |

<br>

扱うデータの個数が固定されている場合は配列、後から要素を追加・削除する場合は`ArrayList`が選択肢になります。

どちらを使用するかは、管理するデータの性質や処理内容に応じて判断します。

<br><br>

## ArrayListを使用するための準備

### ① import文を記述する

`ArrayList`を使用する際は、一般的にソースコードの先頭付近に次のような`import`文を記述します。

```java
import java.util.ArrayList;
```

Javaでは、関連するクラスなどをまとめて管理する仕組みを**パッケージ（package）**といいます。

`ArrayList`は、`java.util`というパッケージに含まれているクラスです。

<br>

`import`文を記述すると、クラスを使用するたびにパッケージ名を含めた長い名前を書く必要がなくなります。

例えば、`import`文を使用しない場合は、次のように記述できます。

```java
java.util.ArrayList<String> songs = new java.util.ArrayList<>();
```

`import`文を使用すると、次のように短く記述できます。

```java
ArrayList<String> songs = new ArrayList<>();
```

なお、`import`文はクラス宣言より前に記述します。`package`文を使用する場合は、その後に記述します。

<br>

### ② ArrayList型の変数を宣言する

文字列を管理する`ArrayList`型の変数は、次のように宣言できます。

```java
ArrayList<String> songs;
```

それぞれの部分には、次のような意味があります。

| 記述 | 意味 |
| --- | --- |
| `ArrayList` | 使用するクラス名 |
| `<String>` | 管理する要素の型を指定する |
| `songs` | 変数名 |

この時点では、参照を保存するための変数を宣言しただけです。

まだ`ArrayList`のインスタンスは生成されていません。

<br>

### ③ インスタンスを生成する

宣言した変数に対して、次のように`new`演算子を使用します。

```java
songs = new ArrayList<>();
```

`new ArrayList<>()`によって、空の`ArrayList`のインスタンスが生成され、その参照が変数`songs`に代入されます。

<br>

変数の宣言とインスタンスの生成は、次のように1行にまとめて記述することもできます。

```java
ArrayList<String> songs = new ArrayList<>();
```

この書き方が、今回使用する基本的な形です。

<br><br>

## ジェネリクスとは？

先ほどのコードでは、クラス名の後ろに`<String>`という記述がありました。

```java
ArrayList<String> songs = new ArrayList<>();
```

このように、クラスやメソッドで扱う型を指定できる仕組みを**ジェネリクス（Generics）**といいます。

また、`<String>`の中に指定している`String`のような型を**型引数**と呼びます。

<br>

`ArrayList`では、型引数を変更することで、管理する要素の型を指定できます。

| 書き方 | 管理するデータ |
| --- | --- |
| `ArrayList<String>` | 文字列 |
| `ArrayList<Integer>` | 整数 |
| `ArrayList<Double>` | 小数 |
| `ArrayList<Boolean>` | 真偽値 |

例えば、`ArrayList<String>`と指定すると、文字列を要素として管理するリストになります。

<br>

### 型を指定するメリット

次のコードは、コンパイルエラーになる例です。

```java
ArrayList<String> songs = new ArrayList<>();

songs.add("朝の海");
songs.add(10);
```

`songs`には、要素の型として`String`が指定されています。

そのため、整数の`10`をそのまま追加しようとすると、型が一致せずコンパイルエラーになります。

文字列として追加したい場合は、`songs.add("10");`のように記述します。

このように、ジェネリクスを使用することで、意図しない型のデータを追加する間違いを、プログラムの実行前に発見できます。

<br>

### 右辺の<>にはなぜ型を書かないのか？

次の2つの書き方を比較してみましょう。それぞれ別の記述例です。

```java
ArrayList<String> songs = new ArrayList<String>();
```

```java
ArrayList<String> songs = new ArrayList<>();
```

今回の場合、どちらも同じ型の`ArrayList`を生成できます。

右辺の`<>`は、**ダイヤモンド演算子**と呼ばれます。

コンパイラが左辺の型などから必要な型引数を推論できるため、右辺の`String`を省略できます。

<br><br>

## add()で要素を追加する

`ArrayList`に要素を追加するときは、`add()`メソッドを使用します。

基本的な書き方は次のとおりです。

```text
変数名.add(追加する要素);
```

例えば、次のように記述します。

```java
ArrayList<String> songs = new ArrayList<>();

songs.add("朝の海");
songs.add("帰り道");
songs.add("星空");
```

今回のように引数を1つ指定する`add()`では、リストの末尾に新しい要素が追加されます。

<br>

要素が追加されていく様子を確認してみましょう。

| 処理 | リストの内容 | 要素数 |
| --- | --- | --- |
| インスタンス生成直後 | `[]` | 0 |
| `songs.add("朝の海");` | `[朝の海]` | 1 |
| `songs.add("帰り道");` | `[朝の海, 帰り道]` | 2 |
| `songs.add("星空");` | `[朝の海, 帰り道, 星空]` | 3 |

`add()`を呼び出すたびに、要素数が1つずつ増えていることがわかります。

<br><br>

## get()で要素を取得する

`ArrayList`から指定した位置の要素を取得するときは、`get()`メソッドを使用します。

基本的な書き方は次のとおりです。

```text
変数名.get(インデックス);
```

**インデックス（index）**とは、要素の位置を表す番号のことです。

ここで注意したいのは、インデックスが**0から始まる**という点です。

<br>

先ほど作成したプレイリストの場合、順番とインデックスの関係は次のようになります。

| 順番 | インデックス | 要素 | 取得方法 |
| --- | --- | --- | --- |
| 1曲目 | 0 | 朝の海 | `songs.get(0)` |
| 2曲目 | 1 | 帰り道 | `songs.get(1)` |
| 3曲目 | 2 | 星空 | `songs.get(2)` |

<br>

例えば、2曲目の曲名を取得して表示する場合は、次のように記述します。

```java
System.out.println(songs.get(1));
```

**実行結果**

```text
帰り道
```

取得した要素を別の変数に保存することもできます。

```java
String secondSong = songs.get(1);
```

`songs`は`ArrayList<String>`なので、`get()`で取得する要素の型も`String`になります。

なお、`get()`で要素を取得しても、リストからその要素が削除されることはありません。

<br><br>

## size()で要素数を取得する

現在、`ArrayList`に何個の要素が格納されているかを調べるには、`size()`メソッドを使用します。

```java
System.out.println(songs.size());
```

**実行結果**

```text
3
```

`size()`は、現在の要素数を`int`型の値として返します。

そのため、次のように変数へ保存することもできます。

```java
int count = songs.size();
```

<br>

### 要素数と最後のインデックスの違い

要素数が3の場合、最後のインデックスも3だと思ってしまうかもしれません。

しかし、インデックスは0から始まるため、両者には次のような違いがあります。

| 要素数 | 使用できるインデックス | 最後のインデックス |
| --- | --- | --- |
| 1 | 0 | 0 |
| 2 | 0、1 | 1 |
| 3 | 0、1、2 | 2 |
| 4 | 0、1、2、3 | 3 |
| 5 | 0、1、2、3、4 | 4 |

この関係から、要素が1つ以上ある場合、最後のインデックスは次の式で求められます。

```text
最後のインデックス = 要素数 - 1
```

<br>

したがって、最後の要素を取得したい場合は、次のように記述できます。

```java
String lastSong = songs.get(songs.size() - 1);
```

今回の場合、`songs.size()`は`3`です。

そのため、`songs.get(3 - 1)`、つまり`songs.get(2)`となり、最後の曲である「星空」を取得できます。

この書き方であれば、後から曲が追加されても、取得するインデックスを手動で変更する必要がありません。

<br><br>

## サンプルコードで一連の処理を確認する

ここまで解説した内容を組み合わせて、プレイリストを管理するプログラムを作成してみましょう。

**ファイル名**　`Main.java`

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> songs = new ArrayList<>();

        System.out.println("追加前=" + songs.size());

        songs.add("朝の海");
        songs.add("帰り道");
        songs.add("星空");

        System.out.println("曲数=" + songs.size());
        System.out.println("1曲目=" + songs.get(0));
        System.out.println("最後の曲=" + songs.get(songs.size() - 1));
    }
}
```

<br>

### 実行結果

```text
追加前=0
曲数=3
1曲目=朝の海
最後の曲=星空
```

<br>

### 処理の流れ

1. `import`文によって`ArrayList`を短いクラス名で使用できるようにする
2. `new ArrayList<>()`で空のリストを生成する
3. `add()`で3曲を順番に追加する
4. `size()`で現在の曲数を取得する
5. `get(0)`で最初の曲を取得する
6. `get(songs.size() - 1)`で最後の曲を取得する

インスタンス生成直後の要素数は`0`ですが、曲を3つ追加した後には`3`になっています。

<br><br>

## 存在しないインデックスを指定するとどうなる？

先ほどのプログラムで、3曲を登録した後に次の処理を実行したとします。

以下は、実行時にエラーが発生する例です。

```java
System.out.println(songs.get(3));
```

要素数は3ですが、使用できるインデックスは`0`、`1`、`2`です。

インデックス`3`は4曲目を指すため、存在しない要素を取得しようとしています。

このコードはコンパイルできますが、実行時に`IndexOutOfBoundsException`という例外が発生します。

**例外**とは、プログラムの実行中に通常の処理を続けられない状況が発生したことを知らせる仕組みです。

<br>

`get()`で指定できるインデックスの範囲は、次のとおりです。

```text
0 ≦ インデックス ＜ 要素数
```

3曲目を取得したい場合は、次のように修正します。

```java
System.out.println(songs.get(2));
```

<br>

### 空のリストにも注意する

次のコードも実行時に例外が発生します。

```java
ArrayList<String> songs = new ArrayList<>();

System.out.println(songs.get(songs.size() - 1));
```

空のリストでは`size()`が`0`を返すため、指定するインデックスは`0 - 1`で`-1`になります。

最後の要素を取得する場合は、リストに少なくとも1つの要素が存在することを確認する必要があります。

<br><br>

## ArrayListにint型を指定できない理由

文字列を管理する場合は、次のように記述しました。

```java
ArrayList<String> songs = new ArrayList<>();
```

それでは、整数を管理する場合は、`String`を`int`に変更すればよいのでしょうか。

次のコードはコンパイルエラーになります。

```java
ArrayList<int> scores = new ArrayList<>();
```

Java 17のジェネリクスでは、`int`や`double`などのプリミティブ型を型引数として直接指定することができないためです。

そこで使用するのが、**ラッパークラス**です。

<br>

### プリミティブ型とラッパークラスの対応

ラッパークラスとは、プリミティブ型の値をオブジェクトとして扱うためのクラスです。

| プリミティブ型 | ラッパークラス |
| --- | --- |
| `byte` | `Byte` |
| `short` | `Short` |
| `int` | `Integer` |
| `long` | `Long` |
| `float` | `Float` |
| `double` | `Double` |
| `char` | `Character` |
| `boolean` | `Boolean` |

整数を管理する`ArrayList`を作成したい場合は、`int`に対応する`Integer`を指定します。

```java
ArrayList<Integer> scores = new ArrayList<>();
```

`Integer`はクラスであり、参照型なので、ジェネリクスの型引数として指定できます。

<br>

### 整数をそのまま追加できるのはなぜ？

`Integer`を指定した`ArrayList`には、次のように整数をそのまま追加できます。

```java
ArrayList<Integer> scores = new ArrayList<>();

scores.add(85);

int score = scores.get(0);

System.out.println(score);
```

**実行結果**

```text
85
```

ここでは、Javaの自動的な型変換が行われています。

| 処理 | 型変換 | 名称 |
| --- | --- | --- |
| `scores.add(85)` | `int` → `Integer` | オートボクシング |
| `int score = scores.get(0);` | `Integer` → `int` | アンボクシング |

<br>

`add()`で整数の`85`を渡すときには、`Integer`への変換が自動的に行われます。

一方、`get()`で取得した`Integer`を`int`型の変数に代入するときには、整数値が自動的に取り出されます。

この仕組みによって、ラッパークラスを使用していても、普段の整数と同じような感覚で追加や取得ができます。

<br><br>

## 練習問題

模擬試験の得点を管理するプログラムを作成してみましょう。

これまでの試験結果は次のとおりです。

| 受験回数 | 得点 |
| --- | --- |
| 1回目 | 78点 |
| 2回目 | 92点 |
| 3回目 | 85点 |

これらの得点を受験した順番に`ArrayList`へ追加し、受験回数、最新の得点、前回からの得点の変化を表示してください。

<br>

**条件**

- `ArrayList<Integer>`を使用する
- `add()`を使用して得点を追加する
- `size()`を使用して受験回数を取得する
- `get()`を使用して最新と前回の得点を取得する
- 得点の変化は「最新の得点 - 前回の得点」で計算する
- 受験記録は必ず2件以上あるものとする
- 4回目以降の得点を追加しても、取得するインデックスを手動で変更する必要がないようにする

<br>

### 期待する実行結果

```text
受験回数=3回
最新の得点=85点
前回との差=-7点
```

**ヒント**

最後の要素のインデックスは`size() - 1`で求められます。

それでは、最後から2番目の要素のインデックスは、どのように求められるでしょうか。

<br>

### 解答例

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> scores = new ArrayList<>();

        scores.add(78);
        scores.add(92);
        scores.add(85);

        int count = scores.size();
        int latest = scores.get(count - 1);
        int previous = scores.get(count - 2);

        System.out.println("受験回数=" + count + "回");
        System.out.println("最新の得点=" + latest + "点");
        System.out.println("前回との差=" + (latest - previous) + "点");
    }
}
```

<br>

### 解答の解説

まず、`size()`を使用して受験回数を取得します。

```java
int count = scores.size();
```

現在、3件の得点が登録されているため、`count`には`3`が保存されます。

<br>

続いて、最新の得点と前回の得点を取得します。

```java
int latest = scores.get(count - 1);
int previous = scores.get(count - 2);
```

それぞれの計算結果は次のとおりです。

| 取得する得点 | インデックスの計算 | 取得結果 |
| --- | --- | --- |
| 最新 | `3 - 1 = 2` | 85点 |
| 前回 | `3 - 2 = 1` | 92点 |

最新の得点から前回の得点を引くと、`85 - 92`で`-7`になります。

つまり、前回より7点下がったことがわかります。

<br>

### 4回目の得点を追加した場合

解答例の`scores.add(85);`の直後に、次の1行を追加してみましょう。

```java
scores.add(95);
```

**変更後の実行結果**

```text
受験回数=4回
最新の得点=95点
前回との差=10点
```

要素数が4に増えたことで、最新の得点と前回の得点を取得するインデックスも変化します。

| 取得する得点 | インデックスの計算 | 取得結果 |
| --- | --- | --- |
| 最新 | `4 - 1 = 3` | 95点 |
| 前回 | `4 - 2 = 2` | 85点 |

このように、`size()`を使ってインデックスを計算することで、データの個数が変化しても対応できるプログラムを作成できます。

<br><br>

## まとめ

- `ArrayList`は、要素を順番に管理し、後から追加や削除ができるクラスです。
- `ArrayList<String> songs = new ArrayList<>();`のように、ジェネリクスで要素の型を指定します。
- `add()`で要素を追加し、`get()`で要素を取得し、`size()`で現在の要素数を取得できます。
- インデックスは0から始まるため、要素が1つ以上ある場合、最後のインデックスは`size() - 1`になります。
- プリミティブ型は型引数に直接指定できないため、整数の場合は`Integer`などのラッパークラスを使用します。

<br><br>

## 参考資料

- [Java SE 17 API - ArrayListクラス（add・get・size）](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/ArrayList.html)
- [Java SE 17 言語仕様 - Chapter 10. Arrays（配列）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-10.html)
- [Java SE 17 言語仕様 - 7.5.1. Single-Type-Import Declarations（単一型のインポート宣言）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-7.html#jls-7.5.1)
- [Java SE 17 言語仕様 - 4.5.1. Type Arguments of Parameterized Types（型引数）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-4.html#jls-4.5.1)
- [Java SE 17 言語仕様 - 15.9. Class Instance Creation Expressions（インスタンス生成とダイヤモンド演算子）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.9)
- [Java SE 17 言語仕様 - 5.1.7. Boxing Conversion（ボクシング変換）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-5.html#jls-5.1.7)
- [Java SE 17 言語仕様 - 5.1.8. Unboxing Conversion（アンボクシング変換）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-5.html#jls-5.1.8)
