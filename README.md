# 🌸 千百度花店官网

> AI 赋能的传统花店创新实践 | 智能选花 · AI 贺卡 · 智能客服

## 🚀 快速部署

### 方案一：Vercel 部署（推荐，永久链接）

```bash
# 1. 安装 Vercel CLI
npm install -g vercel

# 2. 登录 Vercel
vercel login

# 3. 部署到生产环境
cd qianbaihua-flower-shop
vercel --prod
```

部署完成后会获得一个永久有效的链接，如：`https://qianbaihua-flower-shop.vercel.app`

### 方案二：Netlify 部署

```bash
# 1. 安装 Netlify CLI
npm install -g netlify-cli

# 2. 登录并部署
netlify login
netlify deploy --prod --dir=.
```

### 方案三：GitHub Pages

1. 创建 GitHub 仓库
2. 推送代码：
```bash
git remote add origin https://github.com/yourname/qianbaihua-flower-shop.git
git branch -M main
git push -u origin main
```
3. 在 GitHub 仓库设置中启用 Pages（Settings → Pages → Source: main branch）

### 方案四：本地测试

```bash
cd qianbaihua-flower-shop
python3 -m http.server 8080
# 访问 http://localhost:8080
```

## 📁 项目结构

```
qianbaihua-flower-shop/
├── index.html          # 首页（含 AI 智能选花）
├── products.html       # 商品列表页
├── product-detail.html # 商品详情页
├── cart.html          # 购物车
├── checkout.html      # 下单页（含 AI 贺卡生成）
├── payment.html       # 支付页
├── orders.html        # 订单列表
├── custom.html        # 定制花礼
├── admin/             # 后台管理
│   ├── login.html     # 登录页
│   └── index.html     # 管理后台
├── css/
│   └── style.css      # 样式文件
├── js/
│   ├── app.js         # 主应用逻辑
│   └── ai.js          # AI 功能模块
├── data/
│   └── products.json  # 商品数据
└── vercel.json        # Vercel 配置
```

## ✨ 核心功能

### C 端功能
- ✅ AI 智能选花（输入场景智能推荐 3 款花束）
- ✅ AI 贺卡生成（选择对象 + 场景自动生成祝福语）
- ✅ AI 智能客服（常见问题自动回复）
- ✅ 商品浏览/搜索/分类筛选
- ✅ 购物车管理
- ✅ 下单流程（收货信息 + 配送时间 + AI 贺卡）
- ✅ 模拟支付（微信/支付宝）
- ✅ 订单管理（查看/取消/再次购买）
- ✅ 定制花礼

### B 端功能
- ✅ 后台登录
- ✅ 数据概览（订单数/销售额/待处理）
- ✅ 商品管理（列表/上下架）
- ✅ 订单管理（查看/修改状态/搜索）
- ✅ 用户管理（查看下单用户）

## 🎨 设计特色

- **暖粉色调**：主色 #FF6B8A，温馨浪漫
- **传统 + AI 融合**：保持花店温度感，用 AI 提升体验
- **响应式设计**：完美支持手机/平板/电脑
- **流畅交互**：动画过渡，用户体验优秀

## 🔧 配置说明

### AI 接口配置

编辑 `js/ai.js` 文件，取消注释并填入 API 密钥即可使用真实 AI：

```javascript
const API_KEY = 'your-dashscope-api-key';
```

当前使用模拟 AI 响应，无需配置即可体验。

### 商品数据

编辑 `data/products.json` 可修改商品信息。

### 后台账号

- 账号：`admin`
- 密码：`123456`

## 📊 演示数据

- 12 款示例商品（4 个分类）
- 本地存储订单数据
- 模拟支付流程

## 🎯 使用流程

1. **浏览商品**：首页或商品列表页
2. **AI 选花**：输入"送女友生日"等场景，获取智能推荐
3. **加入购物车**：选择商品添加到购物车
4. **下单结算**：填写收货信息，AI 生成贺卡
5. **模拟支付**：选择支付方式完成支付
6. **查看订单**：订单列表查看状态

## 📱 后台管理

访问 `/admin/login.html` 登录后台：
- 查看销售数据
- 管理商品
- 处理订单
- 查看用户

## 🛠️ 技术栈

- 纯 HTML/CSS/JavaScript（无需构建）
- localStorage 数据存储
- 暖粉色系设计
- 响应式布局

## 📝 更新日志

- 2026-04-16：首版发布
  - AI 智能选花
  - AI 贺卡生成
  - AI 智能客服
  - 完整下单流程
  - 后台管理系统

---

**© 2026 千百度花店 | AI 赋能传统花店创新实践**
