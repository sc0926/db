# 待办事项管理系统

全栈待办事项管理应用，支持新增、删除、编辑、查看、分享、上传图片。

## 技术栈

- **前端**：纯 HTML + CSS + JavaScript
- **后端**：Python Flask
- **数据库**：MySQL
- **文件存储**：本地 uploads 目录

## 项目结构

```
todo-app/
├── backend/
│   ├── app.py
│   ├── config.py
│   ├── models.py
│   ├── requirements.txt
│   └── uploads/
├── frontend/
│   ├── index.html
│   ├── css/style.css
│   └── js/app.js
└── README.md
```

## 快速开始

### 1. 准备 MySQL 数据库

```sql
CREATE DATABASE todo_app CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 2. 后端启动

```bash
cd backend
pip install -r requirements.txt
# 修改 config.py 中的数据库配置
python app.py
```

### 3. 前端访问

直接用浏览器打开 `frontend/index.html`，或通过后端 `http://localhost:5000` 访问。

## 功能清单

- ✅ 新增待办事项（标题、描述、优先级、截止日期）
- ✅ 编辑待办事项
- ✅ 删除待办事项
- ✅ 查看待办详情
- ✅ 上传图片附件
- ✅ 分享待办事项（生成分享链接）
- ✅ 筛选与搜索
- ✅ 完成状态切换
