# Integrated Components

**Integrated Unmanned Controller Modification for Kerbal Space Program 1.12.x Version.**

- Target: KSP 1.12.x (Unity 2019.4 / Mono .NET 4.x)
- No new components added
· ModuleManager Patch
· English/Chinese Localization

##Overview

Control behavior follows the same rules as stock probe cores:

- **Power loss:** the added module drains ElectricCharge and loses control when out of power.
- **Signal loss:** telemetry is required; the vessel loses control when the CommNet link is lost (only when the difficulty setting requires a link).

## Features

- **Additive retrofit** — a probe-grade `ModuleCommand` is appended to manned pods / cockpits and fuel tanks. The original command module keeps its stock logic unchanged.
- **Per-part install in the editor** — in the VAB/SPH, right-click a part to install or remove the unmanned controller. The choice persists with the vessel; it cannot be toggled in flight and no action groups are registered.
- **Status display** — the part's right-click panel shows "Installed / Not installed" and, in flight, whether the craft is controllable or out of control.
- **Baked at build time** — installed modules are written into the craft during assembly and stay fixed after launch.
- **Stock-aligned rules** — power and telemetry decisions are computed by the stock `ModuleCommand` logic.
- **Combined fuel (LF/OX + RCS)** — stock rocket tanks holding both LiquidFuel and Oxidizer also carry a reserve of MonoPropellant, so one tank stores both rocket fuel and RCS fuel. Original LF/OX capacity is unchanged. Added RCS capacity pays its own cost uplift and wet mass, and inherits the tank's stock tech gate — no free capacity or mass (see the balance section).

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
            ├── IntegratedParts.cfg       # Retrofit patches: pods / fuel tanks
            └── CombinedFuel.cfg          # Combined fuel: embedded RCS monopropellant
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

1. **Build:** assemble the rocket in the VAB/SPH as usual. Stock fuel tanks and pods already carry the retrofit controller; remove it per-part if needed.
2. **Flight:** the appended probe module works under the stock rules. There is no flight-time master switch and nothing is bound to action groups.
3. **Manned flight still works:** kerbals can still sit in the pod; the original manned command module keeps working, and the appended probe module is just an extra unmanned control source.

### Tuning the part filter

By default the patch matches command parts and fuel tanks by category. To retrofit only specific parts:

- Replace `@PART[*]` in the patch with an explicit part list, e.g.
  `@PART[mk3CommandPod,mk2CommandPod,fuelTankLarge]:HAS[...]`
- Fuel tanks are matched by their resource node (`@RESOURCE[LiquidFuel]`); command parts by `@MODULE[ModuleCommand]`. Add more module or resource conditions to `HAS[]` to extend to structural parts or decouplers.

## Career balance (combined fuel)

- **No free capacity:** original LF/OX capacity stays the same; the addition is a separate MonoPropellant reserve (default 20 units).
- **Cost uplift:** added RCS capacity raises part `cost` at about 3 funds/unit (default +60 funds), between the unit prices of stock RCS tanks (FL-R20 ≈ 10/u, FL-R120 ≈ 2.75/u, FL-R750 ≈ 2.4/u).
- **Wet mass counted:** MonoPropellant density is 0.004 t/unit; wet mass is added automatically by KSP at that density. Dry mass is unchanged (the shared casing is the inherent advantage of an integrated retrofit).
- **Tech gate unchanged:** the tank's stock `TechRequired` still applies; nothing is unlocked earlier.
- **Tunable:** capacity and cost live in `Patches/CombinedFuel.cfg`. The default is a single conservative reserve for every tank; to tier by tank size (less on small tanks, more on large ones), split the patch by part-name lists.

## Compatibility and limits

- **Compatible with:** KSP 1.12.x (Unity 2019.4 / Mono .NET 4.x).
- **Not supported:** KSP 2 (different modding system, API and packaging).
- **Stock-aligned failure:** control is lost when out of ElectricCharge; signal loss only applies when CommNet is enabled and the difficulty setting requires a link, matching stock probe cores.
- A vessel without any retrofitted part cannot be controlled — this is a KSP baseline rule.
-The manned module can simultaneously accommodate the original manned command module and an additional probe module; the active control source is determined by the original KSP logic, and this mod will not override it.
- The patch defaults to command parts and fuel tanks; the match range can be narrowed or extended as needed.

## Bug reports

### Contact

If you run into an issue, please send a report to:

- **Email:** **liumou_2026@qq.com** (include `IntegratedParts` in the subject)

### Report Format

Please fill out the template below and send it along with any screenshots, logs, or save/world files:

```text
[MOD] Integrated Parts 1.0.0
[KSP Version] For example, 1.12.3
[Operating System] For example, Windows 10 / Linux
[ModuleManager] Installed / Not Installed (if known version)

[MOD Environment]
- Other installed mods: (screenshot or GameData list)
- Using this MOD alone can reproduce + MM: Yes / No

[Reproduction Steps]
1. Scene (VAB / SPH / Flight);
2. Which part was operated on, and how it was operated;
3. What happened next.

[Description]
- Actual result: (What you see)
- Expected outcome: (What should happen)
- Attachment: Parts/process screenshots (if any)

[Log File]
- Windows: <KSP installation directory>/KSP_x64_Data/Output_log.txt
- Please provide the complete error stack trace.

[Process / Archive Document]
- If the issue is reproducible, please include the corresponding .craft file or archive.
```

### Quick Self-Check Before the Report

- Has **ModuleManager** been installed?
- Are you using the **KSP 1.12.x** version (KSP 2 is not supported)?
- If the editor buttons/status display is missing, has `IntegratedParts.dll` been compiled and placed in `Plugins/`?
- Does the issue persist after removing other modules to rule out the possibility of conflicts?

## License

Released under the MIT License.