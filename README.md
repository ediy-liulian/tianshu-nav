# 天枢导航 · 客户端安装包

当前版本：1.1.030

- 演示：https://nav.ediy.net/demo/
- 主页：https://nav.ediy.net

## 下载

| 文件 | 架构 | 说明 | 大小 | SHA256 |
| --- | --- | --- | --- | --- |
| `fpk/tianshu-nav-1.1.030-arm.fpk` | ARM64 | 飞牛 fnOS 安装包 | 61.4 MB | `0BE0D39AE04030BF08E8E877D28E6A7266B466E7293AC8B446E2CB6A781A9C1E` |
| `fpk/tianshu-nav-1.1.030-x86.fpk` | x86 / amd64 | 飞牛 fnOS 安装包 | 61.9 MB | `96DFC7790B0BEBB39351821AF53EF0DB329C36C9CDC3F521F7F5F331062847CA` |
| `docker/tianshu-nav-docker-1.1.030-arm.zip` | ARM64 | Docker 离线部署包（含镜像） | 60.2 MB | `E0C9AD035C8F5E5120CF3DAC53AFC066175B43536857E6E9ED669BCAF9B721C0` |
| `docker/tianshu-nav-docker-1.1.030-x86.zip` | x86 / amd64 | Docker 离线部署包（含镜像） | 60.7 MB | `0681B44C045BCD940F8EAFCA913704957E3CD17FB06059FA369A08A79F82D9D2` |
| `docker/tianshu-nav-docker-online-1.1.030-x86.zip` | x86 / amd64 | Docker 在线部署包（本地构建镜像） | 2.2 MB | `CE304E9FD99D546EB78B42E463B8D9E9FED782994234D423DAE2CA812C986EBE` |
| `docker/tianshu-nav-docker-online-1.1.030-arm.zip` | ARM64 | Docker 在线部署包（本地构建镜像） | 2.2 MB | `A932A2DF861BAB3204FCB3A0D471D20F9944C428A1DB8A109622D30F7FAA38CC` |

完整 SHA256 清单见 [SHA256清单-正式版递增-v1.1.030.md](SHA256清单-正式版递增-v1.1.030.md)。

## 安装

飞牛 fnOS：下载对应架构的 `.fpk`，在「应用中心 → 手动安装」中安装，完成后访问 `http://<飞牛IP>:16080`。

Docker 离线包：解压后执行 `docker load -i tianshu-nav-image-<架构>.tar`，再 `docker compose up -d`，访问 `http://<主机IP>:16080`。端口在 `docker-compose.yml` 的 `16080:8080` 处修改。

Docker 在线包：解压后执行 `sh install.sh`（首次会联网拉取 `node:22-alpine`），访问 `http://<主机IP>:16080`。升级用 `sh update.sh`。

默认账号 `admin`，密码见安装包内说明；登录后请自行修改。
