
## [.NETで音声処理を試してみる NAudio編 第1回](http://ouranos.sakura.ne.jp/wordpress/2017/03/07/net%E3%81%A7%E9%9F%B3%E5%A3%B0%E5%87%A6%E7%90%86%E3%82%92%E8%A9%A6%E3%81%97%E3%81%A6%E3%81%BF%E3%82%8B-naudio%E7%B7%A8-%E7%AC%AC1%E5%9B%9E/)
>NAudioはマイクからの入力やスピーカーへの出力をキャプチャしてファイルに出力したりできます。
そうです。録音ソフトを作成できます。今回は、ヘッドフォンやスピーカーへの出力をファイルに書き出すサンプルを作りました。

MMDeviceEnumerator, DataAvailable, WasapiLoopbackCapture, WaveFileWriter, 

```cs
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using NAudio.CoreAudioApi;
using NAudio.Wave;

namespace NAudioDemo.Models
{

    public sealed class AudioOutputWriter : IDisposable
    {

        #region イベント

        public event EventHandler<WaveInEventArgs> DataAvailable;

        #endregion

        #region フィールド

        private readonly string _FileName;

        private WasapiLoopbackCapture _WaveIn;

        private Stream _Stream;

        private WaveFileWriter _WaveFileWriter;

        #endregion

        #region コンストラクタ

        public AudioOutputWriter(string fileName, MMDevice device)
        {
            if (device == null)
                throw new ArgumentNullException(nameof(device));

            this._FileName = fileName;
            this._WaveIn = new WasapiLoopbackCapture(device);
            this._WaveIn.DataAvailable += this.WaveInOnDataAvailable;
            this._WaveIn.RecordingStopped += this.WaveInOnRecordingStopped;

            this._Stream = new FileStream(fileName, FileMode.Create, FileAccess.Write, FileShare.Write);
            this._WaveFileWriter = new WaveFileWriter(this._Stream, this._WaveIn.WaveFormat);
        }

        #endregion

        #region プロパティ

        public bool IsRecording
        {
            get;
            private set;
        }

        #endregion

        #region メソッド

        public void Start()
        {
            this.IsRecording = true;
            this._WaveIn.StartRecording();
        }

        public void Stop()
        {
            this.IsRecording = false;
            this._WaveIn.StopRecording();
        }

        #region オーバーライド
        #endregion

        #region イベントハンドラ

        private void WaveInOnRecordingStopped(object sender, StoppedEventArgs e)
        {
            if (this._WaveFileWriter != null)
            {
                this._WaveFileWriter.Close();
                this._WaveFileWriter = null;
            }

            if (this._Stream != null)
            {
                this._Stream.Close();
                this._Stream = null;
            }

            this.Dispose();
        }

        private void WaveInOnDataAvailable(object sender, WaveInEventArgs e)
        {
            this._WaveFileWriter.Write(e.Buffer, 0, e.BytesRecorded);
            this.DataAvailable?.Invoke(this, e);
        }

        #endregion

        #region ヘルパーメソッド
        #endregion

        #endregion

        #region IDisposable メンバー

        public void Dispose()
        {
            this._WaveIn.DataAvailable -= this.WaveInOnDataAvailable;
            this._WaveIn.RecordingStopped -= this.WaveInOnRecordingStopped;

            this._WaveIn?.Dispose();
            this._WaveFileWriter?.Dispose();
            this._Stream?.Dispose();
        }

        #endregion

    }

}
```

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