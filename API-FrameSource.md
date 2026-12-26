# API reference: FrameSource

A FrameSource channel is one video output of the ISP: it has a size, a pixel format, an optional crop and scaler stage
and a frame rate. The usual SoCs offer three channels: 0 (main stream), 1 (sub stream) and 2 (third stream or an
extension channel). A channel feeds other modules (encoder, OSD, IVS) through `IMP_System_Bind`, or hands raw frames
to the application with `IMP_FrameSource_GetFrame`.

**Typical call order:** `IMP_ISP_Open` and sensor setup, then `IMP_System_Init`, then `CreateChn`, optional
`SetChnFifoAttr` / `SetMaxDelay` / `SetFrameDepth`, bind the channel to its consumers, `EnableChn`. Shut down in the
reverse order: `DisableChn`, unbind, `DestroyChn`.

OpenIMP also offers a fallback frame (a test image delivered while the sensor stalls); it is switched with the
environment variable `OPENIMP_FALLBACK_FRAME` and the OpenIMP extension `OpenIMP_FrameSource_SetFallback`, see
[Beyond the Vendor](Beyond-the-Vendor).

Status columns: T10 T20 T21 T23 T30 T31 T40 T41. As of 2026-11-28. Part of the [API reference](API-Reference).

## Contents

- [Channel lifecycle](#channel-lifecycle) (4)
- [Channel attributes](#channel-attributes) (2)
- [Getting frames](#getting-frames) (9)
- [Delay FIFO and timed frames](#delay-fifo-and-timed-frames) (4)
- [Rotate, flip and mirror](#rotate-flip-and-mirror) (5)
- [Buffer memory](#buffer-memory) (2)
- [External injection (T40 and T41)](#external-injection-t40-and-t41) (7)
- [Other](#other) (16)

Status symbols are those of the [feature matrix](https://lu-fi.github.io/openimp/feature-matrix.html) (API coverage tables):

- `✅` works, device-tested
- `✅+` works, device-tested, better than the vendor
- `✅rt` API round trip on device, no visible effect expected
- `✅r` works: called by the streamer on fleet cameras of this SoC that passed the fleet soak
- `✅○` vendor no-op, OpenIMP matches that
- `✅?` counted as done by user decision, not verified on hardware (the lab board lacks the hardware)
- `🔧h` implemented, host tests only (no camera run yet)
- `🔧a` really connected per static audit, no device test tracked
- `🔧+` API round trip in QEMU, no camera
- `⚠c` value only stored and read back, nothing applied
- `⚠s` returns 0 without any effect
- `❌e` exported but fails or has a known defect
- `❌` not exported by OpenIMP
- `·` function does not exist on this SoC (not in that SoC's vendor API; not a gap)
- `?` state not determined
- `📋` function not provided by the SoC build yet (T32/T33 have a QEMU-only build)

## Channel lifecycle

A channel goes through the states closed, created and running. Size, format and rate can only be changed while it is created but not running.

### IMP_FrameSource_CreateChn

```c
int IMP_FrameSource_CreateChn(int chnNum, IMPFSChnAttr *chn_attr);
```

Creates a channel with the given attributes and registers it as a module that can be bound. The channel does not run yet.

**Parameters**

- `chnNum`: Channel number, normally 0 to 2.
- `chn_attr`: Size, pixel format, crop, scaler, frame rate and number of buffers of the channel.

**Returns:** 0 on success, -1 on an invalid channel number, a NULL attribute, a width that is not a multiple of 16 (not for raw), or a channel 0 that is not of type `FS_PHY_CHANNEL`. On T31 a size above 1280x720 is refused. On T40 and T41 a channel that already exists also returns -1; on T10 to T31 it returns 0 and keeps its attributes (change them with `SetChnAttr`).

The width must be a multiple of 16 unless the format is raw, and channel 0 has to be the physical channel. The structure layout differs between SoC families (T40 and T41 put an I2D block in front, T23 and newer add a frame crop), so build against the header of the SoC you target. A frame rate of `outFrmRateNum/outFrmRateDen` below the sensor rate drops frames; it never raises the rate above the sensor rate. T32 and T33 (2.x libraries) are different: the FrameSource channel passes every sensor frame on whatever its rate, and a bound encoder drops to its own rate against the sensor rate.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest t10wrench 2026-11-03 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg62 2026-10-31 .30
- **T30**: apitest t30b30 2026-11-05 .231
- **T31**: apitest agg61 2026-10-31 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

See also: [`IMP_FrameSource_EnableChn`](#imp_framesource_enablechn), [`IMP_FrameSource_DestroyChn`](#imp_framesource_destroychn)

### IMP_FrameSource_DestroyChn

```c
int IMP_FrameSource_DestroyChn(int chnNum);
```

Releases a channel and its buffers. The channel has to be disabled and unbound first.

**Returns:** 0 on success, also for a channel that was never created. -1 for an invalid channel number or for a channel that is still running.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest t10wrench 2026-11-03 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg62 2026-10-31 .30
- **T30**: apitest t30b30 2026-11-05 .231
- **T31**: apitest agg61 2026-10-31 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

See also: [`IMP_FrameSource_CreateChn`](#imp_framesource_createchn)

### IMP_FrameSource_EnableChn

```c
int IMP_FrameSource_EnableChn(int chnNum);
```

Starts the channel: the capture format is programmed into the frame device and the capture buffers are allocated here.

**Returns:** 0 on success and when the channel is already running. -1 for a channel number out of range, when the channel was not created, when FrameSource is not initialised (T10 to T31), when the frame device cannot be opened or the format or buffer setup is refused, and on T10 to T31 when `nrVBs` plus the delay FIFO depth exceed the buffer limit. On T40 and T41 the pixel format must be NV12 and the size positive, otherwise -1.

Create the channel and set `SetFrameDepth` / `SetMaxDelay` first; both are read at this point. On T10 to T31 (except T20) the frame depth adds that many capture buffers to `nrVBs`. Bind the consumers before enabling, as in the typical order above.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest t10wrench 2026-11-03 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg62 2026-10-31 .30
- **T30**: apitest t30b30 2026-11-05 .231
- **T31**: apitest agg61 2026-10-31 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

See also: [`IMP_FrameSource_DisableChn`](#imp_framesource_disablechn)

### IMP_FrameSource_DisableChn

```c
int IMP_FrameSource_DisableChn(int chnNum);
```

Stops the channel and releases its capture buffers.

**Returns:** 0 on success and when the channel was not running. -1 for a channel number out of range, on T10 to T31 also when FrameSource is not initialised, and on T40 and T41 when stopping the stream fails.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest t10wrench 2026-11-03 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg62 2026-10-31 .30
- **T30**: apitest t30b30 2026-11-05 .231
- **T31**: apitest agg61 2026-10-31 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

See also: [`IMP_FrameSource_EnableChn`](#imp_framesource_enablechn)

## Channel attributes

### IMP_FrameSource_Get/SetChnAttr

```c
int IMP_FrameSource_GetChnAttr(int chnNum, IMPFSChnAttr *chn_attr);
int IMP_FrameSource_SetChnAttr(int chnNum, IMPFSChnAttr *chn_attr);
```

Reads or changes the attribute structure of a channel. The values reach the hardware only when `EnableChn` runs.

**Parameters**

- `chnNum`: Channel number.
- `chn_attr`: Attribute structure to read into or to store.

**Returns:** 0 on success, -1 on a NULL pointer, a channel number out of range, or when the channel does not exist yet. `SetChnAttr` on T10 to T31 also returns -1 when `pixFmt` is not RAW and `picWidth` is not a multiple of 16, when channel 0 is not of type `FS_PHY_CHANNEL`, or when FrameSource is not initialised; `GetChnAttr` returns -1 until an attribute was set. On T40 and T41 `SetChnAttr` on a running channel returns -1 unless the structure is unchanged apart from the I2D and frame rate words.

The height is taken as given (on T10 and T20 checked at 180, 270, 350 and 360 lines). The crop and scaler fields of the structure are applied at `EnableChn`. On T32 and T33 the order is `fcrop` (window of the sensor picture), scaler, `crop` (window of the scaler output), and `picWidth` x `picHeight` is the size after the last step; to cut the sensor picture and scale the result use `fcrop`, not `crop`. A window that does not fit is refused with -1; `mirr_enable` has no effect there (nor with the vendor library), use the I2D mirror.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg47 2026-10-26 .31
- **T20**: apitest agg47 2026-10-26 .107
- **T21**: apitest agg47 2026-10-26 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest t30lab 2026-11-03 .231
- **T31**: apitest next+ko/libimp swap 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

See also: [`IMP_FrameSource_CreateChn`](#imp_framesource_createchn), [`IMP_FrameSource_Get/SetI2dAttr`](#imp_framesource_getseti2dattr)

### IMP_FrameSource_SetYuvAlign

```c
int IMP_FrameSource_SetYuvAlign(int chnNum, IMPFrameAlign *param);
```

Asks for the YUV frames to be padded so that width and height are multiples of 8, 16 or 32.

**Parameters**

- `chnNum`: Channel number.
- `param`: Enable flag and alignment of width and height.

**Returns:** 0 when the channel size already satisfies the alignment (or alignment is disabled), -1 (errno ENOTSUP) when padded frames would be needed or the alignment code is out of range, 0x80010001 for a channel number of 7 or more, 0x80010008 for a missing channel or NULL parameter.

**SoC:** T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅rt |

Tested (tool, date, camera, what was checked):

- **T41**: apitest t41pass 2026-11-04 .34 .32 (API round trip, no visible effect expected)

**Difference from the vendor library:** Refuses padding that the channel would need; the open frame channel cannot pad. Better than the vendor on T33.
See [Beyond the Vendor](Beyond-the-Vendor): [Behaviour that differs from the vendor (better or deviating on purpose)](Beyond-the-Vendor#behaviour-that-differs-from-the-vendor-better-or-deviating-on-purpose).

## Getting frames

The encoder normally pulls its frames through the bind, so a plain streamer never calls these. Use them when the
application needs raw NV12 frames (snapshots, motion detection of its own, analysis). Every frame obtained with
`GetFrame` has to be given back with `ReleaseFrame`, otherwise the channel runs out of buffers.

### IMP_FrameSource_Get/SetFrameDepth

```c
int IMP_FrameSource_GetFrameDepth(int chnNum, int *depth);
int IMP_FrameSource_SetFrameDepth(int chnNum, int depth);
```

Sets or reads how many frames the application may hold at once through `GetFrame`.

**Parameters**

- `chnNum`: Channel number.
- `depth`: Number of frames. 0 removes the depth.

**Returns:** 0 on success, -1 for a channel number out of range or a NULL pointer; the setter on T40 and T41 also refuses a negative depth.

On T41 a depth of 0 makes `GetFrame` return 0 without a frame, and with the depth reached `GetFrame` waits for a `ReleaseFrame`, 2 s at most, then returns 0x80012000 (vendor 1.2.5 behaviour). Not like the vendor: the T41 capture queue is shared and keeps the oldest frames when nobody pulls, where the vendor's depth queue replaces its oldest waiting frame. OpenIMP's own consumers do not count against the depth. On T40 `GetFrame` works without a depth. On T10 to T31 (except T20) the depth is added to the capture buffer count at `EnableChn`, so every frame costs a full capture buffer; keep it small.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg47 2026-10-26 .31
- **T20**: apitest agg47 2026-10-26 .107
- **T21**: apitest agg47 2026-10-26 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest t30lab 2026-11-03 .231
- **T31**: apitest next+ko/libimp swap 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

See also: [`IMP_FrameSource_GetFrame`](#imp_framesource_getframe), [`IMP_FrameSource_ReleaseFrame`](#imp_framesource_releaseframe)

### IMP_FrameSource_GetFrame

```c
int IMP_FrameSource_GetFrame(int chnNum, IMPFrameInfo **frame);
```

Waits for the next frame of the channel and returns a pointer to its description (`IMPFrameInfo`). The pixel data stays in the capture buffer, nothing is copied.

**Parameters**

- `chnNum`: Channel number, which has to be running and have a frame depth.
- `frame`: Receives the frame pointer.

**Returns:** 0 on success, -1 on a bad argument or when no frame arrives within 2 seconds (T10 to T31). On T40 and T41 the call returns 0 without a frame when the frame depth is 0, and `IMP_ERR_FS_*` codes on errors and timeouts.

Give the frame back with `ReleaseFrame`. Frame data is NV12 for the YUV formats; the stride can be larger than the width.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg47 2026-10-26 .31
- **T20**: apitest agg47 2026-10-26 .107
- **T21**: apitest agg47 2026-10-26 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest t30lab 2026-11-03 .231
- **T31**: apitest next+ko/libimp swap 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor, timps.

**Difference from the vendor library:** Waits up to 2 seconds like the vendor library.

See also: [`IMP_FrameSource_ReleaseFrame`](#imp_framesource_releaseframe), [`IMP_FrameSource_Get/SetFrameDepth`](#imp_framesource_getsetframedepth)

### IMP_FrameSource_ReleaseFrame

```c
int IMP_FrameSource_ReleaseFrame(int chnNum, IMPFrameInfo *frame);
```

Gives a frame obtained with `GetFrame` back to the channel. Release every frame, or the channel runs out of buffers.

**Returns:** 0 on success. -1 for a channel number out of range or a NULL frame; on T40 and T41 also when the channel is not running or the frame is not one of its buffers (or was already released).

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg47 2026-10-26 .31
- **T20**: apitest agg47 2026-10-26 .107
- **T21**: apitest agg47 2026-10-26 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest t30lab 2026-11-03 .231
- **T31**: apitest next+ko/libimp swap 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor, timps.

See also: [`IMP_FrameSource_GetFrame`](#imp_framesource_getframe)

### IMP_FrameSource_GetFrameEx

```c
int IMP_FrameSource_GetFrameEx(int chnNum, IMPFrameInfo **frame);
```

Variant of `GetFrame` for T40 and T41 that takes a frame straight from the capture queue and does not need `SetFrameDepth`.

**Returns:** 0 on success, -1 for a channel number of 7 or more or a NULL pointer, otherwise the result of `GetFrame` (no frame within the wait).

T32 and T33: channel 0 to 11 (0x80010001 above), NULL 0x80010010, channel not created 0x80010040; waits for the next frame of the channel without a time limit and keeps that capture buffer until `ReleaseFrameEx`; no `SetFrameDepth` needed.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

See also: [`IMP_FrameSource_ReleaseFrameEx`](#imp_framesource_releaseframeex)

### IMP_FrameSource_ReleaseFrameEx

```c
int IMP_FrameSource_ReleaseFrameEx(int chnNum, IMPFrameInfo *pframe);
```

Gives back a frame obtained with `GetFrameEx`; it does the same as `ReleaseFrame`.

**Returns:** 0 on success, -1 for a channel number of 7 or more, a NULL frame, or the errors of `ReleaseFrame`.

T32 and T33: 0x80010001 / 0x80010010 as `GetFrameEx`, 0x80010040 when the channel does not exist or the frame names another channel (`pool_idx`), 0x80010008 when it is not a frame held by `GetFrameEx`.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

See also: [`IMP_FrameSource_GetFrameEx`](#imp_framesource_getframeex)

### IMP_FrameSource_SnapRaw_Start

```c
typedef struct { uint32_t vinum, count, type, mode, size, paddr, vaddr; } SnapRawAttr;   /* not in the vendor headers */
int IMP_FrameSource_SnapRaw_Start(SnapRawAttr *attr);
```

Captures `count` RAW frames of a sensor into reserved memory (T32, T33; exported by the vendor 2.x library, not declared in its headers). The encoders stop receiving and ISP module bit 11 is set until `SnapRaw_End`. Line length by `type`: 0 width bytes, 2 width x 3/2, others width x 2, rounded up to 8; `mode` 2 doubles the frame.

**Returns:** 0 with `count`, `size` (one frame), `paddr` and `vaddr` filled; 0xfffff008 before `IMP_ISP_Open`, -1 for NULL, a sensor above 4096 pixels, missing memory or a driver refusal.

The vendor library uses its reuse block (free reserved memory) as the buffer, OpenIMP allocates it (kept until the next Start). The open-tx-isp T32/T33 module serves the two RAW requests (0xc004548e / 0xc004548f) since 2026-11-14 (QEMU only); a module without them makes the call return -1.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

See also: [`IMP_FrameSource_SnapRaw_End`](#imp_framesource_snapraw_end)

### IMP_FrameSource_SnapRaw_End

```c
/* IMP_FrameSource_SnapRaw_End: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Ends a RAW capture: tells the driver, clears the ISP module bits `SnapRaw_Start` set and restarts the encoders it stopped.

**Returns:** 0 on success, 0xfffff008 before `IMP_ISP_Open`, -1 when the driver or a module call fails.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_FrameSource_SnapFrame

```c
int IMP_FrameSource_SnapFrame(int chnNum, IMPPixelFormat fmt, int width, int height, void *out_buffer, IMPFrameInfo *info);
```

Copies one frame into a buffer of the application, in the format and size of the channel, and fills a frame description. Meant for snapshots.

**Parameters**

- `chnNum`: Channel number, running.
- `fmt`: Pixel format, must be the format of the channel.
- `width`: Width, must be the channel width.
- `height`: Height, must be the channel height.
- `out_buffer`: Buffer of at least one packed frame (for NV12 `width*height*3/2`).
- `info`: Receives the frame description.

**Returns:** 0 on success, -1 when width, height or format differ from the channel or no frame arrives.

The channel needs no frame depth for this call. The output is packed NV12 without line padding. The call waits up to 2 seconds for a frame (T32 and T33: 3). T32 and T33: one side has to match and the buffer must hold the whole picture, otherwise 0x80010040; on the output channel of a joint that is the joint picture.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg47 2026-10-26 .31
- **T20**: apitest agg47 2026-10-26 .107
- **T21**: apitest agg47 2026-10-26 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest t30lab 2026-11-03 .231
- **T31**: apitest next+ko/libimp swap 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor.

### IMP_FrameSource_SetFrameDepthCopyType

```c
/* IMP_FrameSource_SetFrameDepthCopyType: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Chooses whether frames of the depth queue are copies or are held in place (zero copy). Call it while the frame depth is 0.

**Parameters**

- `chnNum`: Channel number.
- `bNoCopy`: Non-zero for zero copy.

**Returns:** 0 on success, -1 for an invalid channel, or when the frame depth is not in the required state: switching to zero copy needs depth 0, switching back needs the depth reset to 0 first.

**SoC:** T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅rt | · | · |

Tested (tool, date, camera, what was checked):

- **T31**: apitest rc3cov 2026-10-29 .26 (and .33) (refusal path only)

## Delay FIFO and timed frames

A channel can keep the last few frames in a FIFO so the application can ask for the frame that was captured a given time ago (for example to record a few seconds before a motion event).

### IMP_FrameSource_Get/SetChnFifoAttr

```c
int IMP_FrameSource_GetChnFifoAttr(int chnNum, IMPFSChnFifoAttr *attr);
int IMP_FrameSource_SetChnFifoAttr(int chnNum, IMPFSChnFifoAttr *attr);
```

Configures the frame FIFO of the channel. In OpenIMP this is the same as setting the maximum delay to `maxdepth` and the delay to the same value.

**Parameters**

- `chnNum`: Channel number.
- `attr`: `maxdepth` is the number of frames to keep (0 means no FIFO). `type` selects the FIFO behaviour.

**Returns:** 0 on success, -1 on an invalid channel, a channel that was not created, a negative `maxdepth`, or a depth above 0 with a type other than `FIFO_CACHE_PRIORITY`.

A `maxdepth` of 0 is accepted in every state; it clears the delay FIFO while the channel is created and not running, which is what streamers send. With a non-zero depth the call is only allowed between `CreateChn` and `EnableChn` (it calls `SetMaxDelay`). Only `FIFO_CACHE_PRIORITY` is supported when the FIFO is used.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg47 2026-10-26 .31
- **T20**: apitest agg47 2026-10-26 .107
- **T21**: apitest agg47 2026-10-26 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest t30lab 2026-11-03 .231
- **T31**: apitest next+ko/libimp swap 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor.

**Difference from the vendor library:** `FIFO_DATA_PRIORITY` with a non-zero depth is refused with -1, because it needs capture buffers shared between readers that OpenIMP does not have.

See also: [`IMP_FrameSource_Get/SetMaxDelay`](#imp_framesource_getsetmaxdelay), [`IMP_FrameSource_Get/SetDelay`](#imp_framesource_getsetdelay)

### IMP_FrameSource_Get/SetDelay

```c
int IMP_FrameSource_GetDelay(int chnNum, int *delay_ms);
int IMP_FrameSource_SetDelay(int chnNum, int delay_ms);
```

Sets or reads the delay, in frames, of the channel's FIFO, that is how many of the newest frames are kept for `GetTimedFrame`.

**Parameters**

- `chnNum`: Channel number.
- `delay`: Number of frames, between 0 and the value set with `SetMaxDelay`.

**Returns:** 0 on success, -1 when the channel was not created, the delay is below 0 or above 100, or above the value set with `SetMaxDelay`.

The delay can be changed while the channel is running. Each kept frame occupies one capture buffer, so the sum of `nrVBs` and the maximum delay has to fit the buffer budget (checked when the channel is enabled).

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest t10wrench 2026-11-03 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg62 2026-10-31 .30
- **T30**: apitest t30b30 2026-11-05 .231
- **T31**: apitest agg61 2026-10-31 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor.

See also: [`IMP_FrameSource_Get/SetMaxDelay`](#imp_framesource_getsetmaxdelay), [`IMP_FrameSource_GetTimedFrame`](#imp_framesource_gettimedframe)

### IMP_FrameSource_Get/SetMaxDelay

```c
int IMP_FrameSource_GetMaxDelay(int chnNum, int *max_delay_ms);
int IMP_FrameSource_SetMaxDelay(int chnNum, int max_delay_ms);
```

Sets or reads the upper limit of the delay FIFO of a channel.

**Parameters**

- `chnNum`: Channel number.
- `max_delay`: Maximum delay in frames, 0 to 100 in the API; OpenIMP holds fewer (31 frames on T10 to T31, 100 on T40 and T41, subject to the buffers that fit in memory).

**Returns:** -1 when the value is out of range or the channel is not in the created state (not yet running).

Call it between `CreateChn` and `EnableChn`. The default is 0, which keeps no frames.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest t10wrench 2026-11-03 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg62 2026-10-31 .30
- **T30**: apitest t30b30 2026-11-05 .231
- **T31**: apitest agg61 2026-10-31 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor.

See also: [`IMP_FrameSource_Get/SetDelay`](#imp_framesource_getsetdelay)

### IMP_FrameSource_GetTimedFrame

```c
int IMP_FrameSource_GetTimedFrame(int chnNum, IMPFrameTimestamp *framets, int block, void *framedata, IMPFrameInfo *frame);
```

Returns the buffered frame that is closest to a requested capture time, together with the frame data copy.

**Parameters**

- `chnNum`: Channel number.
- `framets`: Requested capture time (`ts`). On T40 and T41 the tolerance before (`minus`) and after (`plus`) is used as well; on T10 to T31 only `ts` is read.
- `block`: Non-zero waits for a matching frame (up to 5 s on T10 to T31, 2 s on T40 and T41), zero returns at once.
- `framedata`: Buffer that receives the frame data.
- `frame`: Receives the frame description.

**Returns:** 0 on success. On T10 to T31: -1 without a delay FIFO (call `SetMaxDelay` before `EnableChn`) or when every held frame is newer than the requested time, -2 when no frame matches and `block` is 0. On T40 and T41 the vendor error codes (`IMP_ERR_FS_*`) are returned for no match, timeout and missing FIFO.

Used for pre-event recording. T40 and T41 keep the delay frames as copies, which costs one frame copy per `GetFrame` while the delay is above 0.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg47 2026-10-26 .31
- **T20**: apitest agg47 2026-10-26 .107
- **T21**: apitest agg47 2026-10-26 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest t30lab 2026-11-03 .231
- **T31**: apitest next+ko/libimp swap 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor.

See also: [`IMP_FrameSource_Get/SetMaxDelay`](#imp_framesource_getsetmaxdelay)

## Rotate, flip and mirror

### IMP_FrameSource_SetChnRotate

```c
int IMP_FrameSource_SetChnRotate(int chnNum, int rotTo90, int width, int height);
```

Turns the channel picture by 90 or 180 degrees in software, before any consumer sees it. Works on T21 and T31 only.

**Parameters**

- `chnNum`: Channel number.
- `rotTo90`: 0 off, 1 90 degrees counterclockwise, 2 90 degrees clockwise, 3 180 degrees.
- `width`: Picture width before the rotation.
- `height`: Picture height before the rotation.

**Returns:** 0 on success. -1 for an unsupported size (odd, above 4096) or mode. On SoCs without software rotation every mode but 0 returns -1. On T21 the size must be a multiple of 16 and is limited for CPU load, so the call refuses large pictures there.

Call it before `CreateChn` (the setting stays through `DestroyChn`). Create the encoder channel with the rotated size (width and height swapped for 90 degrees). The rotation costs CPU time on every frame; on T40 and T41 use the hardware I2D block instead.

**SoC:** T21 and T31 (software rotation). T40 and T41 use `SetI2dAttr`.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | · | · |

Tested (tool, date, camera, what was checked):

- **T31**: apitest next+ko/libimp swap 2026-10-27 .26

Used by: timps.

**Difference from the vendor library:** Mode 3 (180 degrees) is an OpenIMP addition; the vendor library only knows 0 to 2.

### IMP_FrameSource_Get/SetI2dAttr

```c
/* IMP_FrameSource_GetI2dAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_FrameSource_SetI2dAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Rotates, flips or mirrors the output of the channel with the hardware I2D block.

**Parameters**

- `chnNum`: Channel number.
- `attr`: Enable flags for flip, mirror and rotate, and the angle.

**Returns:** 0 on success. Errors are the codes 0x80010001 (channel number 7 or more), 0x80010002 (NULL pointer) and 0x80010040 (channel does not exist or is not supported, or a forbidden flag combination).

The call only stores the attribute in the channel; `EnableChn` applies it, so a running channel takes a new attribute at its next enable. Flip together with mirror, or flip or mirror together with rotate, is refused. For a rotation the frame width and height must be multiples of 8 (width of 16 for 90 and 270 degrees) and the angle 0, 90, 180 or 270, otherwise `EnableChn` fails. The encoder size has to follow a rotation by 90 degrees.

**SoC:** T40 and T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor.

### IMP_FrameSource_SetChnAttr_Expand

```c
/* IMP_FrameSource_SetChnAttr_Expand: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Stores the LDC attribute of a channel (enable, priority, LUT block size, LUT file name; 140 bytes).

**Parameters**

- `chnNum`: Channel number.
- `ldc_attr`: `IMPFSChnLdcAttr`.

**Returns:** 0 on success, 0x80010010 for NULL, 0x80010001 for a channel number of 12 or more.

Stored only: the vendor `EnableChn` turns an enabled attribute into an offline LDC job and the frame thread submits it per frame; OpenIMP does not port that data path yet (matrix cell cache).

**SoC:** T32

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_FrameSource_GetChnAttr_Expand

```c
/* IMP_FrameSource_GetChnAttr_Expand: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the LDC attribute of a channel back (see `SetChnAttr_Expand`).

**Returns:** 0 on success, 0x80010010 for NULL, 0x80010001 for a channel number of 12 or more.

**SoC:** T32

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_FrameSource_UpdateChnLut

```c
/* IMP_FrameSource_UpdateChnLut: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Replaces the LUT file name of the LDC attribute of a channel and passes it to `ISP_LDC_OfflineUpdateLutToJob`.

**Parameters**

- `chnNum`: Channel number.
- `lut_name`: Absolute path of the LUT table (128 bytes).

**Returns:** 0 on success (the result of the job update is ignored, as the vendor), 0x80010001 for a channel number of 12 or more, 0x80010010 for NULL.

Without the LDC job of the data path (see `SetChnAttr_Expand`) the job handle is 0 and the update only stores the name.

**SoC:** T32

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

## Buffer memory

### IMP_FrameSource_Get/SetPool

```c
int IMP_FrameSource_GetPool(int chnNum);
int IMP_FrameSource_SetPool(int chnNum, int poolId);
```

Binds a channel to a memory pool (created with `IMP_System_MemPoolRequest`) so its capture buffers come from that pool, or reads the binding back.

**Parameters**

- `chnNum`: Channel number (T40, T41: 0 to 32; the channel does not have to exist yet).
- `poolId`: Id of the pool. Set it before `EnableChn`.

**Returns:** T40, as the vendor library 1.3.1: -1 for every fault, also from the getter when none is bound. T41, as the vendor library: the setter returns 0x80010001 for a channel number of 33 or more, 0x80010040 if the pool does not exist and 0x80010020 if the channel is already bound; the getter returns the pool id, 0x80010001 for a channel of 33 or more and 0x80010020 when none is bound. T31: the getter returns the pool id or -1 if none was set or the channel is invalid; the setter returns 0, or -1 for an invalid channel, a negative id or a pool already set.

Checked on a T41 camera: three enable/disable cycles with channel 1 frames inside a 2 MB pool, memory use identical before and after, and a 64 KB pool refused.

**SoC:** T23, T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | ✅ |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30
- **T31**: apitest next+ko/libimp swap 2026-10-27 .26
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor.

**Difference from the vendor library:** T40 and T41 pools are real: the pool is a contiguous block of media memory, the capture and I2D buffers of a bound channel are taken from it at the next `EnableChn`, and an `EnableChn` with a pool that is too small fails cleanly. Unbound channels keep using the common arena. Beyond the vendor, `IMP_System_MemPoolFree` releases an idle pool and unbinds the channels that used it. On the other SoCs (T31 and T23) a pool is a name only: `SetPool` records the id, reserves nothing and does not change where the buffers come from.

### IMP_FrameSource_ClearPoolId

```c
/* IMP_FrameSource_ClearPoolId: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Forgets the pool ids that were set, so the buffers come from the default memory again. Takes no channel argument.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

**SoC:** T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | · | · |

Tested (tool, date, camera, what was checked):

- **T31**: apitest agg61 2026-10-31 .26

## External injection (T40 and T41)

A channel that is filled by the application instead of the sensor, for example to run a recorded or generated NV12 image through the encoder.

### IMP_FrameSource_DequeueBuffer

```c
int IMP_FrameSource_DequeueBuffer(int chnNum, IMPFrameInfo **frame);
```

Takes a free buffer of an injection channel (T40 and T41); the application then fills it with an NV12 picture and hands it back with `QueueBuffer`.

**Returns:** 0 on success with the frame in `*frame`; -1 for a bad channel or NULL pointer, when the injection channel is not enabled, or when no buffer is free.

T32 and T33: channel 0 to 11; always -1 in IVDC direct mode (as the vendor library). T32 waits up to 2 seconds for a free buffer, T33, T40 and T41 do not wait.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34 .32

See also: [`IMP_FrameSource_QueueBuffer`](#imp_framesource_queuebuffer)

### IMP_FrameSource_QueueBuffer

```c
int IMP_FrameSource_QueueBuffer(int chnNum, const IMPFrameInfo *frame);
```

Hands a filled buffer of an injection channel to its consumers. The CPU cache is written back first, and a frame without time stamp gets the current system time stamp.

**Returns:** 0 on success, -1 when the channel is not enabled or the frame is not a buffer obtained with `DequeueBuffer`.

T32 and T33: the frame goes to the modules bound to the channel at once (in the calling thread); the buffer is free again when they gave it back.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34 .32

See also: [`IMP_FrameSource_DequeueBuffer`](#imp_framesource_dequeuebuffer)

### IMP_FrameSource_ExternInject_CreateChn

```c
int IMP_FrameSource_ExternInject_CreateChn(int chnNum, IMPFSChnAttr *chnAttr);
```

Creates an injection channel (T40 and T41): a channel without sensor that is fed by the application. Use a channel number that the sensor channels do not use.

**Returns:** 0 on success, -1 for a channel number of 7 or more, a NULL attribute, a width that is not a positive multiple of 16, a height of 0 or less, a pixel format other than NV12, a scaler on channel 0, a channel number that is already a sensor channel, or an injection channel that already exists.

T32 and T33: channel 0 to 11, picture width a multiple of 16, channel 0 only as a physical channel; a channel that already exists (sensor or injection channel) gives 0 without a change, as the vendor library 2.x.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34 .32

See also: [`IMP_FrameSource_DequeueBuffer`](#imp_framesource_dequeuebuffer)

### IMP_FrameSource_ExternInject_DestroyChn

```c
int IMP_FrameSource_ExternInject_DestroyChn(int chnNum);
```

Destroys an injection channel. Disable it first.

**Returns:** 0 on success, -1 for a bad channel number, when the channel does not exist, or while it is still enabled.

T32 and T33: 0 also when the channel does not exist; -1 while it is enabled.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34 .32

### IMP_FrameSource_ExternInject_EnableChn

```c
int IMP_FrameSource_ExternInject_EnableChn(int chnNum);
```

Starts the injection channel and allocates its buffers (`nrVBs`, 3 if unset, at most 8), so buffers can be dequeued.

**Returns:** 0 on success and when already enabled, -1 when the channel does not exist or the frame memory cannot be allocated.

T32 and T33: up to 16 buffers (`nrVBs`). The vendor library T33 2.0.2.1 fails here in QEMU (it asks a frame channel node the injection channel never opened); OpenIMP delivers the frames (see Beyond the Vendor).

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34 .32

**Difference from the vendor library:** 
See [Beyond the Vendor](Beyond-the-Vendor): [Behaviour that differs from the vendor (better or deviating on purpose)](Beyond-the-Vendor#behaviour-that-differs-from-the-vendor-better-or-deviating-on-purpose).

### IMP_FrameSource_ExternInject_DisableChn

```c
int IMP_FrameSource_ExternInject_DisableChn(int chnNum);
```

Stops the injection channel and frees its buffers.

**Returns:** 0 on success, -1 when the channel does not exist or a consumer (such as the encoder) still holds a frame.

T32 and T33: -1 when the channel is not enabled; waits up to one second for the modules to give their frames back.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34 .32

### IMP_EmuFrameSource_*

```c
int IMP_EmuFrameSource_CreateChn(uint32_t chn_num, IMPFSChnAttr *chn_attr);
int IMP_EmuFrameSource_DestroyChn(uint32_t chn_num);
int IMP_EmuFrameSource_EnableChn(uint32_t chn_num);
int IMP_EmuFrameSource_DisableChn(uint32_t chn_num);
int IMP_EmuFrameSource_GetChnAttr(uint32_t chn_num, IMPFSChnAttr *chn_attr);
```

The five calls of the vendor encoder-emulator channel (a channel fed from a file by a vendor test harness). They are exported so a program that links them still starts, but they do nothing.

**Returns:** -1 with errno ENOTSUP on every call; no channel is created and no attribute is written.

The stock T41 libimp of the SDKs we hold does not export these names at all; use `IMP_FrameSource_ExternInject_*` to feed your own NV12 frames.

**SoC:** T40 and T41.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T40**: vendor libimp T40 1.3.1 (uclibc and glibc libimp.so, libimp.a): no IMP_EmuFrameSource_* symbol exported (nm -D, strings); the names only exist in the SDK header imp_emu_framesource.h ...
- **T41**: apitest agg5y 2026-11-01 .34 (open-tx-isp next a84b6be2 + OpenIMP next 246bf938, full-order cases run): case emu 5/5 PASS, every call -1/ENOTSUP, attribute untouched, frames still flow

## Other

### IMP_FrameSource_PM_Suspend

```c
/* IMP_FrameSource_PM_Suspend: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Power management (T32, T33): stops the frame thread of a running channel (bound modules finish their frames first) and writes `FS_PM` to `/sys/power/wake_unlock`.

**Returns:** 0 on success, 0x80010040 when the channel is not running (or already suspended), -1 when the wake-unlock file cannot be written.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

See also: [`IMP_FrameSource_PM_Resume`](#imp_framesource_pm_resume)

### IMP_FrameSource_PM_Resume

```c
/* IMP_FrameSource_PM_Resume: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Restarts the frame thread of a suspended channel and writes `FS_PM` to `/sys/power/wake_lock`; on T32 the ISP gets a one-shot tick after the last channel resumed.

**Returns:** 0 on success, 0x80011000 when the channel is not suspended, 0x80014000 when the thread cannot start or the wake-lock file cannot be written, 0x80012000 when the one-shot tick fails (T32).

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

See also: [`IMP_FrameSource_PM_Suspend`](#imp_framesource_pm_suspend)

### IMP_FrameSource_ChnStatQuery

```c
int IMP_FrameSource_ChnStatQuery(int chnNum, IMPFSChannelState *pstate);
```

Reads the state of a channel as a number.

**Parameters**

- `chnNum`: Channel number.
- `stat`: Pointer to a 32-bit integer that receives 0 (closed), 1 (created) or 2 (running).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

**SoC:** T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | · | · |

Tested (tool, date, camera, what was checked):

- **T31**: apitest next+ko/libimp swap 2026-10-27 .26

### IMP_FrameSource_Get/SetDirectModeAttr

```c
/* IMP_FrameSource_GetDirectModeAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_FrameSource_SetDirectModeAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Stores and reads back the data threshold of the direct (online) mode of a channel. OpenIMP only records the value.

**Parameters**

- `chn`: Channel number.
- `data_threshold`: Threshold value.

**Returns:** 0 on success, -1 when the channel has no attribute yet or the pointer is NULL.

**SoC:** T23

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30

### IMP_FrameSource_SetSource

```c
/* IMP_FrameSource_SetSource: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Declares which physical channel an extension channel (`FS_EXT_CHANNEL`) is derived from; the value is stored in the channel.

**Parameters**

- `extchnNum`: Number of the extension channel.
- `sourcechnNum`: Number of the physical channel it is cut from, 0 to 2.

**Returns:** 0 on success, -1 for an extension channel number out of range, a source channel of 3 or more, or when FrameSource is not initialised.

**SoC:** T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | ✅+ | ✅ | · | · |

Tested (tool, date, camera, what was checked):

- **T30**: T30X b62 2026-11-12 (T30X lab camera, one power cycle, vendor stack then open stack by runtime swap, apitest enc, sc4236, binary 04bedc26): ext channel with encoder stage: open 640x360 and 320x192 PASS (46 H.264 streams in 3 s, 15 fps ...
- **T31**: apitest extchn_t31 2026-11-12 T31L (#370): ext ch 3 (FS_EXT_CHANNEL 320x180) + SetSource(3,1): FS3->ENC5 46 H.264 streams in 3 s on OpenIMP (libimp of claude/t31-370 from /tmp) and 46 on the vendor libimp 1.1.6 + module ...

**Difference from the vendor library:** Better than the vendor on T30.
See [Beyond the Vendor](Beyond-the-Vendor): [Behaviour that differs from the vendor (better or deviating on purpose)](Beyond-the-Vendor#behaviour-that-differs-from-the-vendor-better-or-deviating-on-purpose).

### IMP_FrameSource_EnableChnUndistort

```c
int IMP_FrameSource_EnableChnUndistort(int chnNum, int param);
```

Switches the lens distortion correction of the channel on. Accepted, no effect in OpenIMP.

**Returns:** 0, or -1 for a channel number out of range.

### IMP_FrameSource_DisableChnUndistort

```c
int IMP_FrameSource_DisableChnUndistort(int chnNum);
```

Switches the lens distortion correction of the channel off. Accepted, no effect in OpenIMP.

**Returns:** 0, or -1 for a channel number out of range.

### IMP_FrameSource_SetFrameOffset

```c
int IMP_FrameSource_SetFrameOffset(int chnNum, int x, int y);
```

Sets a frame offset for the channel. Accepted and ignored, returns 0.

**Returns:** 0, or -1 for a channel number out of range.

### IMP_FrameSource_CloseNCUInfo

```c
/* IMP_FrameSource_CloseNCUInfo: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the flag that turns off the per-frame NCU information of the buffer manager. Internal helper of the vendor library, kept for compatibility.

**Returns:** 0 on success, -1 when the buffer manager does not exist yet.

### IMP_FrameSource_GetDirectMode

```c
int IMP_FrameSource_GetDirectMode(int *direct_mode);
```

Reads the direct (online) mode the system was started in: 0 means frames go through memory, 1 to 4 select a direct mode (T32).

**Parameters**

- `direct_mode`: Receives the mode.

**Returns:** 0 on success, -1 for a NULL pointer or when `System_Init` has not run yet.

**SoC:** T32

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_FrameSource_SetDirectMode

```c
int IMP_FrameSource_SetDirectMode(int direct_mode);
```

Chooses the direct mode the kernel uses at the next `System_Init`: 0 for memory, 1 to 4 for the direct modes (T32).

**Parameters**

- `direct_mode`: Mode, 0 to 4.

**Returns:** 0 on success; 0x80010002 for a value outside 0 to 4, 0x80011000 when the IVDC device cannot be opened or the driver refuses (vendor 2.0.2.1 codes).

Call it before `System_Init`; it does not change a running system. Read the active mode with `FrameSource_GetDirectMode`.

**SoC:** T32

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

**Difference from the vendor library:** 
See [Beyond the Vendor](Beyond-the-Vendor): [Behaviour that differs from the vendor (better or deviating on purpose)](Beyond-the-Vendor#behaviour-that-differs-from-the-vendor-better-or-deviating-on-purpose).

### IMP_FrameSource_SetIvdcMemLine

```c
int IMP_FrameSource_SetIvdcMemLine(int ivdc_mem_line);
```

Sets how many picture lines the IVDC keeps in memory in the single-sensor direct mode (T32).

**Parameters**

- `ivdc_mem_line`: Number of lines, 0 to 6480.

**Returns:** 0 on success; 0x80010002 for a value above 6480, 0x80040080 outside direct mode 1 or while channel 0 runs, 0x80011000 when the driver refuses (vendor 2.0.2.1 codes).

**SoC:** T32

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_FrameSource_CreateJoint

```c
/* IMP_FrameSource_CreateJoint: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Creates a joint of several channels laid out on a 12 x 12 board (`IMPFSJointAttr.position`, rows of channel numbers from the top left, 0xff ends a row); returns the joined size and a handle.

**Returns:** 0 on success; 0x80010008 for NULL, 0x80010004 for an invalid channel, 0x80010100 when no memory or handle is left.

T32 / T33: the API state only; the composition of the joined channels in the frame path is not implemented (matrix cell cache).

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

See also: [`IMP_FrameSource_DestroyJoint`](#imp_framesource_destroyjoint), [`IMP_FrameSource_GetJointByHandler`](#imp_framesource_getjointbyhandler), [`IMP_FrameSource_SetJointBackground`](#imp_framesource_setjointbackground)

### IMP_FrameSource_DestroyJoint

```c
/* IMP_FrameSource_DestroyJoint: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Frees a joint created by `CreateJoint`.

**Returns:** 0 on success; 0x80010008 for an unknown handle.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_FrameSource_GetJointByHandler

```c
/* IMP_FrameSource_GetJointByHandler: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads back the board and size of a joint; the handle goes in `joint_attr->handler`.

**Returns:** 0 on success; 0x80010008 for NULL or an unknown handle.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_FrameSource_SetJointBackground

```c
/* IMP_FrameSource_SetJointBackground: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the background colour of joined pictures.

**Returns:** Always 0.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |
