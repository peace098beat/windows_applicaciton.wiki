

## Youtubeチュートリアル
[C# Audio Tutorial 1 - Wave File with NAudio](https://www.youtube.com/watch?v=6XvWRzWzgNI&t=26s)  
```cs
using System;
using System.Windows.Forms;

namespace Tutorial1
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }


        private void Form1_Load(object sender, EventArgs e)
        {
            button_PauseWav.Enabled = false;

        }

        private NAudio.Wave.WaveFileReader wave = null;

        private NAudio.Wave.DirectSoundOut output = null;

        private void button_OpenWav_Click(object sender, EventArgs e)
        {
            OpenFileDialog open = new OpenFileDialog();
            open.Filter = "Wave File (*.wav,*.WAV) |*.wav;*.WAV;|All files (*.*)|*.*";

            if (open.ShowDialog() != DialogResult.OK) return;

            DisposeWave();

            wave = new NAudio.Wave.WaveFileReader(open.FileName);
            output = new NAudio.Wave.DirectSoundOut();
            output.Init(new NAudio.Wave.WaveChannel32(wave));
            output.Play();

            button_PauseWav.Enabled = true;
        }

        private void button_PauseWav_Click(object sender, EventArgs e)
        {
            if (output != null)
            {
                if (output.PlaybackState == NAudio.Wave.PlaybackState.Playing)
                    output.Pause();
                else if (output.PlaybackState == NAudio.Wave.PlaybackState.Paused)
                    output.Play();
            }
        }

        private void DisposeWave()
        {
            if (output != null)
            {
                if (output.PlaybackState == NAudio.Wave.PlaybackState.Playing) output.Stop();
                output.Dispose();
                output = null;
            }
            if (wave != null)
            {
                wave.Dispose();
                wave = null;
            }
        }
        private void Form1_FormClosing(object sender, FormClosingEventArgs e)
        {
            this.DisposeWave();
        }
    }
}

```

[C# Audio Tutorial 2 - MP3/WAV File with NAudio](https://www.youtube.com/watch?v=2ij2vqgprU0)  
[C# Audio Tutorial 3 - Convert MP3 File to Wave File](https://www.youtube.com/watch?v=l9sT26LEiD4)  
[C# Audio Tutorial 4 - Custom WaveStream Object](https://www.youtube.com/watch?v=Tumpkl-xJuA)  
[C# Audio Tutorial 5 - EffectStream Part 1](https://www.youtube.com/watch?v=CFUBse8Rjko)  
[C# Audio Tutorial 6 - Audio Loopback using NAudio](https://www.youtube.com/watch?v=BjnTgIdTXwI&t=481s)  
[C# Audio Tutorial 7 : Recording to a Wave File](https://www.youtube.com/watch?v=FxWj5eK9r_k)  
[C# Audio Tutorial 8 - EffectStream Part 2](https://www.youtube.com/watch?v=LbYuIjQD0Bk)  
[C# Audio Tutorial 9 - EffectStream Part 3 (Echo!)](https://www.youtube.com/watch?v=ZiIJRvNx2N0)  
[C# Audio Tutorial 10 - Plotting Audio Waveforms](https://www.youtube.com/watch?v=ZnFoVuOVrUQ)  
[C# Audio Tutorial 11 - Plotting Audio Waveforms Part 2](https://www.youtube.com/watch?v=BP2MhB2KQe0)  