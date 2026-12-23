# HMPP安装指南

本指南介绍如何在鲲鹏服务器上使用软件包安装和卸载 HMPP。安装前，请核对操作系统和依赖库版本，并验证下载的软件包。

## 环境要求

硬件环境：

| 项目  | 说明    |
| ------------ | ------------ |
| CPU | 鲲鹏920处理器、鲲鹏920新型号处理器、鲲鹏950处理器 |

软件环境：

| 软件  | 版本    |
| ------------ | ------------ |
| OS | openEuler 22.03 LTS SP4/openEuler 24.03 LTS SP4 |
| 编译器 | GCC 10.3.1或以上版本 |
| Make |  4.3或以上版本 |
| CMake | 3.10或以上版本 |

请先执行 `command -v git gcc make wget unzip tar` 检查依赖库安装所需的命令。校验和安装软件包时，Linux 上还需 `sha256sum` 和对应的包管理器。请在有写权限的工作目录中下载和编译。向 `/usr/local` 写入文件以及安装或卸载系统软件包时，需要管理员权限。

## 安装依赖库

  1. 安装安全函数库，通过以下命令安装[libboundscheck](https://atomgit.com/openeuler/libboundscheck)。

      ```shell
      git clone https://atomgit.com/openeuler/libboundscheck.git
      cd libboundscheck
      make CC=gcc
      mkdir -p /usr/local/include/libboundscheck
      mkdir -p /usr/local/lib/libboundscheck
      cp include/* /usr/local/include/libboundscheck
      cp lib/* /usr/local/lib/libboundscheck
      ```

      检查 `/usr/local/include/libboundscheck` 中的头文件和 `/usr/local/lib/libboundscheck` 中的库文件。如果缺失，请核对构建及复制命令的输出。

      ```shell
      ls -l /usr/local/include/libboundscheck/securec.h /usr/local/lib/libboundscheck/libboundscheck*
      cd ..
      ```

  2. 安装鲲鹏数学库KML。

      ```shell
      wget https://mirrors.huaweicloud.com/kunpeng/archive/HPC/KML/KML_26.1.RC1.zip

      unzip KML_26.1.RC1.zip

      tar -zxvf kml-26.1.RC1.aarch64.tar.gz

      cp -r kml /usr/local
      ```

      执行 `ls -l /usr/local/kml/include /usr/local/kml/lib`。确认头文件和目标架构的库文件已复制到对应目录，再继续安装 HMPP。

## 使用软件包安装HMPP

### 获取软件包

从GitCode仓获取HMPP软件包[BoostKit-boostmedia-hmpp_2.6.2.beta1.zip](https://gitcode.com/boostkit/boostmedia/releases/download/v1.0.3-beta1/BoostKit-boostmedia-hmpp_2.6.2.beta1.zip)。

### 校验软件包完整性

为了防止软件包在传递过程或存储期间被恶意篡改，需下载对应的SHA256文件用于完整性验证。

1. 从GitCode仓获取HMPP软件包对应的SHA256文件[BoostKit-boostmedia-hmpp_2.6.2.beta1.zip.sha256sum](https://gitcode.com/boostkit/boostmedia/releases/download/v1.0.3-beta1/BoostKit-boostmedia-hmpp_2.6.2.beta1.zip.sha256sum)。

2. 在下载目录中计算 ZIP 文件的 SHA256 值。以下以 2.6.2.beta1 为例，其他版本请替换为实际文件名。Linux 命令如下。

    ```bash
    sha256sum BoostKit-boostmedia-hmpp_2.6.2.beta1.zip
    ```

    Windows执行命令如下：

    ```bat
    certutil -hashfile BoostKit-boostmedia-hmpp_2.6.2.beta1.zip SHA256
    ```

    命令执行完成后，输出校验值。

3. 对比计算的校验值和SHA256文件中的校验值是否一致，如果校验值一致说明文件完整，如果校验值不一致则可以确认文件完整性已被破坏，需要重新获取。

>![](./public_sys-resources/icon-note.gif) **说明：**
>
>- 如果校验失败，请停止安装并重新下载。若仍然失败，可通过 [HMPP Issues](https://gitcode.com/boostkit/hmpp/issues) 反馈。若页面提示访问受限，请先登录并确认仓库访问权限。
>- 安装前请使用同一版本的 ZIP 文件和对应的校验文件进行比对。

### 安装HMPP

根据系统使用的包管理器选择一种安装方式。使用 rpm 的系统安装 RPM 包，使用 dpkg 的系统安装 DEB 包。以下命令中的 xxxx 需要替换为实际版本号。

  1. 解压软件包。

      ```shell
      unzip BoostKit-boostmedia-hmpp_xxxx.zip
      ```

      xxxx表示版本号。

  2. 安装HMPP。

      使用 RPM 包时执行以下命令。

      ```shell
      rpm -ivh boostmedia-hmpp-xxxx-1.aarch64.rpm
      ```

      使用 DEB 包时执行以下命令。

      ```shell
      dpkg -i boostmedia-hmpp-xxxx.aarch64.deb
      ```

  3. 查看HMPP是否安装成功。

      ```shell
      ls -l /usr/local/lib/HMPP
      ls -l /usr/local/include/HMPP
      ```

      若有HMPP相关的动态库和头文件，则表示HMPP安装成功。

## 卸载HMPP

1. 根据安装方式执行对应的卸载命令。

    使用 RPM 包时执行 `rpm -e boostmedia-hmpp`。使用 DEB 包时执行 `dpkg -r boostmedia-hmpp`。

2. 使用 RPM 包时执行 `rpm -q boostmedia-hmpp`，应提示软件包未安装。使用 DEB 包时执行 `dpkg -s boostmedia-hmpp`，应不再显示 `Status: install ok installed`。

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| --- | --- | --- |
| 01 | 2026-12-30 | 第一次正式发布。 |
