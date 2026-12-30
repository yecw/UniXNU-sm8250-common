# UniXNU-sm8250-common

Shared Qualcomm SM8250 (Snapdragon 865) support for UniXNU device ports. A device repository selects this source in `feeds.toml`; only resources several SM8250 boards share belong here, board wiring stays in the device repository.

There is no official UniXNU organization repository for this SoC. This tree copies the community source at `023fa07ae5e7a4714db93a134dbec511531ee44d` from [chizuki67889/UniXNU-sm8250-common](https://github.com/chizuki67889/UniXNU-sm8250-common). The kebab-ios16-gpu feed still pins `f8d463f83d0efe76e8a5683ac95fc5f2e86d6f42`, whose `dts/sm8250.dtsi` is the 7023-line mainline Linux reference. Current main keeps a 93-line shared include instead.

| Path | Contents |
| --- | --- |
| `soc.toml` | Format 2 SoC description: source pin and component selection |
| `configs/sm8250.config` | SM8250 platform settings; the XNU build reads the `CONFIG_XNU_*` keys |
| `dts/sm8250.dtsi` | Shared SM8250 nodes the board DTS includes: CPUs, PSCI, GICv3, UFS host |
| `patches/xnu/series` | XNU patch series applied for this SoC |
| `kits/Sm8250Platform` | Shared SM8250 platform constants that mirror the DTSI |

`soc.toml` includes `ArmCpu`, `ArmDTPlatform`, and `SoftwareAES`. Those catalog repositories are separate.

SoC layout: [SoC support](https://unixnu.com/porting/soc-support). Repository roles: [repository layout](https://unixnu.com/contributing/repository). Component sources and dependencies: [catalog](https://unixnu.com/reference/components).
