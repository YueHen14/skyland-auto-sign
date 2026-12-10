# skyland-auto-sign

明日方舟、明日方舟：终末地的森空岛每日自动签到脚本，支持本地 / MAA、华为云 FunctionGraph、GitHub Actions 与 Docker / 家用 NAS 四种运行方式。

## 功能特性

- **双游戏支持**：自动查询并签到《明日方舟》与《明日方舟：终末地》绑定角色；明确的“今日已签到”响应按成功处理，单角色或单账号异常不会中断后续执行。
- **多账号解析**：支持换行、英文逗号分隔的多账号 Token，以及森空岛官网返回的完整账号 JSON、每行一个 JSON 或 JSON 数组，并自动去重。
- **多渠道通知**：支持 **Server酱 Max**（新版 `POST /v1/send`、`Authorization: Bearer` 鉴权，正文超 32 KB 自动截断，4xx/429 日志输出状态码、业务 `code`、`Retry-After` 与 `X-Request-ID`）、**PushPlus** 与 **Qmsg**，渠道业务报错会独立记录且不阻塞其余渠道。
- **凭据脱敏与安全防护**：账号 Token 与推送密钥在日志、异常和推送汇总中自动脱敏；网络请求默认 5/20 秒超时、强制校验证书、支持代理开关，仓库附带离线单元测试与容器/云函数包凭据隔离检查。
- **开箱即用部署包**：仓库直接提供适用于 Linux x86_64（glibc 2.28+）的华为云函数预构建包 [cloud_functions/cloud_functions.zip](cloud_functions/cloud_functions.zip)。

| 部署方式 | 适用场景 | 优点 | 说明 |
| --- | --- | --- | --- |
| [方法1：本地电脑 / MAA](#mode1) | 日常桌面使用或配合 MAA | 无需服务器，启动模拟器自动签到 | 需本机保持 Python 3.11+ 或使用脚本 |
| [方法2：华为云 FunctionGraph](#mode2) | 无服务器定时托管 | 提供现成 ZIP，上传即可定时跑 | 适用于 Linux x86_64 定制运行时 |
| [方法3：GitHub Actions](#mode3) | 免费云端定时托管（推荐） | 免维护、有完整运行日志与 CI 检查 | 需注意在 **Actions** Secrets 中配置密钥 |
| [方法4：Docker / 家用 NAS](#mode4) | 群晖等家用 NAS / 自建容器 | 本地可控，构建已排除敏感配置文件 | 普通用户运行，支持 `.env` 与 `config.ini` |

## 快速导航

- [方法1：在自己电脑上运行](#mode1)
  - [配合 MAA 运行](#maa)
- [方法2：在华为云 FunctionGraph 上运行](#mode2)
- [方法3：使用 GitHub Actions 托管](#mode3)
- [方法4：使用 Docker / 家用 NAS 部署](#mode4)
- [推送通知与环境变量说明](#notifications)
- [多账号支持与获取注意事项](#multiple_account)
- [多端登录问题](#multiple_login)
- [开发检查与安全特性](#dev-checks)
- [有关新版本参数验证](#sign-headers)
- [有关新版本获得 Cred 必传的 dId 参数](#dId)

[视频用法](https://www.bilibili.com/video/BV1DP411h7s6)

<a name="mode1"></a>

## 方法1：在自己电脑上运行

1. 安装 Python 3.11 或以上版本。

2. 克隆源代码，并在仓库根目录执行 `python -m pip install -r requirements.txt` 安装固定版本依赖。

3. 命令提示符运行 `python src/main.py`（结果输出如下就代表你成功了）：
![img.png](assets/img_0.png)

（以上 3 步也可以用原仓库打包好的 exe 文件直接运行，链接见 [release](https://gitee.com/FancyCabbage/skyland-auto-sign/releases)；如使用最新功能与推送修复，推荐直接按上方步骤用 Python 源码运行。）

4. 本软件有 3 种模式：

第一个模式和第二个模式不多说了，填入你的信息即可。

就是注意一下输入的密码是不会显示的，但实际是有的，这点需要注意一下！

如果第一种模式和第二种模式你都没法过人机验证的话，可以使用第三种模式：

登录电脑的森空岛[官网](https://www.skland.com/)
![img.png](assets/img.png)

登录完成后，访问[这个网址](https://web-api.skland.com/account/info/hg)。然后复制这里的所有内容，粘贴进去即可。
![img_1.png](assets/img_1.png)
![img_2.png](assets/img_2.png)

最后再次启动的时候，脚本就不会再询问你是否添加账号了，而是直接帮你签到了。

1.3 版本在脚本路径下多了一个 `添加账号.bat`，双击运行会再次出现登录界面，按照步骤走可以再次添加一个账号。

<a name="maa"></a>

### 配合 MAA 运行

可以使用 MAA 自动执行脚本。

MAA 在连接设置里有“运行前脚本”，输入 `main.py` 的路径后，每次连接模拟器时会自动帮你签到。

如果你用的 exe 版本的，请输入 `main.exe` 的路径！
![img_3.png](assets/img_3.png)

第一次执行的话应该还是会出现这个东西：
![img_4.png](assets/img_4.png)

设置完毕后直接应该会执行完成，以后都会这样：
![img_5.png](assets/img_5.png)

`TOKEN` 和日志应该都会被存储在 MAA 根路径下：
![img_6.png](assets/img_6.png)

<a name="mode2"></a>

## 方法2：在华为云 FunctionGraph 上运行

使用华为云 FunctionGraph 托管定时签到。下面沿用原说明的“创建函数 → 上传代码 → 添加账号 → 测试 → 配置定时器”流程，补上当前版本需要填写的参数。

本仓库已提供 [cloud_functions/cloud_functions.zip](cloud_functions/cloud_functions.zip)，下载现成包无需启用 GitHub Actions，也无需在自己电脑上安装 Python 或编译。当前包适用于 **Linux x86_64、glibc 2.28 及以上的兼容环境**。

> 以下配图沿用原说明中的旧版控制台截图，仅供定位操作入口。运行时、文件结构、账号配置和 Cron 表达式请按本节文字填写；控制台界面可能随版本调整。

### 1. 登录华为云并进入 FunctionGraph

先注册并登录华为云账号，按控制台提示完成必要的账号验证，然后进入 [函数工作流 FunctionGraph 控制台](https://console.huaweicloud.com/functiongraph)。选择准备部署的区域，在左侧找到“函数 → 函数列表”。

### 2. 创建一个空白函数

在函数列表页面点击“创建函数”，选择创建空白函数。

![旧版控制台的创建函数入口](assets/img_8.png)

### 3. 选择事件函数和定制运行时

按照下面的表格填写创建页面；名称可以自行修改，例如 `skyland-auto-sign`。

| 配置项 | 填写方式 |
| --- | --- |
| 函数类型 | **事件函数** |
| 区域 / 项目 | 选择自己的部署区域和项目 |
| 函数名称 | 例如 `skyland-auto-sign` |
| 运行时 | **定制运行时** |
| CPU 架构 | 如页面提供架构选项，选择与部署包一致的 **x86_64** |

这个 ZIP 自带 Python 和依赖，由根目录的 `bootstrap` 启动。运行时选择“定制运行时”，不需要为该包另选内置 Python 版本或填写 `src/main.py` 作为入口。其余必填项按控制台提示完成后，创建函数。

![旧版控制台选择事件函数和定制运行时](assets/img_9.png)

### 4. 下载已经构建好的部署包

打开仓库中的 [cloud_functions.zip 文件](cloud_functions/cloud_functions.zip) 并下载，也可以使用 [直接下载链接](https://raw.githubusercontent.com/angel12538/skyland-auto-sign2/main/cloud_functions/cloud_functions.zip)。文件约 18 MB。

需要上传的是这个单独的 `cloud_functions.zip`，不是 GitHub“Download ZIP”下载的整个源码仓库。直接保留下载文件即可，无需先解压、重新压缩；包内的账号文件默认是空的。

本目录还提供 [SHA256 校验值](cloud_functions/cloud_functions.zip.sha256) 和 [构建来源信息](cloud_functions/PACKAGE_INFO.json)，需要时可核对。

### 5. 上传 ZIP 并部署代码

进入刚创建的函数详情页，在“代码”页签找到“上传自 → ZIP 文件”或对应的代码上传入口，选择下载的 `cloud_functions.zip`。上传后，按控制台提示保存并部署。

![旧版控制台上传 ZIP 的入口](assets/img_10.png)

上传的 ZIP 解开后，根目录应直接包含以下内容：

```text
bootstrap
index/index
index/_internal/...
INPUT_HYPERGRYPH_TOKEN.txt
BUILD_INFO.json
```

`bootstrap` 必须位于 ZIP 根目录并保留可执行权限，不能在外面再套一层 `cloud_functions` 文件夹。仓库提供的包已处理好目录和权限，相关要求见 [华为云定制运行时说明](https://support.huaweicloud.com/intl/zh-cn/devg-functiongraph/functiongraph_01_0406.html)。

### 6. 配置账号 TOKEN（推荐使用环境变量）

在函数详情页进入“设置 → 常规设置”，找到“环境变量”，点击编辑或添加环境变量。

| 变量名 | 变量值 | 说明 |
| --- | --- | --- |
| `TOKEN` | 你的鹰角网络通行证 Token | 必填，账号获取方式见上面的“方法1” |
| `TZ` | `Asia/Shanghai` | 建议填写，用于程序的本地日期和时间 |

获取账号时，可以登录森空岛官网，再访问 [账号信息接口](https://web-api.skland.com/account/info/hg)，将返回 JSON 中 `data.content` 的字符串填入 `TOKEN`。当前程序也支持直接填写完整的账号 JSON。

多个账号可以在同一个 `TOKEN` 变量中用英文逗号分隔，例如下面的写法；请把示例文字换成自己的值：

```text
第一个账号的Token,第二个账号的Token
```

填写后点击保存。账号和推送密钥在自己的云函数中配置，不要填回公开仓库的文件。

### 7. 如果想沿用原说明的账号文件方式

也可以在函数“代码”页面打开根目录的 `INPUT_HYPERGRYPH_TOKEN.txt`，每行填入一个账号 Token，再保存并部署。原说明的填写方式如下图，当前代码目录以上传包的实际内容为准。

![原说明中账号文件逐行填写的示例](assets/img_13.png)

使用文件时，**删除函数环境变量里的 `TOKEN` 项**，不要只把值留空：只要存在这个变量，程序就会优先读取它。默认会从云函数代码根目录读取上述文件，通常不需要额外设置 `TOKEN_FILE`；使用自定义位置时，可通过 `TOKEN_FILE` 指定文件的绝对路径。

### 8. 配置推送通知（可选）

仍在函数的“环境变量”中，按需要添加对应渠道的密钥；不使用的渠道不用填写。各渠道参数详情请见 [推送通知与环境变量说明](#notifications)。

| 变量名 | 对应渠道 | 填写内容 |
| --- | --- | --- |
| `SERVERCHAN_SENDKEY` | Server酱 Max | 自己的 SendKey（形如 `scx-12345-XXXX...`），严格区分大小写 |
| `PUSHPLUS_TOKEN` | PushPlus | 自己的推送 Token |
| `QMSG_TOKEN` | Qmsg | 自己的推送密钥 |

默认会记录推送失败，但只把签到失败视为函数执行失败。若希望推送请求失败时函数也报错，可以再添加 `EXIT_WHEN_PUSH_FAIL=on`。保存环境变量后，再执行测试确认通知情况。

### 9. 调整执行超时并检查网络

在“设置 → 常规设置”中，可以先将执行超时设为 **180 秒**、内存设为 **256 MB** 作为初次测试的起点，再根据实际运行耗时和内存使用情况调整。账号、角色或推送渠道较多时，需要相应增加执行超时。

程序需要访问公网中的森空岛、设备 ID 服务及所用推送服务。如果绑定了 VPC 或自定义网络，要确保该网络具备相应的公网出网能力。

注意，控制台前端的等待提醒与函数实际执行超时是两回事：官方说明前端等待超过 90 秒可能提示超时，而后台仍在运行。遇到这种情况先查看运行日志，再判断是否重试。设置项及限制见 [华为云常规信息配置说明](https://support.huaweicloud.com/intl/zh-cn/usermanual-functiongraph/functiongraph_01_1828.html)。

### 10. 保存部署并手动测试一次

确认代码和环境变量都已保存，代码处于已部署状态，然后点击“测试”。首次测试时创建一个测试事件，例如命名为 `manual-test`，事件内容填写：

```json
{}
```

程序会从环境变量或账号文件读取账号，测试事件中不需要填写 Token。创建事件后执行测试。

![旧版控制台创建测试事件的入口](assets/img_14.png)

当前版本的正常返回结果类似下面这样，具体角色和奖励以实际输出为准：

```json
{
  "success": true,
  "push_success": true,
  "logs": [
    "[明日方舟]角色示例角色(官服)签到成功，获得了龙门币×500"
  ]
}
```

`success` 表示所有已处理账号 / 角色的签到结果；明确的“今日已签到”响应也按成功处理。`push_success` 表示已启用推送渠道的请求是否被服务端接受；没有配置推送渠道时，该值也为 `true`，实际送达仍需在手机端确认。

如果某个账号签到失败，程序会保留其他账号和已完成角色的结果，并向华为云上报失败。先查看返回的 `logs` 或“监控 → 日志”中的错误原因，手动测试通过后再配置定时任务。

### 11. 添加每天自动执行的定时触发器

在函数详情页找到“创建触发器”或“添加触发器”，选择“定时触发器（TIMER）”。

![旧版控制台创建触发器的入口](assets/img_16.png)

![旧版控制台选择 TIMER 触发器](assets/img_17.png)

定时器名称可以填 `skyland-daily`，触发规则选择“Cron 表达式”。沿用原说明“每天北京时间凌晨 1 点 01 分执行”的例子，填写：

```text
CRON_TZ=Asia/Shanghai 0 1 1 * * *
```

其中 `CRON_TZ=Asia/Shanghai` 明确指定北京时间；后面六个字段依次是“秒、分、时、日、月、星期”。如果希望每天北京时间 08:15 执行，可以改为：

```text
CRON_TZ=Asia/Shanghai 0 15 8 * * *
```

官方说明未设置 `CRON_TZ` 时默认使用区域所在时区，因此这里显式指定时区。函数环境变量中的 `TZ` 只影响程序本地时间，不会替代触发器的时区配置。规则依据见 [华为云 TIMER 触发器说明](https://support.huaweicloud.com/usermanual-functiongraph/functiongraph_01_0207.html)。

![旧版控制台填写 Cron 的位置，具体表达式按上文填写](assets/img_18.png)

“是否开启”保持启用；“附加信息”可以留空。确认触发器绑定的是刚刚测试通过的函数版本或别名，然后保存。GitHub Actions 的定时设置不会应用到华为云函数。

### 12. 查看后续运行结果和处理常见问题

到下一次触发时间后，在函数的“监控 → 日志”中查看执行结果；配置了推送时，同时检查手机通知。若控制台要求先开启日志记录功能，按页面提示配置后再查询。

| 现象 | 优先检查 |
| --- | --- |
| 提示“没有可用账号” | `TOKEN` 是否已保存；使用文件时是否已删除 `TOKEN` 环境变量，文件名及内容是否正确 |
| 提示认证失败或“用户未登录” | 重新获取鹰角网络通行证，更新云函数中的账号配置 |
| 启动失败、找不到 `bootstrap` 或架构 / glibc 报错 | 是否上传了正确的部署 ZIP、是否选了事件函数和定制运行时，以及运行环境是否兼容 x86_64 / glibc 2.28 基线 |
| 请求失败、设备 ID 获取失败或执行超时 | 公网出网能力、服务是否暂时不可用，以及函数的执行超时设置 |
| 签到正常但没有收到推送 | 对应推送密钥、`push_success` 与日志中的渠道错误，以及手机端实际接收情况 |
| 没有按时执行 | 触发器是否已启用、绑定版本是否正确，以及 Cron 中的时区和时间 |

以后更新程序时，重新上传新的部署 ZIP 并部署，再手动测试一次。修改源码后需要重新构建部署包；Linux 手动打包可参考 [构建脚本](.build/build_cloud_function.sh) 和 [构建依赖](requirements-build.txt)，版本来源及校验值见 [PACKAGE_INFO.json](cloud_functions/PACKAGE_INFO.json) 与 [SHA256 校验文件](cloud_functions/cloud_functions.zip.sha256)。

仓库提供的包已通过 Linux 构建和离线检查，实际账号签到与具体云端环境仍以部署后的测试结果为准。

<a name="mode3"></a>

## 方法3：使用 GitHub Actions 托管

1. 登录 GitHub，Fork 本仓库（或新建私有仓库上传源码）。注意：Fork 仓库不会继承原仓库的 Secrets，需要单独配置。
2. 进入你的仓库主页，点击顶部菜单 `Settings → Secrets and variables → Actions`（请确认在 **Actions** 页签下配置，不要误填到 Codespaces Secrets）。
3. 点击 **New repository secret**，添加以下密钥：
   - `TOKEN`（必填，全大写）：填入鹰角网络通行证 Token；多账号可用换行或英文逗号分隔，也可填写官网完整 JSON。
   - 推送通知密钥（可选）：例如开启 Server酱 Max 推送时创建 `SERVERCHAN_SENDKEY`，也可选配 `PUSHPLUS_TOKEN`、`QMSG_TOKEN`；各渠道申请与格式见 [推送通知与环境变量说明](#notifications)。
4. 点击仓库顶部菜单 `Actions` → `I understand my workflows, go ahead and enable them` 启用工作流。
5. 建议在 `Actions` 左侧选择 **Auto Sign** → **Run workflow** 手动运行一次，查看日志并确认手机通知正常。

- **定时时间**：工作流默认在 [.github/workflows/auto_sign.yaml](.github/workflows/auto_sign.yaml) 中配置为 `cron: '0 1 * * *'`（UTC 01:00，即北京时间每天 09:00），需要调整时间可自行修改该表达式。
- **失败退出策略**：签到失败默认返回非零退出码并标记工作流失败，可在 Actions Variables 中设置 `EXIT_WHEN_FAIL=off` 关闭；推送失败默认仅记录错误，设置 `EXIT_WHEN_PUSH_FAIL=on` 后也会使工作流失败。GitHub 邮件提醒取决于账号自身的 Actions 通知设置。

<a name="mode4"></a>

## 方法4：使用 Docker / 家用 NAS 部署

### 面板直接部署

和 GitHub Actions 的配置方式类似，导入源码后在面板环境变量中填入 `TOKEN` 和所需的推送密钥（如 `SERVERCHAN_SENDKEY`）即可，具体渠道填写见 [推送通知与环境变量说明](#notifications)。

### Docker 部署

1. 在仓库根目录构建镜像并准备 `.env` 文件（请把示例值替换为真实凭据）：

```ini
TOKEN=你的鹰角网络通行证Token
SERVERCHAN_SENDKEY=scx-12345-你的SendKey
```

2. 构建并运行（容器以非 root 用户 `skyland` 运行，`.env`、`TOKEN.txt`、`src/push/config.ini` 和 `logs` 均已被 [.dockerignore](.dockerignore) 排除在镜像之外）：

```sh
docker build -t skyland-auto-sign .
docker run --rm --env-file .env skyland-auto-sign
```

<a name="notifications"></a>

## 推送通知与环境变量说明

### 推送渠道配置

> “请求被服务端接受”仅表示服务端已返回成功受理响应，实际送达仍以手机端接收为准。

| 变量名 | 对应渠道 | 填写说明与细节 |
| --- | --- | --- |
| `SERVERCHAN_SENDKEY` | Server酱 Max | 到 [Server酱 Max 官网](https://max.ft07.com/) 注册并获取 SendKey（形如 `scx-12345-XXXX...`，严格区分大小写），在手机端安装并登录 App。程序直调新版 `POST https://<uid>.max.ft07.com/v1/send`，使用 `Authorization: Bearer` 鉴权，正文超 32 KB 自动截断，详见 [新版推送接口文档](https://doc.max.ft07.com/api/send/) |
| `PUSHPLUS_TOKEN` | PushPlus | 填入 PushPlus 推送 Token |
| `TOPIC` | PushPlus（可选） | 群组编码；不填则按单人推送 |
| `QMSG_TOKEN` | Qmsg | 填入 Qmsg 推送密钥 |
| `QQ` | Qmsg（可选） | 指定接收通知的 QQ 号 |
| `BOT` | Qmsg（可选） | 指定发送通知的机器人 QQ 号 |

本地运行也可将 [src/push/config.example.ini](src/push/config.example.ini) 复制为 `src/push/config.ini` 后填写（该文件已被 Git 和 Docker 忽略；环境变量始终优先于配置文件，旧拼写 `PUSHPLUSH_TOKEN` 会自动兼容并提示改名）。

### 其他运行环境变量

| 变量名 | 默认值 | 说明 |
| --- | --- | --- |
| `TOKEN` | `/` | 账号 Token（优先于账号文件） |
| `TOKEN_FILE` | `/` | 自定义账号文件路径；云函数默认读取代码根目录下的 `INPUT_HYPERGRYPH_TOKEN.txt` |
| `TZ` | `Asia/Shanghai` | 程序运行本地时区 |
| `EXIT_WHEN_FAIL` | `on` | 签到失败时返回非零退出码（设为 `off`/`false`/`0` 可关闭） |
| `EXIT_WHEN_PUSH_FAIL` | `off` | 推送失败时是否也返回非零退出码 |
| `USE_PROXY` | `off` | 显式启用 HTTP/HTTPS 代理（设为 `on`/`true`/`1` 开启）；关闭时仍按 `requests` 规则尊重系统标准代理环境变量 |
| `PROXY_URL` | `http://localhost:8000` | `USE_PROXY` 开启时使用的代理地址 |
| `REQUESTS_CA_BUNDLE` | `/` | 自定义受信任 CA 证书路径（HTTPS 始终强制校验证书） |
| `SKYLAND_PUSH_CONFIG` | `/` | 自定义本地推送 `ini` 配置文件路径 |

<a name="multiple_account"></a>

## 多账号支持与获取注意事项

- 普通 Token 支持换行或英文逗号分隔，解析后自动去重；也支持官网返回的完整账号 JSON、每行一个账号 JSON 或 JSON 数组。无账号的非交互式后台任务会明确失败，不会阻塞等待输入。
- 每个角色和账号独立处理：单个角色失败不会跳过后续角色，已完成的结果会保留。认证失效仅报告当前账号问题，不会删除保存其他账号的文件。

### 使用浏览器登录多个账号获得 TOKEN 时要注意的问题

**不要去登出账号，否则鹰角网络通行证会失效！**

如果要添加多个账号，请删除浏览器缓存，或者使用浏览器自带的隐私浏览模式，拿到 Token 后关闭隐私窗口，再登录一次即可！
![img_20.png](assets/img_20.png)
![img_21.png](assets/img_21.png)

<a name="multiple_login"></a>

## 多端登录问题

同一账号多端登录是没问题的，但要注意电脑端使用密码登录后，手机客户端有可能会被挤下线。

另外请勿随意在客户端里点击“清理会话”，否则会把所有登录状态清空。

<a name="dev-checks"></a>

## 开发检查与安全特性

```sh
python -m pip install -r requirements.txt
python -m unittest discover -s test -v
python -m pip check
```

- 单元测试禁止真实游戏与推送请求，覆盖失败状态码、凭据保留、多账号解析、代理与 HTTPS 证书校验、日志脱敏、推送业务错误与 4xx/429 详情记录、以及云函数入口。
- 网络请求默认连接/读取超时为 5/20 秒，不会自动重试签到 POST。
- `Checks` 工作流会额外在 Python 3.11 / 3.13、`manylinux_2_28_x86_64` 与 Docker 环境下验证依赖兼容性，并确认部署包与镜像不会携带本地凭据。

<a name="sign-headers"></a>

## 有关新版本参数验证（sign-header）

新版本森空岛添加了参数验证，有两个方法可以绕过，推荐第一种方法：

1. 森空岛签名请求头算法：

`接口地址（不包括网址） + （GET 为 URL 问号后的参数；POST 为 body 的 JSON 字符串） + 时间戳 + 请求头四个重要参数 (platform, timestamp, dId, vName).toJSON()`

将此字符串做 HMAC-SHA256 加密，密钥为请求 `cred` 接口返回的一个 `token`，再将加密后的十六进制字符串做 MD5 即得到签名。

例子：

```text
拼接的字符串：
/api/v1/game/player/binding1695184599{"platform":"","timestamp":"1695184599","dId":"","vName":""}
将其做 hmac-sha256：
6b0516d1325dea1207e03f6840cd0c15ef2f55959c3d0ed2f18d99102a9cc7f5
再做 md5：
92229bf3c18c476e77bcd70c2bd997d3
最后就是 sign 请求头
```

注意：

请求头四个值 `platform`、`timestamp`、`dId` 和 `vName` 必传，且 JSON 序列化顺序必须严格保持上述顺序。`platform`、`dId` 和 `vName` 可按客户端规则填写，`timestamp` 为秒级时间戳；若服务器响应“请勿修改设备时间”，可适当将时间戳回调几秒。

2. 使用旧版本森空岛请求头（参考历史兼容写法）：

```text
'User-Agent': 'Skland/1.0.1 (com.hypergryph.skland; build:100001014; Android 31; ) Okhttp/4.11.0',
'vCode': '100001014',
'vName': '1.0.1',
'dId': 'de9759a5afaa634f',
'platform': '1'
```

<a name="dId"></a>

## 有关新版本获得 Cred 必传的 dId 参数

2024.9.10 森空岛登录接口引入了数美参数，请求头必须传递 `dId` 参数，否则无法正常登录。现已解决，具体实现见 [src/SecuritySm.py](src/SecuritySm.py)。
