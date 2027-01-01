# 天枢导航 · 客户端安装包

当前版本：1.1.038

- 演示：https://nav.ediy.net/demo/
- 主页：https://nav.ediy.net

## 下载

| 文件 | 架构 | 说明 | 大小 | SHA256 |
| --- | --- | --- | --- | --- |
| `fpk/tianshu-nav-1.1.038-arm.fpk` | ARM64 | 飞牛 fnOS 安装包 | 63.7 MB | `6F6038A6D5F218662708D4C20CF6624CD1ABC491273AAFDC1E6D2BA51957AD14` |
| `fpk/tianshu-nav-1.1.038-x86.fpk` | x86 / amd64 | 飞牛 fnOS 安装包 | 63.9 MB | `6E3BACC75CC86F9A5D64DBF75FA30F04E82855E69DF4184F21B865B674A6DA5C` |
| `docker/tianshu-nav-docker-1.1.038-arm.zip` | ARM64 | Docker 离线部署包（含镜像） | 60.2 MB | `FFF4CC3BB177C22DF217EFC425A33C1C147E467EE16290970982F8BF3A844E47` |
| `docker/tianshu-nav-docker-1.1.038-x86.zip` | x86 / amd64 | Docker 离线部署包（含镜像） | 60.7 MB | `E339BC19282126B0EEB6B42DFB019A16DA9BA4AD3140F938ADF387B2A553B339` |
| `docker/tianshu-nav-docker-online-1.1.038-x86.zip` | x86 / amd64 | Docker 在线部署包（本地构建镜像） | 2.2 MB | `0E42F7025CBF887D8632E611577DFE7D4794F4E2B4EAABB7225BB9F958F7123A` |
| `docker/tianshu-nav-docker-online-1.1.038-arm.zip` | ARM64 | Docker 在线部署包（本地构建镜像） | 2.2 MB | `82727FF9171F6E97DC55FFBD879A9BF1BF1D9BE19F96A2F85D2BA3D7DF8FA840` |

完整 SHA256 清单见 [SHA256清单-正式版递增-v1.1.038.md](SHA256清单-正式版递增-v1.1.038.md)。

## 安装

飞牛 fnOS：打开「应用商店」搜索「天枢导航」直接安装（系统自动匹配 x86 / ARM 架构），完成后访问 `http://<飞牛IP>:16080`。无法访问应用商店时，下载对应架构的 `.fpk`，在「应用中心 → 手动安装」中上传即可。

Docker 离线包：解压后执行 `docker load -i tianshu-nav-image-<架构>.tar`，再 `docker compose up -d`，访问 `http://<主机IP>:16080`。端口在 `docker-compose.yml` 的 `16080:8080` 处修改。

Docker 在线包：解压后执行 `sh install.sh`（首次会联网拉取 `node:22-alpine`），访问 `http://<主机IP>:16080`。升级用 `sh update.sh`。

默认账号 `admin`，密码见安装包内说明；登录后请自行修改。
