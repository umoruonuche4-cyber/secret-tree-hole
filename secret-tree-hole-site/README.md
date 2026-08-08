# 秘密的树洞

这是一个密码保护的双人远距离聊天网站。默认密码是 `liu123`，进入后可以发送文字、照片和视频。聊天通过服务器转发，所以只要把“秘密的树洞”部署到公网服务器，两个人在不同地方打开同一个网址就能聊天。

## 本地运行

```powershell
node server.js
```

打开：

```text
http://localhost:3000
```

## 部署需要

- 一个支持 Node.js 的公网平台或服务器。
- 启动命令：`npm start`
- 环境变量：
  - `CHAT_PASSWORD=liu123`
  - `MAX_UPLOAD_MB=50`
  - `DATA_DIR=/var/data`，用于保存聊天记录和上传文件。

## 公网部署

把整个 `remote-chat-site` 文件夹上传到支持 Node.js 的服务器或平台，然后执行：

```bash
npm start
```

平台通常会自动提供 `PORT` 环境变量。部署完成后，两个人都打开公网网址，输入同一个密码 `liu123` 即可聊天。

## 说明

- 照片和视频会保存在服务器的 `DATA_DIR/uploads` 文件夹。
- 最近 500 条消息会保存在 `DATA_DIR/messages.json`。
- 这是轻量版本，适合私人使用。公开部署时建议改成更强密码，并开启 HTTPS。
