# 七个家伙 · 部署

像素肉鸽。纯前端：一个 index.html 加一包 png，没有后端、没有 npm、没有依赖。

## 丢给 AI 的一句话

下面整段复制，粘贴给任何一个能执行命令的 AI（Claude Code、Cursor、Codex、Cline…）：

```
把 https://github.com/lsy2139063165-sketch/qige-jiahuo 部署到我这台电脑上，按仓库里的 DEPLOY.md 做，只做四步：
1. 把这个仓库下载到本地（有 gh 就 gh repo clone，没有就下载 zip 解压）
2. 在仓库根目录起一个静态服务器：python -m http.server 8080
   没有 python 就用 npx serve -l 8080 或 node 自带的 http-server
3. 用默认浏览器打开 http://127.0.0.1:8080/
4. 汇报一行结果：成功 / 卡在哪一步
不要改代码，不要装额外依赖，不要上传任何东西，不要动别的文件。
```

## 手动四步

Windows（PowerShell）：

```
cd $HOME
gh repo clone lsy2139063165-sketch/qige-jiahuo
cd qige-jiahuo
python -m http.server 8080
```

macOS / Linux：

```
cd ~
git clone https://github.com/lsy2139063165-sketch/qige-jiahuo
cd qige-jiahuo
python3 -m http.server 8080
```

然后浏览器打开 http://127.0.0.1:8080/

没有 gh：仓库页 Download ZIP，解压后进目录，起服务器那一步不变。

## 不想装东西

在线直接玩：https://lsy2139063165-sketch.github.io/qige-jiahuo/

## 出问题先看这几条

- 起服务器那一步别省。直接双击 index.html 用 file:// 打开，很多浏览器会拦 png，出现白屏
- 没装 python：Windows 去 python.org 装一个，或者 `npx serve -l 8080`
- 想在手机上玩：电脑和手机连同一个 WiFi，手机浏览器开 `http://电脑IP:8080`
- 端口被占：把 8080 换成 8081，地址跟着改

## 目录里是什么

- `index.html` 整个游戏，逻辑、地图、数值全在里面
- `chars/` 七个家伙的行走图
- `bg/` 四张无缝地面
- `fx/` 武器、敌人、被动、粒子的贴图
- `ui/` 数字图集