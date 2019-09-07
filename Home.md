#

## 一般

### 画面を移動させる

<details><summary>Stage1ActivityからStage2Activityに移動する</summary><div>

```Stage1Activity.java

public void moveToNextStage(View v) {
    Intent intent = new Intent(this, Stage2Activity.class);
    startActivity(intent);
}
```

</div></details>


## カウントアプリ

<details><summary>10回カウントしたら色が変わるようにする</summary><div>

### Before

```java:MainActivity.java
public void plus(View v) {
    number = number + 1; // カウントを１増やす
    textView.setText(String.valueOf(number); // 画面に数字を表示させる
}
```

### After

```java:MainActivity.java
public void plus(View v) {
    number = number + 1; // カウントを１増やす
    
    if (number > 9) {
        // もし number が 9 よりも大きくなったら
        textView.setTextColor(Color.RED);
    }

    textView.setText(String.valueOf(number); // 画面に数字を表示させる
}
```

</div></details>


<details><summary>カウントアプリでメソッドを作って、使う</summary><div>

onClick に設定するものも「自分で設定したメソッド」ではあるものの、自分で作って使うには初めは難しいので別のメソッドを作ってみる

### int 型の引数を受け取って textView に表示させる

```java:MainActivity.java
public void displayNumber(int number) {
    textView.setText(String.valueOf(number));
}

// setText の引数として int 型を渡すとエラーで落ちてしまう
// そこで、 String.valueOf で int 型の値である number を String 型に変換する
// String numberString = String.valueOf(number);

```

### String 型の引数を受け取って textView に表示させる

```java:MainActivity.java
public void displayMessage(String message) {
    textView.setText(message);
}

// String 型の message は変換なしで setText の引数に設定できる
```


### int 型の引数を二つ受け取って、合計した値を textView に表示させる

```java:MainActivity.java
public void displayNumberSum(int number1, int number2) {
    int numberSum = number1 + number2;
    textView.setText(String.valueOf(numberSum));
}
```

### int 型の引数を二つ受け取って、戻り値として返す

```java:MainActivity.java
public void displayNumberSum(int number1, int number2) {
    int numberSum = number1 + number2;
    return numberSum;
}
```

</div></details>

# markdown 備忘録

要約

```
<details><summary></summary><div>

</div></details>
```


色を変える

```
<span style="color: red; ">赤</span>
```