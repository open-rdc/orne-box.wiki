# Setup VNCsever for ORNE-box PC
## ディスプレイマネージャーの変更

> ```
>  sudo apt install lightdm
> ```

## X11vncのインストール

> ```
>   sudo apt install x11vnc
> ```

## VNXserver自動起動

> ```
>   cd /etc/sytemd/system
>   mkdir x11vnc.service
>   sudo vim x11vnc.service
> ```
### x11vnc.serviceに記入
> ```
> [Unit]
> Description=x11vnc (Remote access)
> After=network-online.target
> 
> [Service]
> Type=simple
> ExecStart=/usr/bin/x11vnc -usepw -rfbauth /home/orne-box2/.vnc/passwd -forever -noxdamage -repeat -shared  
> ExecStop=/bin/kill -TERM $MAINPID
> ExecReload=/bin/kill -HUP $MAINPID
> KillMode=control-group
> Restart=on-failure
> 
>  [Install]
>  WantedBy=graphical.target
>  ```

### systemdへ登録し起動
>  ```
> sudo systemctl daemon-reload
> sudo systemctl enable x11vnc
> sudo systemctl start x11vnc
>  ```