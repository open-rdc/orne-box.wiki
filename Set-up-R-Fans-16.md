## R-Fans-16のセットアップ方法 

## はじめに
* 製品に付属しているUSBメモリにROSドライバとマニュアルがあります．詳細はそこを確認してください．
* R-Fans-16の動作電圧は**9~36V**です．推奨電圧は12Vです． 

## セットアップ
1. Jetson AGX XavierのROSのワークスペースに[このリポジトリ](https://github.com/BluewhaleRobot/rfans_driver)をクローンします．
```
cd ~/catkin_ws/src
git clone https://github.com/BluewhaleRobot/rfans_driver.git
```  
2. ビルドします．
```
cd ~/catkin_ws
catkin build
```
3. rfans_driver内のlaunchファイルに書かれているmodelを**R-Fans-16**に書き換えてください．
4. ノードを起動します．
```
roslaunch rfans_driver node_manager.launch
```
5. rvizを起動して動作確認をします．rvizで点群を可視化するためにはglobal_frameを**world**に設定して，addボタンを押して追加すると見ることができます．  
動作確認の様子: https://youtu.be/bvi28ZU9-d0

