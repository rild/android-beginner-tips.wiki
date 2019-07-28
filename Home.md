Welcome to the android-beginner-tips wiki!

#
## カウントアプリ

<details><summary>10回カウントしたら色が変わるようにする</summary><div>

### Before

```java:MainActivity.java
public void plus(View v) {
    number = number + 1; // カウントを１増やす
    textView.setText(String.valueOf(number); // 画面に数字を表示させる
}
```

### Before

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

