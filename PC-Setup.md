
ORNE-boxに乗せるPCの環境構築を行うページです.

ROSのバージョン:noetic
* catkin buildを使用するためにpython3-catkin-toolsをインストールします.

> ```
> sudo apt update && sudo apt install python3-catkin-tools python3-vcstool wget
> ```
* ORNE用のワークスペースを作成します
> ```
> mkdir -p ~/orne_ws/src
> ```
> ```
> cd ~/orne_ws
> ```
* ORNE-boxのgithubからソースコードをダウンロードしてきます.
> ```
> wget -P src/
> ```
> ```
> https://raw.githubusercontent.com/open-rdc/orne-box/IGC8810-patch-1/orne_box_pkgs.install
> ```
> ```
> vcs import --recursive src < src/orne_box_pkgs.install
> ```
> ```
> vcs pull src
> ```
> ```
> rosdep update
> ```
> ```
> rosdep install --from-paths src --ignore-src --rosdistro $ROS_DISTRO -y
> ```
> ```
> catkin config -DCMAKE_BUILD_TYPE=Release
> ```
* ビルドします
> ```
> catkin build
> ```
> ```
> echo "source ~/orne_ws/devel/setup.bash" >> ~/.bashrc
> ```