## 开启谱面共享

<img width="497" height="602" alt="image" src="https://github.com/user-attachments/assets/b3dce239-3b28-4e30-881d-eed67c9b7f13" />
<img width="707" height="602" alt="image" src="https://github.com/user-attachments/assets/ea7bf987-b735-4f22-9ee4-9884792d38cc" />

在打开一个铺面后，通过 文件->开启谱面共享 来将自己的谱面共享到局域网连接，之后，大部分对于谱面的操作将被禁用，只能修改当前难度的谱面内容。标题会有Share字样，在下方的状态栏将会显示ip和端口，对于连接将在后面叙述。

## 连接到谱面共享

<img width="186" height="153" alt="image" src="https://github.com/user-attachments/assets/6eb2acc0-4f09-4634-81d4-a59955b0ef11" />

通过 文件->连接到谱面共享 打开连接配置窗口，在这里输入IP和端口即可连接到谱面共享，此时共享的人会在状态栏看到你加入的提示信息，并且你的光标将会出现在他的屏幕上（同理，你也能看到他的）

<img width="705" height="570" alt="image" src="https://github.com/user-attachments/assets/8f3d10bb-86d1-47f2-b52c-d9948adfc728" />

## 连接问题

### 局域网连接
直接把状态栏的IP发给朋友即可。

### 异地连接
**虚拟局域网**：我更推荐使用Radmin VPN搞虚拟局域网来连接，当你和一起写谱的那位物理距离不算特别远时还是可以的。此时你会在状态栏中看到一个 **非192.168开头** 的IP地址，直接把这一串发给你的朋友就可以让他连上啦。

**内网穿透**：只测试了Sakura Frp，但理论都支持，请记住关闭自动https相关的功能！

## 一些可能需要注意的小细节

开启/连接后将会在Majdata目录下创建Sharing文件，里面是临时的track.mp3和majSetting.json，你可以随时删掉它。

节省流量，传输只会传输谱面必要数据，pv/bg是不会同步的。

文件的保存状态是全局同步的，如果客户端按下保存，将会发送请求让服务端将谱面保存回谱面文件夹。

请不要把你的重要文件放在谱面所在的文件夹！共享时你的文件夹内容是公开的。

请不要一瞬间做太大的更改！这个更改会延迟特别久，十几二十秒！