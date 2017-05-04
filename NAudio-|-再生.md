## NAudioデモ参照(SimplePlaybackDemo)

```cs
using NAudio.Wave;
using System;
using System.Windows.Forms;

namespace WindowsFormsApp3
{
    public partial class Form1 : Form
    {
        String SAMPLE_WAV = @"sample-music-16bit-441kHz_01.wav";
        AudioFileReader reader;

        private IWavePlayer wavePlayer;
        private AudioFileReader file;
        private string fileName;


        public Form1()
        {
            InitializeComponent();

            InitializeDeviceCombo();

            this.Disposed += new EventHandler(SimplePlaybackPanel_Disposed);

            this.timer1.Interval = 250;
            this.timer1.Tick += new EventHandler(timer1_Tick);
        }

        private static string FormatTimeSpan(TimeSpan ts)
        {
            return string.Format("{0:D2}:{1:D2}", (int)ts.TotalMinutes, ts.Seconds);
        }

        void timer1_Tick(object sender, EventArgs e)
        {
            if (file != null)
            {
                labelNowTime.Text = FormatTimeSpan(file.CurrentTime);
                labelTotalTime.Text = FormatTimeSpan(file.TotalTime);
            }
        }

        /// <summary>
        /// 再生
        /// </summary>
        private void button2_Click(object sender, EventArgs e)
        {
            //reader = new NAudio.Wave.AudioFileReader(SAMPLE_WAV);
            this.wavePlayer = CreateWavePlayer();
            this.file = new AudioFileReader(SAMPLE_WAV);
            this.file.Volume = 1.0f;

            this.wavePlayer.Init(this.file);
            this.wavePlayer.PlaybackStopped += new EventHandler<StoppedEventArgs>(wavePlayer_PlaybackStopped);
            this.wavePlayer.Play();

            timer1.Enabled = true;

        }

        private IWavePlayer CreateWavePlayer()
        {
            return new WaveOut();
        }

        void wavePlayer_PlaybackStopped(object sender, EventArgs e)
        {
            // we want to be always on the GUI thread and be able to change GUI components
            System.Diagnostics.Debug.Assert(!this.InvokeRequired, "PlaybackStopped on wrong thread");
            // we want it to be safe to clean up input stream and playback device in the handler for PlaybackStopped
            //CleanUp();
            //EnableButtons(false);
            //timer1.Enabled = false;
            //labelNowTime.Text = "00:00";
            MessageBox.Show("Stoopeeeed!");
        }

        /// <summary>
        /// Dispose
        /// </summary>
        void SimplePlaybackPanel_Disposed(object sender, EventArgs e)
        {
            //CleanUp();
        }


        /// <summary>
        /// コンボボックス
        /// </summary>
        private void InitializeDeviceCombo()
        {
            for (int device_id = 0; device_id < WaveOut.DeviceCount; device_id++)
            {
                var capabilities = WaveOut.GetCapabilities(device_id);
                comboBox1.Items.Add(string.Format("Device {0} ({1})", device_id, capabilities.ProductName));
            }
            if (comboBox1.Items.Count > 0)
            {
                comboBox1.SelectedIndex = 0;
            }
        }

        private void comboBox1_SelectedIndexChanged(object sender, EventArgs e)
        {

        }
    }
}

```
