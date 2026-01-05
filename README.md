# 个人学术主页 - GitHub Pages

这是一个专为学术研究人员设计的个人主页模板，适用于大学教授、科研工作者展示研究成果、发表论文和项目。

## 📋 功能特点

- ✅ 响应式设计，支持移动端和桌面端
- ✅ 专业的学术风格设计
- ✅ 包含个人信息、研究方向、发表论文、项目展示等模块
- ✅ 易于自定义和扩展
- ✅ 使用纯 HTML/CSS/JavaScript，无需构建工具

## 🚀 快速开始

### 第一步：准备 GitHub 仓库

1. **创建新仓库**
   - 登录 GitHub
   - 点击右上角 "+" → "New repository"
   - 仓库名格式：`你的用户名.github.io`（例如：`NingWangDMU.github.io`）
   - 设置为 Public（公开）
   - 勾选 "Add a README file"
   - 点击 "Create repository"

2. **克隆仓库到本地**
   ```bash
   git clone https://github.com/你的用户名/你的用户名.github.io.git
   cd 你的用户名.github.io
   ```

### 第二步：上传文件

1. **将模板文件复制到仓库目录**
   - 将 `index.html`、`styles.css`、`script.js` 复制到仓库根目录

2. **准备图片资源**
   - 创建 `images` 文件夹
   - 准备以下图片（建议尺寸）：
     - `photo.jpg` - 个人照片（200x200px，圆形显示）
     - `project1.jpg` - 项目1图片（350x200px）
     - `project2.jpg` - 项目2图片（350x200px）
     - `project3.jpg` - 项目3图片（350x200px）

3. **提交文件到 Git**
   ```bash
   git add .
   git commit -m "Initial commit: Add academic homepage template"
   git push origin main
   ```

### 第三步：启用 GitHub Pages

1. **进入仓库设置**
   - 在 GitHub 仓库页面，点击 "Settings"（设置）

2. **配置 Pages**
   - 在左侧菜单找到 "Pages"
   - 在 "Source" 部分，选择 "Deploy from a branch"
   - Branch 选择 `main`（或 `master`）
   - Folder 选择 `/ (root)`
   - 点击 "Save"

3. **等待部署**
   - GitHub 会在几分钟内自动部署
   - 部署完成后，访问 `https://你的用户名.github.io` 即可查看网站

## ✏️ 自定义内容

### 修改个人信息

编辑 `index.html` 文件，找到以下部分并修改：

1. **页面标题和元信息**（第6行）
   ```html
   <title>您的姓名 - 海洋机器人技术研究</title>
   ```

2. **导航栏名称**（第20行）
   ```html
   <div class="nav-logo">您的姓名</div>
   ```

3. **首页横幅信息**（第32-35行）
   ```html
   <h1 class="hero-title">您的姓名</h1>
   <p class="hero-subtitle">教授 | 海洋机器人技术研究</p>
   <p class="hero-institution">大连海事大学 | 船舶与海洋工程学院</p>
   ```

4. **联系方式**（第25行和第158-168行）
   - 修改邮箱地址
   - 修改 Google Scholar、ORCID、GitHub 链接

### 修改研究方向

编辑 `index.html` 中的研究方向部分（第70-105行），可以：
- 修改研究方向的标题和描述
- 添加或删除研究方向卡片
- 修改图标（使用 Emoji 或 Unicode 字符）

### 添加发表论文

在 `index.html` 的发表论文部分（第108-152行），复制以下模板并修改：

```html
<div class="publication-item">
    <div class="pub-year">2024</div>
    <div class="pub-content">
        <h3 class="pub-title">论文标题</h3>
        <p class="pub-authors"><strong>您的姓名</strong>, 合作者1, 合作者2</p>
        <p class="pub-venue">期刊/会议名称, 年份</p>
        <div class="pub-links">
            <a href="论文PDF链接" class="pub-link">📄 PDF</a>
            <a href="DOI链接" class="pub-link">🔗 DOI</a>
            <a href="BibTeX链接" class="pub-link">📚 BibTeX</a>
        </div>
    </div>
</div>
```

### 添加研究项目

在项目展示部分（第155-195行），复制项目卡片模板并修改内容。

### 修改颜色主题

编辑 `styles.css` 文件，修改 `:root` 变量（第6-14行）：

```css
:root {
    --primary-color: #1e3a8a;      /* 主色调 */
    --secondary-color: #3b82f6;    /* 次要颜色 */
    --accent-color: #06b6d4;       /* 强调色 */
    /* ... 其他颜色变量 */
}
```

## 📁 文件结构

```
你的用户名.github.io/
├── index.html          # 主页面文件
├── styles.css          # 样式文件
├── script.js           # JavaScript 脚本
├── images/             # 图片文件夹
│   ├── photo.jpg       # 个人照片
│   ├── project1.jpg    # 项目1图片
│   ├── project2.jpg    # 项目2图片
│   └── project3.jpg    # 项目3图片
└── README.md           # 说明文档
```

## 🔧 高级配置

### 使用自定义域名

1. 在仓库根目录创建 `CNAME` 文件
2. 在文件中写入你的域名（例如：`www.yourname.com`）
3. 在你的域名 DNS 设置中添加 CNAME 记录，指向 `你的用户名.github.io`

### 添加 Google Analytics

在 `index.html` 的 `<head>` 部分添加：

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### 添加数学公式支持

如果需要显示数学公式，可以使用 MathJax：

```html
<script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
```

## 📝 更新网站内容

每次修改内容后，需要提交到 GitHub：

```bash
git add .
git commit -m "更新：描述你的修改内容"
git push origin main
```

GitHub Pages 会自动重新部署，通常几分钟内即可看到更新。

## 🎨 推荐的主题模板

如果你想要更多模板选择，可以访问以下资源：

1. **Academic Pages** - Jekyll 主题
   - https://github.com/academicpages/academicpages.github.io

2. **Minimal Mistakes** - 学术博客主题
   - https://github.com/mmistakes/minimal-mistakes

3. **Hugo Academic** - Hugo 主题
   - https://github.com/wowchemy/starter-hugo-academic

## ❓ 常见问题

### Q: 网站无法访问？
A: 检查以下几点：
- 确认仓库名格式正确：`用户名.github.io`
- 确认 GitHub Pages 已启用
- 等待几分钟让部署完成
- 检查仓库是否为 Public

### Q: 如何更新内容？
A: 修改本地文件后，使用 `git add`、`git commit`、`git push` 推送到 GitHub。

### Q: 图片不显示？
A: 检查：
- 图片路径是否正确
- 图片文件是否已上传到仓库
- 图片文件名大小写是否匹配

### Q: 如何添加更多页面？
A: 创建新的 HTML 文件（如 `publications.html`），然后在导航栏添加链接。

## 📞 技术支持

如有问题，可以：
- 查看 GitHub Pages 官方文档：https://docs.github.com/en/pages
- 提交 Issue 到本仓库
- 联系维护者

## 📄 许可证

本项目采用 MIT 许可证，可自由使用和修改。

---

**祝您使用愉快！** 🎉
