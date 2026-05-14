# kimi2API

将 Kimi 网页版会话能力封装为 OpenAI 兼容 `/v1` 接口的 API 服务。

![kimi2api](./_resources/6ba4f6aaa7bdace0d5d4f24ec537b81c.png)

项目地址：https://github.com/chopper1026/kimi2api

## 特性

- OpenAI 兼容 API 格式，可直接对接各类客户端
- Docker 一键部署，开箱即用
- Web 管理后台，可视化管理账号
- 多账号支持，可共享给朋友、同事

## 服务器推荐

推荐在境外服务器部署，避免国内地区限制，实现 24 小时调用自由。

> 腾讯云境外服务器：199 元/年，2 核 4G / 30M 带宽 / 60GB SSD / 1.5T 月流量，推荐首尔地区，系统选 Ubuntu 24，可同价续费。
>
> 购买地址：https://curl.qcloud.com/oyWDLkRJ

![腾讯云](./_resources/22afd9f9fcd8e64750c52595659bbf66.png)

---

## 部署教程

### 1. 安装 Docker（Ubuntu 24）

```bash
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

![Docker 安装](./_resources/7c05839de048386401f2b98783229462.png)

### 2. 拉取项目

```bash
cd ~
git clone https://github.com/chopper1026/kimi2api.git
cd kimi2api
mkdir -p data
cp .env.example .env
```

![拉取项目](./_resources/7e0855ad2f1d6c2c99e13ee159b43c7f.png)

### 3. 配置环境变量

编辑 `.env` 文件：

```bash
nano .env
```

确认包含以下配置：

```env
ADMIN_PASSWORD=你的新密码
SECURE_COOKIES=false
PORT=8000
```

![编辑 .env](./_resources/31b9139d461584e0469241f06310d104.png)

### 4. 启动服务

```bash
sudo docker compose up -d --build
```

![启动](./_resources/302ad3a99cd285cdcffbd90a4547a643.png)

### 5. 访问管理后台

浏览器打开：

```
http://服务器IP:8000/admin
```

> **注意：** 需在服务器防火墙中放通 `8000` 端口，否则无法访问。

![管理后台](./_resources/71e43a4044d358c8248d6f8076733a08.png)

### 6. 添加账号

在管理后台的账号管理中新增账号。

![账号管理](./_resources/38bc52eee2147852ff087694cb0009a3.png)

### 7. 获取 Kimi Auth Cookie

1. 登录 [Kimi 官网](https://kimi.moonshot.cn)
2. 按 `F12` 打开开发者工具
3. 进入 **应用** → **Cookie** → 找到 `kimi-auth`
4. 复制该 Cookie 的值

![F12 Cookie](./_resources/7e1df99303f2738293ebded6942452b9.png)

将复制的长串值填入账号管理中即可。

![复制 Cookie](./_resources/fb402ad6dfa522e85ffaf2c124fb9492.png)

### 8. 测试验证

部署完成后的接口信息：

| 项目   | 值                    |
| ------ | --------------------- |
| 接口地址 | `http://服务器IP:8000/v1` |
| 模型   | `kimi-k2.6`           |

![测试成功](./_resources/fde4c1cb8762e5f75b9800c30add730b.png)

---

## 常见问题

**Q: 无法访问管理后台？**
确保服务器防火墙已放通 8000 端口。

**Q: Cookie 过期怎么办？**
重新登录 Kimi 官网，按步骤 7 获取新的 `kimi-auth` Cookie 并更新。

**Q: 如何查看日志？**
```bash
sudo docker compose logs
```

---

项目地址：https://github.com/chopper1026/kimi2api
