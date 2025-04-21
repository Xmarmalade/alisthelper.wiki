欢迎访问 alisthelper 维基！

Alist Helper 是一款使用Flutter开发的应用程序，旨在简化alist在电脑上的使用。它可以管理alist，让您轻松启动和停止 alist 程序。此外还提供了对于 rclone 的支持。

***

## 下载

您可以在[Releases](https://github.com/Xmarmalade/alisthelper/releases)获取对应您操作系统的二进制文件，推荐在较新的操作系统上使用。

## 使用方法

### 首次使用

首次使用会看到首次使用的界面，如下图所示:

<img width="666" alt="alisthelper" src="https://github.com/user-attachments/assets/a1af8432-34bf-4007-87d0-bb6fbfff0cbc" />

由于alisthelper没有捆绑AList/Rclone二进制文件，您需要添加你现有的AList二进制文件或是在alisthelper中配置：

1. 若您的设备**没有**alist，那么请选择自动安装：选择对应的二进制文件，稍后即可安装完成。

<img width="666" alt="auto-install" src="https://github.com/user-attachments/assets/c4a426c8-05e9-4ded-a671-91f7f07ad3dd" />

> 您可以选择符合设备体系结构的二进制文件，对于Windows操作系统，您可以通过 `右键Windows徽标 -> 系统 -> 设备规格中的系统类型` 进行查看。

> 如果您访问GitHub速度较慢，请考虑自行安装。
 
2. 若您的设备**有**AList，并且希望使用原来的配置时，那么请滑动至工作目录，点击选择：

<img width="666" alt="manual-install" src="https://github.com/user-attachments/assets/217cc08b-45ab-4d04-a9b6-41d98f3f2bfc" />

> 您可以输入您已有AList的文件夹的路径或是点选选择目录

配置完成后，点击最下方的按钮，即可完成配置。

### 使用alist

<img width="666" alt="20241222-alisthelper-alisthelper150918" src="https://github.com/user-attachments/assets/c8b71794-1c91-423b-a269-8cecac511344" />

在首页点击`启动`按钮，即可启动AList。

 - 若出现了类似于 “是否允许访问网络” 的对话框，请点击允许，否则 alist 不能正常访问网络。

 - 若您是第一次使用AList，AList会初始化一个密码，您会在日志中看到类似于下面的输出内容：`INFO[YYYY-MM-DD HH:MM:SS] Successfully created the admin user and the initial password is: 12abCDef `
   - 这代表您的初始账户是admin 密码则是12abCDef（仅作示例使用，密码是随机生成的），请牢牢记住密码，丢失需要重置。

更多关于使用的内容，请参考[手动安装 | AList文档](https://alist.nn.ci/zh/guide/install/manual.html)

其他按钮说明：
1. 关闭：关闭alist。
2. 打开Web GUI：打开alist的网页控制面板。
3. 生成随机密码：v3.25.1新版更新了新的密码方式,获取方式也进行了更改，即无法查看原有密码。点击此按钮即可生成新的随机密码。
4. 版本信息：点击即可在日志输出中查看。

### 使用rclone挂载

alisthelper提供了对 rclone 基本操作支持，允许你将alist提供的 WebDAV 作为网络驱动器使用，控制面板按钮的功能和 alist 类似

> [!NOTE]
> 关于AList的WebDAV服务，请查看[WebDAV | AList文档](https://alist.nn.ci/zh/guide/webdav.html) ；关于Rclone的详细内容，请参考[Rclone网站](https://rclone.org/)的文档。特别是[rclone mount](https://rclone.org/commands/rclone_mount/)

> [!WARNING]
> 请注意，由于各大网盘服务商的用户政策复杂性，频繁的文件操作可能违反某些服务商的用户政策，请在完全了解您的网盘服务商的用户政策后使用！

先在设置中设置 rclone 的目录，完成设置后，还需要在alist 和 alisthelper 中设置访问 alist webdav 的账户

<img src="https://github.com/user-attachments/assets/13a08f1b-45ca-47a7-95b0-2c27352c93ec" alt="account" width="666"/>

<img src="https://github.com/user-attachments/assets/32b9a40b-2f6b-45af-bc2e-3245894613f9" alt="account" width="666"/>

#### 配置

> [!NOTE]
> 演示使用的 AList 添加了路径为`root/189` 和 `root/baidu` 的存储，添加了一个名称密码均为 dav 的有读写 webdav 权限的账号。在使用rclone挂载前，请确保您已经打开了alist。

<img src="https://github.com/user-attachments/assets/2fac8ad5-aa6a-4f31-adc7-c77807c9df17" alt="account" width="500"/>

> [!IMPORTANT]
> 要在 Windows 上运行 `rclone mount`，您需要下载并安装[WinFsp](https://winfsp.dev/rel/)。WinFsp 是一个开源的 Windows 文件系统代理（Windows File System Proxy）。

默认参数为`rclone rcd --rc-user admin --rc-pass admin --rc-web-gui-no-open-browser`，意味着默认情况下不启用Web GUI，同时 rclone 账号密码均为admin。

要打开rclone Web GUI，可以使用`rclone rcd --rc-user admin --rc-pass admin --rc-web-gui`；

如果需要单独设置rclone配置文件的地址，可以在参数列表中追加`--config`和`path\to\config.conf`，例如分两行输入`--config`和`D:\rclone\rclone.conf`

在挂载面板上启动rclone，之后可以添加存储。

![image](https://github.com/user-attachments/assets/38422a89-72dd-47e5-a3b0-a75b83875104)

保存后，可点击运行按钮，如果参数设置无误，挂载成功。

![image](https://github.com/user-attachments/assets/e61b8b19-be5f-450f-a6b3-146692cca606)

> [!NOTE]
> 部分网盘需要特别的参数设置才能使用，您可以自行查找他们的挂载方法。

## 常见错误

### 调整缩放后无法打开界面

https://github.com/Xmarmalade/alisthelper/issues/42#issuecomment-2016314326







