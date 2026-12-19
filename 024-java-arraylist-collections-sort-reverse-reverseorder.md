## はじめに

試験の得点を高い順に表示したり、商品の価格を安い順に表示したりするなど、プログラムではデータを特定の順序に並び替えたい場面があります。

このように、データを一定の規則に従って並び替えることを**ソート（sort）**といいます。

Javaでは、`ArrayList`に格納されている要素を、標準ライブラリに用意されているメソッドを使用して並び替えることができます。

この記事ではJava 17を基準に、数値や文字列の並び替え方法、昇順と降順の違い、要素の順序を反転する方法について解説します。

また、元のリストの順番を保持したまま並び替える方法についても紹介します。

<br><br>

## 昇順と降順とは？

データを並び替える際によく使用されるのが、**昇順（しょうじゅん）**と**降順（こうじゅん）**です。

| 種類 | 意味 | 数値の例 |
| --- | --- | --- |
| 昇順（Ascending） | 小さいものから大きいものへ並べる | 1、2、3、4、5 |
| 降順（Descending） | 大きいものから小さいものへ並べる | 5、4、3、2、1 |

例えば、次のような試験の得点があるとします。

```text
[80, 95, 70, 90]
```

これらの得点を昇順と降順に並び替えると、次のようになります。

| 並び順 | リストの内容 |
| --- | --- |
| 元の順番 | `[80, 95, 70, 90]` |
| 昇順 | `[70, 80, 90, 95]` |
| 降順 | `[95, 90, 80, 70]` |

商品の価格を安い順に表示したい場合は昇順、試験の得点を高い順に表示したい場合は降順が適しています。

<br><br>

## Collectionsクラスとは？

Javaには、リストなどのコレクションを操作するための便利なメソッドをまとめた`Collections`クラスが用意されています。

`Collections`クラスには、要素の並び替えや検索、順序の反転などを行うメソッドがあります。

今回は、次の3つのメソッドを使用します。

| メソッド | 役割 |
| --- | --- |
| `Collections.sort()` | リストの要素を並び替える |
| `Collections.reverseOrder()` | 自然順序とは逆の比較規則を取得する |
| `Collections.reverse()` | リストの現在の順序を反転する |

<br>

### import文を記述する

`ArrayList`と`Collections`は、どちらも`java.util`パッケージに含まれています。

クラス名を短く記述できるように、次の2つの`import`文を記述しておきます。

```java
import java.util.ArrayList;
import java.util.Collections;
```

<br>

### Collectionsクラスのメソッドの呼び出し方

`ArrayList`では、次のようにインスタンスを生成してメソッドを呼び出します。

```java
ArrayList<Integer> scores = new ArrayList<>();

scores.add(80);
```

一方、今回使用する`Collections`クラスのメソッドは、クラス名を指定して呼び出します。

```java
Collections.sort(scores);
```

これは、`sort()`などが`static`メソッド（クラスメソッド）として定義されているためです。

`static`メソッドは、クラスのインスタンスを生成せずに、クラス名から呼び出すことができます。

<br><br>

## Collections.sort()で昇順に並び替える

`ArrayList`の要素を昇順に並び替える場合は、`Collections.sort()`を使用します。

基本的な書き方は次のとおりです。

```text
Collections.sort(並び替えるリスト);
```

試験の得点を管理する`ArrayList`を使用して確認してみましょう。

以下は`main`メソッド内の抜粋です。

```java
ArrayList<Integer> scores = new ArrayList<>();

scores.add(80);
scores.add(95);
scores.add(70);
scores.add(90);

Collections.sort(scores);

System.out.println(scores);
```

**実行結果**

```text
[70, 80, 90, 95]
```

数値が小さい順に並び替えられました。

<br>

### 並び替えによるインデックスの変化

並び替え前と並び替え後の状態を比較してみましょう。

| インデックス | 並び替え前 | 並び替え後 |
| --- | --- | --- |
| 0 | 80 | 70 |
| 1 | 95 | 80 |
| 2 | 70 | 90 |
| 3 | 90 | 95 |

要素数は4のままですが、それぞれの要素が格納されている位置が変化しています。

昇順に並び替えた後は、先頭に最小値、末尾に最大値が配置されます。

そのため、今回のように要素が1つ以上存在する場合は、次のように最小値と最大値を取得できます。

```java
int min = scores.get(0);
int max = scores.get(scores.size() - 1);
```

<br><br>

## Collections.reverseOrder()で降順に並び替える

数値を大きい順に並び替えたい場合は、`Collections.sort()`と`Collections.reverseOrder()`を組み合わせて使用します。

基本的な書き方は次のとおりです。

```text
Collections.sort(並び替えるリスト, Collections.reverseOrder());
```

先ほどの得点を降順に並び替えてみましょう。

```java
Collections.sort(scores, Collections.reverseOrder());

System.out.println(scores);
```

**実行結果**

```text
[95, 90, 80, 70]
```

今度は、得点の高い順に並び替えられました。

<br>

### Collections.reverseOrder()は何をしているのか？

`Collections.sort()`は、並び替えるリストに加えて、要素をどのような順序で比較するかを指定できます。

```java
Collections.sort(scores, Collections.reverseOrder());
```

それぞれの引数には、次のような役割があります。

| 引数 | 指定する内容 |
| --- | --- |
| 第1引数 `scores` | 並び替えるリスト |
| 第2引数 `Collections.reverseOrder()` | 自然順序とは逆の比較規則 |

Javaでは、このような比較規則を表すために`Comparator`（コンパレータ）というインターフェースが用意されています。

インターフェースとは、クラスが実装する処理の決まりなどを定義する仕組みです。

<br>

`Collections.reverseOrder()`は、自然順序とは逆の順序で要素を比較する`Comparator`を返します。

**自然順序（natural ordering）**とは、それぞれのクラスに定義されている標準的な並び順のことです。

例えば、`Integer`の自然順序は数値の小さい順です。

その逆の比較規則を指定することで、数値の大きい順に並び替えることができます。

<br>

なお、`Collections.reverseOrder()`を呼び出しただけでは、リストの内容は変更されません。

実際に並び替えを行うのは、その比較規則を受け取った`sort()`メソッドです。

<br><br>

## サンプルコードで昇順と降順を比較する

ここまでの内容を組み合わせて、元の順番、昇順、降順の違いを確認してみましょう。

**ファイル名**　`Main.java`

```java
import java.util.ArrayList;
import java.util.Collections;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> scores = new ArrayList<>();

        scores.add(80);
        scores.add(95);
        scores.add(70);
        scores.add(90);

        System.out.println("元の順番=" + scores);

        Collections.sort(scores);
        System.out.println("昇順=" + scores);

        Collections.sort(scores, Collections.reverseOrder());
        System.out.println("降順=" + scores);
    }
}
```

<br>

### 実行結果

```text
元の順番=[80, 95, 70, 90]
昇順=[70, 80, 90, 95]
降順=[95, 90, 80, 70]
```

同じ変数`scores`を使用していますが、`sort()`を実行するたびにリスト内の要素の順番が変化しています。

<br><br>

## 文字列を並び替える

`Collections.sort()`は、数値だけでなく文字列の並び替えにも使用できます。

例えば、曲名を管理する`ArrayList<String>`を考えてみましょう。

```java
ArrayList<String> titles = new ArrayList<>();

titles.add("曲2");
titles.add("曲10");
titles.add("曲1");

Collections.sort(titles);

System.out.println(titles);
```

**実行結果**

```text
[曲1, 曲10, 曲2]
```

「曲1」「曲2」「曲10」という順番になると思った方もいるかもしれません。

なぜ「曲10」が「曲2」よりも先に並ぶのでしょうか。

<br>

### 文字列の自然順序とは？

`String`クラスでは、文字列の自然順序として**辞書式順序（lexicographical order）**が定義されています。

基本的には、文字列の先頭から順番に文字を比較し、最初に異なる位置の文字の値によって順序を決定します。

Javaの`String`では、UTF-16のコード単位の値をもとに比較が行われます。

<br>

「曲10」と「曲2」を比較してみましょう。

| 比較する位置 | 曲10 | 曲2 | 比較結果 |
| --- | --- | --- | --- |
| 1文字目 | 曲 | 曲 | 同じ |
| 2文字目 | 1 | 2 | `1`のほうが小さい |

2文字目の比較で順序が決まるため、「曲10」が「曲2」よりも先に並びます。

文字列の中に数字が含まれていても、その部分を自動的に整数の`10`や`2`として比較するわけではありません。

<br>

また、「曲1」と「曲10」のように、短い文字列の全体がもう一方の先頭部分と一致する場合は、短い文字列が先に並びます。

そのため、今回の結果は次のようになります。

```text
[曲1, 曲10, 曲2]
```

なお、日本語の文字列についても、読み仮名を考慮した五十音順になるとは限りません。

<br>

### 文字列を逆の順序に並び替える

文字列の場合も、`Collections.reverseOrder()`を使用できます。

```java
Collections.sort(titles, Collections.reverseOrder());

System.out.println(titles);
```

**実行結果**

```text
[曲2, 曲10, 曲1]
```

文字列の自然順序とは逆の順番に並び替えられています。

<br><br>

## Collections.reverse()で要素の順序を反転する

`Collections`クラスには、`reverseOrder()`とよく似た名前の`reverse()`というメソッドも用意されています。

`Collections.reverse()`は、リストに格納されている要素の現在の順序を反転するメソッドです。

基本的な書き方は次のとおりです。

```text
Collections.reverse(反転するリスト);
```

次のコードは、並び替えを行っていない状態から実行する例です。

```java
ArrayList<Integer> scores = new ArrayList<>();

scores.add(80);
scores.add(95);
scores.add(70);
scores.add(90);

Collections.reverse(scores);

System.out.println(scores);
```

**実行結果**

```text
[90, 70, 95, 80]
```

数値の大小に関係なく、要素の順番が逆になっています。

<br>

### 反転によるインデックスの変化

| インデックス | 反転前 | 反転後 |
| --- | --- | --- |
| 0 | 80 | 90 |
| 1 | 95 | 70 |
| 2 | 70 | 95 |
| 3 | 90 | 80 |

先頭の要素が末尾に、末尾の要素が先頭に移動します。

同様に、2番目の要素と後ろから2番目の要素も入れ替わります。

<br><br>

## reverse()とreverseOrder()の違い

名前が似ているため混同しやすいメソッドですが、それぞれの役割は異なります。

同じ初期状態のリストを使用して比較してみましょう。

**元のリスト**

```text
[80, 95, 70, 90]
```

<br>

### ① reverse()で反転した場合

```java
Collections.reverse(scores);
```

**処理後のリスト**

```text
[90, 70, 95, 80]
```

現在の順序をそのまま逆にします。

<br>

### ② reverseOrder()を使って降順にした場合

```java
Collections.sort(scores, Collections.reverseOrder());
```

**処理後のリスト**

```text
[95, 90, 80, 70]
```

数値の大小を比較し、大きい順に並び替えます。

<br>

### 2つの処理を比較する

| 比較項目 | `reverse()` | `sort()`と`reverseOrder()` |
| --- | --- | --- |
| 処理内容 | 現在の順序を反転する | 逆の自然順序で並び替える |
| 数値の大小の比較 | 行わない | 行う |
| 処理結果 | `[90, 70, 95, 80]` | `[95, 90, 80, 70]` |

<br>

ただし、すでに数値が昇順に並んでいる場合は、反転することでも降順になります。

```java
Collections.sort(scores);
Collections.reverse(scores);

System.out.println(scores);
```

**実行結果**

```text
[95, 90, 80, 70]
```

これは、昇順に並び替えてから反転しているためです。

最初から数値を降順に並び替えることが目的であれば、`Collections.reverseOrder()`を`sort()`に渡す方法がわかりやすいでしょう。

一方、追加した順番で管理している履歴を新しい順に表示したい場合などには、`Collections.reverse()`が便利です。

<br><br>

## ArrayListのsort()メソッドとの違い

ここまでは、`Collections`クラスの`sort()`メソッドを使用してきました。

Java 8以降では、`List`インターフェースに用意されている`sort()`メソッドを、`ArrayList`のインスタンスから直接呼び出すこともできます。

<br>

### ① 昇順に並び替える場合

```java
scores.sort(null);
```

`sort()`の引数に`null`を指定すると、要素の自然順序に従って並び替えられます。

`Integer`の場合は、数値の小さい順になります。

なお、ここでの`null`は比較規則を明示的に指定しないという意味であり、リストに`null`を追加する操作ではありません。

<br>

### ② 降順に並び替える場合

```java
scores.sort(Collections.reverseOrder());
```

`Collections.reverseOrder()`を引数に指定することで、数値を大きい順に並び替えられます。

<br>

### 書き方の比較

| 並び順 | Collectionsクラスを使用 | リストから直接呼び出す |
| --- | --- | --- |
| 昇順 | `Collections.sort(scores);` | `scores.sort(null);` |
| 降順 | `Collections.sort(scores, Collections.reverseOrder());` | `scores.sort(Collections.reverseOrder());` |

今回の例では、どちらの書き方でも同じ結果になります。

Java 17の`Collections.sort()`は、内部で対象のリストの`sort()`メソッドに処理を委ねています。

<br>

### 引数の省略に注意する

次のコードはコンパイルエラーになる例です。

```java
scores.sort();
```

リストから直接呼び出す`sort()`メソッドには、比較規則を指定するための引数が1つ必要です。

自然順序で並び替えたい場合は、次のように`null`を指定します。

```java
scores.sort(null);
```

<br><br>

## 並び替えを行うと元のリストが変更される

`Collections.sort()`や`Collections.reverse()`を使用するときに注意したいのが、元のリストの内容が変更されるという点です。

例えば、次の処理を実行します。

```java
Collections.sort(scores);
```

この処理では、`scores`が参照しているリスト自体の要素の順番が変更されます。

新しいリストが戻り値として返されるわけではありません。

<br>

そのため、次のように記述するとコンパイルエラーになります。

```java
ArrayList<Integer> sorted = Collections.sort(scores);
```

`Collections.sort()`の戻り値の型は`void`であり、変数に代入できる値を返さないためです。

リストから直接呼び出す`sort()`や、`Collections.reverse()`についても同様です。

<br>

### 元のリストを残すにはどうすればよいのか？

例えば、試験の得点を受験した順番で管理しているとします。

得点の高い順に並び替えた後も、元の受験順を残しておきたい場合があります。

このような場合は、元のリストをもとに新しい`ArrayList`を生成し、そのリストを並び替えます。

```java
ArrayList<Integer> ranking = new ArrayList<>(scores);

ranking.sort(Collections.reverseOrder());

System.out.println(scores);
System.out.println(ranking);
```

**実行結果**

```text
[80, 95, 70, 90]
[95, 90, 80, 70]
```

<br>

次の部分に注目してみましょう。

```java
ArrayList<Integer> ranking = new ArrayList<>(scores);
```

`ArrayList`のコンストラクタに既存のリストを渡すことで、その要素を同じ順番で持つ新しいリストを生成できます。

`scores`と`ranking`は別々のリストを参照しているため、`ranking`を並び替えても、`scores`の順番は変化しません。

なお、この方法ではリスト自体は新しく生成されますが、格納されている個々のオブジェクトまで複製されるわけではありません。

<br>

### 変数をそのまま代入した場合

次のように記述した場合はどうなるでしょうか。

元の受験順のリストから処理を始めるものとします。

```java
ArrayList<Integer> ranking = scores;

ranking.sort(Collections.reverseOrder());

System.out.println(scores);
System.out.println(ranking);
```

**実行結果**

```text
[95, 90, 80, 70]
[95, 90, 80, 70]
```

元のリストまで並び替えられています。

これは、参照型の変数同士で代入を行うと、参照がコピーされるためです。

`scores`と`ranking`は同じインスタンスを参照しているため、どちらから操作しても同じリストが変更されます。

<br>

| 書き方 | 参照先 | 元の順番 |
| --- | --- | --- |
| `ranking = scores;` | 同じリスト | 変更される |
| `ranking = new ArrayList<>(scores);` | 別のリスト | 保持される |

以前学習したインスタンス化と参照の仕組みは、`ArrayList`を扱う場面でも重要になります。

<br><br>

## 練習問題

陸上競技の練習で計測したタイムを管理するプログラムを作成してみましょう。

これまでの計測結果は次のとおりです。

| 計測回数 | タイム |
| --- | --- |
| 1回目 | 68秒 |
| 2回目 | 62秒 |
| 3回目 | 71秒 |
| 4回目 | 65秒 |

これらのタイムを`ArrayList`に登録し、記録した順番、新しい順番、タイムが速い順番の3通りで表示してください。

さらに、最も速かったタイムも表示してください。

<br>

**条件**

- `ArrayList<Integer>`を使用する
- 元の計測順を変更しない
- 新しい順のリストと速い順のリストをそれぞれ作成する
- `Collections.reverse()`と`sort()`を使用する
- 最速タイムは並び替えたリストから`get()`を使用して取得する
- 計測記録は1件以上存在するものとする
- 新しい記録を追加しても正しく動作するようにする

<br>

### 期待する実行結果

```text
記録順=[68, 62, 71, 65]
新しい順=[65, 71, 62, 68]
速い順=[62, 65, 68, 71]
最速=62秒
```

**ヒント**

新しい順に表示する場合と、タイムが速い順に表示する場合では、並び替えの基準が異なります。

また、タイムは数値が小さいほど速いことにも注意しましょう。

<br>

### 解答例

```java
import java.util.ArrayList;
import java.util.Collections;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> times = new ArrayList<>();

        times.add(68);
        times.add(62);
        times.add(71);
        times.add(65);

        ArrayList<Integer> recent = new ArrayList<>(times);
        Collections.reverse(recent);

        ArrayList<Integer> ranking = new ArrayList<>(times);
        ranking.sort(null);

        System.out.println("記録順=" + times);
        System.out.println("新しい順=" + recent);
        System.out.println("速い順=" + ranking);
        System.out.println("最速=" + ranking.get(0) + "秒");
    }
}
```

<br>

### 解答の解説

#### ① 新しい順のリストを作成する

```java
ArrayList<Integer> recent = new ArrayList<>(times);
Collections.reverse(recent);
```

元の記録をもとに、新しいリスト`recent`を生成します。

今回は古い記録から順番に要素を追加しているため、現在の順序を反転することで、新しい記録から順に並べられます。

**処理後のリスト**

```text
[65, 71, 62, 68]
```

タイムの大小を比較する必要はないため、`Collections.reverse()`を使用しています。

<br>

#### ② タイムが速い順のリストを作成する

```java
ArrayList<Integer> ranking = new ArrayList<>(times);
ranking.sort(null);
```

タイムは数値が小さいほど速いため、昇順に並び替えます。

**処理後のリスト**

```text
[62, 65, 68, 71]
```

得点のランキングでは数値が大きいほど上位になりますが、タイムのランキングでは数値が小さいほど上位になります。

何を基準に順位を決めるのかによって、昇順と降順を使い分けることが大切です。

<br>

#### ③ 最速タイムを取得する

```java
System.out.println("最速=" + ranking.get(0) + "秒");
```

すでにタイムが速い順に並び替えられているため、インデックス`0`には最速タイムが格納されています。

今回の場合は、`62`が取得できます。

<br>

### 5回目の記録を追加した場合

解答例の`times.add(65);`の直後に、次の1行を追加してみましょう。

```java
times.add(59);
```

**変更後の実行結果**

```text
記録順=[68, 62, 71, 65, 59]
新しい順=[59, 65, 71, 62, 68]
速い順=[59, 62, 65, 68, 71]
最速=59秒
```

新しい記録を追加しても、元の計測順を保持しながら、それぞれの目的に合った順番で表示できています。

<br><br>

## まとめ

- `Collections.sort()`を使用すると、要素を自然順序に従って並び替えられます。
- `Collections.reverseOrder()`を比較規則として指定すると、数値を降順に並び替えられます。
- 文字列は辞書式順序で比較されるため、文字列に含まれる数字が数値の大小順に並ぶとは限りません。
- `Collections.reverse()`は、現在の要素の順序を反転します。降順ソートとは処理内容が異なります。
- `sort()`や`reverse()`は対象のリスト自体を変更するため、元の順番を残したい場合は、新しいリストを生成してから操作します。

<br><br>

## 参考資料

- [Java SE 17 API - Collectionsクラス（sort・reverse・reverseOrder）](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collections.html)
- [Java SE 17 API - Listインターフェース（sort）](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#sort(java.util.Comparator))
- [Java SE 17 API - ArrayListクラス（コンストラクタ）](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/ArrayList.html)
- [Java SE 17 API - Stringクラス（compareTo）](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html#compareTo(java.lang.String))
- [Java SE 17 API - Integerクラス（compareTo）](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Integer.html#compareTo(java.lang.Integer))
