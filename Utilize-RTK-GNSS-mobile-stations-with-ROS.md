### はじめに
* GNSS受信モジュールのUblox ZED-F9Pを使ってRTK測位を行う方法をまとめたページです.
* このページは[Ublox ZED-F9P RTK-GNSS 移動局を ROS で使用](https://qiita.com/k-koh/items/8fd8ef6310e4f40fa536)を参考にしています.

### 動作確済の環境
* GALLERIA　GCR2070RGF-QC
> * Ubuntu 18.04
> * RTKLIB 2.4.3 b33
> * ROS melodic
* Ublox ZED-F9P (GNSS受信モジュール)
* Ntripサーバ　(www.rtk2go.com) 
* Ublox ROS package

### 使用パッケージ
* [RTKLIB](https://github.com/tomojitakasu/RTKLIB)
* [ublox ROS package](https://github.com/KumarRobotics/ublox)