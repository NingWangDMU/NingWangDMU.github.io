# GitHub Desktop 快速部署指南

本指南将详细说明如何使用 GitHub Desktop 和 GitHub 快速部署您的学术主页。

## 📦 第一步：安装 GitHub Desktop

### 下载和安装

1. **访问 GitHub Desktop 官网**
   - 打开浏览器，访问：https://desktop.github.com/
   - 点击 "Download for Windows"（或 Mac）

2. **安装 GitHub Desktop**
   - 运行下载的安装程序
   - 按照安装向导完成安装
   - 安装完成后启动 GitHub Desktop

3. **登录 GitHub 账号**
   - 启动 GitHub Desktop 后，会提示登录
   - 点击 "Sign in to GitHub.com"
   - 在浏览器中完成 GitHub 登录授权
   - 返回 GitHub Desktop，确认已登录

---

## 🆕 第二步：在 GitHub 上创建仓库

### 方法一：通过 GitHub 网站创建（推荐）

1. **登录 GitHub 网站**
   - 访问：https://github.com
   - 登录您的账号

2. **创建新仓库**
   - 点击右上角的 "+" 号
   - 选择 "New repository"（新建仓库）

3. **配置仓库信息**
   - **Repository name（仓库名）**：输入 `你的用户名.github.io`
     - 例如：如果您的用户名是 `NingWangDMU`，则输入 `NingWangDMU.github.io`
     - ⚠️ **重要**：仓库名必须严格按照此格式，才能使用 GitHub Pages
   
   - **Description（描述）**：可选，例如 "个人学术主页"
   
   - **Visibility（可见性）**：选择 **Public（公开）**
     - ⚠️ **必须选择 Public**，GitHub Pages 免费版只支持公开仓库
   
   - **不要勾选** "Add a README file"（我们已经有文件了）
   
   - **不要勾选** "Add .gitignore"（我们已经有了）
   
   - **不要选择** License

4. **创建仓库**
   - 点击绿色的 "Create repository" 按钮
   - 仓库创建成功！

---

## 📥 第三步：在 GitHub Desktop 中克隆仓库

### 克隆刚创建的仓库

1. **打开 GitHub Desktop**
   - 启动 GitHub Desktop 应用程序

2. **克隆仓库**
   - 点击左上角的 "File" → "Clone repository"
   - 或者点击 "Add" → "Clone repository"

3. **选择仓库**
   - 在 "GitHub.com" 标签页中
   - 找到您刚创建的 `你的用户名.github.io` 仓库
   - 点击选中它

4. **选择本地路径**
   - 在 "Local path" 中选择一个文件夹位置
   - 例如：`E:\GitHub\` 或 `C:\Users\你的用户名\Documents\GitHub\`
   - 点击 "Clone" 按钮

5. **等待克隆完成**
   - GitHub Desktop 会自动下载仓库到本地
   - 克隆完成后，仓库会显示在左侧列表中

---

## 📁 第四步：添加网站文件到仓库

### 复制文件到仓库文件夹

1. **打开仓库文件夹**
   - 在 GitHub Desktop 中，点击 "Repository" → "Show in Explorer"（在文件管理器中显示）
   - 或者直接导航到您选择的本地路径

2. **复制所有文件**
   - 将以下文件从当前项目复制到仓库文件夹：
     - `index.html`
     - `styles.css`
     - `script.js`
     - `.gitignore`
     - `README.md`
     - `DEPLOYMENT_GUIDE.md`（可选）
     - `images/` 文件夹（如果已有图片）

3. **准备图片资源**（如果还没有）
   - 在仓库文件夹中创建 `images` 文件夹
   - 准备以下图片：
     - `photo.jpg` - 个人照片（200x200px 或更大，正方形）
     - `project1.jpg` - 项目1图片（350x200px 或更大）
     - `project2.jpg` - 项目2图片
     - `project3.jpg` - 项目3图片
   - 如果暂时没有图片，可以先不添加（网站会显示占位符）

---

## 💾 第五步：提交文件到 GitHub

### 在 GitHub Desktop 中提交

1. **查看更改**
   - 返回 GitHub Desktop
   - 左侧会显示 "Changes"（更改）标签
   - 您会看到所有新添加的文件列表

2. **填写提交信息**
   - 在左下角的 "Summary" 框中输入：
     ```
     Initial commit: Add academic homepage template
     ```
   - 在 "Description" 框中可以添加更详细的说明（可选）

3. **提交到本地仓库**
   - 点击左下角的 "Commit to main" 按钮
   - 文件会被提交到本地 Git 仓库

4. **推送到 GitHub**
   - 提交后，点击右上角的 "Push origin" 按钮
   - 或者点击 "Repository" → "Push"
   - 等待推送完成
   - 您会看到 "Pushed to origin/main" 的提示

5. **验证上传**
   - 打开浏览器，访问您的 GitHub 仓库页面
   - 地址：`https://github.com/你的用户名/你的用户名.github.io`
   - 您应该能看到所有文件都已上传

---

## 🌐 第六步：启用 GitHub Pages

### 在 GitHub 网站上配置

1. **进入仓库设置**
   - 在 GitHub 仓库页面，点击顶部的 "Settings"（设置）标签

2. **找到 Pages 设置**
   - 在左侧菜单中，向下滚动找到 "Pages" 选项
   - 点击进入 Pages 设置页面

3. **配置部署源**
   - 在 "Source"（源）部分：
     - 选择 "Deploy from a branch"（从分支部署）
   - 在 "Branch"（分支）下拉菜单中：
     - 选择 `main`（或 `master`，取决于您的默认分支）
   - 在 "Folder"（文件夹）下拉菜单中：
     - 选择 `/ (root)`（根目录）

4. **保存设置**
   - 点击 "Save"（保存）按钮
   - GitHub 会开始构建和部署您的网站

5. **等待部署完成**
   - 部署通常需要 1-3 分钟
   - 页面会显示部署状态
   - 部署成功后，会显示您的网站地址：
     ```
     https://你的用户名.github.io
     ```

6. **访问您的网站**
   - 点击显示的链接，或直接在浏览器中输入地址
   - 您的学术主页应该已经可以访问了！

---

## 🔄 第七步：更新网站内容

### 修改和更新内容

1. **编辑文件**
   - 使用任何文本编辑器（如 VS Code、Cursor）打开仓库文件夹中的文件
   - 修改 `index.html`、`styles.css` 等文件

2. **在 GitHub Desktop 中查看更改**
   - 打开 GitHub Desktop
   - 左侧会显示 "Changes" 标签
   - 您会看到所有修改的文件

3. **提交更改**
   - 在 "Summary" 中输入提交信息，例如：
     ```
     更新：修改个人信息和研究方向
     ```
   - 点击 "Commit to main"

4. **推送更改**
   - 点击 "Push origin" 按钮
   - 等待推送完成

5. **等待自动更新**
   - GitHub Pages 会自动检测更改并重新部署
   - 通常 1-3 分钟后，网站会自动更新
   - 刷新浏览器即可看到最新内容

---

## 📸 添加图片的详细步骤

### 准备图片文件

1. **准备个人照片**
   - 使用照片编辑软件（如 Photoshop、GIMP 或在线工具）
   - 裁剪为正方形（建议 200x200px 或更大）
   - 保存为 `photo.jpg` 或 `photo.png`
   - 文件大小建议控制在 500KB 以内

2. **准备项目图片**
   - 每个项目准备一张展示图片
   - 建议尺寸：350x200px 或更大（16:9 比例）
   - 保存为 `project1.jpg`、`project2.jpg`、`project3.jpg`
   - 文件大小建议控制在 1MB 以内

### 添加图片到仓库

1. **复制图片文件**
   - 将准备好的图片复制到仓库文件夹的 `images/` 目录中

2. **在 GitHub Desktop 中提交**
   - 打开 GitHub Desktop
   - 在 "Changes" 中会看到新的图片文件
   - 填写提交信息：`添加个人照片和项目图片`
   - 点击 "Commit to main"
   - 点击 "Push origin"

3. **验证图片显示**
   - 等待几分钟让 GitHub Pages 更新
   - 刷新网站，检查图片是否正确显示

---

## ⚠️ 常见问题解决

### 问题1：仓库名格式错误

**症状**：GitHub Pages 无法正常工作

**解决**：
- 仓库名必须严格遵循格式：`你的用户名.github.io`
- 如果仓库名错误，需要：
  1. 在 GitHub 上删除错误命名的仓库
  2. 重新创建正确命名的仓库
  3. 重新克隆和上传文件

### 问题2：网站显示 404 错误

**可能原因**：
- GitHub Pages 还在部署中（等待 3-5 分钟）
- 仓库不是 Public（必须是公开仓库）
- 文件路径错误

**解决**：
1. 检查仓库是否为 Public
2. 确认 `index.html` 在根目录
3. 等待几分钟后重试

### 问题3：图片不显示

**可能原因**：
- 图片路径错误
- 图片文件未上传
- 图片文件名大小写不匹配

**解决**：
1. 检查 `index.html` 中的图片路径是否正确
2. 确认图片文件已上传到 `images/` 文件夹
3. 检查文件名大小写是否完全匹配

### 问题4：GitHub Desktop 无法推送

**可能原因**：
- 网络连接问题
- 认证过期

**解决**：
1. 检查网络连接
2. 在 GitHub Desktop 中：`File` → `Options` → `Accounts`，重新登录
3. 尝试重新推送

### 问题5：更改后网站未更新

**解决**：
1. 确认已成功推送到 GitHub（在 GitHub Desktop 中查看）
2. 在 GitHub 仓库的 Settings → Pages 中检查部署状态
3. 清除浏览器缓存后刷新
4. 等待 3-5 分钟让 GitHub Pages 重新部署

---

## 🎯 快速检查清单

部署前请确认：

- [ ] GitHub Desktop 已安装并登录
- [ ] 在 GitHub 上创建了名为 `你的用户名.github.io` 的仓库
- [ ] 仓库设置为 Public（公开）
- [ ] 所有文件已复制到本地仓库文件夹
- [ ] 文件已提交并推送到 GitHub
- [ ] 在 GitHub 设置中启用了 Pages
- [ ] 选择了 `main` 分支和 `/ (root)` 文件夹
- [ ] 等待部署完成（1-3 分钟）
- [ ] 网站可以正常访问

---

## 📚 额外资源

### 有用的链接

- **GitHub Desktop 下载**：https://desktop.github.com/
- **GitHub Pages 文档**：https://docs.github.com/en/pages
- **GitHub 帮助中心**：https://docs.github.com/

### 推荐工具

- **图片压缩**：https://tinypng.com/（减小图片文件大小）
- **在线占位图**：https://via.placeholder.com/（临时使用）
- **Markdown 编辑器**：Typora、Mark Text

---

## 🎉 完成！

恭喜！您的学术主页已经成功部署到 GitHub Pages！

您的网站地址：`https://你的用户名.github.io`

现在您可以：
- 随时更新内容并推送到 GitHub
- 分享您的网站链接给同事和学生
- 在简历和名片上添加网站链接
- 继续自定义和美化您的网站

祝您使用愉快！如有任何问题，请参考本文档的"常见问题解决"部分。
