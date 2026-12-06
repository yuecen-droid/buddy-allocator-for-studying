# Buddy System 伙伴系统分配器

> 在 1MB 模拟物理内存上手搓一个经典伙伴系统（Buddy System），支持跨平台运行、按阶分配、自动分裂与合并，并附带随机压测与自检。

---
##  项目简介
本项目是对 Linux 内核伙伴系统（Buddy Allocator）的一次简化复刻。它在 1MB 模拟物理内存上维护 256 个页框（每页 4KB），通过**空闲链表 + 位图**双机制管理内存，实现了：

- 按阶分配：以 `2^order` 页为单位分配内存（order 0 ~ 8）；
- 自动分裂：找不到刚好大小的时候，对大块逐次对半分裂；
- 自动合并：释放时与"伙伴块"逐阶向上合并，缓解内存碎片；
- 碎片诊断：实时统计空闲页数、最大空闲块与碎片率。

整个项目只依赖 C 标准库与平台原生内存映射 API（Windows `VirtualAlloc` / Linux `mmap`），无第三方依赖，可跨平台编译。

---
##  核心特性
| 特性             | 说明                                             |
|------            |------|
|  跨平台*         | 同一份源码可在 Windows 与 Linux/Unix 上编译运行    |
| 伙伴寻址用异或    | 伙伴页号 = `idx ^ (1 << order)`，无需额外关系表    |
| 位图 + 链表双机制 | 位图答"页在不在用"，链表答"该阶有哪些空闲块首页"    |
| 自动分裂与合并    | 分配时逐阶下劈，释放时逐阶上合                     |
| 碎片诊断          | 提供 `buddy_stat` 统计结构与可打印的 `stat_print` |
| 随机压测 + 自检   | 2000 次随机申请/释放后，验证整块内存能完全合并      |
| 保守合并四关卡    | 越界、在用、非首页、不在链表 → 任一命中即停手不合   |

---
### 环境要求
- C/C++ 编译器：GCC / Clang / MSVC/G++ 均可
- 操作系统：Windows / Linux 
- 内存：可 mmap / VirtualAlloc 1MB 即可

  ### 编译与运行

**Linux / macOS：**

bash
g++ -O2 -Wall -Wextra -g -o friend_system FriendSystem_test.cpp
./friend_system

**Windows：**
cl /W4 /O2 /utf-8 /EHsc /MT /Fe:friend_system.exe FriendSystem_test.cpp
.\friend_system.exe
