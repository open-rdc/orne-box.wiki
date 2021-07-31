## R-Fans-16のセットアップ方法 

## はじめに
* 製品に付属しているUSBメモリにROSドライバとマニュアルがあります．詳細はそこを確認してください．
* R-Fans-16の動作電圧は**9~36V**です．推奨電圧は12Vです． 

## セットアップ
1. 製品付属のUSBメモリにR-Fans-ROS-Driver_vx.x.xというROSパッケージが入ったフォルダがあります．そのフォルダの中に入っているROSDriver.zipを展開して，そのフォルダをワークスペース内(例：catkin_ws/src)に移動させてください.

```
cd /your/path/to/R-Fans-ROS-Driver_vx.x.x
unzip ROSDriver.zip
mv ROSDriver ~/catkin_ws/src
```

2. 依存するライブラリをインストールします．
```
sudo apt-get install libpcap-dev
```
3. ビルドします．
```
cd ~/catkin_ws
catkin build
```
4. rfans_driver内のlaunchファイルに書かれているmodelを**R-Fans-16**に書き換えてください．
5. ノードを起動します．
```
roslaunch rfans_driver node_manager.launch
```
6. rvizを起動して動作確認をします．rvizで点群を可視化するためにはglobal_frameを**world**に設定して，addボタンを押して追加すると見ることができます．  
動作確認の様子: https://youtu.be/bvi28ZU9-d0

