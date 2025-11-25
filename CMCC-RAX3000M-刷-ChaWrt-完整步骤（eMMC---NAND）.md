

# CMCC RAX3000M 刷 ChaWrt 完整步骤（eMMC / NAND）

设备 SoC：MT7981B
刷机方式：TFTP + initramfs 进入临时系统 → sysupgrade 固化

---

# 1. 获取 SSH（原厂固件）

1. 登录路由器 Web 管理界面，下载备份配置文件。
2. 进入 fakeroot，解包配置：

   ```
   tar -zxf cfg_export_config_file.conf
   ```
3. 编辑 `etc/config/dropbear`，将 `enable` 设置为 `1`。
4. 编辑 `etc/shadow`，将 root 密码字段清空，例如：

   ```
   root::19523:0:99999:7:::
   ```
5. 重新打包：

   ```
   tar -zcf cfg_export_config_file.conf etc/
   ```

   若提示 `etc/wireless/mediatek/DBDC_card0.dat` 缺失，可忽略。
6. 上传修改后的配置文件，重启后即可 SSH 登录。

---

# 2. 确认 Flash 类型

查看机身标签：

* 带 “**CH EC CMIIT ID**” → **eMMC 版本**
* 带 “**CH    CMIIT ID**” → **NAND 版本**

---

# 3. eMMC 版本刷机步骤

> 文件名示例（你自己编译得到）：
>
> * `...-emmc-gpt.bin`
> * `...-emmc-preloader.bin`
> * `...-emmc-bl31-uboot.fip`
> * `...-initramfs-recovery.itb`
> * `...-squashfs-sysupgrade.itb`

### (1) SSH 登录后备份分区（尤其是 factory）

```
dd if=/dev/mmcblk0p2 of=/tmp/factory_backup.bin
```

### (2) 写入新的 GPT 表

```
dd if=openwrt-mediatek-filogic-cmcc_rax3000m-emmc-gpt.bin \
   of=/dev/mmcblk0 bs=512 seek=0 count=34 conv=fsync
```

### (3) 擦除并写入 BL2（Preloader）

```
echo 0 > /sys/block/mmcblk0boot0/force_ro
dd if=/dev/zero of=/dev/mmcblk0boot0 bs=512 count=8192 conv=fsync
dd if=openwrt-mediatek-filogic-cmcc_rax3000m-emmc-preloader.bin \
   of=/dev/mmcblk0boot0 bs=512 conv=fsync
```

### (4) 擦除并写入 FIP（BL31 + U-Boot）

```
dd if=/dev/zero of=/dev/mmcblk0 bs=512 seek=13312 count=8192 conv=fsync
dd if=openwrt-mediatek-filogic-cmcc_rax3000m-emmc-bl31-uboot.fip \
   of=/dev/mmcblk0 bs=512 seek=13312 conv=fsync
```

### (5) PC 端设置静态 IP

```
IP: 192.168.1.254
GW: 192.168.1.1
```

### (6) 启动 TFTP 服务器，提供 initramfs 镜像

```
openwrt-mediatek-filogic-cmcc_rax3000m-initramfs-recovery.itb
```

### (7) 断电 → 上电，自动触发 TFTP 恢复

等待设备加载 initramfs 并启动 OpenWrt。

### (8) 进入 OpenWrt 后执行 sysupgrade 固化

```
sysupgrade openwrt-mediatek-filogic-cmcc_rax3000m-squashfs-sysupgrade.itb
```

### (9) （可选）刷入 eMMC Recovery 引导

```
dd if=openwrt-mediatek-filogic-cmcc_rax3000m-initramfs-recovery.itb \
   of=/dev/mmcblk0p4 bs=512 conv=fsync
```

---

# 4. NAND 版本刷机步骤

> 文件名示例：
>
> * `...-nand-preloader.bin`
> * `...-nand-bl31-uboot.fip`
> * `...-initramfs-recovery.itb`

### (1) SSH 登录后备份分区（尤其是 factory）

```
dd if=/dev/mtdX of=/tmp/factory_backup.bin
```

### (2) 擦除并写入 BL2

```
mtd erase BL2
mtd write openwrt-mediatek-filogic-cmcc_rax3000m-nand-preloader.bin BL2
```

### (3) 擦除并写入 FIP

```
mtd erase FIP
mtd write openwrt-mediatek-filogic-cmcc_rax3000m-nand-bl31-uboot.fip FIP
```

### (4) PC 端设置静态 IP

```
IP: 192.168.1.254
GW: 192.168.1.1
```

### (5) 提供 initramfs 镜像（TFTP）

```
openwrt-mediatek-filogic-cmcc_rax3000m-initramfs-recovery.itb
```

### (6) 断电 → 上电，等待 TFTP 恢复启动到 OpenWrt

### (7) 清理 NAND，重建 UBI

```
ubidetach -p /dev/mtd0
ubiformat -y /dev/mtd0
ubiattach -p /dev/mtd0
```

### (8) 创建新的 ubootenv

```
ubimkvol /dev/ubi0 -n 0 -N ubootenv -s 128KiB
ubimkvol /dev/ubi0 -n 1 -N ubootenv2 -s 128KiB
```

### (9) （可选）创建 Recovery 引导环境

```
ubimkvol /dev/ubi0 -n 2 -N recovery -s 20MiB
ubiupdatevol /dev/ubi0_2 \
   openwrt-mediatek-filogic-cmcc_rax3000m-initramfs-recovery.itb
```

### (10) 执行 sysupgrade 固化系统

```
sysupgrade openwrt-mediatek-filogic-cmcc_rax3000m-squashfs-sysupgrade.itb
```

---

# 5. 重要说明

* TFTP 恢复功能在 eMMC 和 NAND 设备上都**永久保留**，不必担心刷机失败导致无法恢复。
* initramfs 镜像用于 **临时启动**，sysupgrade 镜像用于 **固化系统**。
* eMMC 与 NAND 的 preloader/FIP **完全不同，不可混用**。


