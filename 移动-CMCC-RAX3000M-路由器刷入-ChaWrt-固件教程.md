**移动 CMCC RAX3000M 路由器刷入 ChaWrt 固件教程**

**硬件规格:** (仅供参考)
* **SoC**: MediaTek MT7981B (双核 A53)
* **闪存**: 64GB eMMC **或** 128 MB SPI-NAND (版本不同，闪存类型不同)
* **内存**: 512MB
* **以太网**: 4 个 10/100/1000 Mbps 端口
* **交换芯片**: MediaTek MT7531AE
* **WiFi**: MediaTek MT7976C
* **按钮**: Reset (重置), Mesh (组网)
* **电源**: DC 12V 1A
* **UART (串口)**: 3.3v, 115200n8 波特率
    * 引脚布局 (从左到右，接口朝上): GND, TX, VCC, RX

---

**!!! 极度重要警告 !!!**
* **刷机具有极高风险，可能导致设备永久损坏（变砖）！请务必仔细阅读、理解所有步骤后再操作。**
* **本教程基于 OpenWrt 的刷机流程修改而来，用于指导刷写 ChaWrt。所有提及的固件文件名必须替换为您从 ChaWrt 项目获取的、适配 CMCC RAX3000M 对应闪存版本（eMMC 或 NAND）的正确文件！**
* **不同闪存版本 (eMMC / NAND) 的刷机方法完全不同！刷机前必须先确认您的设备版本，并严格按照对应版本的说明操作！**
* **强烈建议在执行任何刷写操作前，备份路由器所有原始分区！这是设备变砖后尝试恢复的关键！**
* **涉及刷写 GPT 分区表、BL2 (Preloader)、FIP (U-Boot) 的步骤风险极高，请加倍小心！**
* **因操作不当导致的任何设备损坏，需自行承担责任。**
* **当前时间:** 2025年4月26日星期六下午5:58:39（太平洋夏令时间）。请注意固件和方法的时效性。

---

**刷机准备:**

1.  **获取 ChaWrt 固件文件:**
    * 从 ChaWrt 官方或可信社区渠道，下载为 **CMCC RAX3000M** 适配的全套 ChaWrt 固件文件。**务必根据您的设备闪存类型 (eMMC 或 NAND) 下载对应的版本！** 通常需要：
        * **eMMC 版本:**
            * `emmc-gpt.bin` 文件 (GPT 分区表)
            * `emmc-preloader.bin` 文件
            * `emmc-bl31-uboot.fip` 文件
            * `initramfs-recovery.itb` (或 `.bin`) 文件 (用于 TFTP 恢复和可选的 eMMC 恢复)
            * `sysupgrade.bin` (或 `.itb`) 文件 (eMMC 最终系统)
        * **NAND 版本:**
            * `nand-preloader.bin` 文件
            * `nand-bl31-uboot.fip` 文件
            * `initramfs-recovery.itb` (或 `.bin`) 文件 (用于 TFTP 恢复和可选的 NAND 恢复)
            * `sysupgrade.bin` (或 `.itb`) 文件 (NAND 最终系统)
    * **下文中将使用 `<占位符文件名>` 表示您需要替换为实际的 ChaWrt 文件名。**
2.  **工具准备:**
    * **TFTP 服务器软件:** 如 Tftpd64 等，安装在您的电脑上。
    * **SSH 客户端:** 如 PuTTY, MobaXterm, Terminal 等。
    * **可能需要 Linux 环境或 WSL (Windows Subsystem for Linux):** 用于修改下载的配置文件 (如果 Windows 下解压/压缩工具处理不当)。

---

**步骤 1: 获取 SSH 权限**

1.  **下载配置:** 电脑连接到 RAX3000M 的 LAN 口或 WiFi。登录路由器 Web 管理界面，找到备份配置文件的选项，下载当前的配置文件 (文件名通常类似 `cfg_export_config_file.conf`)。
2.  **修改配置:**
    * 将下载的 `.conf` 文件复制到 Linux 环境或 WSL 中（如果需要）。
    * 如果你不是 root 用户，进入 `fakeroot` 环境（防止文件权限问题）：`fakeroot bash` (或者根据你的环境使用)。
    * 解压缩配置文件：
        ```bash
        tar -zxf cfg_export_config_file.conf
        ```
        这会解压出一个 `etc/` 目录。
    * 编辑 `etc/config/dropbear` 文件 (使用 `nano` 或 `vim` 编辑器)，找到 `config dropbear` 部分，将 `option enable '0'` 修改为 `option enable '1'` (如果不存在则添加 `option enable '1'`)。
    * 编辑 `etc/shadow` 文件，找到以 `root:` 开头的行，将其修改为（清空密码字段，注意保留其他字段不变）：
        `root::19523:0:99999:7:::`
    * 重新打包 `etc` 目录：
        ```bash
        tar -zcf cfg_export_config_file.conf etc/
        ```
        * 如果打包时出现关于 `etc/wireless/mediatek/DBDC_card0.dat` 的错误，可以忽略它。
3.  **上传配置:** 回到路由器的 Web 管理界面，找到恢复或上传配置文件的选项，将你刚刚修改并重新打包的 `cfg_export_config_file.conf` 文件上传回路由器。
4.  **连接 SSH:** 路由器应用配置后会重启（或配置立即生效）。完成后，你应该可以通过 SSH 客户端连接到路由器的 IP 地址，用户名为 `root`，密码为空。

**步骤 2: 检查闪存类型 (eMMC 或 NAND) - !!! 关键步骤 !!!**

* 查看路由器设备背面的标签。
* **"CH EC CMIIT ID: xxxx"**: 表示这是 **eMMC** 版本。请严格按照下面的 **《eMMC 版本刷机说明》** 操作。
* **"CH    CMIIT ID: xxxx"** (CH 后面有较多空格): 表示这是 **NAND** 版本。请严格按照下面的 **《NAND 版本刷机说明》** 操作。
* **！！！选错版本并执行刷写将导致设备变砖！！！**

---

**《eMMC 版本刷机说明》**

1.  **SSH 连接与备份 (eMMC):**
    * 通过 SSH 连接到 RAX3000M (`root` 用户，无密码)。
    * **备份 eMMC 分区！** eMMC 分区通常是 `/dev/mmcblk0pX` 形式。你需要找出哪些分区是重要的（特别是包含 'factory' 或类似标识的分区，以及引导相关的分区如 `mmcblk0boot0`, `mmcblk0boot1`）。可以使用 `ls /dev/` 和 `cat /proc/partitions` 查看。备份命令通常使用 `dd`，例如：`dd if=/dev/mmcblk0pX of=/tmp/partitionX_backup.img bs=4M`。
    * 将备份文件通过 SCP 下载到电脑安全保存。（'data' 分区通常可以忽略）。

2.  **刷写新 GPT 分区表 (!!! 极高风险 !!!):**
    * 将 ChaWrt 提供的 **eMMC** 版本的 GPT 文件 (`<ChaWrt对应的emmc-gpt文件名>.bin`) 上传到路由器的 `/tmp` 目录。
    * **此命令会完全重写设备的分区表！确保文件正确！**
    * 执行命令：
        ```bash
        dd if=/tmp/<ChaWrt对应的emmc-gpt文件名>.bin of=/dev/mmcblk0 bs=512 seek=0 count=34 conv=fsync
        ```

3.  **擦除并刷写 BL2 (Preloader) (!!! 极高风险 !!!):**
    * 将 ChaWrt 提供的 **eMMC** 版本的 Preloader 文件 (`<ChaWrt对应的emmc-preloader文件名>.bin`) 上传到 `/tmp`。
    * **此命令会覆写核心引导程序！确保文件正确！**
    * 执行命令（先解除 boot0 分区只读，再清空，最后写入）：
        ```bash
        echo 0 > /sys/block/mmcblk0boot0/force_ro
        dd if=/dev/zero of=/dev/mmcblk0boot0 bs=512 count=8192 conv=fsync
        dd if=/tmp/<ChaWrt对应的emmc-preloader文件名>.bin of=/dev/mmcblk0boot0 bs=512 conv=fsync
        ```

4.  **擦除并刷写 FIP (U-Boot) (!!! 极高风险 !!!):**
    * 将 ChaWrt 提供的 **eMMC** 版本的 FIP 文件 (`<ChaWrt对应的emmc-fip文件名>.fip`) 上传到 `/tmp`。
    * **此命令会覆写 U-Boot！确保文件正确及偏移量 (`seek=`) 正确！**
    * 执行命令（先清空目标区域，再写入）：
        ```bash
        dd if=/dev/zero of=/dev/mmcblk0 bs=512 seek=13312 count=8192 conv=fsync
        dd if=/tmp/<ChaWrt对应的emmc-fip文件名>.fip of=/dev/mmcblk0 bs=512 seek=13312 conv=fsync
        ```

5.  **设置电脑静态 IP:**
    * 设置电脑有线网卡的 IP 地址为：
        * IP 地址: `192.168.1.254`
        * 子网掩码: `255.255.255.0`
        * 网关: `192.168.1.1`

6.  **准备 TFTP 服务器:**
    * 将 ChaWrt 提供的 `initramfs-recovery` 镜像文件 (`<ChaWrt对应的initramfs文件名>.itb` 或 `.bin`) 放入电脑 TFTP 服务器的根目录。
    * 启动 TFTP 服务器。

7.  **TFTP 恢复启动:**
    * **彻底断开路由器电源。**
    * 使用网线连接电脑和路由器的任一 LAN 口。
    * **重新给路由器通电。** 刷入了新 U-Boot 后，它通常会自动尝试进入 TFTP 恢复模式，从 `192.168.1.254` 下载 `initramfs` 文件。
    * 观察 TFTP 服务器日志，等待文件传输完成。路由器将加载 `initramfs` 镜像启动 ChaWrt 临时系统。

8.  **刷入 Sysupgrade (完成刷机):**
    * 路由器启动到 ChaWrt initramfs 系统后 (IP 通常为 `192.168.1.1`)。
    * 将 ChaWrt 提供的 **eMMC 版本** 的 `sysupgrade` 文件 (`<ChaWrt对应的sysupgrade文件名>.bin` 或 `.itb`) 上传到路由器的 `/tmp` 目录 (通过 SCP)。
    * SSH 连接到路由器 (`192.168.1.1`)。
    * 执行 `sysupgrade` 命令：
        ```bash
        sysupgrade -n /tmp/<ChaWrt对应的sysupgrade文件名>.bin # 或 .itb (eMMC版本)
        ```
    * 或者通过 LuCI Web 界面 (`http://192.168.1.1`) 上传 `sysupgrade` 文件升级 (不保留配置)。
    * 等待刷写完成并自动重启。

9.  **(可选) 添加 eMMC 恢复功能:**
    * 此功能让你除了 TFTP 外，还可以通过特定的 eMMC 分区启动恢复系统。
    * 确保你已启动到完整的 ChaWrt 系统 (非 initramfs)。
    * 将 ChaWrt 的 `initramfs-recovery` 文件 (`<ChaWrt对应的initramfs文件名>.itb`) 上传到 `/tmp`。
    * 执行命令将其写入指定的分区 (通常是 `p4`，请根据 GPT 确认)：
        ```bash
        dd if=/tmp/<ChaWrt对应的initramfs文件名>.itb of=/dev/mmcblk0p4 bs=512 conv=fsync
        ```

---

**《NAND 版本刷机说明》**

1.  **SSH 连接与备份 (NAND):**
    * 通过 SSH 连接到 RAX3000M (`root` 用户，无密码)。
    * **备份 NAND 分区！** 使用 `cat /proc/mtd` 查看分区。使用 `nanddump` 备份重要分区，特别是 `Factory` 以及 `BL2`, `FIP` 等：
        ```bash
        nanddump -f /tmp/Factory.bin /dev/mtdX # 假设 Factory 是 mtdX
        nanddump -f /tmp/BL2.bin /dev/mtdY   # 假设 BL2 是 mtdY
        # ... 备份其他需要的分区 ...
        ```
    * 将备份文件通过 SCP 下载到电脑安全保存。

2.  **擦除并刷写 BL2 (Preloader) (!!! 极高风险 !!!):**
    * 将 ChaWrt 提供的 **NAND** 版本的 Preloader 文件 (`<ChaWrt对应的nand-preloader文件名>.bin`) 上传到路由器的 `/tmp` 目录。
    * **此命令会覆写核心引导程序！确保文件正确！**
    * 执行命令：
        ```bash
        mtd erase BL2
        mtd write /tmp/<ChaWrt对应的nand-preloader文件名>.bin BL2
        ```

3.  **擦除并刷写 FIP (U-Boot) (!!! 极高风险 !!!):**
    * 将 ChaWrt 提供的 **NAND** 版本的 FIP 文件 (`<ChaWrt对应的nand-bl31-uboot.fip`) 上传到 `/tmp`。
    * **此命令会覆写 U-Boot！确保文件正确！**
    * 执行命令：
        ```bash
        mtd erase FIP
        mtd write /tmp/<ChaWrt对应的nand-bl31-uboot.fip FIP
        ```

4.  **设置电脑静态 IP:** (同 eMMC 版本步骤 5)
    * IP 地址: `192.168.1.254`
    * 子网掩码: `255.255.255.0`
    * 网关: `192.168.1.1`

5.  **准备 TFTP 服务器:** (同 eMMC 版本步骤 6)
    * 将 ChaWrt 提供的 `initramfs-recovery` 镜像文件 (`<ChaWrt对应的initramfs文件名>.itb` 或 `.bin`) 放入电脑 TFTP 服务器的根目录。
    * 启动 TFTP 服务器。

6.  **TFTP 恢复启动:** (同 eMMC 版本步骤 7)
    * **彻底断开路由器电源。**
    * 使用网线连接电脑和路由器的任一 LAN 口。
    * **重新给路由器通电。** 新 U-Boot 会尝试 TFTP 恢复。
    * 等待 TFTP 传输完成，路由器加载 `initramfs` 镜像启动 ChaWrt 临时系统。

7.  **擦除 UBI 卷 (在 Initramfs 环境下):**
    * 路由器启动到 ChaWrt initramfs 系统后 (IP 通常为 `192.168.1.1`)。
    * SSH 连接到路由器 (`192.168.1.1`)。
    * 执行以下命令格式化主 UBI 分区 (通常是 `mtd0`，请用 `cat /proc/mtd` 确认哪个分区是 `ubi`)：
        ```bash
        ubidetach -p /dev/mtd0  # 将 mtd0 替换为实际的 ubi 分区设备
        ubiformat -y /dev/mtd0 # 将 mtd0 替换为实际的 ubi 分区设备
        ubiattach -p /dev/mtd0 # 将 mtd0 替换为实际的 ubi 分区设备
        ```

8.  **创建 U-Boot Env 卷:**
    * 在同一个 SSH 会话中，继续执行命令创建环境变量存储卷：
        ```bash
        ubimkvol /dev/ubi0 -n 0 -N ubootenv -s 128KiB
        ubimkvol /dev/ubi0 -n 1 -N ubootenv2 -s 128KiB
        ```

9.  **(可选) 添加 NAND 恢复功能:**
    * 此功能让你除了 TFTP 外，还可以通过特定的 UBI 卷启动恢复系统。
    * 将 ChaWrt 的 `initramfs-recovery` 文件 (`<ChaWrt对应的initramfs文件名>.itb`) 上传到 `/tmp`。
    * 执行命令创建恢复卷并写入镜像 (卷大小可调整，例如 20MiB)：
        ```bash
        ubimkvol /dev/ubi0 -n 2 -N recovery -s 20MiB
        ubiupdatevol /dev/ubi0_2 /tmp/<ChaWrt对应的initramfs文件名>.itb
        ```

10. **刷入 Sysupgrade (完成刷机):**
    * 将 ChaWrt 提供的 **NAND 版本** 的 `sysupgrade` 文件 (`<ChaWrt对应的sysupgrade文件名>.bin` 或 `.itb`) 上传到路由器的 `/tmp` 目录。
    * 执行 `sysupgrade` 命令：
        ```bash
        sysupgrade -n /tmp/<ChaWrt对应的sysupgrade文件名>.bin # 或 .itb (NAND版本)
        ```
    * 或者通过 LuCI Web 界面 (`http://192.168.1.1`) 上传 `sysupgrade` 文件升级 (不保留配置)。
    * 等待刷写完成并自动重启。

---

**完成:** 如果一切顺利，你的 CMCC RAX3000M 现在应该根据其闪存版本运行着对应的 ChaWrt 固件了。请记得查阅 ChaWrt 的文档进行后续配置。