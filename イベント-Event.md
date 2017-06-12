
```cs
// イベント処理用のデリゲート
// データを持たないイベントデリゲートの宣言
//ここでは"Time"というイベントデリゲートを宣言する
public event EventHandler UpdateSignal;


private void button_OK_Click(object sender, EventArgs e)
{
    // 発行
    UpdateSignal(this, EventArgs.Empty);

    this.Close();
}

```