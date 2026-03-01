## 使用 Electron 在 Windows 上运行待办提醒桌面版

### 1. 准备工作
安装electron
命令提示符里输入
rm -r -force node_modules, package-lock.json; 
$env:ELECTRON_MIRROR='https://npmmirror.com/mirrors/electron/'; 
npm install electron --save-dev --cache .\.npm-cache

安装electron-builder
npm install electron-builder --save-dev --cache .\.npm-cache

安装必要软件
set ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/

- **安装 Node.js**：如果你还没装，请到 Node 官方网站下载安装最新 LTS 版本。  
  安装完成后，在 PowerShell 中执行：

```powershell
node -v
npm -v
```

能看到版本号即可继续。

### 2. 安装依赖（运行 + 打包所需）

在 PowerShell 中进入当前工程目录（包含 `todo-reminder.html`、`package.json` 的那个目录）：

```powershell
cd "C:\Users\wmzm\Desktop\demo试例\demo1"
npm install
```

这一步会自动安装 Electron 和打包工具（electron-builder）。

### 3. 启动 Electron 桌面应用

仍然在同一个目录下执行：

```powershell
npm start
```

会弹出一个独立的桌面窗口，内容就是你原来的 `todo-reminder.html`。  
只要这个 Electron 程序在运行（窗口可最小化），你页面里的 15 秒轮询和通知逻辑就会持续运行，**和浏览器是否打开无关**。

> 注意：如果你通过关闭 Electron 窗口并退出程序（或在任务栏/任务管理器里结束进程），那提醒也会停止。只要需要它在后台提醒，就保持这个程序运行即可（可以最小化）。

### 4. 生成 Windows 安装程序（.exe）

你现在可以一键打包为 Windows 安装程序（内含 exe）：

```powershell
cd "C:\Users\wmzm\Desktop\demo试例\demo1"
npm run dist
```

运行完成后，在当前项目下会多出一个 `dist` 目录，里面包含：

- **安装包**（例如：`TodoReminder Setup 1.0.0.exe`）  

双击这个安装包，就像普通软件那样安装。安装后可以在开始菜单、桌面快捷方式中找到 **TodoReminder**，直接点击就能启动，无需再开命令行或浏览器。

> 可选：如果你有自己的图标文件，可以把一个 `icon.ico` 放到 `assets` 目录下（需要你自己创建 `assets` 文件夹），打包时就会用它作为程序和安装包的图标。


