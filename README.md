# RedPandaKit

RedPanda-CPP 自定义编译工具链，用于 GitHub Actions 自动化编译。

## 两条编译线

| 编译线         | 编译器                                    | Qt            | CMake / Ninja | 产物                                                   |
| ----------- | -------------------------------------- | ------------- | ------------- | ---------------------------------------------------- |
| `build-qt5` | GCC 8.5（本仓库 `toolchain/` 分卷）           | Qt 5.15.19 静态 | 工具链自带         | `RedPanda-CPP-<tag>-<branch>-win64.zip`              |
| `build-qt6` | MinGW-Lite UCRT（按 GCC 主次版本匹配，默认取最新兼容版） | Qt 6.8.x 静态   | runner 自带     | `RedPanda-CPP-<tag>-<branch>-win64-qt6-gcc<gcc>.zip` |

Qt5 线保持原有行为不变；两条线默认都编译远端所有分支，每个分支一个 matrix job，彼此独立（`fail-fast: false`）。产物名里的 `<branch>` 是分支名把 `/` 换成 `-` 后的结果：如果两个分支这样归一化后同名（包括仅大小写不同），或者分支名含 `<>"|,(){}#` 这类会破坏文件名 / 发布参数的字符，`prepare` 阶段会直接报错退出，不会先跑完一轮编译再失败。

## 触发方式与输入

- push 形如 `v*` 的 tag，或手动触发 `workflow_dispatch`。
- `workflow_dispatch` 的输入：

| 输入             | 说明                                                                                |
| -------------- | --------------------------------------------------------------------------------- |
| `tag_name`     | 必填，Release 的 tag 名（默认 `v1.0.0`）。只允许字母、数字和 `. _ + -`，不能含 `..`，不能以 `.` 或 `.lock` 结尾 |
| `gcc_version`  | Qt6 线的 GCC 主次版本，如 `15.3`、`15.3,14.4`；`all` = 全部兼容版；留空 = 自动选最新兼容版                  |
| `qt6_branches` | 只构建这些分支的 Qt6 产物（逗号分隔）；留空 = 所有分支。填了但与远端分支无交集时，Qt6 线整体跳过并给出警告                       |

同一个 tag 的运行按并发组（`release-<tag>`）排队串行，重复触发只是排队等前一次跑完，不会中途取消正在进行的发布，也不会互相抢占 Release。

## 包含内容（Qt5 工具链）

- GCC 8.5 (MinGW Lite, x86_64)
- Qt 5.15.19 (静态编译)
- CMake 3.31.12
- Ninja 1.13.2
- MinGW Make

## Qt6 工具链来源

- Qt: <https://github.com/xccfcpd/qt68lts-static/releases>
- MinGW: <https://github.com/xccfcpd/mingw-lite/releases>

两个包都在 workflow 运行时动态解析，不硬编码版本：Qt 取 `QT6_SERIES`（当前 `6.8`）下最新的、资产名带 `ucrt-<GCC>` 的静态包；MinGW 取主次版本与目标 GCC 一致的 `mingw64-ucrt-*.7z`，因此 Qt 包与 MinGW 的编译器版本始终配对。

两个 `.7z` 都直接从 Release 下载，不使用 Actions Cache（缓存按 ref 作用域存储，tag 之间读不到，收益抵不过压缩上传开销）。完整性校验也不写死常量：优先用 Release 资产自带的 `digest`（`sha256:<64 位 hex>`），没有则下载同 Release 的 `<资产名>.sha256`；两者都没有、或内容不是 64 位十六进制哈希，直接失败。

## 发布

所有产物汇总到该 tag 对应的同一个 Release：先探测并幂等创建一次 Release，各个 matrix job 再用 `gh release upload --clobber` 追加资产（同一 tag 重跑时覆盖同名资产）。若两条编译线都没能产出任何资产、且这个 Release 没有发布说明，收尾会自动把该空 Release 删掉；已有资产或带人工发布说明的 Release 不会被删。

## 下载

见 [Releases](https://github.com/xccfcpd/RedPandaKit/releases)。
