# Box-App

<div align="center">

![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)
![License](https://img.shields.io/badge/license-Proprietary-red.svg)
![Platform](https://img.shields.io/badge/platform-BM1684%20%7C%20BM1684X-green.svg)
![C++](https://img.shields.io/badge/C%2B%2B-17-orange.svg)

**基于算能 TPU 的高性能边缘 AI 推理平台**

[功能特性](#功能特性) • [快速开始](#快速开始) • [文档](#文档) • [架构](#架构) • [贡献](#贡献)

</div>

---

## 📖 项目简介

Box-App 是一个专为边缘计算场景设计的 AI 视频分析平台，基于算能（Sophon）BM1684/BM1684X TPU 芯片开发。系统支持实时视频流的目标检测、图像分割等多种 AI 推理任务，广泛应用于工业视觉检测、智能安防、智慧城市等领域。

### 核心优势

- 🚀 **高性能**: 利用 TPU 硬件加速，支持多路视频流并发处理
- 🔧 **易部署**: 完善的 REST API 和 Web 管理界面
- 🎯 **灵活性**: Lua 脚本引擎支持业务逻辑定制
- 📊 **可扩展**: 模块化设计，易于添加新功能
- 🛡️ **生产级**: 包含授权管理、系统监控、自动重启等运维功能

## ✨ 功能特性

### AI 推理能力

- ✅ YOLOv8 目标检测
- ✅ YOLOv8 实例分割
- ✅ YOLOv8 旋转框检测（OBB）
- ✅ 多模型并发推理
- ✅ ROI 区域配置

### 视频流处理

- ✅ RTSP 视频流接入
- ✅ 硬件解码加速（FFmpeg + BMCV）
- ✅ 跳帧处理优化
- ✅ 自动断线重连
- ✅ 多任务并行处理

### 结果输出

- ✅ MQTT 异步推送
- ✅ HTTP POST 转发
- ✅ SSE 实时图像流
- ✅ Lua 脚本自定义处理

### 系统管理

- ✅ 完整的 REST API（50+ 接口）
- ✅ Web 管理界面
- ✅ 模型热加载
- ✅ 任务动态管理
- ✅ License 授权验证
- ✅ 日志级别动态调整
- ✅ 系统在线更新

## 🚀 快速开始

### 环境要求

**硬件**:
- 算能 BM1684/BM1684X TPU（PCIe 卡或 SoC 盒子）
- 内存: ≥4GB
- 存储: ≥16GB

**软件**:
- Ubuntu 20.04+ / Debian 10+
- Sophon SDK
- GCC 9+ / CMake 3.16+

### 安装依赖

```bash
# 安装系统依赖
sudo apt update
sudo apt install -y build-essential cmake git

# 安装 Sophon SDK（根据实际情况调整）
sudo dpkg -i sophon-*.deb
sudo apt install -f

# 安装其他依赖
sudo ./scripts/install_deps.sh
```

### 编译

**PCIe 模式**:
```bash
mkdir build && cd build
cmake -DTARGET_ARCH=pcie -DCMAKE_BUILD_TYPE=Release ..
make -j$(nproc)
```

**SoC 模式**:
```bash
mkdir build && cd build
cmake -DTARGET_ARCH=soc -DSDK=/opt/sophon/sophon-sdk ..
make -j$(nproc)
```

### 运行

```bash
# 直接运行
./build/bin/box-app.pcie

# 或使用 systemd 服务
sudo systemctl start box-app
```

### 快速测试

```bash
# 检查服务状态
curl http://localhost:9000/api/v1/health

# 上传模型
curl -X POST http://localhost:9000/api/v1/models/upload \
  -F "model_file=@yolov8n.bmodel" \
  -F "type=detection" \
  -F "version=yolov8" \
  -F "hardware=BM1684" \
  -F "model_name=person_det"

# 测试推理
curl -X POST http://localhost:9000/api/v1/detect/detection-yolov8-BM1684-person_det \
  -F "image=@test.jpg"
```

## 📚 文档

完整文档位于 `docs/kiro-docs/` 目录：

| 文档 | 说明 |
|------|------|
| [需求文档](docs/kiro-docs/01-需求文档.md) | 项目需求规格和功能说明 |
| [架构设计](docs/kiro-docs/02-架构设计文档.md) | 系统架构和模块设计 |
| [实现文档](docs/kiro-docs/03-实现文档.md) | 代码实现细节和技术方案 |
| [运行部署](docs/kiro-docs/04-运行部署文档.md) | 部署指南和运维手册 |
| [开发指南](docs/kiro-docs/05-开发指南.md) | 开发环境和编码规范 |
| [数据库指南](docs/kiro-docs/database-guide.md) | SQLite 数据库使用指南 |
| [License 指南](docs/license-usage-guide.md) | License 授权管理指南 |
| [任务系统指南](docs/kiro-docs/task-system-guide.md) | 任务管理系统说明 |

### API 文档

详细的 API 接口文档请参考：

- 📄 [Markdown 格式](docs/apis.md) - 完整的 API 接口说明
- 📋 [OpenAPI 规范](docs/openapi.yaml) - OpenAPI 3.0 标准格式
- 🌐 [Swagger UI](docs/kiro-docs/swagger-ui-setup.md) - 可视化 API 文档（推荐）

#### 设置 Swagger UI

```bash
# 自动安装 Swagger UI
./scripts/setup-swagger-ui.sh

# 启动服务后访问
# http://localhost:9000/swagger-ui/index.html
```

主要接口：
- `/api/v1/health` - 健康检查
- `/api/v1/models` - 模型管理
- `/api/v1/tasks` - 任务管理
- `/api/v1/detect/{model_key}` - 目标检测
- `/api/v1/segment/{model_key}` - 图像分割
- `/api/v1/db/tasks` - 数据库查询（新增）

## 🏗️ 架构

### 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                      Web 接口层                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  REST API    │  │  SSE Stream  │  │  Web UI      │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                      业务逻辑层                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ 任务管理器   │  │ 模型管理器   │  │ 系统控制器   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                      核心处理层                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ 流处理器     │  │ 推理线程池   │  │ 结果转发器   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                      硬件抽象层                              │
│         Sophon SDK + FFmpeg + OpenCV (BMCV)                 │
└─────────────────────────────────────────────────────────────┘
```

### 技术栈

- **语言**: C++17
- **AI 框架**: Sophon SDK (BMRuntime, BMCV)
- **视频处理**: FFmpeg (硬件解码)
- **Web 框架**: cpp-httplib
- **数据库**: SQLite3
- **消息队列**: MQTT (NanoSDK)
- **脚本引擎**: Lua 5.x
- **配置管理**: YAML-CPP
- **日志系统**: spdlog
- **JSON 处理**: nlohmann/json
- **API 文档**: OpenAPI 3.0 + Swagger UI

## 📁 项目结构

```
box-app/
├── CMakeLists.txt          # CMake 构建配置
├── README.md               # 项目说明
├── config/                 # 配置文件
│   └── config.yaml
├── include/                # 头文件
│   ├── task_manager.hpp
│   ├── model_manager.hpp
│   └── ...
├── src/                    # 源文件
│   ├── main.cpp
│   ├── task_manager.cpp
│   └── ...
├── docs/                   # 文档
│   ├── kiro-docs/         # 完整文档
│   └── apis.md            # API 文档
├── scripts/                # 脚本工具
│   ├── install_deps.sh
│   ├── package.sh
│   └── ...
├── web/                    # Web 前端
│   └── index.html
└── tasks/                  # 任务配置（运行时）
```

## 🔧 配置示例

### 系统配置 (config/config.yaml)

```yaml
server:
  host: "0.0.0.0"
  port: 9000

logging:
  level: "info"
  file: "/apps/box-app/logs/box-app.log"

image_cache:
  max_images_per_task: 30
```

### 任务配置 (tasks/task_001.json)

```json
{
  "taskId": "camera_01",
  "devId": "device_001",
  "rtspUrl": "rtsp://192.168.1.100:554/stream",
  "skipFrame": 2,
  "autoStart": true,
  "inferenceTasks": [{
    "type": "detection",
    "modelName": "person_det",
    "forwardInfo": {
      "type": "mqtt",
      "host": "192.168.1.200",
      "port": 1883,
      "topic": "ai/detection/result"
    }
  }]
}
```

## 🎯 应用场景

### 工业视觉检测
- 生产线产品缺陷检测
- 零件装配质量检测
- 包装完整性检测

### 智能安防
- 人员入侵检测
- 车辆违停检测
- 异常行为识别

### 智慧城市
- 交通流量统计
- 违章停车检测
- 垃圾分类监控

### 零售分析
- 客流统计
- 热力图分析
- 货架商品识别

## 📊 性能指标

| 指标 | 数值 | 说明 |
|------|------|------|
| 并发视频流 | ≥10 路 | 1080P 分辨率 |
| 推理延迟 | ≤200ms | 单帧处理时间 |
| API 吞吐量 | ≥100 QPS | 单实例 |
| 内存使用 | ≤4GB | 峰值内存 |
| 系统可用性 | ≥99.9% | 月度统计 |

## 🤝 贡献

欢迎贡献代码、报告问题或提出建议！

### 贡献流程

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'feat: Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

### 代码规范

- 遵循 Google C++ Style Guide
- 使用 clang-format 格式化代码
- 编写单元测试
- 更新相关文档

详细开发指南请参考 [开发指南](docs/kiro-docs/05-开发指南.md)

## 📝 更新日志

### v2.0.0 (2026-03-17)
- ✨ 新增 SQLite 数据库支持
- ✨ 新增 OpenAPI 3.0 规范文档
- ✨ 新增 Swagger UI 可视化文档
- ✨ 新增数据库查询 REST API
- ✨ 新增推理历史记录功能
- ✨ 增加 BM1684X 支持
- ✨ 添加 Lua 脚本引擎
- ✨ 实现任务结果聚合
- 🐛 修复内存泄漏问题
- ⚡ 优化并发性能

详细更新日志请参考 [changelog.md](changelog.md) 和 [CHANGELOG-v2.0.md](docs/kiro-docs/CHANGELOG-v2.0.md)

## 📄 许可证

本项目为商业软件，需要有效的 License 才能运行。

- 开发版 License: 用于开发和测试
- 商业版 License: 用于生产环境

获取 License 请联系：[your-email@example.com](mailto:your-email@example.com)

## 🔗 相关链接

- [算能官网](https://www.sophgo.com/)
- [Sophon SDK 文档](https://developer.sophgo.com/)
- [YOLOv8 官方文档](https://docs.ultralytics.com/)

## 💬 支持

如有问题或需要帮助，请通过以下方式联系：

- 📧 Email: support@example.com
- 💬 微信群: [扫码加入]
- 🐛 Issues: [GitHub Issues](https://github.com/your-org/box-app/issues)

## 👥 团队

本项目由 [Your Team Name] 开发和维护。

## 🙏 致谢

感谢以下开源项目：

- [cpp-httplib](https://github.com/yhirose/cpp-httplib)
- [nlohmann/json](https://github.com/nlohmann/json)
- [spdlog](https://github.com/gabime/spdlog)
- [yaml-cpp](https://github.com/jbeder/yaml-cpp)

---

<div align="center">

**⭐ 如果这个项目对你有帮助，请给我们一个 Star！**

Made with ❤️ by [Your Team Name]

</div>
