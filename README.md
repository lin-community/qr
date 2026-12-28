# qr

> **Deprecated**: `lin-community/qr` is retired. Please migrate new and active projects to [**`lin-community/barcode`**](https://github.com/lin-community/barcode) (unified QR Code / barcode encoder). Existing tags stay frozen for compatibility.

Pure-Lin, zero-dependency QR Code (ISO/IEC 18004 Model 2 Version 1–40) and Code128 (ISO/IEC 15417) encoder for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Full QR Model 2 Version 1–40**: automatic or fixed version selection, all four error correction levels `L / M / Q / H`, and all 160 version/level combinations covered by tests.
- **Optimal single-segment mode selection**: Numeric, Alphanumeric (ISO 45-character set), or Byte UTF-8, with strict UTF-8 validation.
- **GF(256) Reed-Solomon (polynomial `0x11D`)**: block ECC generation, interleaving, and `@NoGC` syndrome verification helper.
- **All 8 ISO masks scored** with the four ISO penalty rules (run length, 2×2 blocks, finder-like patterns, dark/light balance); fixed mask also supported.
- **BCH information**: `BCH(15,5)` format information with mask `0x5412` and `BCH(18,6)` version information for Version ≥ 7, placed in both copies.
- **`@NoGC` bit matrix core**: static `.rodata` `Slice` capacity/EC/alignment/GF tables, stack scratch arrays, zero `unsafe`.
- **Code128 Set B / Set C**: modulo-103 checksum, 10-module quiet zones, 13-module stop pattern; automatic Set C for even-length all-digit input.
- **Renderers**: `BitMatrix.ToSvg`, `ToAscii`, `ToRgba` (row-major RGBA8 bytes ready for `png` / `grove.img`), with strict pixel budgets (`MAX_RENDER_DIM = 4096`, `MAX_RENDER_PIXELS = 16,777,216`).
- **Structured errors**: `QrError { kind; message }` with `ToString()` always prefixed by `qr: `.

## Quickstart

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

	// Raw RGBA8 at scale 4 / quiet zone 4 (edge 116 px for a 21-module symbol).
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

## Public API

### Types, Options & Errors

- `EcLevel`: `.L`, `.M`, `.Q`, `.H`; `ToString()` returns `"L" / "M" / "Q" / "H"`.
- `QrMode`: `.Auto`, `.Numeric`, `.Alphanumeric`, `.Byte`; `ToString()`.
- `QrOptions { ecLevel = .M; mode = .Auto; version = 0; mask = -1 }`: `version = 0` auto-selects the smallest fitting version; `mask = -1` auto-scores all 8 masks; `QrOptions.Default()`.
- `BitMatrix { size; version; mask; ecLevel }`: `Get(x, y) -> Bool` (out-of-bounds light), `Size() -> I64`, `Version() -> I64`, `Mask() -> I64`, `EcLevel() -> EcLevel`, `ToBytes() -> List[U8]`, `ToSvg`, `ToAscii`, `ToRgba`.
- `Code128Bars { modules; width; symbolModules; quietZone; checksum; usedSetC }`: `Get(x) -> Bool`, `Width() -> I64`, `SymbolWidth() -> I64`, `ToAscii() -> String`.
- `QrErrorKind`: `.DataTooLarge`, `.LimitExceeded`, `.InvalidInput`, `.InvalidUtf8`, `.InvalidVersion`, `.InvalidMask`, `.InvalidColor`, `.InvalidMode`, `.InvalidCode128`; `ToString()`.
- `QrError { kind; message }`: `New(kind, message)`, typed constructors, `ToString()` → `"qr: <kind>: <message>"` (empty message omits `": <message>"`).

### Encoding

- `EncodeQr(data: Slice[U8], opts: QrOptions) -> BitMatrix ! QrError`: encodes raw bytes; requires valid UTF-8; empty input and inputs exceeding the requested/auto version capacity return `.DataTooLarge`.
- `EncodeQrText(text: String, level: EcLevel) -> BitMatrix ! QrError`: UTF-8 text with auto mode/version/mask.
- `EncodeCode128(text: String) -> Code128Bars ! QrError`: automatic Set C for even-length all-digit text, otherwise Set B.
- `EncodeCode128SetB(text: String) -> Code128Bars ! QrError` and `EncodeCode128SetC(text: String) -> Code128Bars ! QrError`.
- `IsValidUtf8Bytes(data: Slice[U8]) -> Bool`.

### Rendering

- `ToRgba(m: BitMatrix, scale: I64, quietZone: I64, fgRgba: U32, bgRgba: U32) -> List[U8] ! QrError` (also `m.ToRgba(...)`): row-major RGBA8 bytes, packed colors `0xRRGGBBAA`.
- `ToSvg(m: BitMatrix, scale: I64, quietZone: I64, fgHex: String, bgHex: String) -> String ! QrError` (also `m.ToSvg(...)`): crisp-edge SVG; accepts `#RRGGBB` or `RRGGBB`.
- `ToAscii(m: BitMatrix, invert: Bool) -> String` (also `m.ToAscii(...)`): 2 ASCII characters per module, LF row separators, no trailing newline.
- `RenderDimension(size, scale, quietZone) -> I64 ! QrError`, `NormalizeHexColor(value) -> String ! QrError`.
- Constants: `MAX_RENDER_DIM = 4096`, `MAX_RENDER_PIXELS = 16777216`, `CODE128_QUIET_ZONE = 10`, `CODE128_STOP`.

`ToSvg` and `ToRgba` return `! QrError` so oversized `scale` / `quietZone` requests fail fast with `.LimitExceeded` before any output allocation.

### Standard Tables

`tables.lin` stores ISO capacity/EC block parameters and alignment coordinates as read-only `.rodata` `Slice` constants (`ECC_CODEWORDS_PER_BLOCK`, `NUM_ERROR_CORRECTION_BLOCKS`, `ALIGN_COUNTS`, `ALIGN_POSITIONS`, `TOTAL_CODEWORDS`, `DATA_CODEWORDS`), exposed through `@NoGC` accessors. `rs.lin` stores GF(256) `.rodata` `GF_EXP` / `GF_LOG` tables and exposes `GfMul`, `RsDivisorInto`, `RsRemainderInto`, `RsVerifySyndromes`, `RsDivisor`, `RsEncode`.

## Performance Baselines

Measured with isolated official `Lin 0.20.2` on `aarch64-macos` (shared host; numbers vary with load):

```bash
lin bench . --samples 5 --time 200ms
```

| Benchmark | Median | ± | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchEncodeQrV4Medium` | 2.7 ms | 34.9% | 3.2 KB | 13 |
| `BenchEncodeQrV10High` | 6.0 ms | 34.8% | 8.4 KB | 12 |
| `BenchEncodeCode128` | 10.5 µs | 21.1% | 434 B | 4 |
| `BenchQrToRgbaScale4` | 640.6 µs | 13.0% | 105.9 KB | 4 |

Notes (honest bottleneck analysis, no benchmark-specific shortcuts):

- The soft reference target `BenchEncodeQrV4Medium < 200 µs` is **not reached** on `Lin 0.20.2`. The encode path is dominated by the 8-mask ISO penalty scoring (8 passes of row/column/block scans over `List[U8]` matrix cells) plus mask application; the QR matrix itself is `@NoGC` with stack scratch and `.rodata` tables, allocations are bounded (~8–13 per encode), and complexity is the standard O(size²) per mask with no input-specific fast paths.
- `BenchQrToRgbaScale4` precomputes four matrices and rotates them; the renderer reuses one row buffer and bulk-appends rows (`~160 MB/s`), allocating only the output buffer and small row/header containers.
- `BenchEncodeCode128` rotates four fixed deterministic payloads across Set B and Set C; all benchmarks consume results via `b.Keep` and a cumulative sink and never bypass validation.

## Verification

- **Layer 1 (standard vectors)**: golden matrices for `"HELLO WORLD"` V1-Q, numeric V1-M, UTF-8 V1-M, and a mixed URL+UTF-8 V4-H vector (independently cross-checked against a reference encoder with ECC boosting disabled); Code128 Set B `"HELLO"` / `"Wikipedia"` and Set C `"123456"` vectors; SVG/RGBA dimensions, quiet zones, pixel colors, and ASCII layout.
- **Layer 2 (adversarial)**: empty input, 4000-byte over-capacity payload, fixed version too small, invalid versions/masks, mode mismatches, malformed UTF-8 (overlong, surrogate, truncated), Code128 non-ASCII/control/odd Set C, oversized scale/quiet-zone `.LimitExceeded`, invalid colors.
- **Layer 3 (stress + `--race`)**: test-side structural reader validates **all 160 Version × EC matrices** (finder, timing, alignment, both BCH format copies, both BCH version copies), unmasks/deinterleaves independently, and asserts every Reed-Solomon block has zero syndromes; 100 deterministic random payloads across modes/levels; a 2.5 KiB payload auto-selecting a high version; 4 coroutines concurrently encoding/verifying different versions under `lin test --no-cache --race`.
- **Layer 4**: four `@Bench` cases in `src/qr_bench_test.lin`.

## Known Limitations

- **Encoder only**: no QR barcode decoder / scanner, no image decoding, and no PNG file writer (use `ToRgba` with `png` or `grove.img`).
- **QR scope**: no Micro QR, Aztec, Data Matrix, Kanji mode, ECI, structured append, or FNC1/GS1 mode; Byte mode accepts valid UTF-8 and does not add an ECI designator.
- **Auto mode** selects the most compact single segment (`Numeric` / `Alphanumeric` / `Byte`) for the whole payload; it does not optimize mixed multi-segment mode switches. Alphanumeric mode requires uppercase `A-Z`.
- **Version 1–40 capacity limits** apply; empty input returns `.DataTooLarge` (as required by the adversarial contract), and inputs that do not fit Version 40 return `.DataTooLarge`.
- **Render budget**: `ToSvg` / `ToRgba` reject rendered edges above `4096` pixels or pixel counts above `16,777,216` with `.LimitExceeded`; `scale` must be positive and `quietZone` non-negative.
- **Code128**: supports printable ASCII (`0x20..0x7F`) in Set B and even-length decimal digits in Set C; automatic switching is limited to choosing Set C for even-length all-digit input, otherwise Set B. Set A control characters are not supported; output includes 10 modules of quiet zone on each side.
- **Error Correction boosting** is not performed: `EncodeQrText(text, level)` uses exactly the requested level rather than opportunistically promoting to a higher level at the same version.

## License

Apache-2.0
