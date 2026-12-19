## はじめに

音楽アプリでプレイリストを管理していると、次のようなことを確認したい場面があります。

- 聴きたい曲がすでに登録されているか
- 探している曲が何曲目に登録されているか
- 同じ曲が複数登録されている場合、最後に登場するのは何曲目か
- プレイリストが空になっているか

Javaの`ArrayList`には、こうした情報を取得するためのメソッドが用意されています。

この記事ではJava 17を基準に、`indexOf()`、`contains()`、`lastIndexOf()`、`isEmpty()`の使い方と、検索対象が存在しない場合の動作について解説します。

<br><br>

## 今回使用するメソッド

今回は、次の4つのメソッドを使用します。

| メソッド | 処理内容 | 戻り値の型 |
| --- | --- | --- |
| `indexOf()` | 最初に一致する要素のインデックスを取得する | `int` |
| `contains()` | 指定した要素が存在するか確認する | `boolean` |
| `lastIndexOf()` | 最後に一致する要素のインデックスを取得する | `int` |
| `isEmpty()` | リストが空かどうかを確認する | `boolean` |

メソッドの処理結果として呼び出し元に返される値を**戻り値**といいます。

`int`型は整数を、`boolean`型は`true`（真）または`false`（偽）を扱うデータ型です。

<br>

以降では、次のプレイリストを例に、それぞれのメソッドの使い方を確認していきます。

```java
ArrayList<String> songs = new ArrayList<>();

songs.add("朝の海");
songs.add("帰り道");
songs.add("朝の海");
songs.add("星空");
```

| 順番 | インデックス | 曲名 |
| --- | --- | --- |
| 1曲目 | 0 | 朝の海 |
| 2曲目 | 1 | 帰り道 |
| 3曲目 | 2 | 朝の海 |
| 4曲目 | 3 | 星空 |

今回は、同じ要素が複数存在する場合の動作を確認するために、「朝の海」を2回登録しています。

なお、説明用のコードは`main`メソッド内の抜粋です。`import java.util.ArrayList;`は記述済みとして、後ほどプログラム全体も紹介します。

<br><br>

## indexOf()で要素のインデックスを取得する

指定した要素がリストのどの位置にあるのかを調べたい場合は、`indexOf()`メソッドを使用します。

基本的な書き方は次のとおりです。

```text
変数名.indexOf(検索する要素);
```

例えば、「帰り道」が登録されている位置を調べてみましょう。

```java
int index = songs.indexOf("帰り道");

System.out.println(index);
```

**実行結果**

```text
1
```

「帰り道」は2曲目に登録されています。

インデックスは0から始まるため、戻り値は`1`になります。

<br>

### 同じ要素が複数存在する場合

それでは、2回登録されている「朝の海」を検索すると、どのような結果になるでしょうか。

```java
System.out.println(songs.indexOf("朝の海"));
```

**実行結果**

```text
0
```

「朝の海」はインデックス`0`と`2`の両方に存在しています。

`indexOf()`は、指定した要素と一致するものが複数存在する場合、**最初に一致する要素のインデックス**を返します。

そのため、今回の結果は`0`になります。

<br>

### 検索した要素が存在しない場合

登録されていない「春の風」を検索してみましょう。

```java
System.out.println(songs.indexOf("春の風"));
```

**実行結果**

```text
-1
```

`indexOf()`は、指定した要素が見つからなかった場合に`-1`を返します。

インデックスは0から始まるため、`-1`は通常の要素の位置として使用されません。

この性質を利用して、検索対象が存在しないことを表しています。

<br>

| 検索する要素 | 戻り値 | 理由 |
| --- | --- | --- |
| `"朝の海"` | `0` | 最初の要素に存在する |
| `"帰り道"` | `1` | 2番目の要素に存在する |
| `"星空"` | `3` | 4番目の要素に存在する |
| `"春の風"` | `-1` | リストに存在しない |

`0`は先頭の要素を表す有効なインデックスです。

**要素が存在しない場合に返されるのは、`0`ではなく`-1`**であることを覚えておきましょう。

<br><br>

## contains()で要素が存在するか確認する

要素がどの位置にあるかまでは必要なく、リストに含まれているかどうかだけを確認したい場合は、`contains()`メソッドを使用します。

基本的な書き方は次のとおりです。

```text
変数名.contains(検索する要素);
```

登録されている「朝の海」と、登録されていない「春の風」を検索してみましょう。

```java
System.out.println(songs.contains("朝の海"));
System.out.println(songs.contains("春の風"));
```

**実行結果**

```text
true
false
```

`contains()`は、検索結果を`boolean`型の値として返します。

| 戻り値 | 意味 |
| --- | --- |
| `true` | 指定した要素が1つ以上存在する |
| `false` | 指定した要素が存在しない |

<br>

### 同じ要素が複数存在する場合

今回のプレイリストには、「朝の海」が2回登録されています。

しかし、`contains()`の戻り値は`true`です。

1つだけ存在する場合も、複数存在する場合も、戻り値は同じになります。

`contains()`は要素の存在を確認するメソッドであり、登録されている個数を取得するメソッドではないためです。

<br><br>

## indexOf()とcontains()の違い

`indexOf()`と`contains()`は、どちらも指定した要素を検索するメソッドです。

ただし、取得できる情報が異なります。

| 比較項目 | `indexOf()` | `contains()` |
| --- | --- | --- |
| 取得する情報 | 最初に一致する位置 | 要素の有無 |
| 戻り値の型 | `int` | `boolean` |
| 存在する場合 | `0`以上のインデックス | `true` |
| 存在しない場合 | `-1` | `false` |

<br>

例えば、「星空」を検索する場合は次のようになります。

```java
System.out.println(songs.indexOf("星空"));
System.out.println(songs.contains("星空"));
```

**実行結果**

```text
3
true
```

「星空」が何曲目にあるかを調べたい場合は`indexOf()`、すでに登録されているかを確認したい場合は`contains()`が適しています。

<br>

なお、`indexOf()`を使用して存在を確認することもできます。

```java
boolean exists = songs.indexOf("星空") != -1;
```

`!=`は、左右の値が等しくない場合に`true`を返す比較演算子です。

今回の場合、`indexOf("星空")`の結果は`3`なので、`3 != -1`の結果は`true`になります。

存在確認だけが目的であれば、次のように書くほうが処理の意図を読み取りやすくなります。

```java
boolean exists = songs.contains("星空");
```

<br><br>

## lastIndexOf()で最後に一致する要素を検索する

同じ要素が複数存在するときに、最後に登録されている位置を調べたい場合は、`lastIndexOf()`メソッドを使用します。

基本的な書き方は次のとおりです。

```text
変数名.lastIndexOf(検索する要素);
```

「朝の海」を検索してみましょう。

```java
System.out.println(songs.indexOf("朝の海"));
System.out.println(songs.lastIndexOf("朝の海"));
```

**実行結果**

```text
0
2
```

<br>

プレイリストの内容をもう一度確認してみます。

| インデックス | 曲名 | 検索結果 |
| --- | --- | --- |
| 0 | 朝の海 | `indexOf()`が返す位置 |
| 1 | 帰り道 | |
| 2 | 朝の海 | `lastIndexOf()`が返す位置 |
| 3 | 星空 | |

`indexOf()`は最初に一致する要素のインデックスを返すため、結果は`0`です。

一方、`lastIndexOf()`は最後に一致する要素のインデックスを返すため、結果は`2`になります。

<br>

### 要素が1つだけ存在する場合

「帰り道」は、リストに1回だけ登録されています。

```java
System.out.println(songs.indexOf("帰り道"));
System.out.println(songs.lastIndexOf("帰り道"));
```

**実行結果**

```text
1
1
```

最初に一致する位置と最後に一致する位置が同じなので、どちらも`1`を返します。

<br>

### 要素が存在しない場合

登録されていない「春の風」を検索します。

```java
System.out.println(songs.indexOf("春の風"));
System.out.println(songs.lastIndexOf("春の風"));
```

**実行結果**

```text
-1
-1
```

`lastIndexOf()`も`indexOf()`と同様に、検索対象が存在しない場合は`-1`を返します。

<br>

### 2つのメソッドを組み合わせて重複を確認する

`indexOf()`と`lastIndexOf()`の戻り値を比較すると、ある要素が複数存在するかどうかを判断できます。

| 登録状況 | `indexOf()` | `lastIndexOf()` |
| --- | --- | --- |
| 存在しない | `-1` | `-1` |
| 1つだけ存在する | 0以上 | 左と同じ値 |
| 複数存在する | 最初の位置 | 最初の位置より大きい値 |

例えば、「朝の海」の検索結果は`0`と`2`なので、複数存在することがわかります。

ただし、2つの戻り値が同じだからといって、必ずしも要素が1つだけ存在するとは限りません。

**検索対象が存在しない場合も、両方の戻り値が`-1`になる**ためです。

また、最初と最後の位置だけでは、正確な出現回数までは求められません。

<br><br>

## isEmpty()でリストが空かどうかを確認する

リストに要素が1つも登録されていない状態を、**空のリスト**といいます。

リストが空かどうかを確認する場合は、`isEmpty()`メソッドを使用します。

```java
System.out.println(songs.isEmpty());
```

**実行結果**

```text
false
```

現在のプレイリストには4曲が登録されているため、`false`が返されます。

<br>

次に、`clear()`ですべての要素を削除してから確認してみましょう。

```java
songs.clear();

System.out.println(songs.isEmpty());
```

**実行結果**

```text
true
```

すべての要素が削除され、リストが空になったため、`true`が返されます。

<br>

### size()との関係

`size()`を使用することでも、リストが空かどうかを確認できます。

```java
songs.size() == 0
```

`==`は、ここでは左右の整数値が等しいかどうかを判定する比較演算子です。

次の2つの式は、同じ判定結果になります。

| 要素数 | `songs.size() == 0` | `songs.isEmpty()` |
| --- | --- | --- |
| 0 | `true` | `true` |
| 1 | `false` | `false` |
| 4 | `false` | `false` |

リストが空かどうかを確認する目的であれば、`isEmpty()`を使用すると、コードを読んだときに処理の意図が伝わりやすくなります。

<br>

### contains()とisEmpty()の違い

この2つのメソッドは、どちらも`boolean`型の値を返しますが、確認する対象が異なります。

| メソッド | 確認する内容 |
| --- | --- |
| `contains("春の風")` | 「春の風」が存在するか |
| `isEmpty()` | 要素が1つも存在しないか |

例えば、最初の4曲が登録された状態では、「春の風」は存在しませんが、ほかの曲は登録されています。

そのため、`contains("春の風")`と`isEmpty()`は、どちらも`false`になります。

特定の要素が存在しないことと、リスト全体が空であることは区別しましょう。

<br><br>

## サンプルコードで検索結果を確認する

ここまで紹介した4つのメソッドを組み合わせて、実際の検索結果を確認してみましょう。

**ファイル名**　`Main.java`

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> songs = new ArrayList<>();

        songs.add("朝の海");
        songs.add("帰り道");
        songs.add("朝の海");
        songs.add("星空");

        System.out.println(songs.indexOf("朝の海"));
        System.out.println(songs.lastIndexOf("朝の海"));
        System.out.println(songs.contains("朝の海"));
        System.out.println(songs.indexOf("春の風"));
        System.out.println(songs.contains("春の風"));
        System.out.println(songs.isEmpty());
    }
}
```

<br>

### 実行結果

```text
0
2
true
-1
false
false
```

<br>

### 検索結果の一覧

それぞれの曲名を検索した場合の結果を整理すると、次のようになります。

| 検索対象 | `indexOf()` | `lastIndexOf()` | `contains()` |
| --- | --- | --- | --- |
| 朝の海 | 0 | 2 | `true` |
| 帰り道 | 1 | 1 | `true` |
| 星空 | 3 | 3 | `true` |
| 春の風 | -1 | -1 | `false` |

これらの検索メソッドを使用しても、リストに登録されている要素や要素数は変化しません。

<br><br>

## 検索結果をそのままget()に渡すときの注意点

`indexOf()`で取得したインデックスは、`get()`や`set()`などのメソッドに使用できます。

ただし、検索対象が存在しない場合には注意が必要です。

次のコードは、実行時に例外が発生する例です。

```java
int index = songs.indexOf("春の風");

System.out.println(songs.get(index));
```

「春の風」は登録されていないため、`indexOf()`は`-1`を返します。

その結果、`get(-1)`を実行しようとします。

`-1`は有効なインデックスではないため、実行時に`IndexOutOfBoundsException`という例外が発生します。

<br>

### 検索結果を確認してから処理する

このような問題を防ぐために、`if`文を使用して検索結果を確認する方法があります。

`if`文は、指定した条件が成り立つかどうかによって、実行する処理を切り替える仕組みです。

```java
int index = songs.indexOf("春の風");

if (index != -1) {
    System.out.println((index + 1) + "曲目です");
} else {
    System.out.println("見つかりません");
}
```

**実行結果**

```text
見つかりません
```

`index != -1`は、インデックスが`-1`ではないかを確認しています。

要素が見つかった場合だけ、その位置を使用して処理を行います。

<br>

また、検索対象を「朝の海」に変更すると、次のように表示されます。

```text
1曲目です
```

インデックスは0から始まりますが、人が数える順番は通常1から始まるため、表示するときに`1`を加えています。

<br><br>

## 要素が一致するかどうかはどのように判定される？

ここまで、文字列を指定して要素を検索してきました。

それでは、`ArrayList`はどのようにして、検索対象とリスト内の要素が一致するかを判断しているのでしょうか。

`indexOf()`、`lastIndexOf()`、`contains()`では、基本的に`equals()`メソッドによる等価性の判定が使用されます。

厳密には、`null`も考慮した`Objects.equals()`と同じ基準で比較されます。

<br>

### ==とequals()の違い

`String`型の変数同士を比較する場合、`==`と`equals()`には次のような違いがあります。

| 比較方法 | 確認する内容 |
| --- | --- |
| `==` | 同じオブジェクトを参照しているか、または両方が`null`か |
| `equals()` | 文字列の内容が等しいか |

次のコードでは、比較の違いを確認するために、意図的に`new String()`を使用して別のインスタンスを生成しています。

```java
String target = new String("朝の海");

System.out.println(songs.get(0) == target);
System.out.println(songs.get(0).equals(target));
System.out.println(songs.contains(target));
```

**実行結果**

```text
false
true
true
```

<br>

`songs.get(0)`と`target`は、異なる`String`インスタンスを参照しています。

そのため、`==`による比較結果は`false`になります。

しかし、どちらも文字列の内容は「朝の海」なので、`equals()`による比較結果は`true`になります。

`contains()`も文字列の内容が一致する要素を見つけられるため、`true`を返します。

なお、`equals()`がどのような条件で等しいと判断するかは、クラスの実装によって異なります。

<br>

### contains()は部分一致で検索するのか？

リストに「朝の海」という文字列が登録されている場合、「海」だけを指定しても見つけられるのでしょうか。

```java
System.out.println(songs.contains("海"));
```

**実行結果**

```text
false
```

`ArrayList`の`contains()`は、指定した値と等しい要素が存在するかを確認します。

「朝の海」と「海」は異なる文字列であるため、検索結果は`false`になります。

文字列の一部分が含まれているかを確認する`String`クラスの`contains()`とは、役割が異なるため注意しましょう。

<br>

### nullが格納されている場合

`ArrayList`には、参照先が存在しないことを表す`null`を要素として格納することもできます。

次のコードでは、一度リストを空にしてから`null`を追加しています。

```java
songs.clear();
songs.add(null);

System.out.println(songs.isEmpty());
System.out.println(songs.contains(null));
```

**実行結果**

```text
false
true
```

`null`であっても、リストには1つの要素が登録されています。

そのため、`isEmpty()`は`false`を返し、`contains(null)`は`true`を返します。

<br><br>

## 練習問題

ゲーム内の抽選で出た番号の履歴を管理するプログラムを作成してみましょう。

これまでの抽選結果は次のとおりです。

| 抽選回数 | 出た番号 |
| --- | --- |
| 1回目 | 7 |
| 2回目 | 3 |
| 3回目 | 9 |
| 4回目 | 7 |
| 5回目 | 2 |

指定した番号が、一度も出ていないのか、1回だけ出たのか、複数回出たのかを判定してください。

<br>

**条件**

- `ArrayList<Integer>`を使用して抽選履歴を管理する
- 検索対象の番号を変数`target`に保存する
- `indexOf()`と`lastIndexOf()`を使用する
- 一度も出ていない場合は「一度も出ていません」と表示する
- 1回だけ出た場合は、何回目に出たかを表示する
- 複数回出た場合は、最初と最後に出た回数を表示する
- 検索対象の番号を変更しても正しく動作するようにする

<br>

### 期待する実行結果

**検索対象が7の場合**

```text
複数回出ました
最初は1回目
最後は4回目
```

**検索対象が3の場合**

```text
2回目にだけ出ました
```

**検索対象が5の場合**

```text
一度も出ていません
```

<br>

**ヒント**

`indexOf()`と`lastIndexOf()`の戻り値が同じになるのは、どのような場合だったでしょうか。

`if`、`else if`、`else`を使用すると、複数の条件を上から順番に確認し、最初に成り立った条件に対応する処理を実行できます。

<br>

### 解答例

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> history = new ArrayList<>();

        history.add(7);
        history.add(3);
        history.add(9);
        history.add(7);
        history.add(2);

        int target = 7;
        int first = history.indexOf(target);
        int last = history.lastIndexOf(target);

        if (first == -1) {
            System.out.println("一度も出ていません");
        } else if (first == last) {
            System.out.println((first + 1) + "回目にだけ出ました");
        } else {
            System.out.println("複数回出ました");
            System.out.println("最初は" + (first + 1) + "回目");
            System.out.println("最後は" + (last + 1) + "回目");
        }
    }
}
```

<br>

### 解答の解説

まず、検索対象の番号が最初と最後に登場するインデックスを取得します。

```java
int first = history.indexOf(target);
int last = history.lastIndexOf(target);
```

検索対象によって、取得できる値は次のようになります。

| 検索対象 | `first` | `last` | 登録状況 |
| --- | --- | --- | --- |
| 7 | 0 | 3 | 複数回 |
| 3 | 1 | 1 | 1回のみ |
| 5 | -1 | -1 | 存在しない |

<br>

#### ① 一度も出ていない場合

```java
if (first == -1)
```

`indexOf()`の戻り値が`-1`であれば、検索対象の番号は抽選履歴に存在しません。

この場合は「一度も出ていません」と表示します。

<br>

#### ② 1回だけ出た場合

```java
else if (first == last)
```

最初の条件で、検索対象が存在しない場合はすでに処理されています。

そのため、ここで最初と最後のインデックスが一致していれば、検索対象が1回だけ登場したと判断できます。

<br>

#### ③ 複数回出た場合

検索対象が存在し、最初と最後のインデックスが異なる場合は、同じ番号が複数回登場しています。

今回は番号`7`がインデックス`0`と`3`に存在するため、それぞれに`1`を加えて、1回目と4回目と表示します。

<br>

### なぜ存在しない場合を先に確認するのか？

仮に、最初に次の条件を確認して、成立した場合に「1回だけ出た」と判断したらどうなるでしょうか。

```java
if (first == last)
```

検索対象が存在しない場合、`first`と`last`にはどちらも`-1`が保存されます。

つまり、次の比較が行われます。

```text
-1 == -1 → true
```

一度も出ていない番号まで、1回だけ出たと誤って判定してしまいます。

このように、複数の条件を組み合わせる場合は、**どの条件から確認するかによっても、プログラムの実行結果が変わることがあります。**

<br><br>

## まとめ

- `indexOf()`は、最初に一致する要素のインデックスを返します。
- `lastIndexOf()`は最後に一致する要素のインデックスを返し、`indexOf()`と同様に、見つからない場合は`-1`を返します。
- `contains()`は、指定した要素が存在するかどうかを`boolean`型で返します。
- `isEmpty()`は、リストの要素数が0の場合に`true`を返します。
- 要素の検索には、基本的に`equals()`による等価性の判定が使用されます。

<br><br>

## 参考資料

- [Java SE 17 API - ArrayListクラス（indexOf・contains・lastIndexOf・isEmpty）](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/ArrayList.html)
- [Java SE 17 API - Objectsクラス（equals）](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Objects.html#equals(java.lang.Object,java.lang.Object))
- [Java SE 17 API - Stringクラス（equals）](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html#equals(java.lang.Object))
- [Java SE 17 言語仕様 - 15.21.3. Reference Equality Operators（参照の等価比較）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.21.3)
