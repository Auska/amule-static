所有软件包（包括依赖库和最终主程序）的版本与构建信息，汇总为表格如下：

| 序号 | 软件包 | 版本 | 构建方式 | 主要配置特征 |
|------|--------|------|----------|--------------|
| 1 | **zlib** | 1.3.1 | `make_only` | 静态编译（`--static --64`） |
| 2 | **ncurses** | 6.6 | `make_configure` | 启用终端库，禁用大部分工具，无调试 |
| 3 | **readline** | 8.3 | `make_configure` | 强制静态库（`--enable-static=yes --enable-shared=no`） |
| 4 | **c-ares** | 1.34.6 | `make_configure` | 禁用测试（`--disable-tests`） |
| 5 | **libpsl** | 0.21.5 | `make_configure` | 禁用 NLS、运行时、man 页 |
| 6 | **libressl** | 4.3.2 | `cmake_ninja` | 静态库（`-DBUILD_SHARED_LIBS=OFF`），禁用测试与应用程序 |
| 7 | **nghttp2** | 1.69.0 | `make_configure` | 仅构建库（`--enable-lib-only`） |
| 8 | **curl** | 8.20.0 | `make_curl` | 启用 c-ares、libpsl、OpenSSL、nghttp2，禁用部分可选特性 |
| 9 | **boost** | 1.91.0-1 | `cmake_ninja` | 禁用测试（`-DBUILD_TESTING=OFF`） |
| 10 | **cryptopp-modern** | 2026.6.0 | `cmake_ninja` | 禁用测试（`-DCRYPTOPP_BUILD_TESTING=OFF`） |
| 11 | **libupnp** | 2.0.2 | `make_configure` | 强制静态库，禁用示例和 IPv6 |
| 12 | **libpng** | 1.6.58 | `make_configure` | 禁用共享库（`--enable-shared=no`） |
| 13 | **libgd** | 2.3.3 | `make_configure` | 静态库（`--enable-static --enable-shared=no`） |
| 14 | **wxWidgets** | 3.3.2 | `make_configure` | 静态、无 GUI、单一库（`--disable-shared --disable-gui --enable-monolithic`） |
| 15 | **aMule（主程序）** | 3.0.0 | `cmake_ninja` | 构建守护进程、Web 服务器、CAS、alcc、amulecmd，禁用 NLS 和 GUI 组件 |

### 说明
- **构建方式**中的 `make_configure` / `cmake_ninja` / `make_only` / `make_curl` 是脚本中自定义的函数名，对应不同的编译流程。
- 大部分依赖库都采用了**静态链接**（`--enable-shared=no` 或 `-DBUILD_SHARED_LIBS=OFF`），最终生成的 `amuled` 二进制将不依赖外部动态库，便于部署。
- 表格按脚本中出现顺序排列，方便对照。
