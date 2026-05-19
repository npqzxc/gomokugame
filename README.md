# 五子棋 Gomoku 游戏

基于 Vue 3 + Vite 开发的五子棋人机对战游戏。

## 功能特性

- ✅ 标准 15×15 五子棋棋盘
- ✅ 玩家执黑先手，AI 执白后手
- ✅ 棋子落在交叉点上（符合五子棋规则）
- ✅ 智能 AI 对手（评分算法）
  - 优先完成自己的连子
  - 阻止玩家的四连、五连
- ✅ 胜负判断（五连即胜）
- ✅ 游戏结束提示弹窗
- ✅ 支持重新开始游戏
- ✅ 精美 UI 设计

## 技术栈

- Vue 3 (Composition API)
- Vite
- 纯 CSS（无第三方 UI 框架）
- Docker

## 快速开始

### 方式一：Docker 启动（推荐）

```bash
# 构建并启动
docker-compose up --build

# 后台运行
docker-compose up -d

# 停止
docker-compose down
```

访问：http://localhost:5173

### 方式二：本地开发

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build
```

## 项目结构

```
.
├── src/
│   ├── components/
│   │   └── Gomoku.vue      # 五子棋核心组件
│   ├── App.vue             # 根组件
│   ├── main.js             # 入口文件
│   └── style.css           # 全局样式
├── index.html              # HTML 模板
├── vite.config.js          # Vite 配置
├── package.json            # 项目依赖
├── Dockerfile              # Docker 镜像配置
└── docker-compose.yml      # Docker Compose 配置
```

## AI 算法说明

AI 使用评分型算法，主要逻辑：

1. **位置评估**：遍历所有可落子位置
2. **模式识别**：识别五连、活四、冲四、活三等棋型
3. **评分计算**：
   - 进攻分数：AI 自己形成的棋型
   - 防守分数：阻止玩家的棋型
4. **决策**：选择评分最高的位置落子

评分权重：
- 五连：100000
- 活四：10000
- 冲四：1000
- 活三：1000
- 其他棋型递减

## 游戏规则

1. 玩家（黑子）先手
2. 点击棋盘交叉点落子
3. AI（白子）自动应对
4. 任意方向连续五子即获胜
5. 棋盘下满且无人获胜则平局

## 开发说明

- 使用 Vue 3 Composition API（`setup`、`ref`、`reactive`）
- 状态管理清晰，函数职责分明
- 代码注释完整，易于学习和二次开发
- 支持热更新（HMR）

## 许可证

MIT
