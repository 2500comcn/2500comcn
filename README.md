# 2500comcn · xuniren 虚拟人

> 2500 单字 · 广代码 · 脑语言 —— 用汉字写 JS，用 2500 个单字搭一个可玩的虚拟人世界。

`index.html` 一个文件，双击即跑。没有构建、没有依赖安装、没有后端。

- 当前版本：**v2.6.3**
- 站点：[2500.com.cn](https://2500.com.cn)
- 仓库：[github.com/2500comcn/2500comcn](https://github.com/2500comcn/2500comcn)

---

## 它是什么

**脑语言**是一套把 2500 个汉字一一映射为原子操作的 DSL，源码即原生 JavaScript。
每个单字是一个独立声明的函数，调用形式统一为 `单字(参)`，函数体（广代码）用中文标识符书写。

本项目是脑语言的**运行时 + 编辑器 + 3D 舞台**三合一：

| 层 | 说明 |
|---|---|
| 舞台 | three.js r187 + Rapier 物理，米白背景、真实世界尺度 |
| 解释 | 单字函数表 `私已实现` + 公字典校验，执行前逐字探活 |
| 编辑 | 内置代码编辑器，改一个字立刻看到世界变化 |
| 资产 | 角色 / 植物 / 动物 / 建筑 / 载具 由单字工厂批量生成 |

## 单字覆盖（v2.6.3 实测）

| 状态 | 字数 | 占比 |
|---|---:|---:|
| 已独立实装 | 1196 | 47.8% |
| 工厂批量生成 | 735 | 29.4% |
| **合计可运行** | **1931** | **77.2%** |
| 完全未实现 | 569 | 22.8% |

- 100 个脑类（每类 25 字）中，4 个已 25/25 满编独立实装：颜色、表情、材质、特效。
- 全量明细见 [未实现.md](./未实现.md)。

## 运行

```bash
# 方式一：直接打开
start index.html

# 方式二：本地起个静态服务（推荐，importmap 与模块加载更干净）
python -m http.server 8080
# 打开 http://localhost:8080
```

外链仅三处，均来自 unpkg CDN，首次打开需联网：

```json
"three": "https://unpkg.com/three@0.187.0/build/three.module.js",
"three/addons/": "https://unpkg.com/three@0.187.0/examples/jsm/",
"@dimforge/rapier3d-compat": "https://unpkg.com/@dimforge/rapier3d-compat@0.14.0/rapier.es.js"
```

## 目录

```
.
├── index.html    # 全部内容：样式 / 单字函数表 / 编辑器 / 场景（约 1.3 MB）
├── 未实现.md      # 2500 单字 × 100 脑类的实装审计报告
├── LICENSE
└── README.md
```

## 许可

MIT，见 [LICENSE](./LICENSE)。

---

作者：齐庄 · [2500.ai](https://2500.ai) · 用 2500 个汉字统一命名，是一种信念，也是一场长期实验。
