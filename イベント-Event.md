
```cs
// イベント処理用のデリゲート
// データを持たないイベントデリゲートの宣言
//ここでは"Time"というイベントデリゲートを宣言する
public event EventHandler UpdateSignal;


private void button_OK_Click(object sender, EventArgs e)
{

    string _coins = (string)comboBox1.Items[comboBox1.SelectedIndex];

    string[] coins = _coins.Split('/');

    ReturnValues["PrimaryCoin"] = coins[0]; //ETH
    ReturnValues["SlaveCoin"] = coins[1]; //BTC

    // 発行
    this, EventArgs.Empty);

    this.Close();
}

```