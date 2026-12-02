# 跃码 OJ（LeapOJ）后端 · 微服务版

> 基于 Spring Cloud Alibaba 的在线判题系统（OJ）后端，拆分为网关、用户、题目、判题四个微服务，判题通过 RabbitMQ 异步解耦、由独立代码沙箱执行。

## 简介

跃码 OJ 是一个在线编程判题平台。本项目是其后端「微服务版」实现：把单体应用按业务域拆成 **用户 / 题目 / 判题 / 网关** 四个服务，配合 Nacos 服务发现、Spring Cloud Gateway 统一入口、OpenFeign 服务间调用、Spring Session + Redis 共享登录态、RabbitMQ 异步判题。

## 技术栈

| 分类 | 选型 |
| --- | --- |
| 语言 / 构建 | Java 8、Maven 多模块 |
| 框架 | Spring Boot 2.6.13、Spring Cloud 2021.0.5、Spring Cloud Alibaba 2021.0.5.0 |
| 注册 / 熔断限流 | Nacos Discovery、Sentinel |
| 网关 / 调用 | Spring Cloud Gateway、OpenFeign + LoadBalancer |
| 存储 | MySQL（MyBatis-Plus 3.5.2）、Redis + Spring Session |
| 消息队列 | RabbitMQ |
| 工具 / 文档 | Hutool、Gson、Lombok、Knife4j 4.4.0 |

## 模块划分

| 模块 | 端口 | 职责 |
| --- | --- | --- |
| `leapoj-backend-gateway` | 8101 | 统一入口，路由转发、Knife4j 文档聚合、跨域、拦截 `/inner/**` 内部接口 |
| `leapoj-backend-user-service` | 8102 | 注册 / 登录 / 注销、用户管理、登录态 |
| `leapoj-backend-question-service` | 8103 | 题目与题目提交、投递判题消息 |
| `leapoj-backend-judge-service` | 8104 | 消费判题消息、调用代码沙箱、比对输出、回写结果 |
| `leapoj-backend-service-client` | — | OpenFeign 接口定义（User / Question / Judge） |
| `leapoj-backend-model` | — | 实体、DTO、VO、枚举、代码沙箱模型 |
| `leapoj-backend-common` | — | 统一响应、错误码、全局异常、注解、常量与工具类 |

## 判题流程

```
前端 → 网关(8101)
        └─ /api/question/question_submit/do → 题目服务(8103)
              1. 写入提交记录（status = 等待中）
              2. 发送 questionSubmitId 到 RabbitMQ
                     code_exchange / my_routingKey → code_queue
                                               ↓
                     判题服务(8104) 消费消息 → 状态改为「判题中」
                                               ↓
                     代码沙箱执行（example / remote / thirdParty）
                                               ↓
                     比对输出 → 写入 judgeInfo 与最终状态
```

服务间强依赖的数据读取（如按 id 查用户、查题目、更新提交状态）走 Feign 的 `/inner` 接口，内部接口在网关层被统一禁止外部访问。

## 快速开始

### 1. 前置环境

- JDK 8、Maven 3.6+
- MySQL 8（默认库名 `leapoj`）
- Redis（默认端口 6379）
- Nacos 注册中心（`127.0.0.1:8848`）
- RabbitMQ（`127.0.0.1:5672`，默认 guest/guest）
- 代码沙箱服务（可选，默认 `http://localhost:8090/executeCode`）

### 2. 初始化数据

- 建库 `leapoj`，创建 `user`、`question`、`question_submit` 三张表并导入初始数据。
- 创建判题用交换机与队列：启动前执行一次 `InitRabbitMQ.doInit()`，或手动创建
  交换机 `code_exchange`（direct）、队列 `code_queue`、绑定键 `my_routingKey`。

### 3. 修改配置

各服务 `src/main/resources/application.yml` 中标注 `todo 需替换配置` 的部分需改成本地环境：

- `spring.datasource`：MySQL 地址、用户名、密码
- `spring.redis`：Redis 地址与密码
- `spring.rabbitmq`：RabbitMQ 地址与账号
- `codesandbox.type`：`example`（示例沙箱）/ `remote`（远程沙箱）/ `thirdParty`

### 4. 启动

**启动顺序：user-service → question-service → judge-service → gateway**，然后访问 API 文档：

```
http://localhost:8101/doc.html
```

## 主要接口

| 服务 | 接口前缀 | 示例 |
| --- | --- | --- |
| 用户 | `/api/user` | `/register`、`/login`、`/logout`、`/get/login`、`/list/page/vo` |
| 题目 | `/api/question` | `/add`、`/get/vo`、`/list/page/vo`、`/edit`、`/question_submit/do`、`/question_submit/list/page` |
| 判题 | `/api/judge` | 主要供内部调用（`/inner/do`） |

所有接口经网关（8101）访问，统一返回 `BaseResponse{ code, data, message }`。

## 说明

- 网关基于 WebFlux，**不要引入 `spring-boot-starter-web`**，否则启动会报 MVC 与 Gateway 冲突。
- `@AuthCheck(mustRole = "admin")` 为管理员校验注解，权限切面尚未实现，管理员接口请勿直接暴露到公网。
- 根目录 `src/`、`HELP.md` 为项目初期验证 Nacos / Sentinel 的示例代码，不属于任何 Maven 模块，可忽略。
- `application.yml` 中的数据库 / Redis 密码为本地开发配置，部署前请替换并通过环境变量或配置中心管理。
