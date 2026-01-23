## Cult Chrome LUT
Cult Chrome LUTは、画像編集や動画編集アプリでの使用を想定したルックアップテーブル(LUT)です。  
[Cult Chrome LUT](https://github.com/thrashem/Cult-Chrome-LUT/blob/main/CultChromeLUT.png)
  
下記は適用サンプルです。  
左から、Standard、Classic Chrome、StandardにCult Chromeを適用したものです。  
  
![sample1](https://github.com/thrashem/Cult-Chrome-LUT/blob/main/CultChromeLUT_sample1.jpg?raw=true)
  
![sample2](https://github.com/thrashem/Cult-Chrome-LUT/blob/main/CultChromeLUT_sample2.jpg?raw=true)

ffmpegでの使用例：  
`ffmpeg -y -i DSC00001.JPG -vf "lut3d=CultChromeLUT.cube" -q:v 1 DSC00001_LUT.JPG`  
  
EXIFがリセットされますので、必要なら、exiftoolなどでオリジナルからコピーしてください。  
`exiftool -overwrite_original -TagsFromFile DSC00001.JPG -all:all -Orientation= DSC00001_LUT.JPG`
