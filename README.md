BUG Feedback: liumou_2026@qq.com

· KSP 版本（1.12.x 具体哪个）
· 是否装了 ModuleManager、版本号
· 是否装了 IntegratedParts.dll（还是纯配置模式）
· KSP.log 或 Player.log 里含 IntegratedParts 的行
· 复现步骤（哪个部件、VAB 还是飞行中、右键菜单显示什么）

概述

IntegratedParts 不会为KSP添加任何新部件。它通过 ModuleManager 补丁，在现有的原装指令舱、座舱和燃料箱上附加一个探测级指令舱。原有的载人指令舱保持原样——其乘员、飞行员及遥测检查均不会被绕过。

控制行为遵循与原版探针核心相同的规则：

断电：附加模块会消耗电荷，并在断电时失去控制。
信号丢失：需要遥测；当CommNet链路中断时，飞行器将失去控制（仅在难度设置要求使用链路时生效）。

##功能

- **Additive retrofit** — a probe-grade `ModuleCommand` is appended to manned pods / cockpits and fuel tanks. The original command module keeps its stock logic unchanged.
- **编辑器中的逐部件安装**— 在 VAB/SPH 中，右键点击某个部件即可安装或移除无人控制器。该设置会随飞行器保存；飞行中无法切换，且不会注册任何动作组。
- **Status display** — the part's right-click panel shows "Installed / Not installed" and, in flight, whether the craft is controllable or out of control.
- **Baked at build time** — installed modules are written into the craft during assembly and stay fixed after launch.
- **Stock-aligned rules** — power and telemetry decisions are computed by the stock `ModuleCommand` logic.

## How it works

Whether a part can provide flight control is decided by the fields on its `ModuleCommand`:

| Field | Meaning | Pod default |
| --- | --- | --- |
| `minimumCrew` | Minimum crew required on the part | `1` |
| `requiresPilot` | Whether a pilot must be on board | `true` |
| `requiresTelemetry` | Whether a CommNet link is required | `true` |
| `remoteControl` | Whether remote control over the link is allowed | `true` |

The command module drains ElectricCharge through its own `RESOURCE { name = ElectricCharge; rate = … }` entry; when power is missing it enters the out-of-resource state and loses control.

- **Manned pods / cockpits:** the original `ModuleCommand` is preserved as-is. A separate probe-grade `ModuleCommand` is appended (`minimumCrew = 0`, `requiresPilot = false`, `requiresTelemetry = true`, `remoteControl = true`, EC drain `0.025`/s) as the unmanned control source.
- **Fuel tanks and other non-command parts:** a probe-grade `ModuleCommand` is appended so the part itself can act as an unmanned control node.

> This mod does not change KSP's underlying rules: a vessel still needs at least one active command module to be controllable. It only appends an extra stock-style probe module to existing parts.

### Editor behavior

- Right-click the part → **Install / Remove unmanned controller** (VAB/SPH only).
- Removing the controller disables the appended probe module; the original manned command module is unaffected.
- The choice is saved with the vessel and cannot be changed once in flight.

## Directory structure

```
IntegratedParts/
├── build.sh                              # Linux/macOS build script (mono-mcs, auto-detects KSP)
├── build.bat                             # Windows build script (auto-detects Steam/GOG)
├── install.sh                            # Optional script to install into GameData
└── GameData/
    └── IntegratedParts/
        ├── IntegratedParts.version       # Mod version and compatibility range
        ├── Localization/
        │   └── IntegratedParts.cfg       # English / Chinese text
        ├── Plugins/
        │   └── Source/
        │       ├── IntegratedParts.cs     # Editor toggle + status PartModule source
        │       └── IntegratedParts.csproj # Visual Studio / Rider project
        └── Patches/
            └── IntegratedParts.cfg       # Retrofit patches: pods / fuel tanks
```

## Installation

### Requirements

- **ModuleManager** — required for the patches; without it the patches are skipped.

### Option A: Prebuilt DLL

Copy the whole `GameData/IntegratedParts` folder into:

```
<KSP install directory>/GameData/
```

> Do not nest a second `GameData`; the final path should be `GameData/IntegratedParts/...`.

### Option B: Build from source

The editor toggle and status display require a compiled `IntegratedParts.dll`. The probe command module itself is pure config and works without it.

**Windows**

- Run `build.bat` to auto-detect the Steam / GOG KSP install and place the DLL in `Plugins/`; or
- Open `Plugins/Source/IntegratedParts.csproj` in Visual Studio 2019 / Rider, set `KspManagedDir` to your KSP `KSP_x64_Data\Managed` folder, build, and copy `IntegratedParts.dll` into `Plugins/`.

**Linux / macOS (Mono)**

```bash
KSP_DIR=/path/to/Kerbal\ Space\ Program ./build.sh
```

Dependency: `mono-mcs` (`sudo apt install mono-mcs`).

### Without the DLL

- The probe-grade command module is still added by the config patch and works under the stock rules.
- Only the editor install/remove button and panel status display are missing; the log will report that `ModuleIntegratedParts` could not be found.

## Usage





###调整部件筛选器

默认情况下，补丁会按类别匹配命令部件和燃料箱。若要仅改装特定部件：

-将`@PART[*]`在补丁中替换为显式的部件列表，例如。
  `@PART[mk3CommandPod,mk2CommandPod,fuelTankLarge]:HAS[...]`
-燃料箱由`@MODULE[ModuleFuelTanks]`匹配；指令舱由`@MODULE[ModuleCommand]`匹配。向`HAS[]`添加更多模块条件，以扩展至结构部件或解耦器。

##兼容性与限制

-兼容：**KSP 1.12.x（Unity 2019.4 / Mono .NET 4.x）。
-不支持：**KSP 2（不同的模组系统、API 和打包方式）。

-没有安装任何改装部件的飞行器无法操控——这是KSP的基本规则。
-载人舱段可以同时搭载原有的载人指令舱和附加的探测器舱段；主动控制源由原版KSP逻辑决定，本模组不会对其进行覆盖。
-补丁默认包含指令部件和燃料箱；可根据需要缩小或扩大匹配范围。

##许可证

根据MIT许可证发布。
