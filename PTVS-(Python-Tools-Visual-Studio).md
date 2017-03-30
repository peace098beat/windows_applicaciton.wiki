
## VS2013へのインストール 

* [PTVS 2.2.2](https://github.com/Microsoft/PTVS/releases/v2.2.2)のmsiを使ってインストール

*  Download	Type	Size (KB)
    * Python Tools for VS 2015
    * Python Tools for VS 2013 <=これをダブルクリック
    * Sample Pack	VSIX	1606KB
    * Machine Learning Pack	VSIX	105KB


## IronPythonを動かす
(間違い)IronPythonは2.7でしか動かない．Anacondaで2.7系の仮想環境を作るしかない

ダウンロードしたIronPython 2.7を，新しいインタプリタに設定してあげる．

C#のコンソールアプリケーションを立ち上げる．IronPython.dllとIronMath.dllを参照する．
pythonファイルを作る．

```
using System;
using IronPython.Hosting;
namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {

            PythonEngine pe = new PythonEngine();

            int length = 3;

            pe.Globals.Add("Length", length);

            String ScriptFilePath = @"E:\WindowsAppl\ConsoleApplication1\ipy_sample1.py";

            pe.ExecuteFile(ScriptFilePath);

            int ret = pe.EvaluateAs<int>("Length");


        }
    }
}

```

```python

Length = Length*10

```
## 参考
* [C# から Iron Python を呼び出す。 1.0 と 2.0 で変わってる！](http://odashinsuke.hatenablog.com/entry/20090825/1251153985)


#### (備忘録) VS2015ダウンロードURL
https://www.microsoft.com/ja-jp/download/details.aspx?id=48146