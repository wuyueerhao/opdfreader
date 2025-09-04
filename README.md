# PDF在线阅读器

一个现代化的PDF在线阅读器，支持从指定目录直接读取PDF文档进行在线阅读。

## 功能特性

- 📄 **文档选择**: 从预设的PDF文档列表中选择要阅读的文件
- 📖 **在线阅读**: 完整的PDF阅读体验
- 🔍 **缩放控制**: 支持放大、缩小和重置缩放
- 📄 **页面导航**: 上一页、下一页功能
- 📱 **响应式设计**: 适配桌面和移动设备
- 🎨 **现代化UI**: 美观的渐变背景和卡片式布局

## 技术栈

- React 18
- TypeScript
- PDF.js (react-pdf)
- CSS3 (现代样式和动画)

## 快速开始

### 本地开发

1. 安装依赖：
```bash
npm install
```

2. 启动开发服务器：
```bash
npm start
```

3. 构建生产版本：
```bash
npm run build
```

### 部署到Cloudflare Pages

1. **Fork或克隆此仓库**
2. **在Cloudflare Pages中创建新项目**
3. **连接GitHub仓库**
4. **配置构建设置**：
   - 构建命令: `npm run build`
   - 发布目录: `build`
   - Node.js版本: 18

5. **部署完成**！您的应用将在 `https://your-project.pages.dev` 上线

## 使用方法

1. **添加PDF文件**:
   - 将PDF文件放在 `public/pdfs/` 目录中
   - 在 `src/App.tsx` 中的 `pdfFiles` 数组中添加新文件

2. **选择文档**:
   - 点击文档卡片选择要阅读的PDF
   - 文档会自动加载并显示

3. **阅读控制**:
   - 使用"上一页"/"下一页"按钮导航
   - 使用"放大"/"缩小"按钮调整显示大小
   - 点击"重置"恢复原始大小

## 项目结构

```
src/
├── components/
│   └── PDFViewer.tsx    # PDF查看器组件
├── App.tsx              # 主应用组件
├── App.css              # 样式文件
└── index.tsx            # 应用入口

public/
├── pdfs/                # PDF文件目录
└── pdf.worker.min.js    # PDF.js worker文件

部署配置:
├── _headers             # Cloudflare Pages HTTP头配置
└── wrangler.toml        # Cloudflare Pages配置文件
```

## 添加新的PDF文件

1. 将PDF文件复制到 `public/pdfs/` 目录
2. 在 `src/App.tsx` 中更新 `pdfFiles` 数组：

```javascript
const pdfFiles = [
  { name: '示例文档', path: '/pdfs/sample.pdf' },
  { name: '新文档', path: '/pdfs/new-document.pdf' }, // 添加新文件
];
```

## 浏览器兼容性

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 注意事项

- 确保PDF文件格式正确
- 文件名要与代码中的路径匹配
- 建议使用现代浏览器
- 部署时PDF文件会自动包含在构建中

## 许可证

MIT License
