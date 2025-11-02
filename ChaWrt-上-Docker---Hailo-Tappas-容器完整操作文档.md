## 1️⃣ 启动 Docker 服务

```bash
dockerd --data-root /opt/docker --iptables=false --bridge=none &
```

**参数说明：**

* `--data-root /opt/docker`：指定 Docker 数据存储目录，不用默认的 `/var/lib/docker`。
* `--iptables=false`：Docker 不修改系统 iptables 规则，避免和 OpenWrt 自带防火墙冲突。
* `--bridge=none`：Docker 不创建默认 bridge 网络（docker0），避免和系统已有 docker0 冲突。
* `&`：后台启动 dockerd。

> ✅ 注意：这一步不会创建网络，也不会影响系统已有桥接设备。

---

## 2️⃣ 加载本地 Docker 镜像

```bash
docker load -i hailo-docker-tappas-v3.25.0.tar
```

**参数说明：**

* `-i`：指定本地 tar 文件加载为 Docker 镜像。
* 文件名 `hailo-docker-tappas-v3.25.0.tar` 是你提前下载或拷贝到 OpenWrt 的离线镜像。

加载完成后，可用 `docker images` 查看是否成功：

```bash
docker images
```

---

## 3️⃣ 启动 Tappas 容器实例

```bash
docker run -it --rm --privileged --network host -v /dev:/dev -v /lib/modules:/lib/modules -v /tmp:/tmp hailo_tappas:v3.25.0 /bin/bash
```

**参数说明：**

* `-it`：交互模式 + 伪终端，方便进入容器。
* `--rm`：容器停止后自动删除。
* `--privileged`：授予容器访问主机设备和内核功能的权限。
* `--network host`：容器共享主机网络，不使用 Docker 的虚拟网络。
* `-v /dev:/dev`：挂载主机 `/dev` 设备，容器可以访问设备文件。
* `-v /lib/modules:/lib/modules`：挂载主机内核模块，便于访问特定硬件功能。
* `-v /tmp:/tmp`：挂载临时目录，便于临时文件操作。
* `hailo_tappas:v3.25.0`：镜像名称和标签，必须和 `docker load` 后显示的一致。
* `/bin/bash`：容器启动后进入 bash 交互环境。

---

这三步即可完成 **OpenWrt 上 Docker 启动 → 加载 Hailo Tappas 镜像 → 启动实例** 的完整流程，同时解决了以下问题：

1. 不会自动创建 docker0 bridge，不会冲突。
2. 不修改 iptables，不影响系统防火墙。
3. 可以使用 `--privileged` 访问设备和内核功能。
4. 镜像使用本地 tar 文件，不依赖网络拉取。


