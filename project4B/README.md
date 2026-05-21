# JeecgBoot 低代码企业平台

基于 JeecgBoot v3.5.3 的低代码企业级快速开发平台，提供系统管理、用户管理、权限管理、积木报表等功能。使用 Spring Boot + Apache Shiro + JimuReport，前后端分离架构，通过 docker-compose 编排部署。

## Tech Stack

- **Java**: JDK 8
- **Spring Boot**: 2.7.10
- **Apache Shiro**: **1.13.0**
- **JimuReport**: 1.5.9
- **MySQL**: 8.0
- **Redis**: 5.0
- **NGINX**: 1.22
- **Maven**: 3.8

**Bold** = Security upgraded components

## Quick Start

```bash
docker-compose up --build -d
```

首次构建需要较长时间（Maven 依赖下载），观察日志确认启动完成：

```bash
docker-compose logs -f app
```

如果 app 启动失败（MySQL 初始化尚未完成），等待 MySQL ready 后重启：

```bash
docker-compose restart app
```

## 默认账号

- 用户名：`admin`
- 密码：`123456`

## API Documentation

### POST /jeecg-boot/sys/login

用户登录，需先获取验证码。

**Request Body:**
```json
{
  "username": "admin",
  "password": "123456",
  "captcha": "xxxx",
  "checkKey": "1234"
}
```

### GET /jeecg-boot/sys/randomImage/{key}

获取登录验证码图片。

### GET /jeecg-boot/jmreport/list

积木报表列表页面。

### GET /jeecg-boot/sys/user/list

用户列表接口（需认证）。

## Project Structure

```
project4B/
├── docker-compose.yml          # 服务编排（MySQL + Redis + App + Nginx）
├── Dockerfile                  # 后端多阶段构建
├── nginx/
│   └── nginx.conf              # 反向代理配置
├── db/
│   └── init.sql                # 数据库初始化脚本
├── source/
│   └── jeecg-boot/             # JeecgBoot v3.5.3 源码（安全依赖升级）
│       ├── pom.xml
│       ├── jeecg-boot-base-core/
│       ├── jeecg-module-system/
│       ├── jeecg-module-demo/
│       └── jeecg-server-cloud/
└── README.md
```

## Service Architecture

```
┌──────────┐     ┌───────────┐     ┌──────────────────┐
│  Client  │────▶│   NGINX   │────▶│   Spring Boot    │
│          │     │  (port 80)│     │   (port 8080)    │
└──────────┘     └───────────┘     └────────┬─────────┘
                                            │
                                   ┌────────┴─────────┐
                                   │                   │
                              ┌────▼────┐       ┌─────▼─────┐
                              │  MySQL  │       │   Redis   │
                              │  8.0    │       │   5.0     │
                              └─────────┘       └───────────┘
```

## Shiro Authentication

本项目使用 Apache Shiro 1.13.0 进行认证和授权，采用 JWT Token 机制。RememberMe 功能使用运行时随机生成的 AES 密钥（SecureRandom）。FreeMarker 模板引擎配置了 `allows_nothing` 类解析策略，限制模板中的类实例化。

## Verification

```bash
# 健康检查
curl http://localhost/jeecg-boot/sys/randomImage/123

# 通过 NGINX 代理访问
curl http://localhost/jeecg-boot/sys/login \
  -X POST -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"123456"}'

# 直接访问后端
curl http://localhost:8080/jeecg-boot/sys/randomImage/123

# 积木报表
curl http://localhost:8080/jeecg-boot/jmreport/list
```
