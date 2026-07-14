# Counter-Strike 1.6 Hack - Code Wiki

## 项目概述

本项目是一个针对Counter-Strike 1.6的外挂程序，使用C++开发，基于DLL注入技术实现。项目已停止维护，采用ImGui作为图形界面框架，通过Hook游戏引擎函数实现各种功能。

**项目状态**: 已停止维护 (Project discontinued)

**主要技术栈**:
- C++14
- Win32 API
- OpenGL Hook
- ImGui (图形界面)
- Detours库 (函数Hook)
- Microsoft Visual Studio 2019 (v142工具集)

---

## 项目架构

### 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                     DLL Injection Layer                      │
│                    (loader/Injector)                         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Main Entry Point                        │
│                     (source/main.cpp)                        │
│  - SetupHook(): 初始化所有Hook和功能模块                      │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Core Module │    │ Render Layer │    │  Game SDK    │
│  (source/)   │    │  (imgui/)    │    │   (SDK/)     │
└──────────────┘    └──────────────┘    └──────────────┘
        │                     │                     │
        ├─ Aimbot             ├─ ImGui Core         ├─ Engine API
        ├─ ESP                ├─ OpenGL Hook        ├─ Common Types
        ├─ Movement           ├─ Texture System     └─ Model Structures
        ├─ Visual             └─ Rendering
        └─ Hooks                    │
                                      │
                              ┌───────▼───────┐
                              │  Bass Audio   │
                              │   Library     │
                              └───────────────┘
```

### 目录结构

```
/workspace/
├── SDK/                    # 游戏SDK头文件
│   ├── COMMON/            # 通用定义
│   ├── ENGINE/            # 引擎接口
│   └── MISC/              # 辅助工具
├── bass/                  # 音频库
│   ├── bass.h
│   ├── dll.cpp/h
│   └── dll_image.cpp
├── imgui/                 # ImGui图形界面库
│   ├── imgui.cpp/h
│   ├── imgui_impl_*.cpp/h # 平台实现
│   ├── gl3w.cpp/h         # OpenGL加载器
│   └── SOIL2/             # 图像加载库
├── loader/                # DLL注入器
│   ├── Injector.cpp/h
│   └── Loader.cpp         # 加载器GUI
├── resources/             # 资源文件
│   ├── detours.h          # Microsoft Detours库
│   ├── defs.h             # 基础定义
│   ├── keydefs.h          # 按键定义
│   └── textures.cpp/h     # 纹理管理
├── source/                # 核心源代码
│   ├── main.cpp           # 入口点
│   ├── client.cpp/h       # 客户端Hook
│   ├── aimbot.cpp/h       # 自动瞄准
│   ├── esp.cpp/h          # 透视功能
│   ├── player.cpp/h       # 玩家信息
│   ├── weapons.cpp/h      # 武器信息
│   ├── offset.cpp/h       # 偏移查找
│   ├── opengl.cpp/h       # OpenGL Hook
│   ├── gui.cpp/h          # 界面管理
│   ├── menu.cpp/h         # 菜单实现
│   ├── cvar.cpp/h         # 配置变量
│   ├── norecoil.cpp/h     # 后坐力消除
│   ├── nospread.cpp/h     # 弹道消除
│   ├── strafe.cpp/h       # 空中控制
│   ├── studio.cpp/h       # 模型渲染
│   └── ...                # 其他模块
├── vector/                # 数学向量库
│   ├── Vector.cpp/h
│   └── QAngle.cpp/h
└── hack/                  # 武器皮肤纹理资源
    ├── texture/
    ├── route/             # 路点文件
    └── ...
```

---

## 主要模块职责

### 1. 核心模块 (Core Modules)

#### 1.1 入口与初始化模块 - `source/main.cpp`

**职责**: DLL入口点，负责初始化所有Hook和功能模块

**关键函数**:
- `SetupHook()`: 核心初始化函数
  - 获取渲染器信息
  - 初始化引擎接口 (ClientFuncs, EngineFuncs, StudioFuncs)
  - Hook关键函数 (glReadPixels, PreS_DynamicSound, CL_Move)
  - 初始化命令解释器
  - 设置Steam API Hook
- `DllMain()`: DLL入口点

**初始化流程**:
```
DllMain (DLL_PROCESS_ATTACH)
    ↓
CreateThread → SetupHook()
    ↓
等待渲染器就绪
    ↓
获取引擎接口 (Client/Engine/Studio)
    ↓
Hook OpenGL函数
    ↓
Hook游戏函数 (CL_Move, DynamicSound)
    ↓
初始化功能模块 (Aimbot, ESP, etc.)
```

#### 1.2 客户端Hook模块 - `source/client.cpp/h`

**职责**: Hook游戏客户端函数，拦截游戏事件

**关键Hook函数**:
- `HUD_Redraw()`: HUD绘制Hook，处理每帧更新
- `HUD_Key_Event()`: 按键事件Hook，处理快捷键绑定
- `CL_CreateMove()`: 移动命令Hook，处理用户输入
- `V_CalcRefdef()`: 视角计算Hook，实现Anti-Aim等功能

**关键数据结构**:
```cpp
typedef struct cl_clientfuncs_s {
    int(*Initialize)(cl_enginefunc_t*, int);
    int(*HUD_Init)(void);
    int(*HUD_VidInit)(void);
    void(*HUD_Redraw)(float, int);
    // ... 其他30+个函数指针
} cl_clientfunc_t;
```

#### 1.3 偏移查找模块 - `source/offset.cpp/h`

**职责**: 动态查找游戏内存地址和函数偏移

**类**: `AutoOffset`

**关键方法**:
- `GetRendererInfo()`: 获取渲染器类型 (Hardware/Software/D3D)
- `ClientFuncs()`: 查找客户端函数表地址
- `EngineFuncs()`: 查找引擎函数表地址
- `FindStudioModelRenderer()`: 查找模型渲染器
- `FindSpeed()`: 查找速度控制指针
- `PatchInterpolation()`: 修补插值问题

**支持的渲染器**:
- Hardware OpenGL (hw.dll)
- Software (sw.dll)
- Direct3D (d3dim.dll)
- Non-Steam版本

### 2. 作弊功能模块

#### 2.1 自动瞄准模块 - `source/aimbot.cpp/h`

**职责**: 实现自动瞄准和射击功能

**功能类型**:
1. **Rage Aimbot**: 激进模式，追求最大击杀效率
2. **Legit Aimbot**: 仿真模式，模拟人类行为
3. **Triggerbot**: 触发式自动射击
4. **Knifebot**: 近战武器自动攻击

**关键函数**:
- `AimBot(usercmd_s* cmd)`: 主瞄准逻辑
- `TriggerAimbot(usercmd_s* cmd)`: 触发瞄准逻辑
- `AntiAim(usercmd_s* cmd)`: 视角欺骗
- `FakeLag(usercmd_s* cmd)`: 假延迟
- `FastZoom(usercmd_s* cmd)`: 快速开镜

**配置参数** (`CVARlist`):
```cpp
struct legit_weapons {
    float active;              // 启用标志
    float speed;               // 瞄准速度
    float reaction_time;       // 反应时间
    float humanize;            // 人性化程度
    float recoil_compensation; // 后坐力补偿
    float accuracy;            // 精度
    float fov;                 // 视角范围
    // ... 更多参数
} legit[31]; // 31种武器独立配置
```

#### 2.2 ESP透视模块 - `source/esp.cpp/h`

**职责**: 在游戏世界中绘制额外的视觉信息

**功能列表**:
- 玩家方框 (Box ESP)
- 玩家名称
- 武器名称
- 血量条
- 骨骼显示
- 手雷轨迹预测
- 自定义准星
- 消除闪光效果
- 音效ESP

**关键函数**:
- `DrawPlayerEsp()`: 绘制玩家ESP
- `DrawNoFlash()`: 消除闪光
- `DrawHitMark()`: 击中标记
- `DrawSoundEsp()`: 音效可视化
- `DrawTraceGrenade()`: 手雷轨迹
- `DrawCrossHair()`: 自定义准星
- `CustomFOV()`: 自定义视野

#### 2.3 后坐力与弹道控制 - `source/norecoil.cpp/h` & `source/nospread.cpp/h`

**NoRecoil模块**:
- 消除武器后坐力影响
- `V_CalcRefdefRecoil()`: 视角补偿
- `NoRecoil(usercmd_s* cmd)`: 命令补偿

**NoSpread模块**:
- 消除武器随机弹道
- 计算完美弹道分布
- 实现精准射击

#### 2.4 移动增强模块 - `source/strafe.cpp/h`

**职责**: 增强玩家移动能力

**功能**:
- **Bhop**: 连跳优化
- **Strafe**: 空中转向优化
- **Fast Run**: 快速移动
- **Gstrafe**: 地面滑动
- **Jump Bug**: 跳跃漏洞利用

**关键函数**:
- `Kz(float frametime, usercmd_s* cmd)`: KZ模式移动
- `EdgeDistance()`: 边缘距离计算
- `Damage()`: 伤害计算

#### 2.5 模型渲染Hook - `source/studio.cpp/h`

**职责**: Hook模型渲染系统，实现Chams等效果

**关键结构**: `StudioModelRenderer_t`

**Hook函数**:
- `StudioDrawModel()`: 模型绘制
- `StudioSetupBones()`: 骨骼设置
- `StudioRenderModel()`: 模型渲染

**实现效果**:
- 材质高亮 (Chams)
- 透视材质 (Wallhack)
- 视角模型修改

### 3. 渲染与界面模块

#### 3.1 OpenGL Hook模块 - `source/opengl.cpp/h`

**职责**: Hook OpenGL渲染函数

**Hook函数**:
- `Hooked_glBegin()`: 几何图元绘制Hook
  - 实现透视材质
  - 材质高亮
- `Hooked_glColor4f()`: 颜色设置Hook
  - Chams颜色控制
- `Hooked_wglSwapBuffers()`: 缓冲交换Hook
  - ImGui渲染入口

**关键特性**:
- 材质深度控制 (Wallhack)
- Lambert光照修改
- 手部模型隐藏

#### 3.2 ImGui界面模块 - `source/gui.cpp/h` & `source/menu.cpp/h`

**职责**: 管理图形用户界面

**gui.cpp功能**:
- ImGui初始化
- 纹理加载
- 键位转换
- 无线电菜单

**menu.cpp功能**:
- 菜单窗口绘制
- 配置面板实现
- 功能开关界面

**界面结构**:
```
┌─ Menu Window ─────────────┐
│ [Legit] [Rage] [Visual]   │ ← 标签页
│                           │
│ ┌─ Weapon Settings ─────┐ │
│ │ ☑ Active              │ │
│ │ Speed: [====] 10      │ │
│ │ FOV:   [====] 180     │ │
│ └───────────────────────┘ │
│                           │
│ [Save] [Load] [Reset]     │
└───────────────────────────┘
```

#### 3.3 配置变量模块 - `source/cvar.cpp/h`

**职责**: 管理所有可配置的作弊参数

**类**: `CVARlist`

**配置分类**:
```cpp
class CVARlist {
public:
    // Aimbot设置
    float rage_active, rage_fov, rage_hitbox;
    float legit[31]; // 每种武器独立配置
    
    // 视觉设置
    float visual_box, visual_name, visual_health;
    float chams_player, chams_world;
    
    // 移动设置
    float kz_strafe, kz_bhop, kz_fast_run;
    
    // 界面设置
    float gui_key, gui_radio_volume;
    
    // 200+个配置参数...
};
```

### 4. 辅助模块

#### 4.1 玩家信息模块 - `source/player.cpp/h`

**职责**: 管理玩家状态和信息

**关键类**:
- `PlayerInfoLocal`: 本地玩家信息
  - 位置、速度、血量
  - 当前武器
  - 视角、碰撞等
- `PlayerInfo`: 其他玩家信息
  - 可见性检测
  - 队伍信息
  - 音效追踪
- `player_extra_info_t`: 额外信息
  - 命中点坐标
  - 可见性缓存

#### 4.2 武器信息模块 - `source/weapons.cpp/h`

**职责**: 管理武器数据和行为

**类**: `CBasePlayerWeapon`

**关键属性**:
- 武器ID、名称
- 后坐力参数
- 弹道参数
- 射击速度

#### 4.3 音效ESP模块 - `source/soundesp.cpp/h`

**职责**: 追踪音效源位置

**功能**:
- 监听脚步声
- 监听射击声
- 绘制音效位置

### 5. 注入与加载模块

#### 5.1 DLL注入器 - `loader/Injector.cpp/h`

**职责**: 将DLL注入到游戏进程

**命名空间**: `Injector`

**关键函数**:
- `InjectModule()`: 注入DLL到目标进程
- `GetProcessInfo()`: 获取进程信息
- `GetModuleInfo()`: 获取模块信息

**支持系统**:
- Windows 98/ME
- Windows NT/2000/XP
- Windows 10+

**注入流程**:
```
查找目标进程 (hl.exe/cstrike.exe)
    ↓
打开进程句柄
    ↓
VirtualAllocEx 分配内存
    ↓
WriteProcessMemory 写入DLL路径
    ↓
CreateRemoteThread 调用LoadLibrary
    ↓
DLL加载完成
```

---

## 关键类与函数说明

### 核心类详解

#### 1. `AutoOffset` 类 (offset.h)

**用途**: 动态查找游戏内存地址

**成员变量**:
```cpp
DWORD HwBase;  // hw.dll基址 (Steam)
DWORD ClBase;  // client.dll基址
BYTE HLType;   // 渲染器类型
```

**关键方法**:
```cpp
// 查找客户端函数表
PVOID ClientFuncs();

// 查找引擎函数表
PVOID EngineFuncs();

// 查找模型渲染器
PVOID FindStudioModelRenderer();

// 获取目标地址 (用于Call Hook)
static uintptr_t GetDestination(uintptr_t callPtr);

// 设置目标地址
static void SetDestination(uintptr_t callPtr, uintptr_t destPtr);
```

#### 2. `PlayerInfoLocal` 类 (player.h)

**用途**: 本地玩家状态管理

**成员变量**:
```cpp
cl_entity_s* pEnt;     // 实体指针
bool bAlive;           // 存活状态
int iTeam;             // 队伍
int iHealth;           // 血量
Vector vOrigin;        // 位置
Vector vVelocity;      // 速度
Vector vViewAngles;    // 视角
CBasePlayerWeapon weapon; // 当前武器
```

#### 3. `StudioModelRenderer_t` 结构 (studio.h)

**用途**: 模型渲染器接口

**成员函数指针** (24个):
```cpp
void(*Init)(void);
int(*StudioDrawModel)(int flags);
int(*StudioDrawPlayer)(int flags, entity_state_s*);
void(*StudioSetupBones)(void);
void(*StudioRenderModel)(void);
// ... 共24个函数指针
```

### 核心函数详解

#### 1. `SetupHook()` - 初始化函数

**位置**: source/main.cpp

**功能**: 初始化所有Hook和功能模块

**执行流程**:
```cpp
void SetupHook() {
    // 1. 等待渲染器就绪
    while (!c_Offset.GetRendererInfo())
        Sleep(100);
    
    // 2. 获取引擎接口
    g_pClient = c_Offset.ClientFuncs();
    g_pEngine = c_Offset.EngineFuncs();
    g_pStudio = c_Offset.StudioFuncs();
    g_pStudioModelRenderer = c_Offset.FindStudioModelRenderer();
    
    // 3. Hook关键函数
    glReadPixels_s = DetourFunction(...);
    PreS_DynamicSound_s = DetourFunction(...);
    CL_Move_s = DetourFunction(...);
    
    // 4. 初始化功能模块
    Init_Command_Interpreter();
    HookFunction();
    HookUserMessages();
    HookOpenGL();
    InitRadio();
}
```

#### 2. `AimBot()` - 自动瞄准

**位置**: source/aimbot.cpp

**参数**: `usercmd_s* cmd` - 用户命令

**功能**: 自动瞄准目标

**逻辑流程**:
```
检查武器有效性
    ↓
获取目标列表
    ↓
计算最佳目标 (FOV/距离/血量)
    ↓
计算瞄准角度
    ↓
应用补偿 (后坐力/弹道/延迟)
    ↓
修改视角命令
```

#### 3. `DrawPlayerEsp()` - 玩家ESP

**位置**: source/esp.cpp

**功能**: 绘制玩家透视信息

**绘制内容**:
- 2D方框
- 名称标签
- 血量条
- 武器信息
- VIP标记
- 换弹提示

---

## 依赖关系

### 外部依赖库

#### 1. Microsoft Detours
- **文件**: resources/detours.h, resources/detours.lib
- **用途**: 函数Hook库
- **版本**: 1.5 (静态链接)

#### 2. ImGui
- **文件**: imgui/* 
- **用途**: 即时模式图形界面
- **版本**: Docking分支

#### 3. BASS Audio Library
- **文件**: bass/bass.h, bass/dll.cpp
- **用途**: 音频播放 (无线电菜单、击杀音效)
- **许可证**: 共享软件

#### 4. SOIL2
- **文件**: imgui/SOIL2/*
- **用途**: 图像加载 (纹理)
- **支持格式**: PNG, JPG, BMP, DDS

#### 5. gl3w
- **文件**: imgui/gl3w.cpp
- **用途**: OpenGL扩展加载器

### SDK依赖

#### Half-Life SDK
- **ENGINE**: 引擎接口定义
- **COMMON**: 通用类型定义
- **MISC**: 辅助工具

**关键头文件**:
```cpp
#include "cl_dll.h"      // 客户端DLL接口
#include "cdll_int.h"    // 客户端接口
#include "entity_types.h" // 实体类型
#include "studio.h"      // 模型系统
#include "r_efx.h"       // 特效系统
#include "cvardef.h"     // 控制台变量
```

### 模块间依赖关系

```
main.cpp
    ├── client.h/cpp (核心Hook)
    │   ├── player.h/cpp
    │   ├── weapons.h/cpp
    │   ├── aimbot.h/cpp
    │   ├── esp.h/cpp
    │   ├── cvar.h/cpp
    │   └── offset.h/cpp
    ├── opengl.h/cpp (渲染Hook)
    │   └── gui.h/cpp
    │       └── imgui/*
    ├── studio.h/cpp (模型Hook)
    └── bass/dll.h (音频)
```

---

## 项目运行方式

### 编译环境

**IDE**: Microsoft Visual Studio 2019

**工具集**: v142 (Visual Studio 2019)

**平台**: Win32 (x86)

**C++标准**: C++14

**配置类型**: Dynamic Library (.dll)

### 编译配置

#### Release配置
```xml
<Optimization>MaxSpeed</Optimization>
<RuntimeLibrary>MultiThreadedDLL</RuntimeLibrary>
<PreprocessorDefinitions>
    WIN32;NDEBUG;_WINDOWS;_USRDLL;
    WIN_X86;_CRT_SECURE_NO_WARNINGS
</PreprocessorDefinitions>
<AdditionalDependencies>
    winmm.lib;odbc32.lib;odbccp32.lib;opengl32.lib
</AdditionalDependencies>
```

#### Debug配置
```xml
<Optimization>Disabled</Optimization>
<RuntimeLibrary>MultiThreadedDebugDLL</RuntimeLibrary>
<GenerateDebugInformation>true</GenerateDebugInformation>
```

### 编译步骤

1. **打开项目**:
   ```
   打开 hack.sln
   ```

2. **选择配置**:
   - Release: 生产环境
   - Debug: 调试环境

3. **编译**:
   - 快捷键: Ctrl+Shift+B
   - 或: 生成 → 生成解决方案

4. **输出**:
   - Release: `hack/hack.dll`
   - Debug: `hack/hackd.dll`

### 使用流程

#### 方法1: 注入器加载

1. 启动Counter-Strike 1.6
2. 运行loader/Loader.exe
3. 选择hack.dll
4. 点击注入

#### 方法2: 手动注入

1. 使用任意DLL注入器
2. 目标进程: hl.exe 或 cstrike.exe
3. 注入hack.dll

#### 方法3: 自动注入

将hack.dll放到游戏目录，某些版本会自动加载

### 功能使用

#### 菜单控制
- **打开/关闭菜单**: 配置的热键 (默认可在config中设置)
- **切换模式**: 快捷键切换Legit/Rage模式

#### 配置保存
- 配置文件保存在DLL同目录
- 自动保存退出时的设置
- 支持多配置文件

#### 主要功能键
```cpp
gui_key_hud        // 菜单开关
kz_strafe_key      // 空中转向
kz_bhop_key        // 连跳
route_rush_key     // 自动冲锋
rage_auto_fire_key // 激进射击
```

---

## 技术细节

### Hook技术

#### 1. Detours Hook
```cpp
// 函数Hook示例
typedef void (*glReadPixels_t)(GLint, GLint, GLsizei, GLsizei, GLenum, GLenum, GLvoid*);
glReadPixels_s = (glReadPixels_t)DetourFunction(
    (PBYTE)GetProcAddress(GetModuleHandleA("opengl32.dll"), "glReadPixels"),
    (PBYTE)m_glReadPixels
);
```

#### 2. VTable Hook
```cpp
// 虚表Hook
while (!g_Client.V_CalcRefdef)
    RtlCopyMemory(&g_Client, g_pClient, sizeof(cl_clientfunc_t));
// 修改函数指针
g_Client.V_CalcRefdef = &V_CalcRefdef_Hooked;
```

#### 3. Call Hook
```cpp
// Call指令Hook
uintptr_t original = c_Offset.GetDestination(c_Offset.CL_Move());
c_Offset.SetDestination(c_Offset.CL_Move(), (uintptr_t)&CL_Move_Hooked);
```

### 内存管理

#### 偏移查找算法
```cpp
// 特征码搜索
ULONG __findmemoryclone(const ULONG start, const ULONG end, const ULONG clone, UINT size);

// 引用查找
ULONG __findreference(const ULONG start, const ULONG end, const ULONG address);
```

#### 动态地址计算
- 不使用硬编码偏移
- 运行时搜索特征码
- 支持不同游戏版本

### 反检测机制

#### 1. Steam API Hook
```cpp
int Steam_GSInitiateGameConnection_Hooked(
    void* pData, int iMaxBytes, 
    uint64_t g_SteamID, 
    uint32_t g_ServerIP, 
    uint16_t g_ServerPort, 
    bool bIsSecure
);
```

#### 2. SteamID修改
- 动态修改SteamID
- 绕过服务器验证

---

## 配置系统

### Cvar系统

所有配置通过`CVARlist`类管理:

```cpp
// aimbot配置
cvar.rage_active     = 1;      // 启用激进模式
cvar.rage_fov        = 180;    // FOV 180度
cvar.rage_silent     = 1;      // 静默瞄准

// visual配置
cvar.visual_box      = 1;      // 显示方框
cvar.visual_name     = 1;      // 显示名称
cvar.visual_health   = 1;      // 显示血量
cvar.visual_alpha    = 0.8f;   // 透明度

// movement配置
cvar.kz_bhop         = 1;      // 启用连跳
cvar.kz_strafe       = 1;      // 启用空中转向
```

### 武器独立配置

每种武器(31种)可独立配置:

```cpp
struct legit_weapons {
    float active;
    float speed;
    float fov;
    float accuracy;
    // ...
} legit[31]; // 0=无武器, 1-30=各种武器

// 武器ID映射
enum WeaponID {
    WEAPON_NONE = 0,
    WEAPON_AK47 = 1,
    WEAPON_M4A1 = 2,
    // ...
};
```

---

## 资源文件

### 纹理资源

**位置**: hack/texture/

**分类**:
- `player/`: 玩家模型纹理
  - arctic/, gign/, gsg9/, guerilla/
  - leet/, sas/, terror/, urban/, vip/
- `weapon/`: 武器模型纹理
  - ak47/, m4a1/, awp/, deagle/, ...
- `hands/`: 手部纹理

### 路点文件

**位置**: hack/route/

**文件**: *.route

**用途**: 自动移动路点

**支持地图**:
- de_dust
- de_dust2
- de_inferno

---

## 注意事项

### 已知问题

1. **项目已停止维护**: 需要自行修复问题
2. **游戏版本兼容性**: 仅适用于特定CS 1.6版本
3. **反作弊检测**: 可能被服务器反作弊系统检测

### 免责声明

本项目仅供学习和研究目的:
- 展示DLL注入技术
- 演示图形Hook实现
- 研究游戏引擎结构

使用本程序可能违反游戏服务条款，请勿在正式游戏环境中使用。

---

## 版本历史

- **最后版本**: 未明确标注
- **开发状态**: 已停止 (Project discontinued)
- **许可证**: 未明确指定

---

## 参考资源

### 技术文档
- [Half-Life SDK](https://github.com/ValveSoftware/halflife)
- [ImGui Documentation](https://github.com/ocornut/imgui)
- [Microsoft Detours](https://github.com/microsoft/Detours)

### 相关技术
- DLL注入
- 函数Hook
- OpenGL渲染
- 游戏引擎架构

---

*最后更新: 2026-07-14*