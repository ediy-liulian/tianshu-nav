# 天枢导航 · 客户端安装包

当前版本：1.1.036

- 演示：https://nav.ediy.net/demo/
- 主页：https://nav.ediy.net

## 下载

| 文件 | 架构 | 说明 | 大小 | SHA256 |
| --- | --- | --- | --- | --- |
| `fpk/tianshu-nav-1.1.036-arm.fpk` | ARM64 | 飞牛 fnOS 安装包 | 63.7 MB | `0C7DEE4B0E3B40F5FE223C0F76E76868EAD6F4EA0AD983D5C75447BFF3CC25CA` |
| `fpk/tianshu-nav-1.1.036-x86.fpk` | x86 / amd64 | 飞牛 fnOS 安装包 | 63.9 MB | `287594C749C3150781DD3DAD6BD4C11770123AAA083170839E711BA668B30ADD` |
| `docker/tianshu-nav-docker-1.1.036-arm.zip` | ARM64 | Docker 离线部署包（含镜像） | 60.2 MB | `9F937CD38B9F4BD96F5C3D13A2C11080FA635C63A124C784BBD06E0B2A3BEE26` |
| `docker/tianshu-nav-docker-1.1.036-x86.zip` | x86 / amd64 | Docker 离线部署包（含镜像） | 60.7 MB | `D0D8E47BAF776D8B2CEF188652D0CC508E9CE04F521F26E9AEC16A6BED4EAF31` |
| `docker/tianshu-nav-docker-online-1.1.036-x86.zip` | x86 / amd64 | Docker 在线部署包（本地构建镜像） | 2.2 MB | `23DF1A6E89A38617C0108050668DBD5C32A8CF9A4A261DE97C0CEE4091E85FDD` |
| `docker/tianshu-nav-docker-online-1.1.036-arm.zip` | ARM64 | Docker 在线部署包（本地构建镜像） | 2.2 MB | `6FB327A02FF4D87C27225B95B6D51729C79EFD7D0975E4DA8D87D77199B7DF24` |
| `docker/tianshu-nav-docker-1.1.036-x86.zip` | x86 / amd64 | Docker 离线部署包（含镜像） | 60.7 MB | `D0D8E47BAF776D8B2CEF188652D0CC508E9CE04F521F26E9AEC16A6BED4EAF31` |

完整 SHA256 清单见 [SHA256清单-正式版递增-v1.1.036.md](SHA256清单-正式版递增-v1.1.036.md)。

## 安装

飞牛 fnOS：打开「应用商店」搜索「天枢导航」直接安装（系统自动匹配 x86 / ARM 架构），完成后访问 `http://<飞牛IP>:16080`。无法访问应用商店时，下载对应架构的 `.fpk`，在「应用中心 → 手动安装」中上传即可。

Docker 离线包：解压后执行 `docker load -i tianshu-nav-image-<架构>.tar`，再 `docker compose up -d`，访问 `http://<主机IP>:16080`。端口在 `docker-compose.yml` 的 `16080:8080` 处修改。

Docker 在线包：解压后执行 `sh install.sh`（首次会联网拉取 `node:22-alpine`），访问 `http://<主机IP>:16080`。升级用 `sh update.sh`。

默认账号 `admin`，密码见安装包内说明；登录后请自行修改。
