## Cult Chrome LUT
Cult Chrome LUTは、クラシッククローム風の色味を目指した自作の3D LUT（.cube）です。実際のカメラで撮ったサンプルをもとに、スタンダード設定との色の差を測って作成しました。スタンダード設定で撮ったJPEG写真に適用することを想定しています。画像編集・動画編集アプリでも使えます。   
  
  [Cult Chrome LUT](https://github.com/thrashem/Cult-Chrome-LUT/blob/main/CultChromeLUT.png)
  
下記は適用サンプルです。  
左から、Standard、Classic Chrome、StandardにCult Chromeを適用したものです。  
  
![sample1](https://github.com/thrashem/Cult-Chrome-LUT/blob/main/CultChromeLUT_sample1.jpg?raw=true)
  
![sample2](https://github.com/thrashem/Cult-Chrome-LUT/blob/main/CultChromeLUT_sample2.jpg?raw=true)

ffmpegでの使用例：  
`ffmpeg -y -i DSC00001.JPG -vf "lut3d=CultChromeLUT.cube" -q:v 1 DSC00001_LUT.JPG`  
  
EXIFがリセットされますので、必要なら、exiftoolなどでオリジナルからコピーしてください。  
`exiftool -overwrite_original -TagsFromFile DSC00001.JPG -all:all -Orientation= DSC00001_LUT.JPG`

## Windowsアプリ版
LUTを写真に一括適用できるWindowsアプリ「Cult Chrome」をMicrosoft Storeで公開しています（無料）。  
Cult Chrome LUTを同梱し、任意の.cube LUTにも切り替えられます。フォルダごとの一括適用、適用強度の調整、EXIFの保持に対応しています。

- Microsoft Store: https://apps.microsoft.com/detail/9N35S0SB7F0S
- 紹介ページ: https://m55.jp/cult-chrome/
- winget: `winget install --id 9N35S0SB7F0S --source msstore`
