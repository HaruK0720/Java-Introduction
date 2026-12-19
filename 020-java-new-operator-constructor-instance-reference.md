## はじめに

Javaを学習していると、次のように`new`というキーワードを使ったコードを見かけることがあります。

```java
SaveData data = new SaveData(5);
```

一方で、整数や文字列を変数に代入するときには、次のように`new`を使わずに書くことができます。

```java
int level = 5;
String name = "Taro";
```

この違いはどこから生まれるのでしょうか。

この記事ではJava 17を基準に、クラスとインスタンスの関係から、`new`演算子の役割、コンストラクタの仕組み、変数に保存される参照について解説します。

<br><br>

## クラスとインスタンスの関係

Javaでは、関連するデータや処理をまとめて定義するために**クラス（class）**を使用します。

クラスは、オブジェクトを作るための設計図に例えられることがあります。

例えば、ゲームのセーブデータを管理するプログラムを考えてみましょう。

セーブデータには、次のような情報や操作が必要になります。

| 種類 | 具体例 |
| --- | --- |
| データ | プレイヤー名、レベル、所持金 |
| 処理 | レベルを上げる、所持金を増やす |

これらをまとめて`SaveData`というクラスに定義することで、同じ仕組みを持つ複数のセーブデータを作成できます。

<br>

例えば、同じ`SaveData`クラスから、次のようなセーブデータを作成できます。

| セーブデータ | プレイヤー名 | レベル | 所持金 |
| --- | --- | --- | --- |
| データ1 | Taro | 5 | 1,000 |
| データ2 | Hanako | 12 | 3,500 |
| データ3 | Sora | 20 | 8,000 |

このように、クラスをもとにして作成された個々のオブジェクトを**インスタンス（instance）**と呼びます。

同じクラスから作成されたインスタンスでも、それぞれ異なるデータを持つことができます。

<br><br>

## インスタンス化とは？

クラスをもとにしてインスタンスを生成することを、**インスタンス化（instantiation）**といいます。

Javaでは、クラスのインスタンスを直接生成するときに、`new`演算子を使用します。

基本的な書き方は次のとおりです。

```text
クラス名 変数名 = new クラス名(引数);
```

冒頭で紹介したコードに当てはめてみましょう。

```java
SaveData data = new SaveData(5);
```

それぞれの部分には、次のような役割があります。

| 記述 | 役割 |
| --- | --- |
| `SaveData` | 変数の型 |
| `data` | 変数名 |
| `=` | 右辺の値を左辺の変数に代入する |
| `new` | 新しいインスタンスを生成する |
| `SaveData(5)` | 使用するクラスとコンストラクタに渡す引数を指定する |

<br>

右辺の`new SaveData(5)`によって、新しいインスタンスが生成されます。

そして、生成されたインスタンスへの**参照**が、左辺の変数`data`に代入されます。

参照については、後ほど詳しく解説します。

<br><br>

## コンストラクタとは？

**コンストラクタ（constructor）**とは、インスタンスを生成するときに呼び出される、初期化のための仕組みです。

例えば、ゲームのセーブデータを作成するときに、プレイヤーの初期レベルを設定したいとします。

今回は仕組みを理解しやすくするために、レベルだけを管理するクラスを定義します。

```java
class SaveData {
    int level;

    SaveData(int initialLevel) {
        level = initialLevel;
    }
}
```

このクラスの内容を順番に確認してみましょう。

<br>

### ① フィールドの定義

```java
int level;
```

クラスの中に定義されている、このような変数を**フィールド（field）**といいます。

今回の`level`は、インスタンスごとに用意されるインスタンスフィールドです。

それぞれのセーブデータが、自分自身のレベルを保持できるようになります。

<br>

### ② コンストラクタの定義

```java
SaveData(int initialLevel) {
    level = initialLevel;
}
```

この部分がコンストラクタです。

コンストラクタには、次のような特徴があります。

- クラス名と同じ名前にする
- 戻り値の型を記述しない（`void`も書かない）
- 引数を受け取ることができる
- インスタンスの生成時に呼び出される

`initialLevel`は、コンストラクタが受け取る値を保存する変数です。

このように、処理を呼び出す側から渡された値を受け取る変数を**仮引数**といいます。

<br>

### ③ インスタンス生成時の初期化

先ほどのクラスを使用して、次のようにインスタンスを生成します。

```java
SaveData data = new SaveData(5);
```

ここで指定した`5`が、コンストラクタの`initialLevel`に渡されます。

その後、コンストラクタ内の次の処理が実行されます。

```java
level = initialLevel;
```

これによって、生成されたインスタンスの`level`に`5`が設定されます。

<br>

同様に、次のように異なる値を指定してインスタンスを生成することもできます。

```java
SaveData data1 = new SaveData(5);
SaveData data2 = new SaveData(12);
```

| 変数名 | 参照先のインスタンスのレベル |
| --- | --- |
| `data1` | 5 |
| `data2` | 12 |

コンストラクタを使用することで、インスタンスを生成するときに必要な初期値を設定できます。

<br><br>

## 引数を指定せずにインスタンスを生成できる？

Javaでは、次のように引数を指定せずにインスタンスを生成するコードを見かけることもあります。

```java
SaveData data = new SaveData();
```

ただし、先ほど定義した`SaveData`クラスでこのコードを実行しようとすると、コンパイルエラーになります。

先ほどのクラスには、次のコンストラクタしか定義されていないためです。

```java
SaveData(int initialLevel) {
    level = initialLevel;
}
```

このコンストラクタを呼び出すには、`int`型の値を1つ渡す必要があります。

そのため、今回の場合は`new SaveData(5)`のように引数を指定します。

<br>

### デフォルトコンストラクタとは？

通常のクラスでは、コンストラクタを1つも定義しなかった場合、コンパイラによってデフォルトコンストラクタが暗黙に用意されます。

例えば、次のようにクラスを定義した場合です。

```java
class SaveData {
    int level;
}
```

このクラスでは、次のように引数なしでインスタンスを生成できます。

```java
SaveData data = new SaveData();
```

この場合、`int`型のインスタンスフィールドである`level`には、初期値として`0`が設定されます。

<br>

注意したいのは、**自分でコンストラクタを1つでも定義すると、デフォルトコンストラクタは自動的に用意されなくなる**という点です。

引数ありと引数なしの両方でインスタンスを生成したい場合は、それぞれのコンストラクタを自分で定義する方法があります。

<br><br>

## newで生成したインスタンスは変数にどう保存される？

ここで、もう一度次のコードを確認してみましょう。

```java
SaveData data = new SaveData(5);
```

`SaveData`は参照型です。

参照型の変数には、オブジェクトを指し示す値である**参照（reference）**が保存されます。

<br>

このコードは、次のように変数の宣言と代入に分けて書くこともできます。

```java
SaveData data;
data = new SaveData(5);
```

それぞれの行で行われている処理は異なります。

| コード | 処理内容 |
| --- | --- |
| `SaveData data;` | 参照を保存するための変数を宣言する |
| `new SaveData(5)` | インスタンスを生成・初期化し、その参照を得る |
| `data = ...;` | 得られた参照を変数に代入する |

変数を宣言しただけでは、`SaveData`のインスタンスは生成されません。

また、コンストラクタ自体が参照を返しているわけでもありません。インスタンスへの参照は、`new SaveData(5)`という式全体の評価結果です。

<br>

### インスタンスのフィールドにアクセスする

インスタンスのフィールドにアクセスするときは、`.`（ドット）を使用します。

次のコードは`main`メソッド内の抜粋です。

```java
SaveData data = new SaveData(5);

System.out.println(data.level);
```

**実行結果**

```text
5
```

`data.level`は、変数`data`が参照しているインスタンスの`level`を表します。

<br><br>

## 変数を代入するとインスタンスもコピーされる？

インスタンス化について理解するうえで、特に注意したいのが参照型の変数同士の代入です。

次の2つの書き方には、どのような違いがあるでしょうか。

```java
SaveData shared = original;
SaveData separate = new SaveData(5);
```

実際にプログラムを実行して比較してみましょう。

以下の2つのクラスを、まとめて1つの`Main.java`に保存してください。

```java
public class Main {
    public static void main(String[] args) {
        SaveData original = new SaveData(5);
        SaveData shared = original;
        SaveData separate = new SaveData(5);

        shared.level++;

        System.out.println("original=" + original.level);
        System.out.println("shared=" + shared.level);
        System.out.println("separate=" + separate.level);
    }
}

class SaveData {
    int level;

    SaveData(int initialLevel) {
        level = initialLevel;
    }
}
```

<br>

### 実行結果

```text
original=6
shared=6
separate=5
```

`shared`を使ってレベルを1増やしたところ、`original`から確認したレベルも`6`になっています。

一方、`separate`のレベルは`5`のままです。

なぜこのような違いが生まれるのでしょうか。

<br>

### ① 既存の参照を代入した場合

```java
SaveData original = new SaveData(5);
SaveData shared = original;
```

1行目では、新しいインスタンスを生成しています。

2行目では、`original`に保存されている参照が`shared`にコピーされます。

この時点で、2つの変数は同じインスタンスを参照しています。

そのため、次の処理を実行すると、両方の変数から変更後のレベルを確認できます。

```java
shared.level++;
```

2つのインスタンスが同時に更新されたわけではありません。

**1つのインスタンスを、2つの変数から参照している**ためです。

<br>

### ② newを使って別のインスタンスを生成した場合

```java
SaveData separate = new SaveData(5);
```

ここでは、`new`を使用して新しいインスタンスを生成しています。

初期レベルは同じ`5`ですが、`original`が参照しているインスタンスとは別のものです。

そのため、`shared.level++`を実行しても、`separate`が参照するインスタンスのレベルは変化しません。

<br>

今回のコードで生成されたインスタンスに、説明用の名前としてAとBを付けて整理してみましょう。

| 変数名 | 参照先 | 更新前 | 更新後 |
| --- | --- | --- | --- |
| `original` | インスタンスA | 5 | 6 |
| `shared` | インスタンスA | 5 | 6 |
| `separate` | インスタンスB | 5 | 5 |

変数は3つありますが、生成された`SaveData`のインスタンスは2つです。

このように、変数の数とインスタンスの数は必ずしも一致しません。

<br><br>

## new演算子を使う場合と使わない場合

ここまで、`new`演算子を使用してインスタンスを生成する方法を解説しました。

しかし、Javaではすべての変数に対して`new`を書く必要があるわけではありません。

代表的な例を確認してみましょう。

<br>

### ① プリミティブ型の場合

```java
int level = 5;
double height = 170.5;
boolean completed = false;
```

`int`、`double`、`boolean`などは、プリミティブ型と呼ばれます。

プリミティブ型の変数には、数値や真偽値などの値そのものが保存されます。

これらの値を扱うためにクラスのインスタンスを生成する必要はないため、`new`は使用しません。

<br>

### ② String型の文字列リテラルを使用する場合

```java
String name = "Taro";
```

`String`はクラスであり、参照型です。

それにもかかわらず、`new`を使用せずに文字列を扱うことができます。

これは、Javaには**文字列リテラル**という仕組みが用意されているためです。

<br>

`"Taro"`のように、ダブルクォーテーションで囲んで記述した文字列を文字列リテラルといいます。

文字列リテラルは`String`クラスのインスタンスを参照しており、その参照を変数に代入できます。

次のように、明示的に`new`を使用することもできます。

```java
String name = new String("Taro");
```

ただし、この書き方では追加で新しい`String`インスタンスが生成されます。

通常、単純に文字列を変数へ代入する場合は、文字列リテラルを使用すれば十分です。

<br>

### ③ オートボクシングを使用する場合

```java
Integer number = 10;
```

`Integer`は、プリミティブ型の`int`に対応するラッパークラスです。

ラッパークラスとは、プリミティブ型の値をオブジェクトとして扱うためのクラスです。

Javaには、プリミティブ型の値を対応するラッパークラスのオブジェクトへの参照に自動的に変換する**オートボクシング（autoboxing）**という仕組みがあります。

<br>

先ほどのコードでは、`int`型の値である`10`が、`Integer`型に自動的に変換されます。

これは、次のように記述した場合と同様の変換です。

```java
Integer number = Integer.valueOf(10);
```

なお、オートボクシングが行われるたびに、新しいインスタンスが生成されるとは限りません。

すでに存在するインスタンスが再利用される場合もあります。

<br>

### ④ 既存のインスタンスを参照する場合

```java
SaveData data1 = new SaveData(5);
SaveData data2 = data1;
```

先ほど確認したように、すでに存在するインスタンスを別の変数から参照したい場合も、改めて`new`を書く必要はありません。

この場合は、既存の参照を代入するだけで済みます。

<br>

### newの使用場面を整理する

| 例 | 明示的な`new` | 理由 |
| --- | --- | --- |
| `int x = 5;` | 不要 | プリミティブ型の値を扱うため |
| `String s = "Java";` | 不要 | 文字列リテラルを使用できるため |
| `Integer n = 10;` | 不要 | オートボクシングが行われるため |
| `SaveData b = a;` | 不要 | 既存の参照を代入するため |
| `SaveData a = new SaveData(5);` | 使用する | 新しいインスタンスを直接生成するため |

<br>

このほかにも、メソッドを呼び出して、その戻り値としてインスタンスへの参照を受け取る方法があります。

大切なのは、**`new`を明示的に書いていないことと、オブジェクトが存在しないことは別の話である**という点です。

<br><br>

## 練習問題

ゲームのセーブとロードを簡略化したプログラムを作成してみましょう。

現在、プレイヤーのレベルは8です。

この状態をセーブした後、レベルを2上げます。その後、セーブした時点のレベルに戻してゲームを再開し、さらにレベルを1上げます。

ただし、ゲームを再開した後も、セーブした時点のレベルは変更されないようにしてください。

<br>

**条件**

- レベルを管理する`SaveData`クラスを作成する
- コンストラクタで初期レベルを設定する
- プレイ中のデータを`playing`で管理する
- セーブしたデータを`saved`で管理する
- セーブ時には、プレイ中のレベルを使って別のインスタンスを生成する
- ロード後も、プレイ中のデータとセーブしたデータを独立させる
- 初期レベルの`8`を変更しても正しく動作するようにする

<br>

### 期待する実行結果

```text
ロード前=10
再開後=9
セーブ時=8
```

**ヒント**

次の2つの書き方では、参照先のインスタンスがどのように異なるか考えてみましょう。

```java
SaveData saved = playing;
```

```java
SaveData saved = new SaveData(playing.level);
```

<br>

### 解答例

```java
public class Main {
    public static void main(String[] args) {
        SaveData playing = new SaveData(8);
        SaveData saved = new SaveData(playing.level);

        playing.level += 2;
        System.out.println("ロード前=" + playing.level);

        playing = new SaveData(saved.level);
        playing.level++;

        System.out.println("再開後=" + playing.level);
        System.out.println("セーブ時=" + saved.level);
    }
}

class SaveData {
    int level;

    SaveData(int initialLevel) {
        level = initialLevel;
    }
}
```

<br>

### 解答の解説

#### ① セーブデータを作成する

```java
SaveData playing = new SaveData(8);
SaveData saved = new SaveData(playing.level);
```

`playing.level`に保存されている整数値の`8`を、別のインスタンスのコンストラクタに渡しています。

これによって、同じレベルを持つ2つの独立したインスタンスが生成されます。

<br>

#### ② プレイ中のレベルを上げる

```java
playing.level += 2;
```

プレイ中のレベルは`8`から`10`に上がります。

`saved`は別のインスタンスを参照しているため、セーブしたレベルは`8`のままです。

<br>

#### ③ セーブした状態から再開する

```java
playing = new SaveData(saved.level);
playing.level++;
```

セーブしたレベルを使って新しいインスタンスを生成し、その参照を`playing`に再代入します。

その後、インクリメントによってプレイ中のレベルを`9`に更新します。

<br>

それぞれの処理によるレベルの変化を整理すると、次のようになります。

| 処理 | `playing.level` | `saved.level` |
| --- | --- | --- |
| セーブ直後 | 8 | 8 |
| レベルを2上げた後 | 10 | 8 |
| ロード直後 | 8 | 8 |
| 再開後にレベルを1上げた後 | 9 | 8 |

<br>

### ロード時に参照をそのまま代入するとどうなる？

仮に、ロード時の処理を次のように変更したとします。

```java
playing = saved;
playing.level++;
```

**変更後の実行結果**

```text
ロード前=10
再開後=9
セーブ時=9
```

セーブした時点のレベルまで`9`に変わってしまいました。

`playing = saved;`によって、2つの変数が同じインスタンスを参照するようになったためです。

今回のように、それぞれの状態を独立して管理したい場合は、新しいインスタンスを生成する必要があります。

なお、今回は`int`型のフィールドが1つだけの単純な例です。参照型のフィールドを持つクラスでは、その参照先まで独立させる必要があるかどうかも考える必要があります。

<br><br>

## まとめ

- クラスをもとにインスタンスを生成することをインスタンス化といいます。
- `new`演算子を使用すると、新しいインスタンスを生成できます。
- コンストラクタは、インスタンスの生成時に呼び出され、初期化を行うための仕組みです。
- 参照型の変数同士で代入を行うと、参照がコピーされ、同じインスタンスを共有する場合があります。
- プリミティブ型、文字列リテラル、オートボクシングなど、`new`を明示的に使用する必要がない場面もあります。

<br><br>

## 参考資料

- [Java SE 17 言語仕様 - 4.3.1. Objects（オブジェクトと参照）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-4.html#jls-4.3.1)
- [Java SE 17 言語仕様 - 15.9. Class Instance Creation Expressions（クラスインスタンス生成式）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.9)
- [Java SE 17 言語仕様 - 15.9.4. Run-Time Evaluation of Class Instance Creation Expressions（インスタンス生成式の実行時の評価）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.9.4)
- [Java SE 17 言語仕様 - 8.8. Constructor Declarations（コンストラクタの宣言）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-8.html#jls-8.8)
- [Java SE 17 言語仕様 - 8.8.9. Default Constructor（デフォルトコンストラクタ）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-8.html#jls-8.8.9)
- [Java SE 17 言語仕様 - 3.10.5. String Literals（文字列リテラル）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-3.html#jls-3.10.5)
- [Java SE 17 言語仕様 - 5.1.7. Boxing Conversion（ボクシング変換）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-5.html#jls-5.1.7)
