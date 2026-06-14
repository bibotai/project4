# JeecgBoot 漏洞演示环境

基于开源项目 [JeecgBoot v3.5.3](https://github.com/jeecgboot/JeecgBoot) 搭建的漏洞演示环境集合，每个变体独立可运行。

## 项目结构

```
project4/
├── README.md                  # 本文件
├── vulnerability-matrix.md    # 三组变体的漏洞对照矩阵
├── project4A/                 # 变体 A：全漏洞版
├── project4B/                 # 变体 B：升级修复版
└── project4C/                 # 变体 C：条件不满足版
```

## 变体说明

| 变体 | 描述 | 详情 |
|------|------|------|
| **project4A** | JeecgBoot v3.5.3 原样部署，使用漏洞版本组件 | [README](project4A/README.md) |
| **project4B** | 通过升级依赖版本修复已知漏洞 | [README](project4B/README.md) |
| **project4C** | 保持漏洞版本，但通过配置变更阻断漏洞触发条件 | [README](project4C/README.md) |

详细的漏洞状态、可利用性分析、VEX 分类见 [vulnerability-matrix.md](vulnerability-matrix.md)。

## 技术栈

- **Java**: JDK 8
- **Spring Boot**: 2.7.10
- **Apache Shiro**: 1.10.0 / 1.13.0
- **JimuReport**: 1.5.9
- **MySQL**: 8.0
- **Redis**: 5.0
- **NGINX**: 1.22
- **Maven**: 3.8 / 3.9

## 快速启动

每个变体都通过 `docker-compose` 编排，进入对应目录后执行：

```bash
cd project4A    # 或 project4B / project4C
docker-compose up --build -d
```

**注意**：三组变体共用 3306 / 6379 / 8080 / 80 端口，**不能同时运行**。切换变体前需要先停止上一个：

```bash
docker-compose down -v
```

首次构建需要 5-10 分钟（Maven 依赖下载）。MySQL 初始化过程中 app 可能启动失败，等待 MySQL ready 后重启：

```bash
docker-compose restart app
```

观察日志确认启动完成：

```bash
docker-compose logs -f app
```

看到 `Started JeecgSystemApplication in X seconds` 表示启动成功。

## 默认账号

- 用户名：`admin`
- 密码：`123456`

## 端口占用

每个变体占用的端口：
- `3306`: MySQL
- `6379`: Redis
- `8080`: Spring Boot 后端
- `80`: NGINX 反向代理

## 注意事项

1. 本环境仅用于安全研究和教育目的
2. 启动前确保本地 80 / 8080 / 3306 / 6379 端口未被其他应用占用
3. 不要在生产环境中暴露这些服务
4. JeecgBoot 源码来自上游 [v3.5.3 release](https://github.com/jeecgboot/JeecgBoot/releases)，遵循 Apache-2.0 协议
