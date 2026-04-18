<img width="2559" height="1329" alt="屏幕截图 2026-04-18 170836" src="https://github.com/user-attachments/assets/7f0f8b84-7ddb-4745-8dcb-bbfcb878c895" /><img width="2559" height="1332" alt="屏幕截图 2026-04-18 170928" src="https://github.com/user-attachments/assets/ab160be4-b09a-4d87-bcd4-76483ea0730d" /><h1 align="center">Music Website</h1>

<br/>

## 项目说明

本音乐网站基于成熟的前后端分离架构设计。客户端（面向普通用户）和后台管理端（面向管理员）均使用 **Vue 3** 框架来实现；服务端使用了 **Spring Boot + MyBatis Plus** 来构建高效稳定的 API；数据持久层使用了 **MySQL**，并利用 **Redis** 和 **MinIO** 完善了缓存机制与对象分布式存储。

为了适应现代化的服务器运维和部署，项目的全部模块均已实现**容器化配置（Docker）**，并编写了统一的 Docker Compose 编排脚本，极大地降低了上线部署和二次开发的门槛。

<br/>

## 项目预览

### 前台功能预览

<img width="2559" height="1332" alt="屏幕截图 2026-04-18 170928" src="https://github.com/user-attachments/assets/d4ec6997-4276-49b3-9206-e49c789c088e" />
<img width="2559" height="1329" alt="屏幕截图 2026-04-18 170836" src="https://github.com/user-attachments/assets/aa64302e-cbd7-41e0-bb85-f6ff77fee60d" />
<img width="2558" height="1328" alt="屏幕截图 2026-04-18 170804" src="https://github.com/user-attachments/assets/3b0bad41-9bb4-4a5b-84a5-92f2cee19ded" />
<img width="2555" height="1458" alt="屏幕截图 2026-04-18 170235" src="https://github.com/user-attachments/assets/f2305cda-c159-44b9-b0ef-47f01edab4f3" />


### 后台管理预览

<img width="2559" height="1326" alt="屏幕截图 2026-04-18 171021" src="https://github.com/user-attachments/assets/88270b4d-bcce-4288-8d54-1dfb27bad708" />
<img width="2559" height="1334" alt="屏幕截图 2026-04-18 171104" src="https://github.com/user-attachments/assets/d7a88600-143e-41a2-ad43-d3c818a05801" />


## 核心功能点

- **沉浸式音乐播放器**：支持全局悬浮播放、歌词同步滚动、双端音量及拖动控制
- **社交互动与生态**：歌单打分系统、歌曲及歌单的评论流控制
- **用户鉴权中枢**：全方位的登录、注册、个人资料与自定义头像修改
- **快捷智能检索**：支持对海量歌曲、歌手及精选歌单的模糊匹配与分类检索
- **数据管理后端**：可视化的大屏图标仪表盘，以及对用户、歌曲、歌手及流派的增删改查权限体系

<br/>

## 技术栈与基础设施

### 后端架构
**SpringBoot (v2.6) + MyBatis Plus + Redis + MinIO**

### 前端 UI
**Vue 3.0 + TypeScript + Vue-Router + Vuex + Axios + ElementPlus + Echarts**

### 服务构建与部署环境
**Docker + Docker-Compose + Nginx (前后端反向代理统一分发)**

<br/>

## 快速上手与统一部署 (Docker)

本工程默认支持一键将 前台 Vue + 后台 Vue + Spring 后端服务 组合为纯净的微服务并运行在 Nginx 沙箱内。

### 1、准备本地依赖及静态资源
前往百度网盘下载本网站基础运行依赖的图片集及歌曲文件。
（链接: https://pan.baidu.com/s/1Qv0ohAIPeTthPK_CDwpfWg 提取码: gwa4 ）
保证提取后的 `img` 及 `song` 文件归类进入工程对应的本地目录或随后上传至 MinIO 服务器中。

### 2、启动所有容器
在项目根目录，输入一条命令启动包含应用组件+数据库集群在内的所有服务：
```bash
docker compose up -d --build
```
*这将会自动映射拉起 `MySQL(3306)`、`Redis(6379)` 和 `MinIO(9000)`，自动编译打包前后端应用并挂载进内网互相通信。*

### 3、访问项目与数据绑定
成功拉起容器后，无需再忍受跨域等痛苦，各端口自动分离运作：
- **前台商城 / 用户端访问**： `http://IP:8080`
- **后台运营 / 管理端访问**： `http://IP:8081`

**【重要提示】静态数据与 MinIO 配置**：
本项目的图片上传及展示逻辑默认连接到了敏捷轻量的对象存储服务器 MinIO 身上。请您第一次启动后，在浏览器访问 `http://IP:9001` (账密皆为 `minioadmin`)，并在控制面板新建名称为 `user01` 的数据存储桶（Bucket），再把网盘下好的海报等资源文件放入该桶对应的子文件夹下，即可点亮所有的网站图层渲染。

## License

This application software is licensed under the MIT License.
