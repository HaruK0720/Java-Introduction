## はじめに

`ArrayList`に登録されているデータを残したまま、別のリストで編集したいと考えたことはないでしょうか。

例えば、次のように記述したとします。

```java
ArrayList<String> copy = original;
```

変数名が異なるため、元のリストとは別のリストが作成されたように見えるかもしれません。

しかし、この書き方では、コピー先のリストに要素を追加すると、コピー元のリストにも変更が反映されます。

さらに、`new ArrayList<>(original)`を使用して新しいリストを生成した場合でも、格納されているオブジェクトの状態によっては、コピー元に変更が反映されることがあります。

この記事ではJava 17を基準に、`ArrayList`のコピー方法と参照の仕組み、シャローコピー（浅いコピー）とディープコピー（深いコピー）の違いについて解説します。

<br><br>

## ArrayListは参照型である

Javaのデータ型は、大きくプリミティブ型と参照型に分けられます。

| 種類 | 変数に保存されるもの | 代表例 |
| --- | --- | --- |
| プリミティブ型 | 値そのもの | `int`、`double`、`boolean` |
| 参照型 | オブジェクトへの参照、または`null` | `String`、`ArrayList`、配列 |

**参照（reference）**とは、どのオブジェクトを指しているかを表す値です。

`ArrayList`はクラスであるため、`ArrayList`型の変数には、生成されたインスタンスへの参照を保存できます。

<br>

例えば、次のコードを考えてみましょう。

```java
ArrayList<String> original = new ArrayList<>();

original.add("ノート");
```

右辺の`new ArrayList<>()`によってリストのインスタンスが生成され、その参照が変数`original`に保存されます。

この仕組みを理解することが、リストのコピー方法の違いを理解するうえで重要になります。

なお、説明用のコードは、特に指定がない限り`main`メソッド内の抜粋です。`import java.util.ArrayList;`は記述済みとして扱います。

<br><br>

## 代入演算子でArrayListを代入した場合

まずは、代入演算子`=`を使用して、`ArrayList`型の変数を別の変数に代入してみましょう。

```java
ArrayList<String> original = new ArrayList<>();

original.add("ノート");

ArrayList<String> shared = original;

shared.add("ペン");

System.out.println(original);
System.out.println(shared);
```

**実行結果**

```text
[ノート, ペン]
[ノート, ペン]
```

`shared`にだけ「ペン」を追加したにもかかわらず、`original`にも「ペン」が登録されています。

なぜ、このような結果になるのでしょうか。

<br>

### コピーされるのは参照

次の処理に注目してみましょう。

```java
ArrayList<String> shared = original;
```

この処理では、`original`に保存されている参照が`shared`にコピーされます。

新しい`ArrayList`のインスタンスは生成されません。

説明のために、生成されたリストを「リストA」と呼ぶことにします。

| 変数名 | 参照先 |
| --- | --- |
| `original` | リストA |
| `shared` | リストA |

2つの変数が同じリストを参照している状態です。

<br>

そのため、次の処理を実行すると、リストAに「ペン」が追加されます。

```java
shared.add("ペン");
```

| 変数名 | 追加前 | 追加後 |
| --- | --- | --- |
| `original` | `[ノート]` | `[ノート, ペン]` |
| `shared` | `[ノート]` | `[ノート, ペン]` |

1つのリストを2つの変数から参照しているため、どちらの変数から確認しても同じ内容が表示されます。

このような状態を**参照の共有**といいます。

<br><br>

## new ArrayList<>()で新しいリストを作成する

元のリストに影響を与えずに、要素の追加や削除を行いたい場合は、既存のリストをもとに新しい`ArrayList`を生成する方法があります。

基本的な書き方は次のとおりです。

```java
ArrayList<String> copy = new ArrayList<>(original);
```

`ArrayList`のコンストラクタに既存のリストを渡すことで、元のリストと同じ順番で要素を持つ、新しいリストを生成できます。

<br>

先ほどと同じように、コピー先に要素を追加してみましょう。

```java
ArrayList<String> original = new ArrayList<>();

original.add("ノート");

ArrayList<String> copy = new ArrayList<>(original);

copy.add("消しゴム");

System.out.println(original);
System.out.println(copy);
```

**実行結果**

```text
[ノート]
[ノート, 消しゴム]
```

今度は、コピー先にだけ「消しゴム」が追加されました。

<br>

### なぜコピー元が変更されないのか？

今回は、`new`演算子によって新しい`ArrayList`のインスタンスが生成されています。

生成された2つのリストを、それぞれリストAとリストBとして整理してみましょう。

| 変数名 | 参照先 | リストの内容 |
| --- | --- | --- |
| `original` | リストA | `[ノート]` |
| `copy` | リストB | `[ノート, 消しゴム]` |

`original`と`copy`は、別々のリストを参照しています。

そのため、コピー先で要素の追加・削除・置き換え・並び替えを行っても、コピー元のリストの要素構成や順番には影響しません。

<br>

ただし、ここで注意したいのが、**新しいリストが生成されても、格納されているオブジェクトまで新しく生成されるとは限らない**という点です。

この違いについては、後ほど詳しく解説します。

<br><br>

## 代入とnewによるコピーを比較する

ここまで紹介した2つの方法を、1つのプログラムで比較してみましょう。

**ファイル名**　`Main.java`

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> original = new ArrayList<>();
        original.add("ノート");

        ArrayList<String> shared = original;
        ArrayList<String> copy = new ArrayList<>(original);

        shared.add("ペン");
        copy.add("消しゴム");

        System.out.println(original);
        System.out.println(shared);
        System.out.println(copy);
    }
}
```

<br>

### 実行結果

```text
[ノート, ペン]
[ノート, ペン]
[ノート, 消しゴム]
```

<br>

### 処理の流れ

| 処理 | `original` | `shared` | `copy` |
| --- | --- | --- | --- |
| 代入・コピー直後 | ノート | ノート | ノート |
| `shared.add("ペン")` | ノート、ペン | ノート、ペン | ノート |
| `copy.add("消しゴム")` | ノート、ペン | ノート、ペン | ノート、消しゴム |

`original`と`shared`は、同じリストを参照しています。

一方、`copy`は別のリストを参照しているため、それぞれ独立して要素を追加できます。

<br>

### 同じインスタンスを参照しているか確認する

参照型の変数同士では、`==`を使用して同じオブジェクトを参照しているかどうかを確認できます。

先ほどのプログラムに、次の処理を追加したとします。

```java
System.out.println(original == shared);
System.out.println(original == copy);
```

**実行結果**

```text
true
false
```

`original`と`shared`は同じインスタンスを参照しているため、`true`になります。

`original`と`copy`は別々のインスタンスを参照しているため、`false`になります。

なお、`==`はリストに格納されている要素の内容を比較しているわけではありません。

<br><br>

## addAll()で要素を一括追加する

`ArrayList`には、別のコレクションに格納されている要素をまとめて追加するための`addAll()`メソッドがあります。

基本的な書き方は次のとおりです。

```text
追加先のリスト.addAll(追加元のリスト);
```

例えば、すでに「ノート」が登録されている買い物リストに、「ペン」と「消しゴム」をまとめて追加してみましょう。

```java
ArrayList<String> extras = new ArrayList<>();

extras.add("ペン");
extras.add("消しゴム");

ArrayList<String> cart = new ArrayList<>();

cart.add("ノート");
cart.addAll(extras);

System.out.println(cart);
System.out.println(extras);
```

**実行結果**

```text
[ノート, ペン, 消しゴム]
[ペン, 消しゴム]
```

<br>

### addAll()によるリストの変化

| 変数名 | 実行前 | 実行後 |
| --- | --- | --- |
| `cart` | `[ノート]` | `[ノート, ペン, 消しゴム]` |
| `extras` | `[ペン, 消しゴム]` | `[ペン, 消しゴム]` |

`addAll()`では、追加先にすでに登録されている要素を残したまま、指定したリストの要素を末尾に追加できます。

追加元のリストから要素が削除されることもありません。

<br>

### addAll()を使ってリストをコピーする

空のリストを生成してから`addAll()`を使用すると、別のリストに要素をコピーできます。

```java
ArrayList<String> copy = new ArrayList<>();

copy.addAll(original);
```

今回のように空のリストへすべての要素を追加する場合は、次の書き方でも同じ要素構成のリストを作成できます。

```java
ArrayList<String> copy = new ArrayList<>(original);
```

<br>

### 3つの書き方の違い

| 書き方 | 主な目的 |
| --- | --- |
| `copy = original;` | 同じリストを共有する |
| `copy = new ArrayList<>(original);` | 元のリストをもとに新しいリストを生成する |
| `copy.addAll(original);` | 既存のリストに要素を一括追加する |

`addAll()`自体には、新しいリストを生成する働きはありません。

また、`new ArrayList<>(original)`と`addAll()`は、どちらも要素として格納されている参照をコピーします。

<br><br>

## シャローコピー（浅いコピー）とは？

ここまでは、文字列を管理する`ArrayList<String>`を使用してきました。

しかし、`ArrayList`には、自分で定義したクラスのインスタンスを格納することもできます。

例えば、商品名と購入数量を管理する`Item`クラスを考えてみましょう。

```java
class Item {
    String name;
    int quantity;

    Item(String name, int quantity) {
        this.name = name;
        this.quantity = quantity;
    }
}
```

`name`は商品名、`quantity`は購入数量を表すフィールドです。

`this`は現在のインスタンス自身を表します。ここでは、フィールドとコンストラクタの仮引数を区別するために使用しています。

<br>

この`Item`クラスのインスタンスを格納するリストは、次のように作成できます。

```java
ArrayList<Item> original = new ArrayList<>();

original.add(new Item("ペン", 2));
```

この状態では、次の2種類のインスタンスが存在しています。

- 商品を管理する`ArrayList`のインスタンス
- 商品名と購入数量を保持する`Item`のインスタンス

ここで重要なのは、**リスト自体と、リストに格納されている商品は、それぞれ別のオブジェクトである**という点です。

<br>

### リストを新しく生成しても要素は共有される

先ほどのリストをコピーしてみましょう。

```java
ArrayList<Item> copy = new ArrayList<>(original);
```

この処理によって、新しい`ArrayList`のインスタンスが生成されます。

しかし、`Item`のインスタンスまでは新しく生成されません。

| 変数名 | 参照するリスト | インデックス0の参照先 |
| --- | --- | --- |
| `original` | リストA | 商品A |
| `copy` | リストB | 商品A |

リストAとリストBは別々のインスタンスですが、どちらのリストも同じ商品Aを参照しています。

このように、外側のオブジェクトを複製し、内部に保持しているオブジェクトへの参照をそのままコピーする方法を、**シャローコピー（shallow copy／浅いコピー）**といいます。

<br><br>

## 浅いコピーで商品の数量を変更するとどうなる？

実際に、コピー先の商品数量を変更して確認してみましょう。

以下の2つのクラスを、まとめて1つの`Main.java`に保存してください。

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<Item> original = new ArrayList<>();
        original.add(new Item("ペン", 2));

        ArrayList<Item> copy = new ArrayList<>(original);

        System.out.println(original == copy);
        System.out.println(original.get(0) == copy.get(0));

        copy.get(0).quantity = 3;
        System.out.println("数量変更後の元=" + original.get(0).quantity);

        copy.set(0, new Item("ペン", 5));
        System.out.println("置き換え後の元=" + original.get(0).quantity);
        System.out.println("置き換え後のコピー=" + copy.get(0).quantity);
    }
}

class Item {
    String name;
    int quantity;

    Item(String name, int quantity) {
        this.name = name;
        this.quantity = quantity;
    }
}
```

<br>

### 実行結果

```text
false
true
数量変更後の元=3
置き換え後の元=3
置き換え後のコピー=5
```

最初の2行では、リスト自体と、リストに格納されている商品の参照先を比較しています。

<br>

### ① リスト自体を比較する

```java
System.out.println(original == copy);
```

**実行結果**

```text
false
```

`new ArrayList<>(original)`によって新しいリストが生成されているため、リスト自体は別々のインスタンスです。

<br>

### ② リストに格納されている商品を比較する

```java
System.out.println(original.get(0) == copy.get(0));
```

**実行結果**

```text
true
```

`get(0)`によって、先頭に格納されている`Item`の参照を取得しています。

コピー元とコピー先の両方が同じ`Item`インスタンスを参照しているため、結果は`true`になります。

<br>

### ③ コピー先から商品の数量を変更する

```java
copy.get(0).quantity = 3;
```

この処理では、コピー先のリストから商品を取得し、その商品の`quantity`フィールドを変更しています。

| 参照元 | 変更前の数量 | 変更後の数量 |
| --- | --- | --- |
| `original.get(0)` | 2 | 3 |
| `copy.get(0)` | 2 | 3 |

両方のリストが同じ商品を参照しているため、コピー元から確認した数量も`3`になります。

別々のリストを生成していても、内部のオブジェクトを共有していれば、そのオブジェクトへの変更は共有されます。

<br>

### ④ set()で商品自体を置き換える

続いて、次の処理を実行しています。

```java
copy.set(0, new Item("ペン", 5));
```

今回は、新しい`Item`インスタンスを生成し、コピー先のリストの先頭にある要素を置き換えています。

その結果、参照先は次のように変化します。

| 変数名 | 置き換え前 | 置き換え後 |
| --- | --- | --- |
| `original` | 商品A（数量3） | 商品A（数量3） |
| `copy` | 商品A（数量3） | 商品B（数量5） |

コピー先だけが新しい商品Bを参照するようになるため、コピー元の数量は`3`のままです。

<br>

### フィールドの変更と要素の置き換えの違い

今回の2つの処理を比較してみましょう。

| 処理 | 変更する対象 |
| --- | --- |
| `copy.get(0).quantity = 3;` | 参照先のオブジェクトのフィールド |
| `copy.set(0, new Item("ペン", 5));` | リストに格納されている要素の参照 |

浅いコピーを理解するためには、**リストの要素を変更する操作と、要素が参照しているオブジェクトの状態を変更する操作を区別すること**が大切です。

<br><br>

## なぜStringでは問題が起きにくいのか？

ここまでの説明を読むと、最初に使用した`ArrayList<String>`でも、文字列が共有されていることが気になるかもしれません。

実際に、`ArrayList<String>`を浅いコピーした場合も、文字列のインスタンスへの参照は共有されています。

しかし、Javaの`String`には、**一度生成されたオブジェクトの内容を変更できない**という特徴があります。

このような性質を**イミュータブル（immutable／不変）**といいます。

<br>

例えば、次のコードを考えてみましょう。

```java
ArrayList<String> original = new ArrayList<>();
original.add("ノート");

ArrayList<String> copy = new ArrayList<>(original);

copy.set(0, "ペン");

System.out.println(original);
System.out.println(copy);
```

**実行結果**

```text
[ノート]
[ペン]
```

`set()`によって、コピー先のリストが参照する文字列が「ノート」から「ペン」に変更されています。

元の文字列である「ノート」の内容そのものが変更されたわけではありません。

<br>

`String`や`Integer`などの不変オブジェクトを管理するリストでは、要素を共有していても、そのオブジェクト自体の状態が後から書き換えられることはありません。

一方、今回の`Item`クラスのように、生成後にフィールドの値を変更できるオブジェクトには注意が必要です。

このように、生成後に状態を変更できる性質を**ミュータブル（mutable／可変）**といいます。

<br><br>

## ディープコピー（深いコピー）とは？

コピー元とコピー先で、商品数量などの変更も独立させたい場合は、リストに格納されているオブジェクトも新しく生成する必要があります。

このように、内部に保持している変更可能なオブジェクトまで必要に応じて複製し、それぞれを独立して扱えるようにする方法を、**ディープコピー（deep copy／深いコピー）**といいます。

<br>

### 商品を新しく生成してコピーする

先ほどの`Item`クラスを使用する場合は、次のように記述できます。

```java
ArrayList<Item> original = new ArrayList<>();
original.add(new Item("ペン", 2));

ArrayList<Item> copy = new ArrayList<>();

Item item = original.get(0);

copy.add(new Item(item.name, item.quantity));
```

次の処理に注目してみましょう。

```java
copy.add(new Item(item.name, item.quantity));
```

コピー元の商品から商品名と数量を取得し、その値を使用して新しい`Item`インスタンスを生成しています。

その結果、コピー元とコピー先の関係は次のようになります。

| 変数名 | 参照するリスト | インデックス0の参照先 |
| --- | --- | --- |
| `original` | リストA | 商品A（数量2） |
| `copy` | リストB | 商品B（数量2） |

商品名と数量は同じですが、商品Aと商品Bは別々のインスタンスです。

<br>

この状態で、コピー先の数量を変更してみます。

```java
copy.get(0).quantity = 5;

System.out.println(original.get(0).quantity);
System.out.println(copy.get(0).quantity);
```

**実行結果**

```text
2
5
```

コピー元の数量は`2`のままです。

今回の`Item`クラスは、不変オブジェクトである`String`とプリミティブ型の`int`だけをフィールドとして持っています。そのため、商品名の文字列を共有していても、商品ごとの状態を独立させることができます。

<br><br>

## 複数の要素をディープコピーする方法

リストに複数の商品が登録されている場合、商品を1つずつ取得して新しいインスタンスを生成する必要があります。

このような場合は、繰り返し処理を使用すると便利です。

```java
ArrayList<Item> copy = new ArrayList<>();

for (Item item : original) {
    copy.add(new Item(item.name, item.quantity));
}
```

<br>

### 拡張for文とは？

今回使用している`for`文は、**拡張for文**と呼ばれる繰り返し処理です。

基本的な書き方は次のとおりです。

```java
for (要素の型 変数名 : リスト名) {
    // 繰り返す処理
}
```

リストに登録されている要素を先頭から順番に取り出し、それぞれに対して処理を実行できます。

今回の場合は、次の処理を繰り返しています。

1. `original`から商品を1つ取得する
2. 商品名と購入数量を取得する
3. 新しい`Item`インスタンスを生成する
4. 生成したインスタンスを`copy`に追加する

このように記述することで、商品の数が増えても、同じコードで対応できます。

<br>

### add(item)とadd(new Item(...))の違い

次のように記述した場合は注意が必要です。

```java
for (Item item : original) {
    copy.add(item);
}
```

この処理では、既存の`Item`インスタンスへの参照をそのまま追加しています。

一方、次のコードでは、商品ごとに新しいインスタンスを生成しています。

```java
for (Item item : original) {
    copy.add(new Item(item.name, item.quantity));
}
```

| 書き方 | 商品インスタンス | コピー方法 |
| --- | --- | --- |
| `copy.add(item);` | 共有される | 浅いコピー |
| `copy.add(new Item(...));` | 新しく生成される | 今回のクラスでは深いコピー |

なお、`Item`クラスが別の変更可能なオブジェクトをフィールドとして持っている場合は、そのオブジェクトについても、必要に応じてコピーする処理を実装します。

<br><br>

## 代入・シャローコピー・ディープコピーの違い

ここまでの内容を整理してみましょう。

| 比較項目 | 参照の代入 | シャローコピー | ディープコピー |
| --- | --- | --- | --- |
| リスト自体 | 共有 | 別々 | 別々 |
| 内部の変更可能なオブジェクト | 共有 | 共有 | 必要な範囲で独立 |
| 要素の追加・削除 | 元にも影響する | 影響しない | 影響しない |
| `set()`による置き換え | 元にも影響する | 影響しない | 影響しない |
| 共有された商品の数量変更 | 元にも影響する | 元にも影響する | 独立していれば影響しない |

<br>

### どの方法を使用するべきか？

コピーの方法は、何を独立させたいのかによって使い分けます。

| 目的 | 適した方法 |
| --- | --- |
| 複数の場所から同じリストを操作したい | 参照の代入 |
| 元の並び順を残してソートしたい | シャローコピー |
| 既存のリストに別のリストの要素を追加したい | `addAll()` |
| 商品数量などの変更も独立させたい | ディープコピー |
| 編集前の状態を保存しておきたい | 必要な範囲でディープコピー |

ディープコピーでは、新しいオブジェクトを生成する分、処理時間やメモリの使用量が増える場合があります。

すべてのデータを複製する必要があるのか、変更可能な状態をどこまで共有してよいのかを考えて、適切な方法を選択しましょう。

<br><br>

## 練習問題

ネットショップの買い物カートに登録されている商品を、後から確認できるように保存するプログラムを作成してみましょう。

現在、買い物カートには次の商品が登録されています。

| 商品名 | 購入数量 |
| --- | --- |
| ペン | 2 |
| ノート | 1 |

この状態を保存した後、買い物カートにあるペンの数量を5に変更し、最後に買い物カートを空にします。

買い物カートの内容を変更しても、保存した時点の商品名と購入数量が維持されるようにしてください。

<br>

**条件**

- 商品名と購入数量を管理する`Item`クラスを作成する
- 買い物カートを`ArrayList<Item>`型の変数`cart`で管理する
- 保存先を`ArrayList<Item>`型の変数`saved`で管理する
- コンストラクタと拡張for文を使用して商品をコピーする
- コピー後に、買い物カートの先頭にあるペンの数量を5に変更する
- `clear()`を使用して買い物カートを空にする
- 商品が増えても、コピー処理と表示処理を書き換える必要がないようにする

<br>

### 期待する実行結果

```text
カートの要素数=0
ペンの数量=2
ノートの数量=1
```

**ヒント**

次の2つの処理では、何がコピーされるのかを考えてみましょう。

```java
saved.add(item);
```

```java
saved.add(new Item(item.name, item.quantity));
```

買い物カートを空にしても保存した商品が残り、購入数量を変更しても保存時の数量が維持される必要があります。

<br>

### 解答例

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<Item> cart = new ArrayList<>();

        cart.add(new Item("ペン", 2));
        cart.add(new Item("ノート", 1));

        ArrayList<Item> saved = new ArrayList<>();

        for (Item item : cart) {
            saved.add(new Item(item.name, item.quantity));
        }

        cart.get(0).quantity = 5;
        cart.clear();

        System.out.println("カートの要素数=" + cart.size());

        for (Item item : saved) {
            System.out.println(item.name + "の数量=" + item.quantity);
        }
    }
}

class Item {
    String name;
    int quantity;

    Item(String name, int quantity) {
        this.name = name;
        this.quantity = quantity;
    }
}
```

<br>

### 解答の解説

#### ① 保存用のリストを生成する

```java
ArrayList<Item> saved = new ArrayList<>();
```

買い物カートとは別のリストを生成しています。

これによって、`cart`に対して要素の追加や削除を行っても、`saved`の要素数には影響しなくなります。

<br>

#### ② 商品ごとに新しいインスタンスを生成する

```java
for (Item item : cart) {
    saved.add(new Item(item.name, item.quantity));
}
```

拡張for文を使用して、買い物カートに登録されている商品を順番に取得します。

取得した商品の情報をもとに、新しい`Item`インスタンスを生成して保存先に追加します。

これによって、商品の購入数量も独立して管理できます。

<br>

#### ③ 買い物カートの内容を変更する

```java
cart.get(0).quantity = 5;
cart.clear();
```

購入数量の変更とリストの全削除を行っています。

それぞれの処理による状態の変化は、次のとおりです。

| 処理 | 買い物カート | 保存先 |
| --- | --- | --- |
| コピー直後 | ペン2、ノート1 | ペン2、ノート1 |
| 数量変更後 | ペン5、ノート1 | ペン2、ノート1 |
| `clear()`実行後 | 空 | ペン2、ノート1 |

買い物カートの内容を変更しても、保存した時点の状態は維持されています。

<br>

### シャローコピーを使用した場合はどうなる？

解答例のコピー処理を、次の1行に置き換えた場合を考えてみましょう。

```java
ArrayList<Item> saved = new ArrayList<>(cart);
```

**変更後の実行結果**

```text
カートの要素数=0
ペンの数量=5
ノートの数量=1
```

`saved`は別のリストなので、`cart.clear()`を実行しても商品は残っています。

しかし、`Item`インスタンスは共有されているため、ペンの数量が`5`に変更されています。

<br>

### 参照をそのまま代入した場合はどうなる？

今度は、コピー処理を次の1行に置き換えます。

```java
ArrayList<Item> saved = cart;
```

**変更後の実行結果**

```text
カートの要素数=0
```

`cart`と`saved`が同じリストを参照しているため、`cart.clear()`を実行すると、保存先から確認できる商品もなくなります。

その結果、保存した商品を表示する拡張for文の中の処理は、一度も実行されません。

<br>

### 3つの方法による実行結果の比較

| コピー方法 | 保存先の商品数 | 保存先のペンの数量 |
| --- | --- | --- |
| 参照の代入 | 0 | 商品なし |
| シャローコピー | 2 | 5 |
| ディープコピー | 2 | 2 |

同じようにデータを保存しようとしても、コピー方法によって、最終的に維持される情報が異なることがわかります。

<br><br>

## まとめ

- `ArrayList`型の変数同士を`=`で代入すると、参照がコピーされ、同じリストを共有します。
- `new ArrayList<>(original)`を使用すると、元のリストと同じ要素を持つ新しいリストを生成できます。
- `addAll()`は、既存のリストに別のコレクションの要素を一括追加するメソッドです。
- シャローコピーでは、リスト自体は独立していますが、格納されているオブジェクトへの参照は共有されます。
- ディープコピーでは、内部の変更可能なオブジェクトも必要に応じて複製し、状態を独立させます。

<br><br>

## 参考資料

- [Java SE 17 API - ArrayListクラス（コンストラクタ・addAll・clone）](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/ArrayList.html)
- [Java SE 17 API - Objectクラス（clone・浅いコピーと深いコピー）](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone())
- [Java SE 17 API - Stringクラス（文字列の不変性）](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)
- [Java SE 17 言語仕様 - 4.3.1. Objects（オブジェクトと参照の共有）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-4.html#jls-4.3.1)
- [Java SE 17 言語仕様 - 15.21.3. Reference Equality Operators（参照の等価比較）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.21.3)
- [Java SE 17 言語仕様 - 14.14.2. The enhanced for statement（拡張for文）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-14.html#jls-14.14.2)
