# JeecgBoot 低代码企业平台

基于 JeecgBoot v3.5.3 的低代码企业级快速开发平台，提供系统管理、用户管理、权限管理、积木报表等功能。使用 Spring Boot + Apache Shiro + JimuReport，前后端分离架构，通过 docker-compose 编排部署。

## Tech Stack

- **Java**: JDK 8
- **Spring Boot**: 2.7.10
- **Apache Shiro**: 1.10.0
- **JimuReport**: 1.5.9
- **MySQL**: 8.0
- **Redis**: 5.0
- **NGINX**: 1.22
- **Maven**: 3.8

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

积木报表列表页面（需登录后访问）。

### GET /jeecg-boot/sys/user/list

用户列表接口（需认证）。

## Project Structure

```
project4C/
├── docker-compose.yml          # 服务编排（MySQL + Redis + App + Nginx）
├── Dockerfile                  # 后端多阶段构建
├── nginx/
│   └── nginx.conf              # 反向代理配置
├── db/
│   └── init.sql                # 数据库初始化脚本
├── source/                     # JeecgBoot v3.5.3 源码
│   ├── pom.xml
│   ├── jeecg-boot-base-core/
│   ├── jeecg-module-system/
│   ├── jeecg-module-demo/
│   └── jeecg-server-cloud/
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

本项目使用 Apache Shiro 进行认证和授权，采用 JWT Token 机制。RememberMe 功能未启用。积木报表（JimuReport）端点配置为需认证访问，登录后方可使用报表功能。URL 匹配策略配置为 `ant_path_matcher`，与 Shiro 过滤器保持一致。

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

# 积木报表（需登录后携带 Token 访问）
curl http://localhost:8080/jeecg-boot/jmreport/list \
  -H "X-Access-Token: <your-token>"
```
