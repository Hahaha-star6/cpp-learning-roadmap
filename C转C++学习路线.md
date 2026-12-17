# C → C++ 学习路线

<a id="toc-preface" name="toc-preface"></a>
## 前言

很高兴大家愿意点开这份文件！对很多刚学完 C 语言的同学来说，转向 C++ 时的第一个难题，往往是不知道该学什么、怎么转：网上的 C++ 零基础课程很多，但真正站在 C 语言基础上讲的教程却少之又少。从头完整看一遍，太费时间；跳着看，又怕漏掉关键内容、基础打不牢。

这份文档正是为解决这个问题准备的。它先讲清 C++ 在 C 语言之上「多」了什么，帮你在心里建立一张整体地图；再列出转 C++ 之前需要补齐的 C 语言底子；最后按由浅入深的顺序，整理出学 C++ 需要掌握的全部知识点清单。你可以从头按顺序学，也可以对照自己的情况挑着补。

祝大家学业顺利，报错越来越少！

---

## 目录

- [第一部分 · C++ 比 C 多了什么](#toc-part1)
- [第二部分 · 转 C++ 前需要掌握的 C 知识](#toc-part2)
- [第三部分 · C++ 新增知识点清单（73 项）](#toc-part3)

---

<a id="toc-part1" name="toc-part1"></a>
# 第一部分 · C++ 比 C 多了什么

<a id="toc-1-1" name="toc-1-1"></a>
## 1.1 C++ 的 4 个主要新增部分

| 层 | 内容 | 解决 C 的什么问题 | 对应清单分组 |
| --- | --- | --- | --- |
| 底座（沿用 C） | 过程式：指针 / 数组 / 函数 / `struct` | — | 前置 |
| ① 语法桥接 | `cin`/`cout`、`string`、引用、`const`、`nullptr`、重载、命名空间 | 写法更短、类型检查前移到编译期 | 语法桥接 |
| ② 面向对象 | 封装 / 继承 / 多态 / 运算符重载 / 抽象类 | 数据和行为打包、接口统一、运行时分派 | 面向对象 |
| ③ 泛型编程 | 函数模板 / 类模板 / 模板特化 | 一套代码通吃所有类型，编译期检查 | 泛型编程 |
| ④ RAII | 构造拿资源、析构还资源；确定性释放；智能指针 | 根治「忘记 `free` / 提前 `return` 就泄漏」 | 内存与生命周期（RAII） |
| ⑤ 标准库 STL | `vector` / `map` / `sort` / 迭代器 | 不必自己造轮子 | 标准库 STL |
| 贯穿 | 异常、lambda、`auto`、`constexpr`、移动语义、`static_cast` 等类型转换，等等 | 错误处理、函数式写法、移动语义、编译期计算 | 语法桥接（`auto`）、泛型编程（lambda）、内存与生命周期（移动语义）、工程实践（异常）、现代 C++（`constexpr`、右值引用） |

先看一张思维导图，建立整体印象：

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 880 510" width="100%" role="img" aria-label="C++ 比 C 多了什么 思维导图" style="max-width:820px;display:block;margin:0 auto;font-family:'PingFang SC','Microsoft YaHei',system-ui,sans-serif">
  <defs>
    <marker id="mm-arrow" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M1 1 L7 4 L1 7 Z" fill="#93a79a"/>
    </marker>
  </defs>
  <g fill="none" stroke="#93a79a" stroke-opacity="0.45" stroke-width="1.6" marker-end="url(#mm-arrow)">
    <path d="M190 253 C 215 253, 215 53, 240 53"/>
    <path d="M190 253 C 215 253, 215 133, 240 133"/>
    <path d="M190 253 C 215 253, 215 213, 240 213"/>
    <path d="M190 253 C 215 253, 215 293, 240 293"/>
    <path d="M190 253 C 215 253, 215 373, 240 373"/>
    <path d="M190 253 C 215 253, 215 453, 240 453"/>
  </g>
  <rect x="20" y="215" width="170" height="76" rx="12" fill="#728779"/>
  <text x="105" y="248" text-anchor="middle" fill="#FFFFFF" font-size="17" font-weight="600">C++ 比 C</text>
  <text x="105" y="272" text-anchor="middle" fill="#FFFFFF" font-size="17" font-weight="600">多了什么</text>
  <g>
    <rect x="240" y="20" width="600" height="66" rx="10" fill="rgba(148,163,184,0.12)" stroke="rgba(148,163,184,0.45)"/>
    <rect x="240" y="20" width="5" height="66" rx="2.5" fill="#93a79a"/>
    <text x="262" y="45" fill="currentColor" font-size="15" font-weight="600">语法桥接</text>
    <text x="262" y="68" fill="currentColor" fill-opacity="0.68" font-size="13">cin/cout · string · 引用 · const · auto · 范围 for · nullptr · 重载 · 命名空间</text>
  </g>
  <g>
    <rect x="240" y="100" width="600" height="66" rx="10" fill="rgba(148,163,184,0.12)" stroke="rgba(148,163,184,0.45)"/>
    <rect x="240" y="100" width="5" height="66" rx="2.5" fill="#93a79a"/>
    <text x="262" y="125" fill="currentColor" font-size="15" font-weight="600">面向对象</text>
    <text x="262" y="148" fill="currentColor" fill-opacity="0.68" font-size="13">封装 · 继承 · 多态 · 运算符重载 · 抽象类</text>
  </g>
  <g>
    <rect x="240" y="180" width="600" height="66" rx="10" fill="rgba(148,163,184,0.12)" stroke="rgba(148,163,184,0.45)"/>
    <rect x="240" y="180" width="5" height="66" rx="2.5" fill="#93a79a"/>
    <text x="262" y="205" fill="currentColor" font-size="15" font-weight="600">泛型编程</text>
    <text x="262" y="228" fill="currentColor" fill-opacity="0.68" font-size="13">函数模板 · 类模板 · 模板特化</text>
  </g>
  <g>
    <rect x="240" y="260" width="600" height="66" rx="10" fill="rgba(148,163,184,0.12)" stroke="rgba(148,163,184,0.45)"/>
    <rect x="240" y="260" width="5" height="66" rx="2.5" fill="#93a79a"/>
    <text x="262" y="285" fill="currentColor" font-size="15" font-weight="600">RAII</text>
    <text x="262" y="308" fill="currentColor" fill-opacity="0.68" font-size="13">构造拿资源 · 析构还资源 · 确定性释放 · 智能指针</text>
  </g>
  <g>
    <rect x="240" y="340" width="600" height="66" rx="10" fill="rgba(148,163,184,0.12)" stroke="rgba(148,163,184,0.45)"/>
    <rect x="240" y="340" width="5" height="66" rx="2.5" fill="#93a79a"/>
    <text x="262" y="365" fill="currentColor" font-size="15" font-weight="600">标准库 STL</text>
    <text x="262" y="388" fill="currentColor" fill-opacity="0.68" font-size="13">vector · map · set · 迭代器 · sort / find</text>
  </g>
  <g>
    <rect x="240" y="420" width="600" height="66" rx="10" fill="rgba(148,163,184,0.12)" stroke="rgba(148,163,184,0.45)"/>
    <rect x="240" y="420" width="5" height="66" rx="2.5" fill="#93a79a"/>
    <text x="262" y="445" fill="currentColor" font-size="15" font-weight="600">贯穿</text>
    <text x="262" y="468" fill="currentColor" fill-opacity="0.68" font-size="13">异常 · lambda · auto · constexpr · 移动语义 · static_cast 等</text>
  </g>
</svg>

C++ 是在 C 的基础上发展出来的：C 的语法、指针、数组、结构体、函数在 C++ 里依然能用。C++ 没有推翻 C，而是在它上面增加了新的组织程序的方式。上面的表格回答的是「有哪些」；下面按「是什么、有什么用」来说一遍。

**语法桥接**是把 C 里的老写法换成 C++ 更省心的写法：用 `cin` / `cout` 代替 `printf` / `scanf`，用 `std::string` 代替 `char[]`，再加上引用、`const`、`auto`、范围 for、`nullptr`、函数重载与命名空间。它的用处是把类型检查尽量前移到编译期，写法更短，也不容易因格式符对不上或字符串越界出错，是 C 程序员进入 C++ 的第一道入口。

**面向对象**是把数据和操作数据的函数封装成类（封装），通过继承复用已有类，通过虚函数让同一接口在不同子类里有不同实现（多态），运算符也可以重载。它解决 C 里 `struct` 只能装数据、函数只能写在外面、想实现「同一接口不同实现」得自己用函数指针拼的问题，让程序以对象为单位组织：数据和行为在一起，接口统一，按对象类型自动分派。

**泛型编程**是让「类型」本身也可以作为参数：写好一份函数模板或类模板，编译器按用到的类型生成对应代码。它解决 C 里同一份逻辑要为 `int`、`double`、自定义 `struct` 各写一遍、或用宏 / `void*` 硬凑的问题（宏只是文本替换、没有类型检查，`void*` 会丢类型还要强转）；一份模板代码就能通吃所有类型，而且类型检查在编译期完成。

**RAII**（Resource Acquisition Is Initialization）是把资源的申请放进构造函数、把资源的释放放进析构函数。对象一创建就拿到资源，离开作用域时——不管是正常结束、提前 `return` 还是抛异常——析构函数都会自动执行，资源自动归还。它解决 C 里 `malloc` 之后每条提前返回的路径都得记得 `free`、漏一处就内存泄漏的问题；`vector`、`string`、`unique_ptr`、`fstream` 都是在析构里释放资源，这是 C++ 最核心的资源管理机制。

**标准库 STL** 是 C++ 自带的一套通用容器（`vector`、`map`、`set`、`stack` 等）、算法（`sort`、`find` 等）和迭代器，基于模板写成。它解决了 C 标准库太薄、动态数组、链表、哈希表、排序都要自己写的问题；容器能装下任意类型靠的是模板（泛型），离开作用域自动释放内存靠的是析构（RAII），所以 STL 正是泛型编程与 RAII 结合出来的现成产物。

> **一句话概括**：**C++ 比 C 多的不是零散语法，而是整套把程序组织起来的工具——用对象封装数据与行为（面向对象），用模板泛化类型（泛型编程），用对象生命周期管理资源（RAII），并把它们做成现成可用的标准库（STL）**；语法桥接则是这一切在日常代码里的入口。
>
> **三条迁移原则**：**能查标准库就不自己造** · **能让对象管资源就别拿裸指针** · **编译报错只看第一条**。

---

<a id="toc-part2" name="toc-part2"></a>
# 第二部分 · 转 C++ 前需要掌握的 C 知识

<a id="toc-2-1" name="toc-2-1"></a>
## 2.1 必须掌握的 8 项

> 「要求」一栏是硬门槛：**能独立写完 / 说清**才算达标，不查资料、照着做得到。

| # | C 知识 | 学前要求（做到什么程度） | 到 C++ 里会变成什么 |
| --- | --- | --- | --- |
| 1 | 数据类型与运算符 | 正确使用 `int` / `double` / `char`；懂整型提升、取模、运算符优先级 | 照用，多了 `bool`、`auto`、引用 |
| 2 | 流程控制 | 独立写出 `if` / `switch` / `for` / `while`，正确使用 `break` / `continue` | 照用，循环可改成范围 for |
| 3 | 函数 | 懂形参实参、值传递与返回值、作用域与生命周期；**能说清「函数返回后，为什么栈上的局部变量不能再用」** | 多了重载、默认参数、引用传参 |
| 4 | 数组与 C 字符串 | 懂下标、越界、`'\0'`、`strlen` / `strcpy` / `strcmp`；**能说清为什么 `char s[]` 比较要用 `strcmp(s, t) == 0`，而 `s == t` 比的是地址** | 被 `std::array` / `std::vector` / `std::string` 取代；**懂它的痛才知道 C++ 好在哪** |
| 5 | **指针（重点）** | 懂地址与解引用、指针运算、指针与数组；**能用指针作参数修改外部结构体数组的第 2 个元素**；**能用二级指针修改外部 `int*` 让它指向别处**；**能用函数指针实现「按名字排序 / 按分数排序」的策略切换**（C 里模拟多态的唯一办法） | `this`、引用（本质是指针常量）、虚函数表、迭代器 |
| 6 | **`struct`** | 会定义、嵌套、用结构体数组与结构体指针；懂 `sizeof` 与内存对齐 | 升级为 `class`：能放函数、能设访问权限 |
| 7 | **动态内存** | 懂 `malloc` / `calloc` / `realloc` / `free`，栈与堆的区别，内存泄漏、野指针、悬空指针；**能用 `malloc` + `realloc` 写一个自动扩容的 `int` 数组（自己记 `len` 与 `cap`）** | `new` / `delete`、RAII、智能指针、容器的自动释放 |
| 8 | 多文件与编译 | 会用 `#include`、头文件、声明与定义；能用 `gcc` 编译链接多个源文件 | `g++`、`.h` / `.cpp` 分离、`#pragma once` |

> C++ 直接沿用 C 的过程式底座。这些不牢，之后学到 `this`（「指向自己的指针」）、虚表（「函数指针数组」）、迭代器时，全都会变成死记硬背。
>
> **卡住 2 项以上**：先把那几项补掉再开始学 C++；否则会在指针、引用、拷贝构造那里成倍返工。
>
> **C++ 前不必准备的东西**：不需要先背 STL、不用先学模板元编程、也不必先啃完《C++ Primer》——这条路线本身就从「会 C」出发。

<a id="toc-2-2" name="toc-2-2"></a>
## 2.2 了解即可的内容

下面这些 C 里的内容，在 C++ 里要么有更安全、更方便的替代写法，要么基本用不到——知道对应关系即可，不必回头重学：

| C 里的写法 / 概念 | 在 C++ 里的情况 |
| --- | --- |
| `enum` | 用 `enum class`：带作用域、禁止隐式转 `int`、可指定底层类型 |
| `#define` 定义常量 | 用 `const` / `constexpr`：有类型、有作用域、调试可见 |
| `NULL` | 用 `nullptr`：有独立类型，不会和整数 `0` 混淆 |
| `(int)x` 强制转换 | 用 `static_cast<int>(x)`：编译期检查更严格 |
| `printf` / `scanf` | 用 `cin` / `cout`：编译器核对类型，不用记 `%d` `%lf` |
| `char[]` + `strcpy` / `strlen` / `strcmp` | 用 `std::string`：自带长度，能 `+` 拼接、直接用 `==` 比较 |
| `malloc` / `free` | 用 `new` / `delete`，更推荐 `vector` / 智能指针自动管理 |
| 手写链表、动态数组、哈希表 | 直接用 STL 容器：`vector`、`list`、`map`、`unordered_map` 等 |
| 用函数指针模拟多态 | 用继承 + 虚函数；需要小的可调用对象时用 lambda / 仿函数 |
| `fopen` / `fread` / `fclose` | 用 `fstream` |
| 靠返回码 / `errno` 处理错误 | 多了 `try` / `catch` 异常（后期再学） |
| `typedef` 起别名 | 推荐 `using`（如 `using MyInt = int;`），`typedef` 仍可用 |
| C 风格变长数组（VLA） | C++ 标准不支持，改用 `std::vector` |
| `<stdio.h>` / `<math.h>` / `<ctype.h>` 等 | 对应 `<cstdio>` / `<cmath>` / `<cctype>`（去 `.h` 加 `c`），或直接用 `iostream` 那套 |
| `goto`、宏模板 | 不要求，C++ 里也很少用 |

两条最容易误解的：

- `auto`：C 里是「自动存储期」说明符（几乎没人用），C++11 起变成类型推导——只是写法一样，含义完全不同。
- `bool`：C 里需要 `#include <stdbool.h>` 才有 `bool` / `true` / `false`，C++ 直接内置。

---

<a id="toc-part3" name="toc-part3"></a>
# 第三部分 · C++ 新增知识点清单（73 项）

<a id="toc-3-1" name="toc-3-1"></a>
## 3.1 知识点清单

### 语法桥接（13 项）

- [ ] `#include <iostream>` 与 `std::cout` / `std::cin`
- [ ] C++ 头文件与 C 头文件的区别（如 `<iostream>` vs `<stdio.h>`、`<cmath>` / `<cstdio>` 等）
- [ ] `std::endl`（换行并刷新缓冲区，与 `'\n'` 的区别）
- [ ] `std::string` 的创建、拼接、比较、长度
- [ ] 引用 `&`：定义、作参数、作返回值
- [ ] `const`：修饰变量、参数、成员函数
- [ ] 命名空间 `std` 与 `using namespace std` 的取舍
- [ ] `auto` 类型推导
- [ ] 范围 for（`for (int x : arr)`）
- [ ] `nullptr` 与 `bool` 类型
- [ ] 函数重载与默认参数
- [ ] `enum class` 强类型枚举（替代 C 的 `enum`）
- [ ] C 风格数组 → `std::array`

### 面向对象（17 项）

- [ ] `class` 与访问控制 `public` / `private`
- [ ] `struct` 与 `class` 的唯一区别：默认访问权限（`struct` 默认 `public`）
- [ ] 构造函数（含初始化列表）
- [ ] `explicit` 与单参构造的隐式转换
- [ ] `= default` / `= delete`（控制编译器自动生成的特殊成员函数）
- [ ] 析构函数
- [ ] `const` 成员函数
- [ ] `this` 指针
- [ ] `static` 成员变量与成员函数
- [ ] 运算符重载（至少 `<<` 与 `==`）
- [ ] 转换函数 `operator T()`（进阶）
- [ ] 友元 `friend`
- [ ] 继承与派生类
- [ ] 虚函数与 `override`
- [ ] 纯虚函数与抽象类
- [ ] 虚析构函数
- [ ] `vptr` / `vtable` 底层机制（进阶）

### 泛型编程（8 项）

- [ ] 函数模板
- [ ] 类模板
- [ ] 模板特化（全特化 / 偏特化）
- [ ] 函数对象（仿函数）
- [ ] lambda 表达式（后期）
- [ ] 成员模板（进阶）
- [ ] 可变参数模板（进阶）
- [ ] 模板模板参数（进阶）

### 内存与生命周期（RAII，10 项）

- [ ] 程序内存分区（栈 / 堆 / 静态区 / 常量区）与对象生命周期
- [ ] RAII 思想：资源跟着对象走
- [ ] `new` / `delete` 与自动析构的差别
- [ ] 拷贝构造与赋值（浅拷贝、深拷贝）
- [ ] 引用传参避免无谓拷贝
- [ ] `std::unique_ptr`
- [ ] `std::shared_ptr`
- [ ] 移动语义 `std::move`（可放到后期）
- [ ] `operator new` / `operator delete` 重载（进阶）
- [ ] placement new（进阶）

### 标准库 STL（13 项）

- [ ] `std::vector`：增删查、扩容、`size()` / `at()`
- [ ] `std::string` 常用操作
- [ ] `std::map` 与 `std::unordered_map`
- [ ] `std::set`
- [ ] `std::pair`
- [ ] `std::tuple`
- [ ] 其他常用容器：`list` / `deque` / `priority_queue` / `unordered_set`
- [ ] 迭代器 `begin()` / `end()`
- [ ] 迭代器失效（`vector` 扩容 / `erase` 之后）
- [ ] `<algorithm>`：`sort` / `find` / `count`
- [ ] `std::stack` / `std::queue`
- [ ] `std::function`
- [ ] 常备标准库头文件：`<cmath>` / `<cctype>` / `<cstdlib>` / `<cstdio>`

### 工程实践（7 项）

- [ ] 头文件 `.h` 与实现 `.cpp` 分离
- [ ] 头文件保护（`#pragma once`）
- [ ] `g++` 多文件编译
- [ ] 用命名空间组织自己的代码
- [ ] 断点调试（看变量、单步）
- [ ] `fstream` 文件读写
- [ ] `try` / `catch` 异常处理（后期）

### 现代 C++（4 项，后期）

- [ ] 结构化绑定 `auto [a, b]`
- [ ] 移动语义与右值引用
- [ ] `constexpr`
- [ ] 范围库 `std::ranges`

- 等等：现代 C++ 的内容还有很多，后续根据工程需要再具体补充。

### 选读（1 项）

- [ ] 并发与多线程（`std::thread` / `mutex` / `async`，选读）

<a id="toc-3-2" name="toc-3-2"></a>
## 3.2 顺序提醒

- **按清单顺序学**：语法桥接 → 面向对象 → 泛型编程 → 内存与生命周期（RAII）→ 标准库 STL → 工程实践 → 现代 C++。前置关系：RAII 需要面向对象（构造 / 析构）；标准库 STL 需要面向对象与 RAII；工程实践需要前面五组；现代 C++ 需要标准库 STL 与泛型编程。
- **「面向对象」组内先易后难**：先学类与对象（封装、构造、析构、拷贝），再学继承与虚函数（多态）；基础不牢就上多态，只能背语法。
- **RAII 必须在 STL 之前**：容器的自动释放就是「析构函数」；不懂 RAII，STL 只是背 API。
- **模板要在用 STL 的同时学**：`vector<int>` / `map<string, int>` 本身就在用类模板；先会用，再看懂怎么写；lambda 可以放到后期。
- **标了「后期」「进阶」「选读」的项可以先跳过**：移动语义、lambda、`try` / `catch` 等不影响主线推进；现代 C++ 基础学完再动，进阶内容按需再看。
- **工程实践可以穿插做**：面向对象写出第一个类之后，就可以开始练 `.h` / `.cpp` 分离和多文件编译。

---

<div align="center"><em>花自飘零水自流</em></div>
