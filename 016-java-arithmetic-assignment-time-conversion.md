# 【Java入門】計算結果を変数に代入する方法｜時間の変換で学ぶ四則演算と余りの活用

## はじめに

105分の学習時間を「1時間45分」と「1.75時間」の2通りで表示するには、どのような計算が必要でしょうか。

「1時間45分」と表示するには、105を60で割った**商の整数部分と余り**を使います。「1.75時間」と表示するには、同じ割り算で**小数部分まで**求める必要があります。

この記事ではJava 17を基準に、学習時間の集計を例として、計算結果を変数に代入し、次の計算に利用する方法を解説します。

<br><br><br>

## 計算結果を変数に保存する

25分の講義と15分の演習を1セットとして、3セット分の学習時間を計算してみましょう。ここでは、整数を扱う`int`型の変数を使います。

```java
int minutesPerSet = 25 + 15;
int plannedMinutes = minutesPerSet * 3;
```

1行目では、`25 + 15`の計算結果である`40`を、1セットあたりの時間を表す`minutesPerSet`に保存します。

2行目では、その`40`を使って`40 * 3`を計算します。予定時間を表す`plannedMinutes`に入る値は`120`です。

このように、**計算の途中で求めた値に名前を付けると、次の式で何を計算しているのかがわかりやすくなります。**

<br>

### 今回使う5つの算術演算子

数値の計算に使う記号を**算術演算子**といいます。今回は最後の演習だけを省略したとします。5つの演算子を使って、実際の学習時間を順番に求めてみましょう。

| 演算子 | 計算の目的 | 式 | 結果 |
| --- | --- | --- | --- |
| `+`（加算） | 講義と演習の時間を足す | `25 + 15` | 40分 |
| `*`（乗算） | 3セット分の時間を求める | `40 * 3` | 120分 |
| `-`（減算） | 省略した演習の時間を引く | `120 - 15` | 105分 |
| `/`（除算） | 60分が何回分あるか求める | `105 / 60` | 1時間 |
| `%`（剰余） | 60分ずつに分けた余りを求める | `105 % 60` | 45分 |

<br><br>

## 予定時間と実際の学習時間を表示する

予定と実績を後から比較できるように、それぞれの計算結果を別の変数に保存します。

**ファイル名**　`StudyTime.java`

```java
public class StudyTime {
    public static void main(String[] args) {
        int lessonMinutes = 25;
        int practiceMinutes = 15;
        int setCount = 3;

        int minutesPerSet = lessonMinutes + practiceMinutes;
        int plannedMinutes = minutesPerSet * setCount;

        int actualMinutes;
        actualMinutes = plannedMinutes - practiceMinutes;

        int hours = actualMinutes / 60;
        int remainingMinutes = actualMinutes % 60;

        System.out.println("予定は" + plannedMinutes + "分です。");
        System.out.println("実績は" + actualMinutes + "分です。");
        System.out.println(hours + "時間" + remainingMinutes + "分勉強しました。");
    }
}
```

**実行結果**

```text
予定は120分です。
実績は105分です。
1時間45分勉強しました。
```

<br>

### 引き算をしても予定時間が120分のままなのはなぜ？

`actualMinutes = plannedMinutes - practiceMinutes;`の`=`は、右辺の計算結果を左辺の変数に入れる**代入演算子**です。

右辺で`plannedMinutes`の値を読み出し、`120 - 15`を計算します。結果の`105`を代入する先は`actualMinutes`なので、`plannedMinutes`には`120`が残ります。

もし`plannedMinutes = plannedMinutes - practiceMinutes;`と書くと、計算結果が`plannedMinutes`に再代入され、元の予定時間を上書きしてしまいます。

<br>

### 105分を「1時間45分」に分ける仕組み

`int`のような整数型同士で割り算をすると、商の小数部分が0に向かって切り捨てられます。`105 / 60`の結果は`1`です。

残りの時間を分で求めるには、割り算の余りを計算する`%`を使います。`105 % 60`の結果は`45`です。

**1時間分の60分と、余った45分を足すと、元の105分に戻ります。**

<br><br>

## doubleに代入したのに1.0になるのはなぜ？

同じ105分を、小数を使って時間単位で表してみましょう。次のコードでは、どちらの計算結果も、小数を扱える`double`型の変数に保存します。

**ファイル名**　`DecimalHours.java`

```java
public class DecimalHours {
    public static void main(String[] args) {
        int actualMinutes = 105;

        double result1 = actualMinutes / 60;
        double result2 = actualMinutes / 60.0;

        System.out.println(result1 + "時間");
        System.out.println(result2 + "時間");
    }
}
```

**実行結果**

```text
1.0時間
1.75時間
```

<br>

違いは、**割り算をする時点での数値の型**です。

| 右辺の式 | 割り算の結果 | `double`型の変数に入る値 |
| --- | --- | --- |
| `actualMinutes / 60` | 整数の`1` | `1.0` |
| `actualMinutes / 60.0` | 小数の`1.75` | `1.75` |

1つ目の式では、整数同士の割り算が終わってから、結果の`1`が`double`型に変換されます。この時点では、すでに小数部分が失われています。

2つ目の式では、`60.0`が`double`型なので、`actualMinutes`の値も`double`型に変換されてから割り算が行われます。

なお、`1.75`時間の小数部分は`0.75`時間です。`0.75 × 60 = 45`なので、1時間45分と同じ長さです。

<br><br>

## 括弧を付ける位置で予定時間が変わる

最初の例では、1セットの時間と3セット分の予定時間を2行に分けて計算しました。これを1つの式にまとめるときは、**演算子の優先順位**に注意が必要です。

| 式 | 計算の順序 | 結果 |
| --- | --- | --- |
| `25 + 15 * 3` | `25 + 45` | 70分 |
| `(25 + 15) * 3` | `40 * 3` | 120分 |

`*`・`/`・`%`は、`+`・`-`よりも優先されます。括弧がない式では、演習の15分だけが3倍になり、講義は1回分しか含まれません。

講義と演習を合わせて3回繰り返す場合は、`(25 + 15)`のように、先に計算したい部分を括弧で囲みます。

今回の5つの演算子のうち、同じ優先順位のものが続く場合は、左から順にまとまります。例えば、`120 / 60 * 2`は`(120 / 60) * 2`と同じで、結果は`4`です。

<br><br><br>

## 練習問題

### 問題

2分40秒の曲を3回再生します。曲と曲の間には、それぞれ15秒の休憩を入れます。最後の曲が終わった後に休憩はありません。

曲の長さを秒に換算して変数に保存し、休憩を含めた合計時間を「秒」「分と秒」「小数で表した分」の3通りで表示してください。

**期待する実行結果**

```text
合計510秒
8分30秒
8.5分
```

**ヒント**　休憩の回数は、再生回数から1を引くと求められます。

<br>

### 解答例

**ファイル名**　`PlaybackTime.java`

```java
public class PlaybackTime {
    public static void main(String[] args) {
        int songSeconds = 2 * 60 + 40;
        int playCount = 3;
        int breakSeconds = 15;

        int totalSeconds = songSeconds * playCount
                + breakSeconds * (playCount - 1);

        int minutes = totalSeconds / 60;
        int remainingSeconds = totalSeconds % 60;
        double decimalMinutes = totalSeconds / 60.0;

        System.out.println("合計" + totalSeconds + "秒");
        System.out.println(minutes + "分" + remainingSeconds + "秒");
        System.out.println(decimalMinutes + "分");
    }
}
```

1曲は160秒なので、3回で480秒です。休憩時間は`15 * (3 - 1)`で30秒となり、合計は510秒です。

合計を`totalSeconds`に保存しておけば、曲の長さや休憩時間をもう一度足し直すことなく、同じ値を使って3通りの表示ができます。

<br><br>

## まとめ

- `=`の右辺で計算した結果は、左辺の変数に代入されます。
- 元の値を残したいときは、計算結果を別の変数に保存します。
- 整数の`/`と`%`を組み合わせると、合計時間を「時間と分」や「分と秒」に分けられます。
- 小数部分が必要なときは、割り算をする時点で一方を`double`型にする方法があります。
- `*`・`/`・`%`は`+`・`-`より優先されます。先に足したり引いたりしたい部分は括弧で囲みます。

<br><br>

## 参考資料

- [Java SE 17 言語仕様 - 15.26.1. Simple Assignment Operator（単純代入）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.26.1)
- [Java SE 17 言語仕様 - 15.17. Multiplicative Operators（乗算・除算・剰余）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.17)
- [Java SE 17 言語仕様 - 15.18. Additive Operators（加算・減算）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.18)
- [Java SE 17 言語仕様 - 5.6. Numeric Contexts（数値の型変換）](https://docs.oracle.com/javase/specs/jls/se17/html/jls-5.html#jls-5.6)
