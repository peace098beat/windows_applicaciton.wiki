
## [.NETで音声処理を試してみる NAudio編 第1回](http://ouranos.sakura.ne.jp/wordpress/2017/03/07/net%E3%81%A7%E9%9F%B3%E5%A3%B0%E5%87%A6%E7%90%86%E3%82%92%E8%A9%A6%E3%81%97%E3%81%A6%E3%81%BF%E3%82%8B-naudio%E7%B7%A8-%E7%AC%AC1%E5%9B%9E/)
>NAudioはマイクからの入力やスピーカーへの出力をキャプチャしてファイルに出力したりできます。
そうです。録音ソフトを作成できます。今回は、ヘッドフォンやスピーカーへの出力をファイルに書き出すサンプルを作りました。

## [【C#】PCのマイクで拾った音をPepperに送って再生させる【qi Framework】](http://www.baku-dreameater.net/archives/10441)
>C#で声の入力を拾う方法ですが、音声出力のプログラムでもお世話になったNAudioは当然と言わんばかりに音声入力にも対応しているため、再びNAudioを使います。入力を拾うにはWaveInEventクラスを利用すればよく、使い方もそんなに複雑ではありません。例えばPCにマイク入力を入れ、そのままエコーバック的に出力する場合は次のようなコードを書きます。

WaveInEvent, DataAvailable, StartRecording, StopRecording

```cs
using (var waveIn = new WaveInEvent())
{
    waveIn.DataAvailable += (_, e) =>
    {
        //byte[]であるe.Bufferのうち先頭からe.BytesRecorded個が有効な録音データなので
        //それを使って何かする
    };
    //音声の取得開始
    waveIn.StartRecording();
 
    //他の処理
 
    //終了
    waveIn.StopRecording();
}
```