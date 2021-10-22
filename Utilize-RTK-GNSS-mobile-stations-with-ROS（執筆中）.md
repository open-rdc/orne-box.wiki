### はじめに
* GNSS受信モジュールのUblox ZED-F9Pを使ってRTK測位を行う方法をまとめたページです.
* このページは[Ublox ZED-F9P RTK-GNSS 移動局を ROS で使用](https://qiita.com/k-koh/items/8fd8ef6310e4f40fa536)を参考にしています.
---
### 動作確済の環境
* GALLERIA　GCR2070RGF-QC
> * Ubuntu 18.04
> * RTKLIB 2.4.3 b33
> * ROS melodic
* Ublox ZED-F9P (GNSS受信モジュール)
* Ntripサーバ　(www.rtk2go.com) 
* Ublox ROS package
---
### 使用パッケージ
* [RTKLIB](https://github.com/tomojitakasu/RTKLIB)
* [ublox ROS package](https://github.com/KumarRobotics/ublox)
---
### 使用方法
1.RTKLIBの導入
* RTKLIBをビルドする
```
git clone -b rtklib_2.4.3 https://github.com/tomojitakasu/RTKLIB.git
cd RTKLIB/lib/iers/gcc/
make   
cd RTKLIB/app/consapp
make  
```
**注意**
``` 
git clone -b rtklib_2.4.3 https://github.com/tomojitakasu/RTKLIB.git
```
はそのままコピペするとうまく行かないことがあるので、GithubのURL部分は一度[RTKLIB](https://github.com/tomojitakasu/RTKLIB)に飛んでリンクをコピーすること.

* Ntripサーバから基準局情報を取得する
```
cd str2str/gcc
./str2str -in ntrip://rtk2go.com:2101/[基準局のMountPoint] -out serial://ttyACM0:230400
```
> * 基準局のMountPointは[善意の基準局掲示板](https://rtk.silentsystem.jp)等を参照
> * 接続先、ボーレートは要確認のこと

2.ublox ROS packageの導入


