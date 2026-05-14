kimi2api 是一个把 Kimi 网页版的会话能力封装成 OpenAI 兼容 /v1 接口的 API 服务。

![6ba4f6aaa7bdace0d5d4f24ec537b81c.png](../_resources/6ba4f6aaa7bdace0d5d4f24ec537b81c.png)

项目地址：https://github.com/chopper1026/kimi2api

推荐服务器部署，不要选择国内地区，实现24小时调用自由，还可以共享给朋友，同事等

腾讯云国外价格是199元一年，2核4G30M带宽，60GBSSD盘 1.5T月流量，推荐首尔地区↓↓↓，系统选Windows，可以同样价格续费

购买地址：https://curl.qcloud.com/oyWDLkRJ

![22afd9f9fcd8e64750c52595659bbf66.png](../_resources/22afd9f9fcd8e64750c52595659bbf66.png)

**教程**

1.Ubuntu24系统安装Docker

```
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker run hello-world
```

![7c05839de048386401f2b98783229462.png](../_resources/7c05839de048386401f2b98783229462.png)

2. 拉取项目

```
cd ~
pwd
git clone https://github.com/chopper1026/kimi2api.git
cd kimi2api
mkdir -p data
cp .env.example .env
```

![7e0855ad2f1d6c2c99e13ee159b43c7f.png](../_resources/7e0855ad2f1d6c2c99e13ee159b43c7f.png)

3.编辑 .env

```
nano .env
```

![31b9139d461584e0469241f06310d104.png](../_resources/31b9139d461584e0469241f06310d104.png)

确认有这几项：

```
ADMIN_PASSWORD=你的新密码
SECURE_COOKIES=false
PORT=8000
```

4.启动

```
sudo docker compose up -d --build
```

![302ad3a99cd285cdcffbd90a4547a643.png](../_resources/302ad3a99cd285cdcffbd90a4547a643.png)

5.浏览器访问后台

```
http://服务器IP:8000/admin
```

记得防火墙放通8000端口，否则无法访问

![71e43a4044d358c8248d6f8076733a08.png](../_resources/71e43a4044d358c8248d6f8076733a08.png)

6.账号管理新增账号

![38bc52eee2147852ff087694cb0009a3.png](../_resources/38bc52eee2147852ff087694cb0009a3.png)

7.登录kimi官网，F12找到应用——cookie下面的地址——kimi-auth

![7e1df99303f2738293ebded6942452b9.png](../_resources/7e1df99303f2738293ebded6942452b9.png)

把只一长串复制进去即可

![fb402ad6dfa522e85ffaf2c124fb9492.png](../_resources/fb402ad6dfa522e85ffaf2c124fb9492.png)

8.测试成功

![fde4c1cb8762e5f75b9800c30add730b.png](../_resources/fde4c1cb8762e5f75b9800c30add730b.png)

接口：http://服务器IP:8000/v1

模型：kimi-k2.6