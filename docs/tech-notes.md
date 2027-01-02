# 技术笔记

三个原型的关键参数、实现取舍、踩过的坑。参数都是从代码里抄出来的，不是回忆。

## 一、`pixel-racer.html`（Canvas 2D，竖屏）

画布 **320×560**，竖屏手机比例，三车道。整个游戏只有 21.7 KB，零依赖。

```js
speed0: 300, speedMax: 980, speedGain: 10        // 速度与加速度
steerAccel: 1500, latMax: 300                    // 转向加速度、横向速度上限
gripNormal: 9, gripDrift: 2.4                    // 抓地力：正常 vs 漂移
yawMax: 0.42                                     // 最大偏航角（视觉倾斜）
driftMinSpeed: 380, driftRate: 0.55, nitroPerDrift: 0.34   // 漂移计分与氮气转化
nitroTime: 2.0, nitroBoost: 1.55, nitroMin: 0.25           // 氮气时长、倍率、最低触发量
spawnStart: 1.0, spawnMin: 0.42                  // 敌车生成间隔，随时间收紧
skidMax: 320                                     // 刹车痕数量上限（环形复用）
```

**核心设计**：漂移不是"按住手刹"，而是 `grip` 从 9 掉到 2.4 —— 抓地力一变，横向位移自己就滑出去，玩家只需要控方向。**漂移量转成氮气**（`nitroPerDrift: 0.34`），所以奖励的是持续漂移，不是踩一下氮气。这两个数值是整个手感的核心，改之前先想清楚。

配色是写死的调色板（草地 `#1b2b1f`、路面 `#282d34`、玩家车 `#e8b100`、6 种敌车色），像素风不需要动态色，写死反而统一。

## 二、`road-racer-3d.html`（Three.js ES Module，横屏）

单位是真实单位：米、米每秒。**这是三版里唯一有物理量纲的**。

```js
roadW: 14, laneCount: 2
accel: 9.5          // 油门加速度 m/s²
brake: 16           // 刹车减速度
engineBrake: 2.2    // 松油门的自然减速
vMax: 78            // ≈ 280 km/h
steerMax: 0.9 rad   // 最大前轮转角
gripLat: 26         // 横向抓地
carLen: 4.4, carWid: 1.85
camDist: 7.4, camHeight: 2.15
traffic: 6, treeCount: 26
fogNear: 60, fogFar: 260
```

渲染层的两个决定：

1. **`ACESFilmicToneMapping`，exposure 1.05** —— 不加这个，直出的颜色发灰，像玩具；加了之后才有"傍晚公路"的感觉。
2. **雾用暖色** `new THREE.Fog(0xc08457, 60, 260)` —— 远景不是变白，是变暖，这是黄昏场景的关键；山的材质 `roughness: 1` 且开 `fog: true`，让远景自动虚化（近实远虚）。

车模当时是从 CDN 直接引的 CC0 低多边形车（`Vuena/free-low-poly-toy-cars-cc0` 里的 `muscle_blue.glb`），后来才换成本地 `assets/cars/*.glb`。

## 三、`neon-racer-3d.html`（Three.js 全局构建）

用 `three.min.js` 全局版本，写法短、不用起 http 服务。发光感靠 **`CanvasTexture` 现画发光带**，不是 Bloom 后处理——便宜、低端机也能跑。这条经验在 `road-racer` 里也沿用了（尾灯、路面反光都是 CanvasTexture）。

## 四、踩过的坑

| 坑 | 现象 | 结论 |
|---|---|---|
| 3D 里直接调手感 | 越调越乱，说不清哪里不对 | 手感参数以 2D 版为准，3D 只做映射 |
| `file://` 加载 GLB | 模型不出现，控制台跨源报错 | 必须起静态服务器 |
| 不加色调映射 | 颜色发灰、像塑料玩具 | ACES + 1.05 曝光 |
| 用 Bloom 做霓虹 | 帧率掉、边缘糊 | 改 CanvasTexture 画发光带 |
| 雾用白色 | 远景像起大雾 | 暖色雾，配合黄昏 |

## 五、还没验证的

- 移动端实测帧率（只在桌面浏览器跑过）
- GLB 减面与贴图压缩的实际收益
- 长时间（>3 分钟）运行的数值漂移，尤其敌车生成间隔收到 0.42 之后

## 六、移动端性能（2026-12-28）

用无头 Chromium（390×844，DPR 2，SwiftShader）实测 `road-racer-3d.html`：
**改动前约 488 draw calls/帧，改后约 265**，并且修掉了一个会冻结游戏的 bug。

改了 4 处（`road-racer-3d.html` 与 `neon-racer-3d.html` 同步）：

| 项 | 改前 | 改后 |
|---|---|---|
| antialias | true | false（+ powerPreference: high-performance） |
| pixelRatio | min(DPR, 2) | 手机 min(DPR, 1.5) |
| 阴影 | PCFSoftShadowMap 1024 | 手机 BasicShadowMap 512 / 桌面 PCFShadowMap 1024 |
| 材质 | MeshPhysicalMaterial（clearcoat / transmission） | MeshStandardMaterial |

**顺带修掉的 bug**：`wheels[w].children[0].rotation.x` —— GLB 的轮子是叶子节点（没有 children），
每帧抛 `TypeError`，`update()` 中断、之后不再 requestAnimationFrame → **GLB 一加载完，游戏就卡住不动**。
这很可能就是"手机上看很卡"的真凶之一。改成：有子节点取第一个，否则用节点自身，并判空。

没做的：树/立柱/山/交通车还是逐个 Mesh（原计划第 4 步，InstancedMesh + mergeGeometries），
再压一次估计能到 100 以内。测帧率只能上真机，无头里是软件光栅，帧数不作数。

## 七、移动端性能第二批：InstancedMesh + 自适应分辨率（2026-12-28 凌晨）

参考的开源做法：
- `threejs-adaptive-resolution`（MIT）：按帧时间 EMA 调 pixelRatio，带滞回 —— 这里**内联实现**（不引依赖，保持单文件）
- three.js 的 `InstancedMesh`：同模型重复物一次 draw call

改了什么（只动了 `road-racer-3d.html`）：
- 16 座山 → 1 个 InstancedMesh（scale 出随机大小/朝向）
- 44 根立柱 → 1 个 InstancedMesh（每帧只更新 44 个平移矩阵）
- 26 棵树（树干 + 树冠）→ 2 个 InstancedMesh
- 自适应分辨率：`fpsEma < 48` 且冷却 1.5s 时把 pixelRatio 降 0.15（下限 0.8），`fpsEma > 58` 时回升，上限还是手机 1.5 / 桌面 2
- 这批实例都设了 `frustumCulled = false`（实例矩阵是每帧改的，包围球不准，会被误剔除）

实测（同一套无头测量，390×844 DPR2）：
| 阶段 | draw calls/帧 |
|---|---|
| 原始 | ~488 |
| 第一批（AA/阴影/材质） | ~265 |
| 第二批（实例化 + 自适应） | ~181 |

`neon-racer-3d.html` 实测 122 calls/帧，暂时够用（它没有阴影，主要靠 CanvasTexture），26 栋楼还是独立 Mesh，没动。

没做：交通车（6 辆 × 十几个子 Mesh）还是独立 draw call，估计占 100 左右，是下一个大头。

## 八、移动端性能第三批：交通车合并（2026-12-28）

交通车原来是 6 辆 × 24 个子 Mesh = 144 次 draw call，是最后的大头。做法：

- 用 `buildCar(0xffffff, false)` 造一辆模板车，按材质把部件归成 8 桶
  （paint / glass / dark / tire / rim / disc / head / tail）
- 每桶先 `toNonIndexed()` 再 `BufferGeometryUtils.mergeBufferGeometries()` 合成一份几何
- 每桶一个 `InstancedMesh`，实例数 = 6
- **漆色用 `instanceColor` 区分**：`setColorAt(i, 颜色)`，6 辆车仍是 6 种颜色
- 位置每帧走 `writeTrafficInstances()` 写 6 个平移矩阵（`frustumCulled=false`）
- 交通车状态从 Group 改成 `{x, z, speed}` 纯对象（碰撞判断、重置逻辑跟着改）

实测：181 → **24.4 draw calls/帧**（instances 143.5/帧）。截图核对：路面/护栏/树/山/立柱/主车/交通车都在，
前车颜色确实不同。原话结论：**InstancedMesh 不要求外观一样，只要几何一样；颜色可 per-instance，材质类型不行。**

注意点：`mergeBufferGeometries` 要求所有几何的索引状态与属性集合一致（ExtrudeGeometry 非索引、Box/Cylinder 索引），
所以统一 `toNonIndexed()` 后再合；合不上会返回 null 并打 warn。

## 九、三种景色主题 + 昼夜循环 + 雨雪天气（2026-12-28，road-racer-3d）

用户反馈「氮气没光晕 / 长按油门弹复制菜单 / 昼夜和日晒雨淋没了」。前两项当场修，第三项查了全部 8 次提交：
仓库从未有过昼夜/天气/多景色的实现（`docs/next-steps.md` 里只是一条未做规划），于是按这条待办补做。

**氮气光晕**：尾焰加 `THREE.PointLight(0x66ccff, 0..3.1, 9, 2)`，挂在 flames 组里（随车尾走），
每帧 `intensity = boosting ? 2.2 + Math.random()*0.9 : 0`。材质是 MeshStandardMaterial，所以车尾有蓝光反射。

**长按文本菜单**：`html,body{user-select:none;-webkit-touch-callout:none;-webkit-tap-highlight-color:transparent}` +
`button,canvas{touch-action:manipulation}`，`input{-webkit-user-select:text;user-select:text}` 保留输入框可选。
三份 HTML（road / neon / pixel）都加了。

**主题表 THEMES**：dusk（黄昏，默认）/ night（夜路）/ snow（雪地），每项一套参数：
`sky[6]` 渐变 6 色 + `glowCore/glowMid/glowR` 太阳/月亮 + `fog` + `sun/sunI/sunOff` + `hemiSky/hemiGround/hemiI` +
`ground/shoulder/hill/leaf/trunk/road/rail/pole/road` 材质颜色 + `weather` + `exposure`。

- `makeEnvTexture(theme)` 改成吃主题，换主题时重建 CanvasTexture（equirect）、`pmremGen.fromEquirectangular`
  重算 environment（旧的 dispose）。
- buildWorld 里把 road/肩/地/山/护栏/立柱/树干/树冠 8 个材质存成全局引用（原来是局部变量），applyTheme 直接改色。
- 太阳位置原来写死 `state.x - 26, 22, -46`，改成 `state.x + theme.sunOff[0], ...`。
- 换主题不改几何，所以 draw call 不涨。

**自动切换（用户纠正后的最终版）**：第一版做成手动三个按钮，用户说「天气昼夜都是根据赛道变化，不是自己点击选择」→
删掉按钮，改为**按里程自动换**：`CONFIG.themeSpan = 700` 米，`update()` 里
`Math.floor(state.dist / CONFIG.themeSpan) % THEME_ORDER.length` 得到主题，变了就 `applyTheme`；
`THEME_ORDER = ['dusk','night','snow']`（黄昏→夜路→雪地循环），天气跟主题绑定（黄昏=无、夜路=雨、雪地=雪）。
右上角只留一个只读标签 `#envInfo`（「夜路 · 雨」）。

**过渡**：切主题不是硬切——`themeFade = {from, to, k}`，`themeValues()` 把 14 个颜色/数值打成一个对象，
`applyThemeValues()` 统一写回，`updateThemeFade(dt)` 按 2.5 秒线性插值（数值 lerp、THREE.Color.lerp）。
天空贴图在切换瞬间重建（CanvasTexture → PMREM），雾/光/材质色走插值。

**天气**：`THREE.Points` 单点云 900（雨）/700（雪）；雨斜着快落、雪慢落带 sin 横漂；
掉到 y<0.5 就回收重置位置。**只有可见时才计 draw call（+1）**。

验证（headless swiftshader 390×844，按住油门直跑）：0 m 黄昏 → **705 m 夜路·雨** → **1412 m 雪地·雪**，console 无报错；
三主题截图平均亮度 156 / 106 / 142（夜路那张拍在过渡中，所以没到最暗）。

## 十、声音：Web Audio 纯代码合成（2026-12-28，road-racer-3d）

用户问「是不是没了音响」→ 查全部 9 次提交，`AudioContext` / `new Audio` 一次都没有，从来没做过（next-steps「五、声音」两条一直没勾）。于是补上。

- **引擎**：`sawtooth`（f=46+r*150）+ `square`（f×0.5）→ `lowpass`（340+r*1500）→ gain（0.035+r*0.085）。
  r = v/vMax，氮气超速可到 1.4。
- **刹车胎噪**：循环白噪声 → bandpass 1700 → gain，仅 `actions.brake && v>8` 时 0.09+r*0.11。
- **氮气喷流**：循环白噪声 → highpass 1100 → gain，`nitroT>0` 时 0.16。
- **碰撞**：低通轰（620Hz 噪声 0.7s 衰减）+ 120→42Hz 正弦 0.5s，在 `gameOver()` 里触发。
- 音频在点「上路」时才 `new AudioContext()` + `resume()`（浏览器要求用户手势）；右上角「声音 开/关」按钮切 master gain（存 localStorage `roadrace.sound`）。
- 噪声缓冲只建一次（2s），两条 loop 源复用。

验证（headless，hook `createGain` 读 gain 值）：启动后 gains `[0.9, 0.042, 0, 0]`；跑起来 → engine 0.072；
按 n → nitroG 0.096；刹车 → skidG 0.108。ctx.state='running'，无 console 报错；静音按钮 开/关 正常。
（headless 无音频设备，AnalyserNode 读 RMS 恒 0，不代表没声音——以 gain 值为准。）

## 十一、状态栏重叠修复 + 掠过车音效 + 雨声风声 + 车头灯（2026-12-28，road-racer-3d）

**HUD 重叠**：`#envInfo` / `#btnMute` 原来是 `position:fixed; top:62/92px`，压在 DIST 卡上（截图可见）。
改成 `.hud{flex-wrap:wrap}` + 内部 `.hudline{flex-basis:100%;justify-content:flex-end}` 作为第二行，
卡片 bottom=68、第二行 y=76~102，实测不重叠；`.hudline` 不拦触摸，只有按钮 `pointer-events:auto`。

**掠过车「嗖」**：交通车 `car.lastZ` 记录上一帧 z，`lastZ<0 && z>=0 && |dx|<6.5` 触发 `passWhoosh(dx)`：
白噪 → bandpass 1600→320Hz（0.45s 扫频，模拟多普勒）→ 包络 0.1s 起、0.55s 落，音量 0.24/(1+|dx|*0.85)。
（相对 z 从负变正 = 从身边超过。）

**雨声/风声**：都在 `initAudio` 里建、循环白噪 → 滤波 → gain。
雨 `highpass 1100`，`weatherKey==='rain'` 时 0.055；风 `lowpass 400 Q0.7` + 0.16Hz LFO(±0.012)，
一直 0.016，雪地 0.05。增益在 `updateAudio` 里按 dt 平滑追。

**车头灯（记录）**：`buildCar(paint, isPlayer)` 里本来就有 `SpotLight(0xfff0d0, 2.2, 70, 0.42, 0.5, 1.2)`，
但**只有 isPlayer 为 true 的分支有**；而 `buildCar(..., true)` 只在 GLB 加载失败时当兜底车用，
正常路径是 `loadPlayerCar()` 的 GLB 模型（没有灯）→ 所以「晚上车头灯不亮」。
补法：`buildHeadlights()` 建独立 `headGroup`（SpotLight + target + 两盏发光灯罩球），
`update()` 里跟 `carGroup` 同样的位置/朝向（`Math.PI - heading*0.9`）；
主题加 `beamI`：黄昏 0.6 / 夜路 2.8 / 雪地 1.4，`themeValues`/`applyThemeValues` 里插值（跟着昼夜渐变）。

实测：初始主题强制夜路截图，beamI 2.8 vs 0 的灰度差最大 204、0.3~0.45 屏高处均值差 17.6（光斑可见）；
夜路雨声 gain 0.041（爬向 0.055）、风声 0.016；一趟 700m 内 whoosh 调了 5 次（__gains 7→12）；无报错。

## 十二、时段 × 天气 拆成两个独立维度（2026-12-29，road-racer-3d）

用户说「下雨天不一定是夜晚，可以昼夜交替加天气变成多种场景变化，风景可以根据开源项目来设计」。

**参考的开源项目**（都读过 README/源码结构）：
- `LakshmanChelliah/EndlessChase` —— 明确写 "time of day (dawn·midday·golden hour·dusk·night) × weather (clear·overcast·rain·thunderstorm·fog·snow) 的矩阵，
  sky / sun shadows / fog / particles 全部跟着走"。**主要借鉴：矩阵式组合，而不是「一个主题=一套天气」。**
- `@overworld-engine/environment` —— timeOfDay(0~1) 的阶段（dawn/day/dusk/night）+ 独立天气轮换，`getDaylightFactor` 做平滑插值。
- `StarKnightt/nightdrive` —— 用 keyframe 表（golden hour→sunset→dusk→night→dawn→sunrise，每行 sun/hemi/fog/exp/star…）做昼夜插值，星空是随机点。
- `thepc101/CLoSE-LLM-Cars` —— 地域/生物群系驱动天气（雨雪雾），跨场景的「世界」由区域参数决定。

**这版怎么改的**：
- 原来 `THEMES` 把「黄昏/夜路/雪地」当 3 个平级主题（夜路绑死 rain、雪地绑死 snow）→ 拆成
  `TODS`（4 个时段配色板：dawn 黎明 / day 白天 / dusk 黄昏 / night 夜晚，sky 改成数字色）+
  `buildLook(tod, weather)` 天气滤镜：rain 把天空往灰蓝 0x4d5560 混 55%、sunI×0.45、ground 压暗、glowR 缩到 1/4；
  snow 把 ground/shoulder/hill/leaf 往白调、fog 往白、sky 灰化 45%、sunI×0.85。
- `SCHEDULE` 表（8 组，每 `CONFIG.themeSpan = 500` 米换一组，循环）：
  黄昏·晴 → 夜晚·雨 → 黎明·晴 → 白天·晴 → 白天·雨 → 黄昏·雨 → 夜晚·晴 → 白天·雪
  → 同一天气出现在多个时段（雨在夜/白天/黄昏都会遇到）。
- `applyScene(tod, w)` 取代 `applyTheme`：天空贴图立即换（CanvasTexture→PMREM），
  光照/材质色 `themeFade` 2.5 秒插值；`updateEnvInfo` 显示「白天 · 雨」。
- 顺手加了夜晚星空：`buildLook` 给 `stars`（night 1 / dawn 0.25），makeEnvTexture 夜空随机撒 150 颗白点到 canvas。
- makeEnvTexture 的 sky 由 hex 字符串改成数字色 + `hexCss()`，否则没法混色。

验证（headless swiftshader 390×844，按住油门直跑）：0 m 黄昏·晴 → 507 m 夜晚·雨 → 1006 m 黎明·晴 → 1505 m 白天·晴，
console 无报错；截图亮度随之变化（夜雨 142 过渡中、白天 169）。

## 十三、风景细节：远山两层 + 路边石头草丛 + 雨天湿路（2026-12-29，road-racer-3d）

延续「风景参考开源 low-poly 场景」的方向，补了三处最省钱的路边层次：

- **远山第二层** `hillFarInst`：Cones×14，半径 70~150、高 40~95、z −520~−740（原来那层 z −330~−480）。
  单独材质 `matHillFar`，颜色 = 当前 `hill` 颜色与 `fog` 各混 50% → 被雾吃掉一半，远近有层次。
- **路边石头** `rockInst`：`DodecahedronGeometry(1,0)` ×22，半径 0.35~0.9，x 在路肩外 2.4~12.4m，z 每 9m 一个；
  **草丛** `grassInst`：`ConeGeometry(0.24,0.6,4)` ×70，x 1.7~14.7m，z 每 2.7m 一个。
  两者直接复用 `matHill` / `matLeaf` 材质 → 自动跟着时段/天气变色，不额外写颜色逻辑。
  每帧像树一样 `z += v*dt`，过 z>20 回收（石头 −200，草丛 −190），`writeRockGrass()` 写实例矩阵。
- **雨天湿路**：`buildLook` 加 `wet`（rain=1），经 `themeValues` 进插值；`applyThemeValues` 里
  `matRoad.roughness = 0.88 − 0.33*wet`、`metalness = 0.02 + 0.22*wet` → 下雨路面更亮更反光，渐变换天气时也跟着渐。

成本：+3 次 draw call。实测 `/tmp/perf4.py`：**24.4 → 29.7 calls/帧**（含车头灯 2 个灯罩面片），instances 232.6/帧，仍远低于 100。
无头按住油门 12s：黄昏·晴，dist 28，console 无报错。

## 十四、氮气手感：更强加速 + 背推感 + 速度线 + 多指修复（2026-12-29，road-racer-3d）

用户反馈：「液氮喷射好像没怎么加速，背推感没有，画面也没速度线，长按油门和液氮好像不能同时进行」。

**1）多指同时按（根因）**
`hold()` 原来在 `pointerup / pointerleave / pointercancel` 都调用 `off()`。多指操作时第二根手指按下会让前一根手指的按钮收到事件（或 pointerleave），
把 `actions.gas` 清成 false → 只剩氮气、没油门 → 失去加速。改成 **按 pointerId 记账**：
`ids[pointerId]=1` 才按下，`pointerup/cancel/lostpointercapture` 对得上 id 才删，没有活跃 id 才 off；
不再用 pointerleave，并 `setPointerCapture` + 拦 contextmenu。
CDP 触摸实测：按住油门 16s（124 km/h）→ 第二指按氮气 → 能量 58%→31%、速度继续 124→147→209，气（gas）没被清掉。

**2）加速更猛**
`nitroT 2.0 → 2.2`；`vTop = vMax*1.42`（78→110.8 m/s ≈ 399 km/h）；有油门时加速度 ×2.1；
**氮气时不踩油门也推**（`else if (boosting) v += accel*0.9*dt`）；
`startNitro()` 一按立即 `v = min(vTop, v + 4.5)` 给一档「起爆」速度。

**3）背推感（相机）**
新增全局 `boostAmt`（0..1，`loop()` 里按 nitroT 指数平滑）。`render()`：
相机 z = camDist + boostAmt*1.15（往后坐）；y/lookX 加随机抖动；lookZ 再往前推 -7；FOV 额外 +11°。
于是氮气一按、视野变宽 + 相机后撤 + 轻微抖 = 推背感。

**4）速度线**
新增全屏 `<canvas id="fx">`（fixed、pointer-events:none、z-index 4），26 条从画面中心向外放射的短白线，
每条有角度 + 相位，相位随 dt 前进、越界随机换角度；透明度/长度跟 `boostAmt`；`amt<=0.02` 时清空一次。
无头实测：氮气中 fx 非透明像素 1452→1912，平时 0。

---

## 十五、星空改成 3D 星场（跟着车转）+ 地貌轴（森林/沙漠/草原/山区）（2026-12-29，road-racer-3d）

用户：晚上星星不跟着车变化；场景可以从森林→沙漠→草原→山区去更新。

**参考（开源）**
- three.js 官方 `three/addons/objects/Sky.js`（Preetham 大气散射天穹，含 nightsky 项）—— 说明业界「天」要由 shader 跟着 sunPosition 变化而不是贴图，
  我们这版没上 shader，只把「星星」挪出贴图。
- `StarKnightt/nightdrive`：`THREE.Points` 星 + 月亮 + 时间轴 keyframe。
- `kdinosaur/astrophotographer`：SphereGeometry/Points + 鼠标视差（整个 universe group 跟着转）。
- Shane Brumback 的 three.js star field 教程：Points 一 draw call 画几千颗星 + per-star twinkle。
- 之前用过的 `LakshmanChelliah/EndlessChase`（time × weather 矩阵）继续沿用。

**1）星空 3D 化**
原来星星是画在 equirect CanvasTexture（scene.background）上的——它属于「背景贴图」，除相机朝向几乎不动 → 车怎么开星星都是死的。
改成 `buildStars()`：420 颗 `THREE.Points` 撒在 R=380 的半球上（`y = 0.05 + pow(rand,0.7)*0.9` 偏地面），
顶点色 0.45~1 的亮度差，`sizeAttenuation:false`（像素大小固定 2.1），`fog:false`、`depthWrite:false`、renderOrder -1。
`update()`：`starField.rotation.y = state.heading * 1.6`（打方向时星空跟着转）、`starField.position.x = state.x * 0.6`（横向视差）。
透明度进 look：`themeValues.stars`（night 1 / dawn 0.25）→ `starField.material.opacity = v.stars * 0.95`，跟着 2.5s 渐变。
并把 canvas 里烘焙的 150 颗星星删了（避免双重）。

**2）地貌第三条轴**
原来「场景」= 时段 × 天气（schedule 8 组 × 500m）。现在加第三个轴：
`BIOMES = ['forest','desert','grass','mountain']`，`CONFIG.biomeSpan = 1000` 米换一种。
`buildLook(tod, weather, biome)`：在天气滤镜**之前**调色（这样下雪/下雨还会照常覆盖）——
desert 地面/山往沙色 0xd8b87a 混 85%、树叶偏黄绿；grass 地面偏鲜绿 0x6f9a4a；
mountain 地面/山偏岩灰 0x6f757a、树深绿。`applyBiomeProps()` 控制植被密度：
沙漠藏掉树干/树冠/草丛（只剩石头），草原 `treeEvery = 3`（`writeTreeInstances` 里把 i%3 的实例矩阵设成 0 缩放），森林/山区满树。
4×8=32 组组合，8000 米一轮（森林 0-1km 黄昏晴→夜雨，沙漠 1-2km 黎明晴→白天晴，草原 2-3km 白天雨→黄昏雨，山区 3-4km 夜晚晴→白天雪）。
HUD 标签变成「森林 · 黄昏 · 晴」。

**验证**：把 themeSpan/biomeSpan 临时改成 30/60 跑（test 副本）→ 标签按 森林→沙漠→草原→山区 循环、每条 8 组时段天气循环，console 无报错；
夜场星场 opacity 0.95、打方向时 rotation.y −1.12、横向 position.x −0.10（跟着车走）。

## 十六、真机反馈修正：双指/氮气减速/地貌植被（2026-12-29，road-racer-3d）

用「桥」（Agent-VScreen 副屏 + com.android.browser）在真机上玩了一遍：打开 URL → 上路 → press 油门 4s → tap 氮气。
看到：120 km/h（4s/217m）→ 氮气后 150 km/h（420m）→ 氮气结束几秒后 131（松油门自然减速）→ 再踩油门 31（已从 131 掉下来后起步）。
也看到了地貌切换：**沙漠 · 黎明 · 晴**（跑过 1000m 时切）。

**1）真机双指仍无效 → touch-action**
上一版把按钮设成 `touch-action:manipulation`（= 允许 pinch-zoom）。Chrome Android 上第二根手指按下时会被当成捏合手势 →
发 `pointercancel`，第一根的 `actions.gas` 被清掉 → 「按着油门点氮气没反应」。
CDP 的 `Input.dispatchTouchEvent` 不走手势识别器，所以之前测试通过了、真机却失败。
改成 `.pad, .pad button { touch-action:none }`，同时 `html,body{touch-action:none}`。vscreen 没有多指接口，这项只能真手复测。

**2）氮气结束速度硬砍**
`state.v = clamp(state.v, 0, vTop)`，氮气一结束 vTop 从 1.42× 掉回 1× → 399 km/h 瞬间变 281 km/h（用户说的「三百多降到 200 多」）。
改为：boosting 时仍 Math.min；不 boosting 且 v > vMax 时
`v = max(vMax, v - (v-vMax)*min(1,2.5dt) - 6dt)` → 从 300 每帧慢慢掉，实测 300→295→291→288→286→284（约 2 秒落回 284）。

**3）地貌植被按用户要求**
- 森林：42 棵树（26→42），有草
- 沙漠：没有树没有草，只有石头（+ 沙色地面）
- 草原：没有树，只有草（草丛 70→110，范围 300m）
- 山区：没有树没有草，只有山和石头
`applyBiomeProps` 改成 4 个布尔：hasTrees = forest；hasGrass = grass|forest；hasRocks = desert|mountain。

## 十七、双人口令联机 + 选车下拉（2026-12-29，road-racer-3d）

**参考**：mohali11/coil（单文件 + 4 位口令，PeerJS 公共信令，无服务器）、
arifulislamat/p2p-maze-shooter（host 权威 / guest 只发输入）、
dduerinckx/sleep-token-3d-chess（口令 = peer id 前缀）、
TheRealMarcusChiu/birdseye-arena（房间码冲突重试、输入限流）。
结论：单文件里能放的最小联机层就是 PeerJS 1.5.4（CDN 全局 `Peer`，不用 npm）。

**实现**（约 180 行，全部在文件内）：
- 口令归一化成大写字母数字，3~8 位。host 用固定 peer id `amoo-racer-<CODE>` 占位，
  guest 用随机 id `peer.connect('amoo-racer-<CODE>')` → 一个口令就是一个房间。
- 公共信令 0.peerjs.com，STUN 用 google 的；无 TURN，遇对称 NAT 会失败（已给错误文案）。
- 双方连上后各自倒计时 3-2-1-GO（本地计时，无同步时钟），然后 reset() 开局。
- 同步协议只有 3 条：`{t:'s',d}`（每 100ms 报里程）、`{t:'fin',d,r}`（到达/撞车/超时）。
  不传位置（这条赛道是直线，比的就是里程），所以没有插值/预测。
- 终点 `CONFIG.finishDist = 8000`（themeSpan 500 × 8 组 = 4000m 一轮 → 两遍），
  限时 `CONFIG.raceTime = 150` 秒；先到 8000m 或时间到里程多者胜。
- 撞车：自己撞了发 `r:'crash'`，对方收到后提示「对手撞车了，你跑完就是胜利」继续跑。
  撞车方判负。
- HUD 第二行加一个 `#mpInfo`：`双人 · 你 x/8000m · 对手 y m · 剩 Ns`。

**选车下拉**：`CARS` 数组 7 项 → 默认肌肉蓝（CDN）+ `../assets/cars/*.glb`（仓库里的 5 个，
police/fire_red/icecream_pink/monster_orange + agata）+ hypercar。
- `loadPlayerCar(url, useDraco)`：换车前 `scene.remove(carGroup)`、清 wheels。
- 各车模尺寸差异大（monster 2.74 宽 2.71 高，police 1.95×1.57，agata 33 mesh 且**没有 wheel_ 节点**）
  → 统一用 `4.4 / size.z` 归一化车长，再按 box 居中 + 贴地；轮子按名字包含 `wheel_fl` 等查（大小写不敏感），
  查不到就空数组（不报错）。
- **hypercar.glb 是 Draco 压缩的**，裸 GLTFLoader 会报 `No DRACOLoader instance provided`
  → 按需 `setDRACOLoader(new DRACOLoader())`，decoder 路径 `three@0.149.0/examples/jsm/libs/draco/`
  （draco_wasm_wrapper.js + draco_decoder.wasm 都在，200）。
- 选中的车存 localStorage `roadrace.car`。

**验证（本地 http.server + 无头 Chromium）**
- 两个页面：A 创建 TEST77 → B 输入 TEST77 加入 → 双方 countBox 显示 3 → 4s 后 overlay 隐藏、
  mpInfo 出现「双人 · 你 0/8000m · 对手 0m · 剩 150s」，各自跑动后双方里程互相刷新（1m/2m），
  无 console error（只有 favicon 404）。
- 选车切换 hypercar/fire_red/agata 均成功 load（服务端日志有请求），无 pageerror。

## 十八、联机时在自己画面里显示对手的车（2026-12-29，road-racer-3d）

参考：`Mohdamju/car-tag`（PeerJS online，对手车 100ms 插值绘制）、`Nariii-DONN/CAR-GO-Multiplayer`（host 快照带 x/z）、
`yahiathiernom-star/neon-circuit`（ghost cars：各端 10Hz 报 lane/distance/speed，在镜像位置画幽灵车）、
`dxy/…iron-clash`（同 peerjs 房间）。
做法（最小改动，不加新通道）：
- 握手时多发一条 `{t:'hi', car: carIdx}` → 对方 `loadOpponentCar(idx)` 按 `CARS[idx]` 加载同一款车模
  （沿用 4.4m 归一化 / 居中贴地 / Draco 逻辑，失败回退 `buildCar(0x22c55e)` 绿色简易车）。
- `s` 报文加 `x`（横向坐标，两位小数），收端记 `mp.oppX`。
- `update()` 末尾按 `odz = state.dist - mp.oppDist` 把对手车放到世界 z（前进方向是 −z，正值=在我后方），
  只在 `-180 < odz < 2.5` 时可见（太远雾里看不见、太近会在镜头后面穿帮）。
- HUD 双人行从「对手 xxx m」改成领先/落后距离：「双人 · 你 1/8000m · 你领先 1m · 剩 150s」。
- 对手车是真实车模（不是半透明幽灵），车头朝向固定；没做车轮转动/碰撞（撞对手车不判定，仍只撞交通车）。

验证（本地双页面 + 无头 Chromium，临时暴露 window.__opp 后已删）：
A 创建 OPP88、B 加入 → 双方 `oppCar.visible=true`，`z` 一个 +0.76（在后方）、一个 −0.24（在前方）；
A 改选「烈焰红」(idx 1) 再开局 → B 这边 `oppCarIdx = 1`，说明车模按对方选的车同步；无 pageerror。

## 十九、对手车残影/跳动：快照缓冲 + 120ms 延迟插值（2026-12-30，road-racer-3d）

用户：「看前面领先的车有残影」。原因：对手位置来自 10Hz 的 `s` 报文（每 0.1s 一个 d）——
两次报文之间对方车停在原地、下一条报文一到就跳 7.8m（78m/s × 0.1s），所以看上去像拖影/残影。

**解法（开源标准做法）**：
- `Mohdamju/car-tag`："other cars are drawn 100 ms in the past and interpolated between updates"
- `Nariii-DONN/CAR-GO-Multiplayer`："smooth 60fps entity interpolation of binary network snapshots"
- benryandev 的 three.js 多人地图：150ms interpolation on the client

实现：`oppBuf` 存每条 `{t(performance.now/1000), d, x}`（最多 60 条、清 1.5s 前的）；
`sampleOpp()` 取 `now - OPP_DELAY(0.12s)` 时刻，落在两条之间就线性插值 d 和 x；
`update()` 里渲染用 `sp.d/sp.x` 算 `odz = state.dist - sp.d`（不再直接用最新报文）。
保留 `mp.oppDist` 原始最新值给 HUD/胜负判断用；mpCleanup/mpBeginRace 清缓冲。

数值验证（合成 10Hz 快照 7.8m/条）：16ms 步进的取样为 28.08→29.33→30.58… 每步恒定 1.25m（=78m/s），
不再出现「停 0.1s 再跳 7.8m」。

## 二十、手机自带浏览器没有 WebRTC → 联机改走 MQTT 中继（2026-12-30，road-racer-3d）

用户截图：输入口令 321 点加入，提示「联机出错：browser-incompatible」。
查 PeerJS 1.5.4 源码：`!supports.audioVideo && !supports.data` 时才报 browser-incompatible，
而 `supports()` 里 `if (!t.webRTC) return t;`、`isWebRTCSupported = typeof RTCPeerConnection !== 'undefined'`。
→ 结论：那台手机的自带浏览器（com.android.browser）**没有 RTCPeerConnection**，用不了 WebRTC。
手机上也只有这一个浏览器（vscreen apps 只看到 浏览器）。

**做法**：联机统一改走公共 MQTT（WebSocket）中继，不再用 PeerJS：
- CDN 加 `mqtt@5.10.1/dist/mqtt.min.js`；删掉 peerjs script（代码里不再有 new Peer）。
- `mpMqttStart(code, role)`：`mqtt.connect('wss://broker.emqx.io:8084/mqtt', {clientId: 随机 cid, keepalive: 30})`，
  topic = `amoo-racer/<CODE>`，同一口令 = 同一 topic = 同一房间；payload `{c: cid, m: 报文}`，自己的 c 直接忽略。
- 握手：订阅成功后每 700ms 发一条 `{t:'ping',car}` 直到「收到对方任意一条消息」→ 记 connected、清定时器、
  发 `{t:'hi',car}`、倒数 3-2-1-GO。已 connected 的一方收到 ping 也回一条 `hi`（否则后进来的人永远收不到消息，会卡住）。
- `mp.conn` 变成一个 shim `{open:true, send(obj){cli.publish(...)}}`，原来的 mpSend/mpOnData 一行没改。
- mpCleanup 里 `mqttClient.end(true)`。

**验证**（本地双页面 + 无头）：把 window.RTCPeerConnection 删掉（模拟手机浏览器）→ 双方走「中继」，
都能倒计时开局、HUD 里程互刷；不删（有 WebRTC 的 Chrome）同样能连（现在大家都用中继）。

## 二十一、选车后自己还是默认肌肉蓝（2026-12-30，road-racer-3d）

现象：A 选超跑、B 选警车，双方看到的「对手车」都对，但各自自己开的都是默认肌肉蓝。
根因（两个）：
1. `init()` 里 `buildWorld()` 调 `loadPlayerCar(CARS[carIdx].url)` 在先，`carIdx = load('roadrace.car')` 读存档在后
   → 刷新页面时先按 0 号肌肉蓝加载，之后只改了 `<select>` 的显示值，没重新加载车 → 自己的车回退成默认。
   （对手车走 `hi` 报文的 carIdx，所以对方的视角一直是对的。）
2. `loadPlayerCar` 没有请求令牌：先发的请求（CDN 肌肉蓝）晚回来会把后选的车型覆盖掉。

修：
- 把 `carIdx = parseInt(load('roadrace.car',0),10)` 挪到 `initThree()/buildWorld()` 之前（下拉框那处重复读取删掉，只留下 `carSelect.value = carIdx`）。
- `loadPlayerCar` 加 `playerCarToken`：每次调用 `++token`，回调里 `if (token !== playerCarToken) return;`（error 回调也一样）。

验证（无头，临时暴露 __carinfo 后已删）：默认 5 mesh（muscle_body/wheel_*）→ 选 5 号后 34 mesh（Hypercar_*）→
reload 后仍是 34 mesh、select 值 5。修好了。

## 二十二、对手车没有影子（2026-12-30，road-racer-3d）

`loadOpponentCar()` 的 traverse 里只换了材质，没开 `castShadow / receiveShadow`（玩家车 `loadPlayerCar` 里是有的），
所以对手车光秃秃没影子。补上 `o.castShadow = true; o.receiveShadow = true;`
（回退的 `buildCar(0x22c55e)` 本来就带 shadow，没动）。

验证：双页面联机后两边 `oppCar` 都 5 个 mesh、5 个 castShadow=true、visible=true。

## 二十三、氮气不再自动回充：要「左右左右」漂移才攒（2026-12-30，road-racer-3d）

用户：氮气一直按就无限有，需要像马里奥赛车那样左右左右漂移才涨氮气条，不摆就不涨。
- 删掉 `state.nitro = Math.min(1, state.nitro + dt * 0.16)` 自动回充（这是无限氮气的根源）。
- 新增摆动检测（`update()` 内）：取当前方向输入 `sdir = (right?1:0)-(left?1:0)`，
  记录 `state.driftDir` 和每次变向时间 `state.lastFlipT`；**方向反向 && 0.9s 内 && 车速 > 18 m/s** → `nitro += 0.06`，
  并置 `state.driftCharge = 1`（视觉/声音用，按 dt×0.9 衰减）。始终同一方向或不打方向 → 不涨。
- 手感反馈：`#nitroBar` 加 `.charging` 类（金黄描边+外发光）在蓄力时亮一下；胎噪声 `skid` 在 driftCharge > 0.3 时也响。
- 提示文案改成「氮气要『左右左右』来回打方向漂移才攒，攒够 30% 按 Shift /「氮气」」。
- 每摆一次 0.06，攒到 0.3 可放需要 5 次反向（约 1.2 秒左右的来回摆）。

验证（无头）：按住油门 16s → 氮气 0%（122 km/h）；左右左右摆 8 遍 → 54%，条子带 charging；只按住左 1.5s → 仍 54%（不涨）。

### 二十三续：漂移手感 + 摆动判定修复（2026-12-30）

- **判定 bug**：上一版在 `sdir === 0`（松手）时把 `driftDir` 清零 → 手机上「按一下、松手、再按另一边」时中间那一帧是 0，
  方向永远记不住，摆动判定直接废掉（无头没测出来，因为帧慢，中间帧没被采样）。
  改成：松手不清零，只有 `nowSec - lastFlipT > 1.5s` 才忘掉上一个方向。
- 漂移视觉：`driftCharge > 0.1` 时车身多侧偏 0.30rad（`carGroup.rotation.y` 多加 `driftDir*0.3`），HUD 出一行
  「漂移蓄力 N%」（`#driftInfo`，蓄力衰减后自动隐藏）。
- 实测：油门 16s → 0%，124 km/h；左右 8 组 → 84%；之后继续按左 1.5s → 只再 +6%（一次合法反向），不连续涨。

## 二十四、尾焰不跟车尾（漂移歪头没跟上）（2027-01-03，road-racer-3d）

用户：氮气尾焰没跟随车尾，车怎么摆左右它都是一个方向。
查：`carGroup.rotation.y = Math.PI - state.heading*0.9 - driftYaw`（漂移时多 0.30 rad 歪头），
但 `flames.rotation.y = -state.heading * 0.9` 只有 heading 这一项，而且 `headGroup`（车头灯）也是。
→ 摆方向攒氮气时车头在左右歪，尾焰/车灯却不动，看着就是「尾焰不跟车尾」。

修：`update()` 里抽一个 `carYaw = -state.heading*0.9 - driftYaw`（`driftYaw = driftCharge>0.1 ? driftDir*0.30 : 0`），
`carGroup.rotation.y = Math.PI + carYaw`、`headGroup.rotation.y = Math.PI + carYaw`、`flames.rotation.y = carYaw` 三处共用。

验证（临时暴露 __yaw，已删）：氮气中读 car/flames/head 三个偏航 = -0.418 完全一致；
反向摆一次后三者同步变 0.451。
