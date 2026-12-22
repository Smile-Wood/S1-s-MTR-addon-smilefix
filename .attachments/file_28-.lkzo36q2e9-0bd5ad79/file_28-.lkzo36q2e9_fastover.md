# S1 MTR Addon 速览（先读这个，无需扫仓库）

Minecraft 1.20.1 / 1.20.4 双版本 Fabric 模组（id `s1mtraddon`，版本 `1.1-beta3`，Java 17，MTR 4.0.x）。核心功能：MTR 客户端遮挡/深度剔除与调试可视化、站台延迟开关门、轨道/侧线限速、造轨工具与配置界面。JiJ 依赖 Smile's Lib Box 1.0.32（jar 在 `libs/`，源码在 `C:\Projects\Smile's Lib Box`）。

## 构建（改完必须双版本通过）
```bash
./gradlew build -x test                  # → build/libs/s1mtraddon-mc1.20.1-1.1-beta3.jar
./gradlew build -x test -Ptarget=1.20.4  # → build/libs/s1mtraddon-mc1.20.4-1.1-beta3.jar
```
- 1.20.1 实测安装：覆盖复制到 `C:\Apps\MC\.minecraft\versions\qiongling\mods\`（写完后 `unzip -t` 校验再让用户启动）。
- 不跑 `run client`；靠构建 + `run/logs/latest.log` / `debug.log` 定位，实机由用户回传截图/日志。
- 版本号在 `gradle.properties` 的 `mod_version`；Libbox 版本在 `build.gradle` 的 `libboxVersion`（`compileOnly` + `remapJar.nestedJars.from`，不可改 `implementation`）。

## 代码地图（`src/main/java/top/s1metro/s1mtr/`）
- `service/TrainCullingService`：剔除决策主入口、模型盒缓存、轨道/装饰判定、诊断日志、冻结射线。
- `service/DepthCullingService`：低分深度缓冲 + 逐像素射线-OBB/AABB 可见性判定。
- `service/ModelGeometryService`、`RenderedGeometryCapture`：真实渲染顶点 AABB 捕获（bbmodel/OBJ）；按渲染分件捕获（门扇/门灯/顶盖）。
- `client/render/DebugDepthOverlay`、`DebugLineRenderer`、`DepthGray{Hud,Shader}Service`：调试叠加、线框、灰度深度；总闸门 `S1mtrConfig.debugMode()`（仅 JDWP 或 `-Dsmile_libbox.debug=true`）。
- `mixin/`（通用）与 `mixin/client/`（渲染/访问器）：新增 Mixin 必须注册进 `resources/s1mtraddon.mixins.json`；`S1mtrMixinPlugin` 处理条件加载与方速互斥。
- `mixin/VehicleSimulateMixin`：站台延迟开关门——不改到发时刻与停站时长，只在停站窗口内调整开关门，关门动画取 `Vehicle.DOOR_MOVE_TIME`；配置挂到达段（上一段 PathData）rail 的 styles：`s1mtr:doorOpenDelay=<秒>` / `s1mtr:doorCloseDelay=<秒>`。
- `client/RailSpeedHelper`、`service/{SidingSpeedLimit,SidingAutoSpeedLimit,TrainSpeedLimit,VehicleDelayTracker}`：限速与人为延迟剔除（`VehicleDelayTracker` 目前仅侧线限速）。
- `item/*`、`client/screen/*`、`network/PacketS1mtr*`、`service/PlacementQueue`：造轨工具、UI、网络包、跨 tick 分帧放置；注册入口 `S1mtraddon` / `client/S1mtraddonClient`。
- `service/S1mtrConfig`（`config/s1mtr/config.json`）与 `client/S1mtrLibboxConfig`（配置页，文案在 `assets/s1mtraddon/lang/{zh_cn,en_us}.json`）。

## 硬规则
- 判定逻辑与调试可视化必须同源口径；新物件首帧用本帧判定结果；无有效几何时 fail-open（不剔）。
- 可动门统一走通用动画判定路径，不写零散特调；门灯独立判定框；高转角顶盖/高玻璃尾部交回原版管线。
- 中文回复、简洁直接、UI 文案简短；改完双版本构建并告知 jar 路径与复测点。
- **未经用户明确指令禁止 `git push`**；允许本地 commit 备份。提交署名见 `.trae/rules/commit-attribution.md`（各 Agent 用自身邮箱）。

## 更多
细节、历史迭代与逐轮根因见 `HANDOVER.md`（第 0 节同源速览，文末为最新改动记录）。
