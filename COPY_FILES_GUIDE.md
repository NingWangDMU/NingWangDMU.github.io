# 📁 如何将文件复制到仓库文件夹 - 详细步骤

## 方法一：使用 Windows 文件管理器（最简单）

### 步骤 1：找到当前项目文件夹

您当前的项目文件夹位置是：
```
E:\BaiduSyncdisk\GitHub\NingWangDMU.github.io
```

**打开方法：**
1. 打开 Windows 文件管理器（按 `Win + E`）
2. 在地址栏输入：`E:\BaiduSyncdisk\GitHub\NingWangDMU.github.io`
3. 按 Enter 键

或者：
- 在 Cursor 编辑器中，右键点击左侧文件列表中的任意文件
- 选择 "Reveal in File Explorer"（在文件管理器中显示）

### 步骤 2：找到 GitHub Desktop 克隆的仓库文件夹

**如果已经克隆了仓库：**

1. **打开 GitHub Desktop**
   - 启动 GitHub Desktop 应用程序

2. **找到仓库位置**
   - 在 GitHub Desktop 中，点击顶部菜单：`Repository` → `Show in Explorer`
   - 或者右键点击左侧的仓库名称 → `Show in Explorer`
   - 这会自动打开仓库文件夹

3. **记住仓库路径**
   - 仓库文件夹通常位于类似这样的位置：
     - `C:\Users\你的用户名\Documents\GitHub\NingWangDMU.github.io`
     - 或您选择的其他位置

**如果还没有克隆仓库：**
- 请先按照 `DEPLOYMENT_GUIDE.md` 中的步骤克隆仓库

### 步骤 3：复制文件

**方式 A：使用复制粘贴（推荐）**

1. **在项目文件夹中选择文件**
   - 在 `E:\BaiduSyncdisk\GitHub\NingWangDMU.github.io` 文件夹中
   - 按住 `Ctrl` 键，依次点击以下文件：
     - `index.html`
     - `styles.css`
     - `script.js`
     - `.gitignore`
     - `README.md`
   - 然后点击 `images` 文件夹
   - 按 `Ctrl + C` 复制（或右键 → 复制）

2. **粘贴到仓库文件夹**
   - 打开仓库文件夹（GitHub Desktop 克隆的位置）
   - 按 `Ctrl + V` 粘贴（或右键 → 粘贴）
   - 如果提示文件已存在，选择"替换"或"跳过"

**方式 B：使用拖拽**

1. **打开两个窗口**
   - 窗口1：项目文件夹（`E:\BaiduSyncdisk\GitHub\NingWangDMU.github.io`）
   - 窗口2：仓库文件夹（GitHub Desktop 克隆的位置）

2. **拖拽文件**
   - 从窗口1中选择文件
   - 拖拽到窗口2中
   - 释放鼠标

### 步骤 4：验证文件已复制

在仓库文件夹中，您应该看到：
```
仓库文件夹/
├── index.html
├── styles.css
├── script.js
├── .gitignore
├── README.md
└── images/
    └── README.md
```

---

## 方法二：使用命令行（PowerShell）

### 步骤 1：打开 PowerShell

1. 在项目文件夹中，按住 `Shift` 键
2. 右键点击空白处
3. 选择 "在此处打开 PowerShell 窗口" 或 "在此处打开终端"

### 步骤 2：确认当前位置

```powershell
# 查看当前路径
pwd

# 应该显示：E:\BaiduSyncdisk\GitHub\NingWangDMU.github.io
```

### 步骤 3：复制文件

**假设您的仓库文件夹在：`C:\Users\您的用户名\Documents\GitHub\NingWangDMU.github.io`**

```powershell
# 复制单个文件
Copy-Item "index.html" -Destination "C:\Users\您的用户名\Documents\GitHub\NingWangDMU.github.io\"
Copy-Item "styles.css" -Destination "C:\Users\您的用户名\Documents\GitHub\NingWangDMU.github.io\"
Copy-Item "script.js" -Destination "C:\Users\您的用户名\Documents\GitHub\NingWangDMU.github.io\"
Copy-Item ".gitignore" -Destination "C:\Users\您的用户名\Documents\GitHub\NingWangDMU.github.io\"
Copy-Item "README.md" -Destination "C:\Users\您的用户名\Documents\GitHub\NingWangDMU.github.io\"

# 复制整个 images 文件夹
Copy-Item "images" -Destination "C:\Users\您的用户名\Documents\GitHub\NingWangDMU.github.io\" -Recurse
```

**或者一次性复制所有需要的文件：**

```powershell
# 设置目标路径（请修改为您的实际路径）
$targetPath = "C:\Users\您的用户名\Documents\GitHub\NingWangDMU.github.io"

# 复制文件
Copy-Item "index.html" -Destination $targetPath
Copy-Item "styles.css" -Destination $targetPath
Copy-Item "script.js" -Destination $targetPath
Copy-Item ".gitignore" -Destination $targetPath
Copy-Item "README.md" -Destination $targetPath

# 复制 images 文件夹
Copy-Item "images" -Destination $targetPath -Recurse
```

### 步骤 4：验证

```powershell
# 切换到目标文件夹
cd "C:\Users\您的用户名\Documents\GitHub\NingWangDMU.github.io"

# 列出文件
ls
```

---

## 方法三：直接在 GitHub Desktop 中操作

### 如果仓库文件夹就是当前项目文件夹

**好消息！** 如果您的项目文件夹 `E:\BaiduSyncdisk\GitHub\NingWangDMU.github.io` 就是您要部署的仓库，那么：

1. **直接在 GitHub Desktop 中添加这个文件夹**
   - 打开 GitHub Desktop
   - File → Add Local Repository
   - 点击 "Choose..." 按钮
   - 选择 `E:\BaiduSyncdisk\GitHub\NingWangDMU.github.io` 文件夹
   - 点击 "Add repository"

2. **如果提示需要先创建 GitHub 仓库**
   - 按照之前的步骤在 GitHub 上创建仓库
   - 然后在 GitHub Desktop 中：
     - Repository → Repository Settings → Remote
     - 添加远程仓库 URL

---

## 📋 文件清单检查

复制完成后，请确认仓库文件夹中包含以下文件：

- [ ] `index.html` - 主页面文件
- [ ] `styles.css` - 样式文件
- [ ] `script.js` - JavaScript 脚本
- [ ] `.gitignore` - Git 忽略配置
- [ ] `README.md` - 说明文档
- [ ] `images/` - 图片文件夹
  - [ ] `images/README.md` - 图片说明（可选）

---

## ⚠️ 注意事项

1. **`.gitignore` 文件**
   - 这是一个隐藏文件（以点开头）
   - 在文件管理器中，需要启用"显示隐藏文件"才能看到
   - 方法：文件管理器 → 查看 → 勾选"隐藏的项目"

2. **文件覆盖**
   - 如果目标文件夹中已有同名文件，系统会询问是否替换
   - 建议选择"替换"以确保使用最新版本

3. **图片文件**
   - `images` 文件夹中的 `README.md` 是说明文件，可以保留
   - 记得添加实际的图片文件（photo.jpg, project1.jpg 等）

4. **路径中的空格**
   - 如果路径中包含空格，在命令行中需要用引号括起来
   - 例如：`"C:\Users\My Name\Documents\GitHub\..."`

---

## 🎯 快速操作流程总结

1. ✅ 打开项目文件夹：`E:\BaiduSyncdisk\GitHub\NingWangDMU.github.io`
2. ✅ 打开仓库文件夹（通过 GitHub Desktop → Show in Explorer）
3. ✅ 选择文件：`index.html`, `styles.css`, `script.js`, `.gitignore`, `README.md`, `images` 文件夹
4. ✅ 复制（Ctrl+C）
5. ✅ 粘贴到仓库文件夹（Ctrl+V）
6. ✅ 验证文件已复制

完成！现在可以在 GitHub Desktop 中提交这些文件了。

---

## 💡 小技巧

**快速打开两个文件夹：**
- 在文件管理器中，点击"新建窗口"按钮（或按 `Ctrl + N`）
- 这样可以在两个窗口中同时查看源文件夹和目标文件夹
- 方便拖拽复制文件

**使用文件管理器地址栏：**
- 直接输入路径并按 Enter，可以快速跳转到任何文件夹
- 支持复制粘贴路径
