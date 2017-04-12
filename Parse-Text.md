テキストをパースする．
愚直にやるならTextParserを使う．

## 
```cs

        private void openToolStripMenuItem_Click(object sender, EventArgs e)
        {

            //ストップウォッチを開始する
            sw.Start();

            // 圧力ファイルを開く
            if (openFileDialog_pressure.ShowDialog() != DialogResult.OK) return;


            // ファイル名描画
            label1.Text = openFileDialog_pressure.FileName;

            // Open CSV: http://stackoverflow.com/questions/18806757/parsing-csv-file-into-2d-array

            string filePath = openFileDialog_pressure.FileName;
            StreamReader sr = new StreamReader(filePath);
            var lines = new List<string[]>();



            while (!sr.EndOfStream)
            {
                string[] Line = sr.ReadLine().Split(null);

                if (Line[0].StartsWith("BEGIN_DATA"))
                {
                    textBox1.Text = string.Format("BEGIN_DATA");

                    while (true)
                    {
                        string[] DLine = sr.ReadLine().Split(null);
                        if (DLine[0].StartsWith("END_DATA")) break;
                        lines.Add(DLine);
                    }
                }
            }

            var data = lines.ToArray();


            //ストップウォッチを止める
            sw.Stop();
            textBox1.Text = string.Format("{0}", sw.Elapsed);
        }
```

## TextParser

200000行のデータだと30秒かかった
```cs

        private void _openToolStripMenuItem_Click(object sender, EventArgs e)
        {


            // 圧力ファイルを開く
            if (openFileDialog_pressure.ShowDialog() == DialogResult.OK)
            {
                //ストップウォッチを開始する
                sw.Start();

                // ファイル名描画
                label1.Text = openFileDialog_pressure.FileName;

                //MICデータ
                //var mic1 = 

                // パーサー
                TextFieldParser parser = new TextFieldParser(openFileDialog_pressure.FileName);
                parser.TextFieldType = FieldType.Delimited; // 区切られている
                parser.SetDelimiters("\t"); // タブ区切り(TSVファイルの場合)

                // バッファ
                int number_of_points = 0;
                int num_row = 0;
                int num_channels = 8;
                int count_data = 0;

                double[][] mics = new double[num_channels][];

                //フラグ
                string state = "";

                // メインループ
                while (parser.EndOfData == false)
                {
                    if (num_row % 1000 == 0)
                    {
                        label1.Text = num_row.ToString();
                        // 随時処理
                        Application.DoEvents();
                    }
                    // 一行読み込む
                    string[] column = parser.ReadFields();

                    /*************************************************************/
                    // 状態判定
                    /*************************************************************/
                    if (column[0].StartsWith("BEGIN_HEADER")) { state = "HEADER"; continue; }
                    else if (column[0].StartsWith("END_HEADER")) { state = ""; continue; }
                    else if (column[0].StartsWith("BEGIN_INFO")) { state = "INFO"; continue; }
                    else if (column[0].StartsWith("END_INFO")) { state = ""; continue; }
                    else if (column[0].StartsWith("BEGIN_DATA")) { state = "DATA"; continue; }
                    else if (column[0].StartsWith("END_DATA")) { state = ""; continue; }

                    /*************************************************************/
                    // -- 総列数を取得
                    /*************************************************************/
                    else if (column[0].StartsWith("Number_of_points"))
                    {
                        number_of_points = int.Parse(column[1]);

                        // リスト初期化
                        for (int i = 0; i < num_channels; i++) mics[i] = new double[number_of_points];

                        // もし行数が0以下ならエラー
                        if (number_of_points <= 0) { MessageBox.Show("圧力ファイルの行数が0です"); }
                        // ループ終了
                        continue;

                    } // 総列数を取得

                    /*************************************************************/
                    /*************************************************************/
                    else if (state == "DATA")
                    {
                        for (int i = 0; i < number_of_points; i++)
                        {
                            // 一行分をmics配列に格納
                            for (int j = 0; j < num_channels; j++)
                            {
                                mics[j][i] = double.Parse(column[j]);
                            }
                        }

                    }

                    num_row++; // 読み込んだ行数
                    label2.Text = num_row.ToString();

                    //// デバッグ表示
                    //for (int i = 0; i < column.Length; i++)
                    //{
                    //    textBox1.Text += ", "+ column[i] ;
                    //}

                    //textBox1.Text += "===\r\n";


                    // 随時処理
                    //Application.DoEvents();
                    //Thread.Sleep(0);
                }

                //ストップウォッチを止める
                sw.Stop();

                //結果を表示する
                Debug.WriteLine(sw.Elapsed);

                textBox1.Text = string.Format("{0}", sw.Elapsed);

            }
        } // openToolStripMenuItem_Click

```