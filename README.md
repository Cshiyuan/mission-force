# Mission Force

**任务协作管理应用（课程大作业）**

一个帮助用户高效管理日常任务的移动应用。支持个人任务管理、小组协作、投票决策和专注倒计时模式，让任务执行更有条理。

## 功能

- **任务管理** -- 创建、分类、设置截止日期与提醒
- **小组协作** -- 创建小组，分配任务给成员，跟踪进度
- **投票决策** -- 小组内发起投票，集体决策
- **专注模式** -- 倒计时 + 勿扰模式，减少手机干扰
- **用户系统** -- 注册登录、个人资料管理

## 截图

<img src="docs/screenshots/%E5%9B%BE%E7%89%87%201.png" width="30%" /> <img src="docs/screenshots/%E5%9B%BE%E7%89%87%202.png" width="30%" /> <img src="docs/screenshots/%E5%9B%BE%E7%89%87%203.png" width="30%" />

<img src="docs/screenshots/3%E6%9C%88-17-2017%2015-53-15.gif" width="45%" /> <img src="docs/screenshots/3%E6%9C%88-17-2017%2015-53-34.gif" width="45%" />

## 技术架构

```
Android 客户端 (Java)
    ↓ HTTP (Volley)
PHP API 服务端 (PhalApi)
    ↓
MySQL
```

- **客户端**: Android 原生开发 (Java)，Volley 网络请求，ButterKnife 视图绑定，Material Design 风格 UI
- **服务端**: PHP + PhalApi 框架，三层架构 (Api / Domain / Model)，NotORM 数据库抽象层

## 项目结构

```
├── android/    Android 客户端
├── api/        PHP API 后端
└── docs/       截图等文档
```

## 本地开发

**Android 端**：使用 Android Studio 打开 `android/` 目录。

**API 端**：

1. 导入 `api/Data/` 下的 SQL 文件到 MySQL
2. 修改 `api/Config/dbs.php` 中的数据库连接信息
3. 将 `api/` 部署到 PHP 环境（如 Apache/Nginx + PHP 5.3+）
4. API 入口：`api/Public/missionforce/`
