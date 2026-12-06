# BookEase
> 由于 EasyX 是调用 Windows 的图形库, 故仅 Windows 端可编译和运行  


该项目已改为C++版, 原C语言版在[此处](https://github.com/Flmpx/BookEase/tree/b7d746571cc74b304fe7e75661ff7a69986d5f41)  


## 程序运行流程图

```mermaid
flowchart TD
    A(程序启动) --> B[注册与登录] --> C[主界面]
        C --> D1[购买书籍]
        C --> D2[发布书籍]
        C --> D3[我的页]
        C --> D4[设置页]

            D1 --> 搜索书籍 --> 查看搜索到的书籍 --> 预定书籍

            D2 --> 修改并发布书籍

            D3 --> E1[我的信息]
            D3 --> E2[我的发布]
            D3 --> E3[我的购买]

                E1 --> F1[修改基本信息]
                E1 --> F2[修改密码]

                E2 --> F3[在售卖]
                E2 --> F4[已被预定]
                E2 --> F5[已被购买]
                E2 --> F6[已下架]

                E3 --> F7[已预定]
                E3 --> F8[已购买]

            D4 --> E4[多书籍界面设置]
            D4 --> E5[关于]
                E4 --> F9[行列数设置]
                E5 --> F10[统计信息]

```


## 项目目录结构

```txt
├── CHANGELOG.md                        # 版本记录
├── CMakeLists.txt                      # CMake构建文件
├── LICENSE                             # 开源许可证
├── README.md                           # 本文档
├── main.cpp                            # 程序入口
├── base                                # 基础类, 结构体以及枚举等
│   ├── base.cpp
│   └── base.hpp
├── docs
│   └── design.md                       # 设计文档
├── easyx                               # EasyX图形库
│   ├── include
│   │   ├── easyx.h
│   │   └── graphics.h
│   └── lib
│       ├── libeasyx.a
│       └── libeasyxw.a
├── menu                                # 菜单工具
│   ├── menu.cpp
│   ├── menu.hpp
│   └── theme.hpp
├── process
│   ├── about                           # 关于
│   │   ├── about.cpp
│   │   └── about.hpp
│   ├── buy                             # 购买书籍
│   │   ├── buy.cpp
│   │   └── buy.hpp
│   ├── login                           # 注册与登录
│   │   ├── login.cpp
│   │   └── login.hpp
│   ├── mainpage                        # 主页
│   │   ├── mainpage.cpp
│   │   └── mainpage.hpp
│   ├── my                              # 我的页
│   │   ├── my.cpp
│   │   └── my.hpp
│   ├── settings                        # 设置页
│   │   ├── settings.cpp
│   │   └── settings.hpp
│   └── post                            # 发布书籍
│       ├── post.cpp
│       └── post.hpp
└── tools                               
    ├── cmps.hpp                        # 比较函数
    ├── tools.hpp                       # 工具函数
    └── src                             # 工具函数的实现文件
        ├── auth.cpp                 
        ├── change.cpp
        ├── draw.cpp
        ├── file.cpp
        ├── input.cpp
        └── print.cpp
    
```



## 构建(仅限Windows)

### 首先将仓库克隆下来  
```shell
git clone https://github.com/Flmpx/BookEase.git # 如果配置了ssh, 可用使用 git@github.com:Flmpx/BookEase.git

cd BookEase
```

### 使用 `CMake` 进行构建  

> 这里使用 `MinGW` 构建来举例子, 如果你使用 `Ninja` 也是可以的, 或者直接不写这个选项, 使用默认的  

```shell
cmake -B build -S . -G "MinGW Makefiles" 
```


### 构建可执行文件

```shell
cmake --build build
```

### 大功告成

切换到 `bin/` 目录, 你会看到 `BookEase.exe` 可执行文件, 运行它!  

### 其他

若要使用 `ssh` 来拉取该项目所依赖的库, 在配置和构建之前, 输入下面的 `git` 命令  

```bash
git config --global url."git@github.com:".insteadOf "https://github.com/"
```

若要去除, 输入下面的命令  

```bash
git config --global --unset url."git@github.com:".insteadOf
```


## 依赖的项目

| 依赖的项目 | 链接 |
| --- | --- |
| `flJson` | [Flmpx/flJson](https://github.com/Flmpx/flJson) |
| `EasyX` | [EasyX Graphics Library for C++](https://easyx.cn/) |