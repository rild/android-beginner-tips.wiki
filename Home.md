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