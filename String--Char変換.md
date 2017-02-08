```cpp
// CONVERT::  String ^s => Char str
String ^ sFilename = this->openFileDialog_waveOpen->FileName;
pin_ptr<const wchar_t> wch = PtrToStringChars(sFilename);
size_t convertedChars = 0;
size_t  sizeInBytes = ((sFilename->Length + 1) * 2);
errno_t err = 0;

char    *cFilename = (char *)malloc(sizeInBytes);

err = wcstombs_s(&convertedChars,
                 cFilename, sizeInBytes,
                 wch, sizeInBytes);
```
