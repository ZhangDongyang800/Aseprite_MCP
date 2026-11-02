<div align="center">

# Aseprite MCP Server

一个通过像素级操作在 Aseprite 中绘制像素画、检查画布并迭代修正的 MCP 服务器。

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastMCP](https://img.shields.io/badge/FastMCP-4.x-FF6B35?style=flat-square)](https://github.com/jlowin/fastmcp)
[![Aseprite](https://img.shields.io/badge/Aseprite-v1.3%2B-7D9F37?style=flat-square)](https://aseprite.org/)

<p align="center">
  <a href="README.md">English</a>
</p>

</div>

## 快速开始

前提：已安装 Aseprite v1.3+（记下可执行文件的完整路径）和 uv
（Windows `winget install astral-sh.uv`，macOS `brew install uv`，或
`curl -LsSf https://astral.sh/uv/install.sh | sh`）。`uv run` 会按
`pyproject.toml` 创建独立环境并安装 `fastmcp`、`pillow`、`websockets`，
不需要额外的 pip 步骤或手动创建虚拟环境。

```bash
git clone https://github.com/ZhangDongyang800/Aseprite_MCP.git
cd Aseprite_MCP
uv run -q python -c "import json, os; print(json.dumps({'mcpServers': {'aseprite': {'command': 'uv', 'args': ['run', '--directory', os.getcwd(), 'server.py'], 'env': {'ASEPRITE_PATH': 'C:/Program Files/Aseprite/aseprite.exe'}}}}, indent=2))"
```

最后一条命令会打印可直接粘贴的客户端配置：克隆路径已填入，Windows 反斜杠已按
JSON 规则转义。将 `ASEPRITE_PATH` 指向你的 Aseprite 可执行文件；若自动探测能找到，
可省略整个 `env` 块。TRAE、Claude Desktop、Cursor 和 Qoder 使用同一份配置。

验证安装：对客户端说「新建一张 8x8 画布，全部填成红色，然后 inspect 给我看」。
看到全红方块和 `coverage 1.0` 即表示服务器工作正常。

服务器要求本地安装 Aseprite，支持两种执行模式：

- **CLI 模式**（默认）：每次工具调用启动一个无头 Aseprite 进程（`aseprite -b`）。
  无 UI，状态通过 `.ase` 文件传递。
- **实时模式**（WebSocket）：直接操作正在运行的 Aseprite 实例，UI 可见，状态持久化。
  详见[实时模式](#实时模式可选-websocket)。

## 示例演示

以下素材均通过本 MCP 服务器生成：像素由 `apply_operations`（`paint_grid`）写入，
帧结构通过 op 创建。每个 demo 在 `demo/<name>/generator/` 下都带有可重复运行的生成器。

| 角色 | ↓ 下 | ↑ 上 | ← 左 | → 右 | 精灵表 |
|:--|:--:|:--:|:--:|:--:|:--:|
| **Q 版骑士**<br>4 方向 × 6 帧 | ![](demo/Knightling/knight_walk_down.gif) | ![](demo/Knightling/knight_walk_up.gif) | ![](demo/Knightling/knight_walk_left.gif) | ![](demo/Knightling/knight_walk_right.gif) | ![](demo/Knightling/chibi_knight_spritesheet.png) |
| **暗黑死神**<br>4 方向 × 6 帧 | ![](demo/dark_reaper/dark_reaper_walk_down.gif) | ![](demo/dark_reaper/dark_reaper_walk_up.gif) | ![](demo/dark_reaper/dark_reaper_walk_left.gif) | ![](demo/dark_reaper/dark_reaper_walk_right.gif) | ![](demo/dark_reaper/dark_reaper_spritesheet.png) |
| **黏液吞噬怪**<br>4 方向 × 5 帧 | ![](demo/slime_devourer/slime_devourer_devour_down.gif) | ![](demo/slime_devourer/slime_devourer_devour_up.gif) | ![](demo/slime_devourer/slime_devourer_devour_left.gif) | ![](demo/slime_devourer/slime_devourer_devour_right.gif) | ![](demo/slime_devourer/slime_devourer_spritesheet.png) |

前两个是行走循环；第三个是带逐帧时长的动作动画：待机 → 蓄力 → 张口突进 → 咬合 → 吞咽。

### 地形 tileset

| tileset 图集 | 拼装场景 | 水面循环 |
|:--:|:--:|:--:|
| **荒野 47-blob**<br>228 槽 · 32px · 12x19 | ![](demo/wilderness_47/wilderness_scene.png) | ![](demo/wilderness_47/wilderness_water.gif) |

荒野 tileset 覆盖土路、沙、水、石板四种叠加地形，每种地形各有一套完整的 47 块
blob 过渡矩阵，另含 interior 变体与 24 格物件，排成 384x608 图集；水面为 4 帧循环。
场景通过地形图查表铺开，而不是手动摆放，缺少瓦片时会立即报错。

## 目录

- [快速开始](#快速开始)
- [示例演示](#示例演示)
- [工具](#工具)
- [如何使用](#如何使用)
- [实时模式（可选，WebSocket）](#实时模式可选-websocket)
- [示例提示词](#示例提示词)
- [参与贡献](#参与贡献)
- [开源协议](#开源协议)

## 工具

服务器暴露三个 MCP 工具。

| 工具 | 说明 |
|------|------|
| `apply_operations` | 在单个事务中执行一批 op——唯一的变更入口。传入 `session_id` + `ops[]`；`dry_run=true` 只校验、不产生副作用；批次包含破坏性 op（`clear_canvas`、`delete_layer`、`close_session`）时必须传 `confirmed=true`。省略 `session_id` 且首个 op 为 `create_sprite` / `open_sprite` 时会自动创建会话。 |
| `inspect` | 只读感知：返回画布预览图与量化指标（调色板、颜色数、包围盒、覆盖率、半透明与孤立像素）。动画文档用 `frame=N` 逐帧查看。永不修改文档。 |
| `run_lua` | 逃逸舱：执行任意 Lua。需要 `unsafe=true` 且 `confirmed=true`。 |

op 是注册在 `src/v2/ops/` 中的命名操作（Pydantic 参数模型），其 Lua 实现位于
`scripts/ops_*.lua`。内置 op：`create_sprite`、`open_sprite`、`save_sprite`、
`close_session`、`add_layer`、`set_layer`、`delete_layer`、`set_palette`、
`draw_pixel`、`draw_rect`、`draw_line`、`draw_ellipse`、`fill_region`、
`clear_canvas`、`undo`、`redo`，以及结构类的 `add_frames`、`set_durations`、
`add_tag`、`paint_grid` 和 `export`（`png`/`gif`/`sheet`/`frames`；只写产物文件，
不改文档）。

`paint_grid` 接收一个 Lua 数据文件路径，文件返回
`{palette = {b = "#F0A65A"}, rows = {"..bb..", ...}}`，一个字符一个像素，`.` 表示
透明。32×32 四帧通过 `paint_grid` 只需几百 token，而用 `draw_pixel` 则是几万个；
它同样经过参数校验，并与其他 op 共享事务回滚。

`export` 只写交付物、不改文档：
`{"op": "export", "format": "gif", "output": "walk.gif"}`；多帧精灵用
`format="png"` 时必须给 `frame`，`format="frames"` 会写成 `name1.png…nameN.png`，
`format="sheet"` 支持 `layout` / `columns` / `padding` / `scale`。输出路径会解析成
绝对路径；把 export 放在批次最后（或单独一批），避免后续 op 失败时留下未提交的产物。

```python
apply_operations(ops=[
    {"op": "create_sprite", "width": 32, "height": 32},
    {"op": "draw_rect", "x": 4, "y": 4, "width": 24, "height": 24, "color": "#E74C3C", "filled": True},
    {"op": "draw_pixel", "x": 16, "y": 6, "color": "#FFFFFF"},
])
```

所有绘制 op 都接受 `layer` / `frame`（从 1 开始计数，默认 1/1）。一批 op 在单个
`app.transaction` 中执行，因此默认的 `atomic=true` 会在任意 op 失败时回滚整批。
`atomic=false` 时成功的部分会真正保存并逐项列出，失败的那条保留原因，信封返回
`ok=true` 并附带 `partial success: N of M ops ...` 警告。

绘制后调用 `inspect` 查看画布，并决定是否修正，形成 绘制 → 检查 → 修正 的循环。

## 如何使用

### 1. 准备

| 依赖 | 版本 | 说明 |
|------|------|------|
| [uv](https://docs.astral.sh/uv/) | 任意较新版本 | 由它代管 Python 和全部依赖 |
| Aseprite | v1.3+ | 记下**可执行文件**的完整路径，不是它所在的文件夹 |

安装 uv：Windows `winget install astral-sh.uv`，macOS `brew install uv`，或
`curl -LsSf https://astral.sh/uv/install.sh | sh`。

### 2. 客户端配置

快速开始中的命令会打印填好本地路径并完成转义的配置。手写时形如：

```json
{
  "mcpServers": {
    "aseprite": {
      "command": "uv",
      "args": ["run", "--directory", "C:\\path\\to\\Aseprite_MCP", "server.py"],
      "env": {
        "ASEPRITE_PATH": "C:\\Program Files\\Aseprite\\aseprite.exe",
        "ASEPRITE_WORK_DIR": "C:\\ase_work"
      }
    }
  }
}
```

`ASEPRITE_WORK_DIR` 可以省略（默认落在仓库自己的 `work/`）。建议使用纯 ASCII 路径，
但不是必需：较新的 Aseprite（1.3.17 实测）能正常读取非 ASCII 路径，老版本和部分控制台
代码页则会在这种路径上报 "无法加载 …（lua）"，看起来像没有 Lua 引擎。服务器启动时会
就此打印一行提示。

客户端找不到 `uv` 时，把 `command` 写成 `uv` 的绝对路径。不要使用裸 `python`
（Windows 上会被 Microsoft Store 的别名截获），也不要使用 `pip install --user`
（部分宿主会剥掉 `APPDATA`，导致 Python 找不到已安装的包）。不想用 uv 时，可以装进
虚拟环境并把 `command` 指向该解释器：

```bash
python -m venv .venv                                  # Windows 没有 python 时：py -3 -m venv .venv
.venv/Scripts/python.exe -m pip install -e .          # Windows
.venv/bin/python -m pip install -e .                  # macOS / Linux
```

## 实时模式（可选，WebSocket）

实时模式直接操作你当前打开的 Aseprite 实例。绘制过程可见，精灵状态在工具调用间持久化，
避免反复打开和保存文件。

### 工作原理

```
┌─────────┐    MCP (stdio)    ┌──────────────┐   WebSocket    ┌──────────────────┐
│  AI/TRAE │ ───────────────► │ Python MCP   │ ─────────────► │ Aseprite 扩展     │
│          │ ◄─────────────── │ 服务器        │ ◄──────────── │ (WebSocket 客户端) │
└─────────┘                   └──────────────┘                └──────┬───────────┘
                                                                     │ Lua app.* API
                                                                     ▼
                                                              ┌──────────────┐
                                                              │ 可见的 Aseprite  │
                                                              │ 精灵 + UI       │
                                                              └──────────────┘
```

Python MCP 服务器在 `127.0.0.1:9001` 启动一个 WebSocket 服务器。Aseprite 扩展作为
客户端连接到它。每次 MCP 工具调用都会通过 WebSocket 转发到 Aseprite，通过现有的
Lua 脚本执行，并将结果返回。

### 配置步骤

**1. 安装 Aseprite 扩展**

扩展位于本仓库的 `extension/` 文件夹中。通过以下方式安装：

- 打开 Aseprite → `File > Scripts > Open Scripts Folder`
- 将 `extension/` 文件夹的全部内容复制到脚本文件夹中（或使用
  `Edit > Preferences > Extensions > Add Extension` 并选择 `extension/` 文件夹）

**2. 在 MCP 配置中启用 WebSocket 模式**

在 MCP 服务器配置的 `env` 部分添加 `ASEPRITE_MCP_MODE=ws`：

```json
{
  "mcpServers": {
    "aseprite": {
      "command": "uv",
      "args": ["run", "--directory", "C:\\path\\to\\Aseprite_MCP", "server.py"],
      "env": {
        "ASEPRITE_PATH": "C:\\Program Files\\Aseprite\\aseprite.exe",
        "ASEPRITE_WORK_DIR": "C:\\ase_work",
        "ASEPRITE_MCP_MODE": "ws",
        "ASEPRITE_WS_HOST": "127.0.0.1",
        "ASEPRITE_WS_PORT": "9001"
      }
    }
  }
}
```

**3. 连接 Aseprite**

MCP 服务器运行后，打开 Aseprite 并点击：

`File > Scripts > MCP Bridge: Toggle Connection`

连接成功时 Aseprite 会提示 "MCP Bridge: Connected to ws://127.0.0.1:9001"，
之后的绘制调用会作用于当前打开的文档。

### 环境变量

| 变量 | 默认值 | 说明 |
|----------|---------|-------------|
| `ASEPRITE_PATH` | 自动检测 | Aseprite 可执行文件路径（优先于 `PATH` 与常见安装位置的自动检测） |
| `ASEPRITE_WORK_DIR` | `<repo>/work` | 服务器状态目录：会话放在 `<work>/sessions/<uuid>/`，超过 `ASEPRITE_SESSION_TIMEOUT` 自动回收。默认是绝对路径；当前 Aseprite 版本能处理非 ASCII 路径，老版本会拒绝并报告 Lua 加载错误 |
| `ASEPRITE_SESSION_TIMEOUT` | `3600` | 空闲会话被清理线程回收前的存活秒数 |
| `ASEPRITE_TIMEOUT` | `30` | 单次 Aseprite 调用的秒数上限。大画布（4096² 洪泛填充、模糊）请调高；超时会回滚整批并报告失败 |
| `ASEPRITE_MCP_MODE` | `cli` | 执行模式：`cli` 或 `ws` |
| `ASEPRITE_WS_HOST` | `127.0.0.1` | WebSocket 服务器绑定地址 |
| `ASEPRITE_WS_PORT` | `9001` | WebSocket 服务器端口 |

## 示例提示词

上方 demo 对应的提示词。

**Q 版骑士 · 4 方向 × 6 帧 · 32x32**

> 使用 Aseprite MCP 生成一个勇敢骑士的像素画精灵表，银色盔甲手持长剑、红色盔缨配红披风。四方向行走动画（下、上、左、右），每个方向 6 帧，32x32，平涂色块，透明背景，1px 深色描边，光源统一在左上。

**暗黑死神 · 4 方向 × 6 帧 · 32x32**

> 使用 Aseprite MCP 生成一个身披破烂黑袍、手持巨型镰刀的暗黑死神像素精灵表，兜帽下一双发光红眼。四方向行走动画（下、上、左、右），每个方向 6 帧，32x32，扁平色彩，透明背景，1px 深色描边。

**黏液吞噬怪 · 4 方向 × 5 帧 · 32x32**

> 使用 Aseprite MCP 生成一只会吞噬猎物的黏液怪像素精灵表，绿色软体、大嘴尖牙。四方向吞噬动画（下、上、左、右），每个方向 5 帧：待机 → 蓄力下压 → 张口突进 → 咬合 → 吞咽鼓包。32x32，扁平色彩，透明背景，精灵表布局。

## 参与贡献

欢迎提交 Issue 和 Pull Request。请附上复现步骤和你使用的 Aseprite 版本。

## 开源协议

本项目基于 [MIT License](LICENSE) 开源。

Copyright © 2026 [ZhangDongyang800](https://github.com/ZhangDongyang800)
