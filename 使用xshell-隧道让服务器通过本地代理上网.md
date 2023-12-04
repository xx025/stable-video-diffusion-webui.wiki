


Xshell 免费版本:https://www.xshell.com/zh/free-for-home-school/

请自行了解xshell 登录服务器相关,这里不再多叙

## 1. 第一步
复制下面的内容，到一个文本文件，保存名`porxy.fwr`

![image](https://github.com/xx025/stable-video-diffusion-webui/assets/71559822/a765adfa-3e62-48c5-b874-816c6bb625c8)

```text
[CONNECTION:SSH]
FwdReq_0_Incoming=1
FwdReq_0_Description=Proxy By Clash On Port 7890
FwdReq_0_Source=127.0.0.1
FwdReq_0_Port=7890
FwdReq_0_LocalOnly=0
FwdReq_0_Host=127.0.0.1
FwdReqCount=1
FwdReq_0_HostPort=7890
```

在这个配置信息中 远程端口使用 7890 本地 127.0.0.1:7890 为代理上网地址

## 2. 第二步

7890 端口已经是常用的代理软件的默认理端口，请保证端口对应正确

<img src="https://github.com/xx025/stable-video-diffusion-webui/assets/71559822/ca57dd24-baff-4f6e-a211-578a62293609" height = "400" />

## 3. 第三步

打开Xshell ，在ssh 隧道中导入 上面保存的文件

<img src="https://github.com/xx025/stable-video-diffusion-webui/assets/71559822/1d2830dd-8f4a-467f-9eaf-b6e15629b6ad" height = "400" />

<img src="https://github.com/xx025/stable-video-diffusion-webui/assets/71559822/d00a7ced-d28f-40ec-aab3-bae0084b2549" height = "400" />

## 4. 第四步

此时，服务器已经可以通过 `127.0.0.1:7890` 代理上网了

如果只是临时使用，可以命令行中执行
```sh
export http_proxy=http://127.0.0.1:7890 && export https_proxy=http://127.0.0.1:7890
```

连接谷歌测试
```sh
wget google.com
```


如果要在python文件中使用，可以设置，让下面的语句在python 文件最前面

```python
import os

# 设置自己的 http代理
os.environ['http_proxy'] = 'http://127.0.0.1:2233/'
os.environ['https_proxy'] = 'http://127.0.0.1:2233/'
```

