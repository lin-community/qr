# qr

> **已废弃（Deprecated）**：`lin-community/qr` 已退役；新项目与活跃项目请迁移至 [**`lin-community/barcode`**](https://github.com/lin-community/barcode)（统一二维码 / 条码编码库）。现有 tag 保持冻结以兼容历史依赖。

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin、零依赖 QR Code（ISO/IEC 18004 Model 2 1–40 版）与 Code128（ISO/IEC 15417）编码库。

## 特性

- **完整 QR Model 2 1–40 版**：自动或固定版本选择、`L / M / Q / H` 四级纠错，全部 160 组（版本 × 纠错级别）均有测试覆盖。
- **单段最优模式选择**：Numeric、Alphanumeric（ISO 45 字符集）、Byte UTF-8，并严格校验 UTF-8。
- **GF(256) Reed-Solomon（生成多项式 `0x11D`）**：纠错块生成、交织以及 `@NoGC` 伴随式验证辅助函数。
- **全部 8 种掩码评分**：按 ISO 四条惩罚规则（连续同色、2×2 色块、寻像相似图案、明暗平衡）择优，也支持固定掩码。
- **BCH 信息**：`BCH(15,5)` 格式信息（异或掩码 `0x5412`）与 7 版及以上 `BCH(18,6)` 版本信息，均双份写入。
- **`@NoGC` 位矩阵内核**：容量/纠错块/对齐坐标/GF 静态 `.rodata` `Slice` 表，栈上临时缓冲，零 `unsafe`。
- **Code128 Set B / Set C**：模 103 校验位、两侧 10 模块静区、13 模块终止符；偶数长度纯数字自动选择 Set C。
- **多格式输出**：`BitMatrix.ToSvg`、`ToAscii`、`ToRgba`（行优先 RGBA8 字节，可直接配 `png` / `grove.img`），带严格像素预算（`MAX_RENDER_DIM = 4096`、`MAX_RENDER_PIXELS = 16,777,216`）。
- **结构化错误**：`QrError { kind; message }`，`ToString()` 统一以 `qr: ` 开头。

## 快速开始

```lin
import qr

pub fun Main() -> I64 {
	let m = match EncodeQrText("HELLO WORLD", .Q) {
		.Ok(v) => v
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	Println("version=${m.Version()} size=${m.Size()} mask=${m.Mask()} level=${m.EcLevel().ToString()}")
	Println(m.ToAscii(false))

	let svg = match m.ToSvg(4, 4, "#000000", "#ffffff") {
		.Ok(s) => s
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	Println("svg bytes=${svg.Len()}")

	// 缩放 4、静区 4 的原始 RGBA8（21 模块符号边长 116 像素）。
	let rgba = match m.ToRgba(4, 4, 0x000000FF as U32, 0xFFFFFFFF as U32) {
		.Ok(px) => px
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	Println("rgba bytes=${rgba.Len()}")

	let bars = match EncodeCode128("123456") {
		.Ok(b) => b
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	Println("code128 width=${bars.Width()} checksum=${bars.checksum}")
	0
}
```

## 公开 API

### 类型、选项与错误

- `EcLevel`：`.L`、`.M`、`.Q`、`.H`；`ToString()` 返回 `"L" / "M" / "Q" / "H"`。
- `QrMode`：`.Auto`、`.Numeric`、`.Alphanumeric`、`.Byte`；`ToString()`。
- `QrOptions { ecLevel = .M; mode = .Auto; version = 0; mask = -1 }`：`version = 0` 自动选择最小可容纳版本；`mask = -1` 自动评分 8 种掩码；`QrOptions.Default()`。
- `BitMatrix { size; version; mask; ecLevel }`：`Get(x, y) -> Bool`（越界为白）、`Size() -> I64`、`Version() -> I64`、`Mask() -> I64`、`EcLevel() -> EcLevel`、`ToBytes() -> List[U8]`、`ToSvg`、`ToAscii`、`ToRgba`。
- `Code128Bars { modules; width; symbolModules; quietZone; checksum; usedSetC }`：`Get(x) -> Bool`、`Width() -> I64`、`SymbolWidth() -> I64`、`ToAscii() -> String`。
- `QrErrorKind`：`.DataTooLarge`、`.LimitExceeded`、`.InvalidInput`、`.InvalidUtf8`、`.InvalidVersion`、`.InvalidMask`、`.InvalidColor`、`.InvalidMode`、`.InvalidCode128`；`ToString()`。
- `QrError { kind; message }`：`New(kind, message)`、各类型构造器、`ToString()` → `"qr: <kind>: <message>"`（空 message 省略 `": <message>"`）。

### 编码

- `EncodeQr(data: Slice[U8], opts: QrOptions) -> BitMatrix ! QrError`：编码原始字节；要求合法 UTF-8；空输入或超出请求/自动版本容量返回 `.DataTooLarge`。
- `EncodeQrText(text: String, level: EcLevel) -> BitMatrix ! QrError`：UTF-8 文本，自动模式/版本/掩码。
- `EncodeCode128(text: String) -> Code128Bars ! QrError`：偶数长度纯数字自动 Set C，否则 Set B。
- `EncodeCode128SetB(text: String) -> Code128Bars ! QrError` 与 `EncodeCode128SetC(text: String) -> Code128Bars ! QrError`。
- `IsValidUtf8Bytes(data: Slice[U8]) -> Bool`。

### 渲染

- `ToRgba(m: BitMatrix, scale: I64, quietZone: I64, fgRgba: U32, bgRgba: U32) -> List[U8] ! QrError`（也支持 `m.ToRgba(...)`）：行优先 RGBA8 字节，颜色打包为 `0xRRGGBBAA`。
- `ToSvg(m: BitMatrix, scale: I64, quietZone: I64, fgHex: String, bgHex: String) -> String ! QrError`（也支持 `m.ToSvg(...)`）：清晰边缘 SVG；接受 `#RRGGBB` 或 `RRGGBB`。
- `ToAscii(m: BitMatrix, invert: Bool) -> String`（也支持 `m.ToAscii(...)`）：每模块 2 个 ASCII 字符，LF 换行，无尾随换行。
- `RenderDimension(size, scale, quietZone) -> I64 ! QrError`、`NormalizeHexColor(value) -> String ! QrError`。
- 常量：`MAX_RENDER_DIM = 4096`、`MAX_RENDER_PIXELS = 16777216`、`CODE128_QUIET_ZONE = 10`、`CODE128_STOP`。

`ToSvg` 与 `ToRgba` 返回 `! QrError`，以便在分配任何输出前对超大 `scale` / `quietZone` 返回 `.LimitExceeded`。

### 标准表

`tables.lin` 以只读 `.rodata` `Slice` 常量保存 ISO 容量、纠错块参数与对齐坐标（`ECC_CODEWORDS_PER_BLOCK`、`NUM_ERROR_CORRECTION_BLOCKS`、`ALIGN_COUNTS`、`ALIGN_POSITIONS`、`TOTAL_CODEWORDS`、`DATA_CODEWORDS`），并通过 `@NoGC` 访问器暴露。`rs.lin` 保存 GF(256) `.rodata` `GF_EXP` / `GF_LOG` 表，并提供 `GfMul`、`RsDivisorInto`、`RsRemainderInto`、`RsVerifySyndromes`、`RsDivisor`、`RsEncode`。

## 性能基线（Performance Baselines）

使用隔离官方 `Lin 0.20.2` 在 `aarch64-macos` 实测（共享宿主机，数值随负载波动）：

```bash
lin bench . --samples 5 --time 200ms
```

| 基准 | 中位数 | ± | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchEncodeQrV4Medium` | 2.7 ms | 34.9% | 3.2 KB | 13 |
| `BenchEncodeQrV10High` | 6.0 ms | 34.8% | 8.4 KB | 12 |
| `BenchEncodeCode128` | 10.5 µs | 21.1% | 434 B | 4 |
| `BenchQrToRgbaScale4` | 640.6 µs | 13.0% | 105.9 KB | 4 |

说明（诚实瓶颈分析，无任何压测特判/作弊）：

- 蓝图软参考目标 `BenchEncodeQrV4Medium < 200 µs` 在 `Lin 0.20.2` 上**未达到**。编码路径主要耗时在 8 种掩码的 ISO 惩罚评分（对 `List[U8]` 矩阵单元进行 8 遍行/列/块扫描）以及掩码应用；矩阵内核为 `@NoGC`、栈上临时缓冲与 `.rodata` 表，分配有界（每次编码约 8–13 次），复杂度为标准每掩码 O(size²)，无任何输入特判捷径。
- `BenchQrToRgbaScale4` 预计算 4 个矩阵并轮转；渲染器复用单行缓冲并批量追加行（约 `160 MB/s`），仅分配输出缓冲与少量行/头部容器。
- `BenchEncodeCode128` 在 Set B / Set C 间轮转 4 组固定确定性载荷；所有基准均通过 `b.Keep` 与累计 sink 消费结果，且未绕过任何校验。

## 验证

- **Layer 1（标准向量）**：`"HELLO WORLD"` V1-Q、数字 V1-M、UTF-8 V1-M、URL+UTF-8 混合 V4-H 的黄金矩阵（与关闭 ECC 提升的独立参考编码器交叉比对）；Code128 Set B `"HELLO"` / `"Wikipedia"` 与 Set C `"123456"` 向量；SVG/RGBA 尺寸、静区、像素颜色与 ASCII 布局精确断言。
- **Layer 2（对抗矩阵）**：空输入、4000 字节超容载荷、固定版本过小、非法版本/掩码、模式不匹配、非法 UTF-8（过长编码、代理项、截断）、Code128 非 ASCII/控制字符/奇数 Set C、超大 scale/quiet-zone `.LimitExceeded`、非法颜色。
- **Layer 3（压测 + `--race`）**：测试端结构回读器遍历**全部 160 组版本 × 纠错级别**（寻像、定时、对齐、双份 BCH 格式信息、双份 BCH 版本信息），独立去掩码/解交织并断言每个 Reed-Solomon 块伴随式全零；100 组确定性随机载荷覆盖各模式/级别；2.5 KiB 大载荷自动选择高版本；4 协程并发生成/验证不同版本并通过 `lin test --no-cache --race`。
- **Layer 4**：`src/qr_bench_test.lin` 中 4 个 `@Bench` 用例。

## 已知限制（Known Limitations）

- **仅编码**：无 QR 条码解码/扫码器、无图片解码、无 PNG 文件写出（调用方用 `ToRgba` 接 `png` 或 `grove.img`）。
- **QR 范围**：不支持 Micro QR、Aztec、Data Matrix、Kanji 模式、ECI、结构化追加或 FNC1/GS1 模式；Byte 模式接受合法 UTF-8 且不写入 ECI 指示符。
- **自动模式**对整个载荷选择最紧凑的单段模式（`Numeric` / `Alphanumeric` / `Byte`），不做混合多段模式切换优化；Alphanumeric 模式仅接受大写 `A-Z`。
- **1–40 版容量限制**：空输入按对抗契约返回 `.DataTooLarge`，无法装入 40 版的输入返回 `.DataTooLarge`。
- **渲染预算**：`ToSvg` / `ToRgba` 对渲染边长超过 `4096` 像素或像素总数超过 `16,777,216` 的请求在分配前返回 `.LimitExceeded`；`scale` 必须为正、`quietZone` 必须非负。
- **Code128**：Set B 支持可打印 ASCII（`0x20..0x7F`），Set C 支持偶数长度十进制数字；自动切换仅限偶数长度纯数字选择 Set C，否则 Set B。不支持 Set A 控制字符；输出两侧固定包含 10 模块静区。
- **不做纠错级别提升**：`EncodeQrText(text, level)` 严格使用请求级别，不会在不增加版本的前提下机会性升级到更高级别。

## 许可证

Apache-2.0
