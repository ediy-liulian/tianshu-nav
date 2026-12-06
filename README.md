# 天枢导航 · 客户端安装包

当前版本：1.1.031

- 演示：https://nav.ediy.net/demo/
- 主页：https://nav.ediy.net

## 下载

| 文件 | 架构 | 说明 | 大小 | SHA256 |
| --- | --- | --- | --- | --- |
| `fpk/tianshu-nav-1.1.031-arm.fpk` | ARM64 | 飞牛 fnOS 安装包 | 63.7 MB | `D72A292D0D40B2DFFEC8E6A07BF65550F7A5D0F3B2A4AFE14BA2F25996688F7B` |
| `fpk/tianshu-nav-1.1.031-x86.fpk` | x86 / amd64 | 飞牛 fnOS 安装包 | 63.9 MB | `21DC9DF62E68AD7F28739A1141841F811B3F9CBF3200CCD2286A7451BA1BC7A0` |
| `docker/tianshu-nav-docker-1.1.031-arm.zip` | ARM64 | Docker 离线部署包（含镜像） | 60.2 MB | `BC6661ABA729C3EA0E3BC714F8740A4AE43742A25E4503B6792B3BB99721F98C` |
| `docker/tianshu-nav-docker-1.1.031-x86.zip` | x86 / amd64 | Docker 离线部署包（含镜像） | 60.7 MB | `4028F978432DB4861422D3A62494B1F92AC676D4CAE15AEC90F4A8A877DD9DC7` |
| `docker/tianshu-nav-docker-online-1.1.031-x86.zip` | x86 / amd64 | Docker 在线部署包（本地构建镜像） | 2.2 MB | `C83DFAAD66509D8ABD9A2FB877A70CB3740FB88D9E5E8F1DE0B7AE8B4AD943D9` |
| `docker/tianshu-nav-docker-online-1.1.031-arm.zip` | ARM64 | Docker 在线部署包（本地构建镜像） | 2.2 MB | `D0354713057C2CFF9EFF5B87DAB05765C477C8447E9F099640E24DCC0F6CE192` |
| `docker/tianshu-nav-docker-1.1.031-x86.zip` | x86 / amd64 | Docker 离线部署包（含镜像） | 60.7 MB | `4028F978432DB4861422D3A62494B1F92AC676D4CAE15AEC90F4A8A877DD9DC7` |

完整 SHA256 清单见 [SHA256清单-正式版递增-v1.1.031.md](SHA256清单-正式版递增-v1.1.031.md)。

## 安装

飞牛 fnOS：下载对应架构的 `.fpk`，在「应用中心 → 手动安装」中安装，完成后访问 `http://<飞牛IP>:16080`。

Docker 离线包：解压后执行 `docker load -i tianshu-nav-image-<架构>.tar`，再 `docker compose up -d`，访问 `http://<主机IP>:16080`。端口在 `docker-compose.yml` 的 `16080:8080` 处修改。

Docker 在线包：解压后执行 `sh install.sh`（首次会联网拉取 `node:22-alpine`），访问 `http://<主机IP>:16080`。升级用 `sh update.sh`。

默认账号 `admin`，密码见安装包内说明；登录后请自行修改。
