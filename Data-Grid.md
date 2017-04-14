

* [[C#] データグリッドビュー (DataGridView) の使用](https://code.msdn.microsoft.com/windowsapps/WindowsForm-howto-886e7d03)
ボタン複合型グリッドの基本説明

* [10 行でズバリ!! 複合 Grid の作成 (C#)](https://code.msdn.microsoft.com/10-Grid-C-509464bc)
ボタン・チェックボックス・等の複合グリッドの基本説明


* [DOBON.NET > プログラミング道 > .NET Tips > DataGridView](http://dobon.net/vb/dotnet/datagridview/index.html)
安定のドボンネット

```cs
public Form1() 
{ 
    InitializeComponent(); 
 
    // DataGridView にデータを追加 
    this.dataGridView1.Rows.Add("削除", "山田　太郎", 28); 
    this.dataGridView1.Rows.Add("削除", "鈴木　衛", 47); 
    this.dataGridView1.Rows.Add("削除", "斉藤　花子", 32); 
    this.dataGridView1.Rows.Add("削除", "田中　美恵", 50); 
}
```