# 信号処理

## Signalクラス
http://accord-framework.net/docs/html/T_Accord_Audio_Signal.htm

```cs
// create an empty audio signal 
Signal signal = new Signal( channels, length, sampleRate, format );
Copy
float[,] data = 
{
    {  0.00f, 0.2f  },
    {  0.32f, 0.1f  },
    {  0.22f, 0.2f  },
    {  0.12f, 0.42f },
    { -0.12f, 0.1f  },
    { -0.22f, 0.2f  },
};

// or create an audio signal from an array of audio frames
Signal target = Signal.FromArray(data, sampleRate: 8000);
```