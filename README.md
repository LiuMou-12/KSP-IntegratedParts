IntegratedParts
An additive retrofit mod for KSP 1.12.x. It adds no new parts. Through ModuleManager patches, it extends existing stock parts during assembly (VAB/SPH): it can append a probe-grade unmanned command module to manned pods, cockpits and fuel tanks, and lets rocket tanks switch between Fuel Only and Fuel + RCS, carving out an RCS reserve under a mass-balanced swap. All control and fuel logic follows the stock rules; the original crew, pilot and telemetry checks are never bypassed.
What this mod does
Unmanned retrofit: right-click a part to add or remove a probe-grade unmanned controller, so an empty pod can still be controlled. Power loss and signal loss follow the stock rules; the choice persists with the craft, is locked in flight, and uses no action groups.
Combined fuel: switch a tank between fuel only and fuel + RCS. An editor slider adjusts the RCS mass share in real time (default 15%, max 25%). The swap is mass-balanced — no free capacity, wet mass stays roughly the same, and the RCS amount scales with tank size. Generic fuel detection works with CryoTanks / RealFuels cryogenic fuels.
Career balance: tech gates stay tied to each part's original TechRequired; nothing is unlocked earlier.
Requirements
KSP 1.12.x (1.12.0 – 1.12.99), ModuleManager required. KSP 2 is not supported.
Editor buttons, status display and the fuel slider need the compiled IntegratedParts.dll (see build.bat / the csproj). Without the DLL, the controller patch still works in pure config mode.
Bug reports
Email liumou_2026@qq.com with IntegratedParts in the subject line.
Please use the format below to make the issue easy to track.

[MOD] IntegratedParts 1.0.1
[KSP version] e.g. 1.12.3
[OS] e.g. Windows 10 / Linux
[ModuleManager] installed / not installed (version if known)

[Mod environment]
- Other installed mods: (screenshot or GameData list)
- Reproducible in a clean install of this mod + MM only: yes / no

[Steps to reproduce]
1. Scene (VAB / SPH / Flight)
2. Which part was used and what was done
3. What happened next

[Description]
- Actual behavior: (what you saw)
- Expected behavior: (what should happen)
- Attachments: part / craft screenshots (if any)

[Log]
- Windows: <KSP install>/KSP_x64_Data/Output_log.txt
- Include any error stack trace

[Save / craft file]
- Attach the .craft or save if it reproduces reliably