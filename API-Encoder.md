# API reference: Encoder

The encoder module turns frames from a FrameSource channel into H.264, H.265 or JPEG streams. An encoder channel
belongs to a group; the group is bound to a FrameSource channel with `IMP_System_Bind`. The application pulls
finished streams with `GetStream` (or waits with `PollingStream` first) and gives them back with `ReleaseStream`.

**Typical call order:** `CreateGroup`, `CreateChn` with a `IMPEncoderChnAttr` (use `SetDefaultParam` to fill it),
`RegisterChn`, bind the group to the FrameSource, `StartRecvPic`, then the loop `PollingStream`, `GetStream`,
process, `ReleaseStream`. Stop with `StopRecvPic`, `UnRegisterChn`, `DestroyChn`, `DestroyGroup`.

Rate-control behaviour differs between SoCs; the pages state where a setting is only stored. The rate-control modes
are `FIXQP`, `CBR`, `VBR`, `CAPPED_VBR` and `CAPPED_QUALITY` (some SoCs also `SMART`). What OpenIMP does beyond the vendor
library (closed-loop capped modes, HEVC on T31, telemetry) is collected in [Beyond the Vendor](Beyond-the-Vendor).
Calls whose status is `·` on a SoC do not exist in that SoC's vendor library.

Status columns: T10 T20 T21 T23 T30 T31 T40 T41. As of 2026-11-28. Part of the [API reference](API-Reference).

## Contents

- [Groups and channels](#groups-and-channels) (8)
- [Streams](#streams) (8)
- [Channel attributes and defaults](#channel-attributes-and-defaults) (3)
- [Rate control](#rate-control) (9)
- [GOP, key frames and frame rate](#gop-key-frames-and-frame-rate) (11)
- [Quantiser, regions and picture quality](#quantiser-regions-and-picture-quality) (19)
- [H.264 and H.265 options](#h264-and-h265-options) (20)
- [JPEG](#jpeg) (5)
- [Unbound encoding of own frames (YUV interface)](#unbound-encoding-of-own-frames-yuv-interface) (22)
- [Memory, buffer sharing and pools](#memory-buffer-sharing-and-pools) (10)
- [Other](#other) (10)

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

## Groups and channels

### IMP_Encoder_CreateGroup

```c
int IMP_Encoder_CreateGroup(int encGroup);
```

Creates an encoder group, the container a FrameSource channel is bound to.

**Parameters**

- `encGroup`: Group number.

**Returns:** 0 on success, -1 if the group number is invalid. Creating a group twice is not an error.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

See also: [`IMP_Encoder_CreateChn`](#imp_encoder_createchn), [`IMP_Encoder_RegisterChn`](#imp_encoder_registerchn)

### IMP_Encoder_DestroyGroup

```c
int IMP_Encoder_DestroyGroup(int encGroup);
```

Removes a group. All channels must be unregistered from it first.

**Returns:** 0 on success, -1 for an invalid or never created group, or when a channel is still registered in it.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

### IMP_Encoder_CreateChn

```c
int IMP_Encoder_CreateChn(int encChn, IMPEncoderCHNAttr *attr);
```

Creates an encoder channel from an attribute structure (profile, size, rate control, GOP). The channel is idle until it is registered and receives pictures.

**Parameters**

- `encChn`: Channel number.
- `attr`: Encoder, rate control and GOP attributes.

**Returns:** 0 on success, -1 on an invalid channel number or NULL attribute, a channel that already exists, invalid rate-control attributes, or a profile the SoC cannot encode (H.265 on a SoC without HEVC).

Create the channel before `RegisterChn`. The picture size has to match the FrameSource channel, and the rate-control block has to belong to the selected mode. The log prints the rate control that is really used; the requested mode can map to a different one on some SoCs.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest t30b39 2026-11-06 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

**Difference from the vendor library:** Asking for H.265 on a SoC without HEVC hardware fails with -1 and a log line. The vendor library returns 0 and creates a channel that never produces a frame.

See also: [`IMP_Encoder_SetDefaultParam`](#imp_encoder_setdefaultparam), [`IMP_Encoder_RegisterChn`](#imp_encoder_registerchn)

### IMP_Encoder_DestroyChn

```c
int IMP_Encoder_DestroyChn(int encChn);
```

Destroys a channel and frees its buffers. The channel has to be unregistered first (`StopRecvPic`, then `UnRegisterChn`).

**Returns:** 0 on success, -1 for an invalid or never created channel, a channel that is still registered, or a stream that has not been released.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

### IMP_Encoder_RegisterChn

```c
int IMP_Encoder_RegisterChn(int encGroup, int encChn);
```

Attaches a created channel to a group, which makes it a destination of the FrameSource bound to that group.

**Parameters**

- `encGroup`: Group number.
- `encChn`: Channel number.

**Returns:** 0 on success, -1 for an invalid group or channel, a channel that was not created, or one that is already registered.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

### IMP_Encoder_UnRegisterChn

```c
int IMP_Encoder_UnRegisterChn(int encChn);
```

Detaches a channel from its group. Stop the channel with `StopRecvPic` first.

**Returns:** 0 on success, -1 for an invalid, not created or not registered channel, or one that is still receiving pictures.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

### IMP_Encoder_StartRecvPic

```c
int IMP_Encoder_StartRecvPic(int encChn);
```

Starts encoding. Pictures that arrive after this call are encoded.

**Returns:** 0 on success, -1 for an invalid channel or one that is not registered.

Call after `RegisterChn` and after the bind.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

See also: [`IMP_Encoder_StopRecvPic`](#imp_encoder_stoprecvpic)

### IMP_Encoder_StopRecvPic

```c
int IMP_Encoder_StopRecvPic(int encChn);
```

Stops encoding. A stream that is already encoded can still be fetched.

**Returns:** 0 on success, -1 for an invalid or not created channel.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

## Streams

One call chain per picture - `PollingStream` (wait), `GetStream` (take), `ReleaseStream` (return). OpenIMP keeps one outstanding stream per channel, so release it before the next fetch.

### IMP_Encoder_GetStream

```c
int IMP_Encoder_GetStream(int encChn, IMPEncoderStream *stream, int block);
```

Takes the next encoded stream of a channel. The stream consists of packs that point into the stream buffer of the channel.

**Parameters**

- `encChn`: Channel number.
- `stream`: Receives the pack list and the stream description.
- `block`: Non-zero waits for a stream (up to 1 second, as `PollingStream` does), zero returns at once.

**Returns:** 0 on success, -1 when there is no stream (timeout or `block` 0 without a ready stream), the channel is invalid, or on error.

A stream is one picture, in several packs (parameter sets and slices). Return it with `ReleaseStream` before you take the next one: OpenIMP keeps one outstanding stream per channel.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest t30b39 2026-11-06 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

**Difference from the vendor library:** On T40 and T41 the picture is encoded when the application polls, not ahead of time; the encoder keeps at most one finished stream.

See also: [`IMP_Encoder_PollingStream`](#imp_encoder_pollingstream), [`IMP_Encoder_ReleaseStream`](#imp_encoder_releasestream)

### IMP_Encoder_GetStream_Impl

```c
/* IMP_Encoder_GetStream_Impl: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Internal worker behind `GetStream` (`GetStream(chn, stream, block)` is `GetStream_Impl(chn, stream, block, 0)` in the vendor library); the extra argument only matters for the vendor's internal drain path.

**Returns:** Same as `GetStream`.

Exported for compatibility with the vendor library; applications call `IMP_Encoder_GetStream`. In OpenIMP the extra argument is ignored.

### IMP_Encoder_ReleaseStream

```c
int IMP_Encoder_ReleaseStream(int encChn, IMPEncoderStream *stream);
```

Returns a stream taken with `GetStream`.

**Returns:** 0 on success, -1 when the channel has no stream outstanding (nothing was fetched, or it was already released).

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

### IMP_Encoder_PollingStream

```c
int IMP_Encoder_PollingStream(int encChn, uint32_t timeoutMsec);
```

Waits until the channel has a stream or the timeout expires.

**Parameters**

- `encChn`: Channel number.
- `timeoutMsec`: Maximum wait in milliseconds.

**Returns:** 0 when a stream is ready, -1 on timeout, for an invalid channel, or for a channel that is not created or not registered.

A second thread that polls the same channel waits for the first to finish.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

**Difference from the vendor library:** On T40 the wait honours its timeout even when the ISP delivers no frames.
See [Beyond the Vendor](Beyond-the-Vendor): [Normal thread priority for polling and encoder threads (T32/T33, #747)](Beyond-the-Vendor#normal-thread-priority-for-polling-and-encoder-threads-t32t33-747).

See also: [`IMP_Encoder_GetStream`](#imp_encoder_getstream)

### IMP_Encoder_PollingModuleStream

```c
int IMP_Encoder_PollingModuleStream(uint32_t *encChnBitmap, uint32_t timeoutMsec);
```

Waits until at least one of the selected channels has a stream ready and reports which ones.

**Parameters**

- `encChnBitmap`: Bit mask of channels to wait on; on return the channels that are ready.
- `timeoutMsec`: Maximum wait in milliseconds.

**Returns:** 0 when at least one channel is ready, -1 on timeout or for a NULL pointer.

The bitmap is input and output: a 0 on input means all channels, on output only channels of the input set are reported. The wait is shared over the selected active channels in short slices, so one idle channel does not starve the others.

**SoC:** not in the vendor API of T10, T20, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | ✅ | ✅ | · | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest t23pass 2026-11-04 .30
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34 .32

### IMP_Encoder_FlushStream

```c
int IMP_Encoder_FlushStream(int encChn);
```

Requests a key frame and drops a finished stream that nobody has taken yet, so the next stream is fresh.

**Returns:** 0 on success, -1 for an invalid or not created channel.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor.

### IMP_Encoder_GetFd

```c
int IMP_Encoder_GetFd(int encChn);
```

Returns a file descriptor that becomes readable while a finished stream waits for `GetStream`, for use with `select` or `poll`.

**Returns:** The descriptor, or -1 for an invalid or not created channel.

In OpenIMP the descriptor is the read end of a pipe. The first call starts a helper thread that polls the channel and fills the pipe; `ReleaseStream` and `FlushStream` empty it again. `UnRegisterChn` and `DestroyChn` stop the helper and close the pipe. Not in the vendor library of T10 and T20.

**SoC:** not in the vendor API of T10, T20

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor.

**Difference from the vendor library:** 
See [Beyond the Vendor](Beyond-the-Vendor): [New in RC1 (since the 2026-10-06 state)](Beyond-the-Vendor#new-in-rc1-since-the-2026-10-06-state).

### IMP_Encoder_Query

```c
int IMP_Encoder_Query(int encChn, IMPEncoderCHNStat *stat);
```

Reads the channel statistics: registration state, pictures and streams waiting, and whether the encoder is working.

**Parameters**

- `encChn`: Channel number.
- `stat`: Receives the six-word statistics structure (`registered`, `leftPics`, `leftStreamBytes`, `leftStreamFrames`, `curPacks`, `work_done`).

**Returns:** 0 on success, -1 for an invalid channel, a NULL pointer or a channel that was not created. On T41 the channel errors are the vendor codes 0x80040001 and 0x80040008.

`leftPics` is 1 while a picture is being encoded, otherwise 0. `leftStreamFrames` is 1 while a finished stream waits for `GetStream`; `leftStreamBytes` and `curPacks` are filled from it on T41 and the other SoCs built on the same backend, and stay 0 on T40. `work_done` is 0 while a picture is being encoded and 1 when idle. There are no bit rate counters.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor, timps.

**Difference from the vendor library:** OpenIMP has no input queue on T40 and T41: the encoder works on demand in `PollingStream` / `GetStream`, so `leftPics` is at most 1 and the number of waiting pictures is not a measure of load.

## Channel attributes and defaults

### IMP_Encoder_GetChnAttr

```c
int IMP_Encoder_GetChnAttr(int encChn, IMPEncoderChnAttr *attr);
```

Reads the attribute structure of a channel as it is currently stored.

**Returns:** 0 on success, -1 for an invalid channel, a NULL pointer or a channel that was not created.

The structure reflects what the Set calls stored; on T41 the rate-control and GOP members are the read-back values, and the GOP length is reported the way the vendor does: GOP length times the same-scene count (the key frame distance).

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor.

See also: [`IMP_Encoder_CreateChn`](#imp_encoder_createchn)

### IMP_Encoder_SetDefaultParam

```c
int IMP_Encoder_SetDefaultParam(IMPEncoderChnAttr *attr, IMPEncoderProfile profile, IMPEncoderRcMode rcMode, int width, int height, int fpsNum, int fpsDen, int gopLen, int maxSameSceneCnt, int quality, int bitrate);
```

Fills an attribute structure with defaults for a profile, rate-control mode, size, frame rate, GOP length, quality and bitrate.

**Parameters**

- `attr`: Structure to fill (cleared first).
- `profile`: `IMP_ENC_PROFILE_*`, for example AVC main or HEVC main.
- `rcMode`: Rate-control mode (`IMP_ENC_RC_MODE_*`, 0 to 8; JPEG accepts any).
- `width`: Picture width.
- `height`: Picture height.
- `fpsNum`: Frame rate numerator.
- `fpsDen`: Frame rate denominator.
- `gop_length`: GOP length in frames.
- `max_same_scene`: Maximum length of an unchanged scene (`uMaxSameSenceCnt`).
- `quality`: Initial QP (for FIXQP the QP itself).
- `bitrate`: Target bitrate in kbit/s. For VBR and the capped modes the maximum is set to 4/3 of it.

**Returns:** 0 on success, -1 for a NULL attribute, a size or frame rate of 0, an unknown codec type or an unknown rate-control mode (the structure is not touched then).

Start from this and then change the fields you need.

**SoC:** T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: timps.

### IMP_Encoder_GetChnEncType

```c
int IMP_Encoder_GetChnEncType(int encChn, IMPPayloadType *encType);
```

Reads the payload type (H.264, H.265 or JPEG) of a channel.

**Returns:** 0 on success, -1 for an invalid channel, a NULL pointer or a channel that was not created.

The type is an `IMPPayloadType` (`PT_H264`, `PT_H265`, `PT_JPEG`) on T21, T23 and T30 and an `IMPEncoderEncType` on the other SoCs.

**SoC:** not in the vendor API of T10, T20

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor.

## Rate control

Modes: `FIXQP` keeps one quantiser, `CBR` holds the bitrate, `VBR` lets it vary within a range, the capped modes limit
the quality-driven rate to a ceiling. Bitrate is in kbit/s in the attribute structures.

### IMP_Encoder_Get/SetChnAttrRcMode

```c
int IMP_Encoder_GetChnAttrRcMode(int encChn, IMPEncoderAttrRcMode *rcMode);
int IMP_Encoder_SetChnAttrRcMode(int encChn, IMPEncoderAttrRcMode *rcMode);
```

Reads or changes the rate-control attribute (mode and its parameters) of a created channel.

**Returns:** 0 on success, -1 for an invalid or not created channel, a NULL pointer, or a rate-control mode the SoC does not know or the codec refuses. On T41 the codes 0x80040001 (bad channel), 0x80040008 (channel not created) and 0x80040010 (bad argument) are used where the vendor does.

Bit rates are in kbit/s. On T31, T40 and T41 the QP values are normalised before they reach the codec.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest t30b39 2026-11-06 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor, timps.

**Difference from the vendor library:** On T21 and T23 the getter returns the values the running controller actually uses (clamped), so a read after a write can differ from what was written. On T41 the call at run time only changes the bit rate (target and maximum) and the QP window, and only when they differ from the current values; the mode, initial QP, deltas, maximum picture size and PSNR are ignored and not read back, and a FIXQP target is ignored. On a JPEG channel the T41 getter returns 0 and leaves the structure alone.

See also: [`IMP_Encoder_Get/SetChnRcAttr`](#imp_encoder_getsetchnrcattr)

### IMP_Encoder_Get/SetChnRcAttr

```c
int IMP_Encoder_SetChnRcAttr(int encChn, void *rcAttr);
int IMP_Encoder_GetChnRcAttr(int encChn, void *rcAttr);
```

Reads or sets the rate-control block of a channel through a generic pointer.

**Returns:** Declared in the header only.

OpenIMP does not implement these two calls on any SoC, so a program that uses them does not link. Use `SetChnAttrRcMode` and the other rate-control calls of this page.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: the symbol is not exported by the real vendor library: nm -D of libimp 3.12.0 shows no Get/SetChnRcAttr; only the old 3.9.0 libimp exports it and no 3.9.0 binary was available to re-check
- **T20**: the symbol is not exported by the real vendor library: nm -D of libimp 3.12.0 shows no Get/SetChnRcAttr; only the old 3.9.0 libimp exports it and no 3.9.0 binary was available to re-check
- **T21**: the symbol is not exported by the real vendor library: nm -D of libimp 1.0.33 shows no Get/SetChnRcAttr; only the old 3.9.0 libimp exports it and no 3.9.0 binary was available to re-check

### IMP_Encoder_SetChnBitRate

```c
int IMP_Encoder_SetChnBitRate(int encChn, int bitrate, int bitrateMax);
```

Changes the target and maximum bitrate of a channel without touching the other rate-control settings.

**Parameters**

- `bitrate`: Target in bit/s (not kbit/s; OpenIMP divides by 1000).
- `bitrateMax`: Upper limit in bit/s. 0 or less uses the target; in CBR mode the maximum equals the target.

**Returns:** 0 on success, -1 for an invalid or not created channel or a bitrate of 0 or less. On T41, calls with no target bitrate, with FIXQP, or with a missing maximum in a mode other than CBR are ignored and return 0.

The bitrate fields of the attribute structures (`uTargetBitRate`, `outBitRate`) are in kbit/s; this call takes bit/s.

**SoC:** T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: timps.

### IMP_Encoder_Get/SetMbRC

```c
int IMP_Encoder_GetMbRC(int encChn, int *enable);
int IMP_Encoder_SetMbRC(int encChn, int enable);
```

Switches macroblock-level rate control on or off for a created channel. When on, the quantiser can change inside a picture to hold the picture budget.

**Parameters**

- `channel`: Channel number.
- `enable`: 0 or 1; any other value is refused.

**Returns:** 0 on success, -1 for an invalid or not created channel, a NULL pointer or an enable value other than 0 and 1.

On T21 and T23 the switch is passed to the macroblock rate control of the Helix encoder; its default is chosen with the `OPENIMP_EPRC_MBRC` variable. On the other SoCs that have the call the value is stored and read back. Only on the legacy encoder API (T10, T20, T21, T23, T30); T31, T40 and T41 do not have the call.

**SoC:** not in the vendor API of T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅○ | ✅ | ✅ | ✅ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231

Used by: raptor.

### IMP_Encoder_Get/SetSuperFrameCfg

```c
int IMP_Encoder_GetSuperFrameCfg(int encChn, IMPEncoderSuperFrmCfg *config);
int IMP_Encoder_SetSuperFrameCfg(int encChn, const IMPEncoderSuperFrmCfg *config);
```

Configures what happens when a single picture gets much larger than planned (a super frame): the size thresholds for I and P pictures and the action.

**Returns:** 0 on success, -1 for an invalid or not created channel or a NULL pointer. T20 accepts only the modes none and re-encode, T21 only none (no super-frame control in its rate controller); other modes return -1.

The configuration is stored and read back by the getter. On T20 it is passed to the rate controller, on T23 to the encoder worker.

**SoC:** not in the vendor API of T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231

Used by: raptor.

### IMP_Encoder_Get/SetChnMaxPictureSize

```c
int IMP_Encoder_GetChnMaxPictureSize(int encChn, uint32_t *maxPictureSizeI, uint32_t *maxPictureSizeP);
int IMP_Encoder_SetChnMaxPictureSize(int encChn, uint32_t maxPictureSizeI, uint32_t maxPictureSizeP);
```

Sets or reads the largest size of an I and a P picture before the encoder lowers the quality. On T41 the sizes are in kbit and the encoder keeps both pictures at about 95 percent of the limit; on T23 one shared limit (the larger of the two) is used.

**Parameters**

- `maximum_i`: Limit for I pictures; 0 is refused (T23) or ignored (T41).
- `maximum_p`: Limit for P pictures; 0 is refused (T23) or ignored (T41).

**Returns:** 0 on success, -1 for an invalid or not created channel or when a value is 0 (T23); on T41 a value of 0 is ignored with return 0, and the codec refusing the limit gives -1. The getter exists on T23 only; it reports the shared limit for both pictures.

**SoC:** T23, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | · | ✅ |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor.

### IMP_Encoder_SetChnRcTrigLevel

```c
int IMP_Encoder_SetChnRcTrigLevel(int encChn, float level, int mode);
```

Sets the trigger level and mode (new maximum QP) of the rate controller's QP-cap lift. There is no getter.

**Returns:** 0 for a valid channel (also for one that was not created), -1 for a channel number of 6 or more (the vendor limit) or an invalid one.

T10 and T20: a created H.264 channel hands the pair to the rate controller, which lifts the QP cap from the application's maximum QP to the new maximum while a GOP uses more than level times its budget (stock behaviour). The call only stores the pair: it counts from the next natural IDR, where the controller is set up again with it; the level is then rounded down to an integer from 2 to 10 and the mode is raised to the application's maximum QP and capped at 51, as the vendor does. Compared with the vendor library on cameras and against its controller code on the host. T21: the pair is stored with the stock return codes only; the vendor T21 controller has no trigger either.

**SoC:** not in the vendor API of T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅○ | ✅rt | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest case rctrig 2026-11-03 .31 (real A/B: vendor libimp 3.12.0 and OpenIMP next via LD_LIBRARY_PATH, library checked by md5 and log markers; starved CBR 640x360, 6 scenarios of 120/150 pictures ...
- **T20**: apitest case rctrig 2026-11-03 .107 (real A/B: vendor libimp 3.12.0 and OpenIMP next via LD_LIBRARY_PATH, library checked by md5 and log markers; starved CBR 640x360, 6 scenarios of 120/150 pictures ...
- **T21**: apitest t2xcov 2026-10-29 .24 (return codes as stock: idle channel 0, channel 99 -1; the pair is kept; the vendor 1.0.33 controller never reads it, host oracle with five different pairs on seven scenarios: 0 differences ...
- **T23**: apitest agg62 2026-10-31 .30 (API round trip, no visible effect expected)
- **T30**: apitest T30X b67 2026-11-12 (vendor 1.0.5 and OpenIMP on the same camera, one power cycle, 0 oopses): enchelp_t23: idle channel 0, channel 99 -1, vendor and open identical

### IMP_Encoder_GetChnAveBitrate

```c
int IMP_Encoder_GetChnAveBitrate(int encChn, IMPEncoderStream *stream, int frames, double *bitrate);
```

Averages the bitrate over a number of streams that you pass in one by one.

**Parameters**

- `stream`: A stream just fetched; its pack sizes are added up.
- `frames`: Window length in streams; when that many have been counted the average is published and the window restarts.
- `bitrate`: Receives the result in kbit/s (a double on T40 and T41, an int on the others).

**Returns:** 0 on success, -1 for an invalid channel, a NULL pointer or `frames` of 0 or less.

**SoC:** only in the vendor API of T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | · | · |

Tested (tool, date, camera, what was checked):

- **T31**: apitest rc3gaps2 2026-10-27 .26

Used by: timps.

### IMP_Encoder_SetFrameRelease

```c
int IMP_Encoder_SetFrameRelease(int encChn, int num, int den);
```

Stores a ratio (num/den of a frame interval) at which the vendor library hands the source frame back before the encoder has finished with it.

**Returns:** 0 on success. T31 and T40: -1 for an invalid or not created channel. T41: 0x80040001 for a channel of 8 or more, 0x80040008 for a channel that was not created.

OpenIMP always returns each capture frame as soon as the hardware encoder has consumed it, so the stored ratio has no effect.

**SoC:** T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅○ | ✅○ | ✅ |

Tested (tool, date, camera, what was checked):

- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

**Difference from the vendor library:** Stored only; the early release of the vendor library is not needed here.

## GOP, key frames and frame rate

### IMP_Encoder_Get/SetChnFrmRate

```c
int IMP_Encoder_GetChnFrmRate(int encChn, IMPEncoderFrmRate *rate);
int IMP_Encoder_SetChnFrmRate(int encChn, const IMPEncoderFrmRate *rate);
```

Reads or changes the output frame rate of a created channel.

**Parameters**

- `rate`: Frame rate as numerator and denominator; either value 0 is refused.

**Returns:** 0 on success, -1 for an invalid or not created channel, a NULL pointer, a zero numerator or denominator, or when the codec refuses the rate. On T41 the codes 0x80040001, 0x80040008 and 0x80040010 are used where the vendor does.

The call takes effect at run time; the output time stamps restart at the next picture. On T21, T23 and T30 the functions take only the channel and the rate; on T31, T40 and T41 the header declares an additional, unused third argument. Keep the rate at or below the FrameSource rate.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor.

### IMP_Encoder_Get/SetGOPSize

```c
int IMP_Encoder_GetGOPSize(int encChn, IMPEncoderGOPSizeCfg *cfg);
int IMP_Encoder_SetGOPSize(int encChn, const IMPEncoderGOPSizeCfg *gop);
```

Reads or sets the GOP length - the number of pictures between two key frames - through the legacy `IMPEncoderGOPSizeCfg` structure.

**Parameters**

- `gop`: Structure holding `gopsize`.

**Returns:** 0 on success, -1 for a NULL pointer, a `gopsize` of 0 or less, or an invalid or not created channel (T20 getter: -1 for a channel that was not created).

The setter changes the maximum GOP length of the channel (the same value `SetChnGopLength` changes). A short GOP recovers faster after packet loss, a long one gives a smaller stream. The legacy structure exists on T10, T20, T21, T23 and T30; T31, T40 and T41 use `SetChnGopLength`.

**SoC:** not in the vendor API of T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231

Used by: raptor.

### IMP_Encoder_Get/SetChnGopAttr

```c
int IMP_Encoder_GetChnGopAttr(int encChn, IMPEncoderGopAttr *gopAttr);
int IMP_Encoder_SetChnGopAttr(int encChn, IMPEncoderGopAttr *gopAttr);
```

Reads or sets the GOP attributes of a channel.

**Returns:** 0 on success, -1 for an invalid or not created channel or a NULL pointer; on T41 an error from the channel check, and the encoder result on Set.

T23 and T30 only carry the GOP length (the maximum GOP of the rate-control attribute); Get zeroes the rest of the structure. On T41 Set stores the attribute without a range check and applies it when `uGopLength` is non-zero, combined with the same-scene count (`uMaxSameSenceCnt`).

**SoC:** T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

### IMP_Encoder_SetChnGopLength

```c
int IMP_Encoder_SetChnGopLength(int encChn, int gopLength);
```

Changes the GOP length of a created channel and applies it to the running encoder.

**Returns:** 0 on success, an error for an invalid or not created channel or a length of 0 or less (T41: a length of 0 or less returns 0 without applying anything).

On T41 the length is combined with the same-scene count of the GOP attribute (`uMaxSameSenceCnt`), so the key frame distance is length times that count; a length of 0 or less is stored without being applied and returns 0. On T23 and T30 the length is the maximum GOP of the rate-control attribute.

**SoC:** T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

### IMP_Encoder_RequestIDR

```c
int IMP_Encoder_RequestIDR(int encChn);
```

Asks the encoder to make the next picture a key frame (IDR), with fresh parameter sets.

**Returns:** 0 on success, -1 for an invalid or not created channel. On a JPEG channel the call does nothing and returns 0.

Use it when a new client connects, or after a loss.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor, timps.

### IMP_Encoder_Get/SetGDRCfg

```c
int IMP_Encoder_GetGDRCfg(int encChn, IMPEncoderGDRCfg *cfg);
int IMP_Encoder_SetGDRCfg(int encChn, const IMPEncoderGDRCfg *cfg);
```

Sets or reads gradual decoder refresh, which refreshes the picture in slices over several frames instead of one large key frame.

**Parameters**

- `cfg`: `IMPEncoderGDRCfg`: `enable`, `gdrCycle` (frames between refreshes) and `gdrFrames` (frames one refresh is spread over).

**Returns:** 0 on success; -1 for an invalid channel, a NULL pointer (Set) or a channel that is not created.

With `enable` set, a `gdrCycle` outside 3 to 65535 becomes 120 and a `gdrFrames` outside 2 to 10 becomes 6. Setting `enable` to 0 switches it off. Get returns the values as stored. `Encoder_RequestGDR` starts one refresh on demand.

**SoC:** T23, T32, T33 (#480)

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30

### IMP_Encoder_RequestGDR

```c
int IMP_Encoder_RequestGDR(int encChn, int gdrFrames);
```

Starts a gradual refresh cycle (GDR) of the given number of frames: instead of one IDR picture the channel refreshes the picture over those frames.

**Parameters**

- `encChn`: Channel number.
- `gdrFrames`: Number of frames of the cycle, 2 to 10.

**Returns:** 0 on success; -1 for a bad channel, a channel that was not created, or a frame count outside 2 to 10.

T23 only; the request is passed to the encoder with the frame control of the next picture. Checked in the userspace audit only.

**SoC:** T23, T32, T33 (#480)

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30

### IMP_Encoder_Get/SetChangeRef

```c
int IMP_Encoder_GetChangeRef(int encChn, int *bEnable);
int IMP_Encoder_SetChangeRef(int encChn, int bEnable);
```

Reads or sets the switch for changing the reference picture.

**Returns:** The setter returns 0 for a created channel and -1 for one that does not exist (T20: -1 also for a started channel). The getter returns 0, also for a channel that does not exist (T20: -1).

On T10 and T20 (skip types H1M_FALSE and H1M_TRUE) a base picture that the rate controller asks to code again is coded a second time with the previous picture as reference and the smaller of the two tries is kept, as the vendor (docs/T20_HSKIP.md); on T20 the new value counts from the next picture, on T10 from the next rate-control set-up. On T21 the flag has no effect in the vendor either (the second try is never requested by its rate controller, docs/T21_HSKIP.md): the value is kept and read back with the vendor return codes. Other SoCs only keep the value.

**SoC:** not in the vendor API of T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅○ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: changeref 2026-11-02 .31: per-picture structure vs the vendor library on the same camera (SMART H1M_FALSE / H1M_TRUE, flag on and off, CBR): 7 / 8 list modifications against 7 / 8 (H1M_FALSE), 9+12 against 9+12 (H1M_TRUE) ...
- **T20**: changeref 2026-11-02 .107: per-picture structure vs the vendor library on the same camera (SMART H1M_FALSE / H1M_TRUE, flag on and off, CBR): flag off and CBR identical ...
- **T21**: hskip 2026-11-02 .24 vs the vendor libimp 1.0.33 on the same camera: SetChangeRef on/off identical streams in structure (0 differing pictures), as the vendor has no second try on T21 (oracle: flag never set over 6952 judge calls); apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: host test; vendor 1.0.5 behaviour matched (apitest expectation is the T20 stored value)

### IMP_Encoder_Get/SetChnHSkip

```c
int IMP_Encoder_GetChnHSkip(int encChn, IMPEncoderAttrHSkip *attr);
int IMP_Encoder_SetChnHSkip(int encChn, const IMPEncoderAttrHSkip *attr);
```

Reads or sets the hierarchical skip attribute (skip type, same-scene count and related words) of a channel.

**Returns:** 0 on success, -1 for an invalid channel, a NULL pointer, a skip type above the channel's `maxHSkipType`, or (T20 and T10 only) a channel that was never created.

T10 and T20 code the vendor reference structure (skip types N2X, N4X, HN1, H1M): base pictures predict from a long-term picture, the pictures in between are drop-able (a client that drops them still decodes), and for N1X and H1M the same-scene count sets the IDR period in GOPs. A new value starts with the next IDR picture (as the vendor), the structure needs three picture buffers for the types above N2X, and with `bEnableScenecut` a base picture of the H1M types that is larger than the last IDR picture, at a whole second, is coded again as an IDR picture (docs/T20_HSKIP.md). T21 codes the same structure in SMART rate control only (as the vendor: every other mode clears the skip attributes and sets the same-scene count to 1); N1X and N2X use three picture buffers and the encoder leaves the shared reference ring for separate pictures when a structure starts (docs/T21_HSKIP.md). On T23 the same-scene count sets the IDR period in GOPs for the skip types N1X and H1M, and a change makes the encoder code a new IDR and restart rate control; the skip reference structure itself is not coded there. On T30 the value is only stored. On an idle channel Get answers all zero (T21, T30). Reading before the channel exists is an error on T20.

**SoC:** not in the vendor API of T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: hskip 2026-11-02 .31: OEM reference structure coded (skip types 0..6, m/n, maxSameSceneCnt, run-time Set at the next IDR); per-picture structure (NAL ref_idc, slice type, frame_num, list modification, MMCO ...
- **T20**: hskip 2026-11-02 .107: OEM reference structure coded (skip types 0..6, m/n, maxSameSceneCnt, run-time Set at the next IDR); per-picture structure (NAL ref_idc, slice type, frame_num, list modification, MMCO ...
- **T21**: hskip 2026-11-02 .24 vs the vendor libimp 1.0.33 on the same camera (LD_LIBRARY_PATH, FrameSource ch0 1920x1080 15 fps, SMART 200 kbit/s, 130 pictures per scenario): per-picture structure (NAL ref_idc, slice type, frame_num, list modification, MMCO ...
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: T30X b69 2026-11-13 (audit/t30/b69, one power cycle, vendor 1.0.5 stack then OpenIMP next + b67 ko, no flash): SMART type 0 (240 pictures) against type 2 (90 pictures), per-picture H.264 structure (slice type ...

### IMP_Encoder_SetChnHSkipBlackEnhance

```c
int IMP_Encoder_SetChnHSkipBlackEnhance(int encChn, const int bBlackEnhance);
```

Sets the black enhancement flag of the skip mode.

**Returns:** -1 for an invalid channel, otherwise 0.

T10, T20 and T21: with a skip structure running, the drop-able pictures are coded as all-skip slices at QP 0 (21 bytes at 640x360, 71 bytes at 1920x1080, the decoder repeats the reference picture), from the next picture on, as the vendor; on T21 the structure runs in SMART rate control only and a black picture reaches neither the re-encode judge nor the rate controller's picture end (docs/T21_HSKIP.md). On the other SoCs OpenIMP keeps the flag in the channel attribute only, because the Helix path codes no skip structure there.

**SoC:** not in the vendor API of T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: hskip 2026-11-02 .31: black enhancement as the vendor: the drop-able pictures are all-skip slices at QP 0, 21 bytes at 640x360 as the vendor (slice data byte-identical for 635 macroblock counts under the emulator, tests/hskip) ...
- **T20**: hskip 2026-11-02 .107: black enhancement as the vendor: the drop-able pictures are all-skip slices at QP 0, 21 bytes at 640x360 as the vendor (slice data byte-identical for 635 macroblock counts under the emulator, tests/hskip) ...
- **T21**: hskip 2026-11-02 .24: black ENHANCE pictures identical to the vendor libimp on the same camera (65 pictures of 71 bytes at 1080p, QP 0, structure 0 differing pictures); decode clean, drop test clean, 0 oopses
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: T30X b69 2026-11-13 (audit/t30/b69, one power cycle, vendor 1.0.5 stack then OpenIMP next + b67 ko, no flash): SMART type 0 (240 pictures) against type 2 (90 pictures), per-picture H.264 structure (slice type ...

### IMP_Encoder_Get/SetChnFrmUsedMode

```c
int IMP_Encoder_GetChnFrmUsedMode(int encChn, IMPEncoderAttrFrmUsed *attr);
int IMP_Encoder_SetChnFrmUsedMode(int encChn, const IMPEncoderAttrFrmUsed *attr);
```

Stores or reads the frame use mode (enable, mode, times). The vendor encoder uses it to reuse or skip input frames when the source is slower than the encoder.

**Returns:** 0 on success, -1 for an invalid channel or a NULL pointer.

OpenIMP paces every channel at its frame rate, so the setting is only stored and read back. It can be set before or after `CreateChn`.

**SoC:** not in the vendor API of T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231

## Quantiser, regions and picture quality

### IMP_Encoder_SetChnQp

```c
int IMP_Encoder_SetChnQp(int encChn, int iQP);
```

Fixes the quantiser (QP) of the channel to one value for I, P and B pictures.

**Returns:** 0 on success, -1 for an invalid or not created channel or a QP outside 0 to 51.

**SoC:** T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | · | · |

Tested (tool, date, camera, what was checked):

- **T31**: apitest rc3gaps2 2026-10-27 .26

### IMP_Encoder_SetChnQpBounds

```c
int IMP_Encoder_SetChnQpBounds(int encChn, int minQp, int maxQp);
```

Sets the lowest and highest quantiser the rate control may use.

**Parameters**

- `minQp`: Lowest QP, lower means better quality.
- `maxQp`: Highest QP (51 at most).

**Returns:** 0 on success, -1 for an invalid or not created channel, a minimum below 0, a maximum above 51, or a minimum above the maximum. On T41 values of 0 or less are ignored and return 0.

On T41 the values are clamped to what the hardware accepts.

**SoC:** T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: timps.

### IMP_Encoder_SetChnQpBoundsPerFrame

```c
int IMP_Encoder_SetChnQpBoundsPerFrame(int encChn, int minQpI, int maxQpI, int minQpP, int maxQpP);
```

Sets separate QP bounds for I and P pictures.

**Returns:** 0 on success, -1 for an invalid or not created channel, or values outside 0 to 51 or a minimum above a maximum. On T41 the codes of `SetChnQpBounds` are used, and the call is silently ignored (return 0) unless all four values are above 0. Where the backend has one QP window only, the union of the two windows is applied.

**SoC:** T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

Tested (tool, date, camera, what was checked):

- **T41**: apitest t41pass 2026-11-04 .34

### IMP_Encoder_SetChnQpIPDelta

```c
int IMP_Encoder_SetChnQpIPDelta(int encChn, int delta);
```

Sets the QP difference between I and P pictures.

**Returns:** 0 on success, -1 for an invalid or not created channel or when the codec refuses the value.

**SoC:** T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | · | · |

Tested (tool, date, camera, what was checked):

- **T31**: apitest rc3gaps2 2026-10-27 .26

Used by: timps.

### IMP_Encoder_SetChnInitQP

```c
int IMP_Encoder_SetChnInitQP(int encChn, uint32_t initQP);
```

Sets the quantiser of the first picture (T23).

**Returns:** 0 on success, -1 for an invalid channel or a QP outside 1 to 51.

**SoC:** T23

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30

### IMP_Encoder_Get/SetQpgMode

```c
int IMP_Encoder_GetQpgMode(int encChn, IMPEncoderQpgMode *mode);
int IMP_Encoder_SetQpgMode(int encChn, const IMPEncoderQpgMode *mode);
```

Selects the quantiser generator mode (`ENC_QPG_CLOSE` to `ENC_QPG_SASM_TAB`, 0 to 7).

**Returns:** 0 on success, -1 for an invalid or not created channel, a NULL pointer or a mode outside 0 to 7. T21 does not check the range and returns 0 for a channel that does not exist, as the vendor library does.

The mode is stored and read back. On T23 it is passed to the encoder worker; on T21 nothing reads it.

**SoC:** only in the vendor API of T21, T23, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | ✅○ | ✅ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231

Used by: raptor.

### IMP_Encoder_Get/SetChnROI

```c
int IMP_Encoder_GetChnROI(int encChn, IMPEncoderROICfg *config);
int IMP_Encoder_SetChnROI(int encChn, const IMPEncoderROICfg *config);
```

Defines up to eight regions of interest (index 0 to 7) in which the picture is coded with a different quantiser.

**Parameters**

- `config`: Index of the region, enable flag, relative or absolute QP and the rectangle.

**Returns:** 0 on success, -1 for an invalid or not created channel, a NULL pointer or an index of 8 or more. A non-H.264 channel accepts the call and ignores it. On T23 a channel that was not created also returns 0. The T30 build refuses an enabled region with -1.

The rectangle is converted to the 16-pixel macroblock grid, so the getter returns the rounded rectangle. The relative QP range is -25 to 25, the absolute range 0 to 51; values outside are clamped (a warning is logged once). The T21 region can be turned off with `OPENIMP_T21_ROI=0`. Only on the legacy encoder API (T10, T20, T21, T23); T31, T40 and T41 use `SetChnRoiAttr`.

**SoC:** not in the vendor API of T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅+ | ✅ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231

Used by: raptor.

**Difference from the vendor library:** Better than the vendor on T21.

### IMP_Encoder_Get/SetChnRoiAttr

```c
int IMP_Encoder_GetChnRoiAttr(int encChn, IMPEncoderRoiAttr *roiAttr);
int IMP_Encoder_SetChnRoiAttr(int encChn, IMPEncoderRoiAttr *roiAttr);
```

Sets or reads the ROI windows (several regions, each with a QP value) of an H.264 channel; the windows go into the macroblock QP table from the next picture on.

**Returns:** 0 on success, -1 for an invalid or not created channel, a NULL pointer, a channel that is not H.264, or when the encoder refuses the windows (H.265, absolute QP, a window outside the picture). Get returns the stored attribute.

On T40 the function can be switched off with `OPENIMP_T40_ROI=0`; see the status row for what the hardware does with the table.

**SoC:** T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅+ |

Tested (tool, date, camera, what was checked):

- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

**Difference from the vendor library:** Better than the vendor on T41.
See [Beyond the Vendor](Beyond-the-Vendor): [New in RC1 (since the 2026-10-06 state)](Beyond-the-Vendor#new-in-rc1-since-the-2026-10-06-state).

### IMP_Encoder_SetChnMapRoi

```c
int IMP_Encoder_SetChnMapRoi(int encChn, IMPEncoderMapRoiAttr *pstMapRoi);
```

Sets a region of interest from a map with one entry per macroblock; H.264 channels only.

**Returns:** 0 on success, -1 for an invalid or not created channel, a NULL pointer, a channel that is not H.264, or when the encoder refuses the map.

The map is copied. On T40 the function can be switched off with `OPENIMP_T40_ROI=0`.

**SoC:** T40, T41, T32, T33 (#480)

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅+ |

Tested (tool, date, camera, what was checked):

- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

**Difference from the vendor library:** Better than the vendor on T41.

### IMP_Encoder_Get/SetChnColor2Grey

```c
int IMP_Encoder_GetChnColor2Grey(int encChn, IMPEncoderColor2GreyCfg *config);
int IMP_Encoder_SetChnColor2Grey(int encChn, const IMPEncoderColor2GreyCfg *config);
```

Makes the encoder code an H.264 picture without colour (the chroma plane is neutral), which saves bits at night.

**Returns:** 0 on success, -1 for an invalid or not created channel or a NULL pointer.

The enable flag is stored and read back. On T10, T20 and T21 it is applied from the next IDR picture on, and only on an H.264 channel; on T23 it is passed to the encoder worker.

**SoC:** T10, T20, T21, T23, T30, T32, T33 (#480)

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231

Used by: raptor.

### IMP_Encoder_Get/SetChnDenoise

```c
int IMP_Encoder_GetChnDenoise(int encChn, IMPEncoderAttrDenoise *config);
int IMP_Encoder_SetChnDenoise(int encChn, const IMPEncoderAttrDenoise *config);
```

Reads or sets the encoder-side noise filter (type and the QP values for I and P pictures).

**Returns:** 0 on success. -1 for an invalid channel or a NULL pointer; the setter on T23 and the other SoCs also -1 for a channel that was not created (T20 and T21: 0). The setter on T30 returns -1 for a filter type other than 0 when the channel was created with denoise enabled.

The on/off switch of the filter is the one given at channel creation; the setter changes only the type and the QP values. T20 and T21 check the combination of values in the same way as the vendor library. On T10 and T20 the 3.9.0 names `Get/SetChnH264Denoise` are the same functions.

**SoC:** T10, T20, T21, T23, T32, T33 (#480)

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231

Used by: raptor.

### IMP_Encoder_Get/SetChnDemask

```c
int IMP_Encoder_GetChnDemask(int encChn, IMPEncoderAttrDemask *attr);
int IMP_Encoder_SetChnDemask(int encChn, const IMPEncoderAttrDemask *attr);
```

Sets or reads the demask attribute (enable and auto flags, count, threshold): a control loop that lowers the ISP sharpness step by step while the encoder's QP is above the threshold and raises it again afterwards.

**Returns:** 0 on success, -1 for an invalid channel or a NULL pointer.

Valid before and after `CreateChn`, which copies the same block in from the rate-control attribute. Every H.264 picture compares the QP of the previous picture with the threshold; while the strategy is active the ISP sharpness steps down by 0x14 per picture to 0, otherwise up to the application's own `IMP_ISP_Tuning_SetSharpness` value, with a hold of the count and a one-step hysteresis. Disabling at run time restores the application's sharpness at once. The auto flag is not supported (as the vendor). The 3.9.0 names `Get/SetChnH264Demask` are the same functions (docs/T20_DEMASK.md).

**SoC:** T10, T20

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | · | · | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest case demask 2026-11-02 .31 (vendor library and OpenIMP, 7 scenarios, ioctl shim; OpenIMP 7/7)
- **T20**: apitest case demask 2026-11-02 .107 (vendor library and OpenIMP, 7 scenarios + 3.9.0 names, ioctl shim; 7/7 EQUAL, 6 of 7 identical to the vendor per picture)
- **T21**: the symbol is not exported by the real vendor library: nm -D of libimp 1.0.33 shows no Get/SetChnDemask; only the old 3.9.0 libimp exports it and no 3.9.0 binary was available to re-check

### IMP_Encoder_Get/SetChnH264Demask

```c
int IMP_Encoder_GetChnH264Demask(int encChn, IMPEncoderAttrDemask *attr);
int IMP_Encoder_SetChnH264Demask(int encChn, const IMPEncoderAttrDemask *attr);
```

The 3.9.0 names of `Get/SetChnDemask`: the same functions (one symbol), same attribute.

**Returns:** As `Get/SetChnDemask`: 0 on success, -1 for an invalid channel or a NULL pointer.

Exported by the older 3.9.0 vendor library only; OpenIMP exports them as aliases of `Get/SetChnDemask`. The 3.9.0 channel-attribute layout of `CreateChn` is not provided.

**SoC:** T10, T20

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | · | · | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: same function as Set/GetChnDemask (alias; the T10 ran the ChnDemask name)
- **T20**: apitest case demask DEMASK_OLDNAME=1 2026-11-02 .107 (36 controls equal, read-back ok)
- **T21**: the symbol is not exported by the real vendor library: nm -D of libimp 1.0.33 shows no Get/SetChnH264Demask; only the old 3.9.0 libimp exports it and no 3.9.0 binary was available to re-check

### IMP_Encoder_Get/SetChnH264Denoise

```c
/* IMP_Encoder_GetChnH264Denoise: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_Encoder_SetChnH264Denoise: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

The 3.9.0 names of `Get/SetChnDenoise`: the same functions (one symbol), same attribute.

**Returns:** As `Get/SetChnDenoise`.

Exported by the older 3.9.0 vendor library only; OpenIMP exports them as aliases of `Get/SetChnDenoise`. The 3.9.0 channel-attribute layout of `CreateChn` is not provided.

**SoC:** T10, T20

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | · | · | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: alias of Set/GetChnDenoise (enc area 2026-11-01 .31)
- **T20**: alias of Set/GetChnDenoise (enc area 2026-11-01 .107)
- **T21**: the symbol is not exported by the real vendor library: nm -D of libimp 1.0.33 shows no Get/SetChnH264Denoise; only the old 3.9.0 libimp exports it and no 3.9.0 binary was available to re-check

### IMP_Encoder_Get/SetChnCrop

```c
int IMP_Encoder_GetChnCrop(int encChn, IMPEncoderCropCfg *cfg);
int IMP_Encoder_SetChnCrop(int encChn, const IMPEncoderCropCfg *cfg);
```

Sets or reads the crop window (x, y, w, h and an enable flag) at the encoder input of an H.264 channel.

**Returns:** 0 on success, -1 for an invalid or not created channel, a NULL pointer, a window that leaves the encoded picture, or on Set any of x, y, w, h being odd.

Get on a non-H.264 channel returns zero values. The window is passed to the running encoder. On T10, T20 and T21 (exported by the vendor library without a header) x, y, w and h must be multiples of 16 (any other value is -1, also with enable 0), a channel that was never created answers 0 and does nothing, and an enabled window must be non-empty and inside the picture. The window is the visible rectangle of the stream: it is written as frame cropping into the SPS, applied between two pictures, and the next picture is an IDR. Only H.264 channels; JPEG channels answer 0 without effect.

**SoC:** T10, T20, T21, T23, T32, T33 (#480)

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest issue357 2026-11-01 .31 (crop 16,16 576x320 read back, SPS visible size 576x320, misaligned/outside/NULL/bad channel -1, crop off restores; stream of the cropped window decodes clean with ffmpeg strict mode and VA-API, 45 frames ...
- **T20**: apitest issue357 2026-11-01 .107 (crop 16,16 576x320 read back, SPS visible size 576x320, misaligned/outside/NULL/bad channel -1, crop off restores; stream of the cropped window decodes clean with ffmpeg strict mode and VA-API, 45 frames ...
- **T21**: apitest issue357 2026-11-01 .24 (crop 16,16 576x320 read back, SPS visible size 576x320, misaligned/outside/NULL/bad channel -1, crop off restores; stream of the cropped window decodes clean with ffmpeg strict mode and VA-API, 45 frames ...
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: T30X b62 2026-11-12 (T30X lab camera, one power cycle, vendor stack then open stack by runtime swap, apitest enc, sc4236, binary 04bedc26): crop 16,16 576x320 read back, SPS visible size 576x320 (was 640x360), x=8 / outside the picture / chn 99 -1, NULL -1 ...

**Difference from the vendor library:** T10, T20, T21: the vendor library hands the window to its closed encoder in macroblock units; OpenIMP crops through the SPS of its own Helix encoder (the stream decodes to the window size). The coded picture is still the whole macroblock-aligned picture.

### IMP_Encoder_SetChnResizeMode

```c
int IMP_Encoder_SetChnResizeMode(int encChn, int en);
```

Stores the resize mode (0 or 1) of the channel.

**Returns:** 0 on success, -1 for an invalid channel or a value other than 0 or 1.

**SoC:** T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T30**: T30X b62 2026-11-12 (T30X lab camera, one power cycle, vendor stack then open stack by runtime swap, apitest enc, sc4236, binary 04bedc26): on 0, off 0, value 5 0 (any non-zero = on), chn 99 -1: PASS on open and vendor ...
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

### IMP_Encoder_MappingTransform

```c
/* IMP_Encoder_MappingTransform: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Remaps a QP map through a table of up to 16 entries (used by `SetChnMapRoi`).

**Returns:** 0 on success; 0x80040010 for NULL, 0x80040002 for a table longer than 16 or a map entry above 16.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_SetChnQpgAIEnable

```c
/* IMP_Encoder_SetChnQpgAIEnable: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Enables the AI-driven QP grouping of a channel; must be called before the channel is created.

**Returns:** 0 on success; 0x80040001 for a channel of 16 or more, 0x80040004 once the channel exists.

T32 / T33: stored; the HERA encoder does not use it yet (cell cache).

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_SetMotionQualityEnable

```c
/* IMP_Encoder_SetMotionQualityEnable: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Enables the motion-quality mode of a channel; must be called before the channel is created.

**Returns:** 0 on success; 0x80040001 for a channel of 16 or more, 0x80040004 once the channel exists.

T32 / T33: stored; not used by the HERA encoder yet (cell cache).

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

## H.264 and H.265 options

### IMP_Encoder_Get/SetH264TransCfg

```c
int IMP_Encoder_GetH264TransCfg(int encChn, IMPEncoderH264TransCfg *config);
int IMP_Encoder_SetH264TransCfg(int encChn, const IMPEncoderH264TransCfg *config);
```

Reads or sets the H.264 chroma QP index offset.

**Returns:** 0 on success, -1 for an invalid or not created channel, a NULL pointer or an offset outside -12 to 12. The T30 build accepts only an offset of 0.

The offset applies from the next IDR picture on (written into the picture parameter set). Stored and read back on T23 and T30; T10, T20 and T21 follow the vendor library (see the SoC notes).

**SoC:** T10, T20, T21, T23, T32, T33 (#480)

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅+ | ✅ | ✅ | ✅ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest case transcfg 2026-11-02 .31 (vendor library 3.12.0 and OpenIMP on the same camera: return codes and read-backs equal; the vendor codes the offset in the PPS only and the picture shifts colour, OpenIMP keeps the PPS at 0; see note)
- **T20**: apitest case transcfg 2026-11-02 .107 (vendor library 3.12.0 and OpenIMP on the same camera: return codes, read-backs and the PPS offsets of the streams equal; see note)
- **T21**: apitest case transcfg 2026-11-02 .24 (vendor library 1.0.33 and OpenIMP on the same camera: return codes, read-backs and the PPS offsets of the streams equal; see note)
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231

Used by: raptor.

**Difference from the vendor library:** T21 (docs/T21_H264TRANS.md, as the vendor library 1.0.33): a channel number of 6 or more is -1; a channel that does not exist (not created, destroyed, JPEG) answers 0 on Set (nothing happens) and 0 on Get with the structure zeroed; Get returns the offset the encoder codes with now, so a Set shows only after the next IDR picture; a value outside -12..12 is accepted (0) and coded as -12 or 12. T10 and T20 (docs/T21_H264TRANS.md, as the vendor library 3.12.0): the same Set semantics, but Get never shows the offset (zeroed structure with intraTransMode = interTransMode = 1, returns 0). T10: the PPS keeps offset 0 (the vendor T10 codes the offset in the PPS only and the decoded chroma shifts; the T10 hardware cannot apply it). Better than the vendor on T10.
See [Beyond the Vendor](Beyond-the-Vendor): [Behaviour that differs from the vendor (better or deviating on purpose)](Beyond-the-Vendor#behaviour-that-differs-from-the-vendor-better-or-deviating-on-purpose).

### IMP_Encoder_Get/SetH265TransCfg

```c
int IMP_Encoder_GetH265TransCfg(int encChn, IMPEncoderH265TransCfg *config);
int IMP_Encoder_SetH265TransCfg(int encChn, const IMPEncoderH265TransCfg *config);
```

Reads or sets the H.265 chroma QP offsets for Cb and Cr. Stored and read back on T30; dropped on T21 and T23.

**Returns:** 0 on success. -1 for an invalid channel or a NULL pointer; on T30 also a channel that was not created or an offset outside -12 to 12. T21 and T23 check only channel and pointer, store nothing, and the getter returns zeros.

**SoC:** T20, T21, T23, T32, T33 (#480)

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | ✅○ | ✅○ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T30**: T30X b63 2026-11-12 (lab camera, open stack by runtime swap, libimp 0c3ea363 = next 28b43c10 + claude/t30-399 2e4cd57a + claude/t30-hskip, apitest enc with OPENIMP_T30_H265=1): H.265 GetH265TransCfg cr -3 cb -3, SetH265TransCfg round trip PASS ...

Used by: raptor.

### IMP_Encoder_SetChnEntropyMode

```c
int IMP_Encoder_SetChnEntropyMode(int encChn, IMPEncoderEntropyMode mode);
```

Chooses CAVLC or CABAC for H.264. It can be called before the channel is created, in which case the mode is used at creation.

**Returns:** 0 on success, -1 for an invalid channel or any mode other than CAVLC or CABAC; otherwise the result of the encoder when the channel already exists.

**SoC:** T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | · | · |

Tested (tool, date, camera, what was checked):

- **T31**: apitest rc3gaps2 2026-10-27 .26

### IMP_Encoder_Get/SetChnSeiAttr

```c
int IMP_Encoder_GetChnSeiAttr(int encChn, IMPEncoderSeiAttr *SeiAttr);
int IMP_Encoder_SetChnSeiAttr(int encChn, IMPEncoderSeiAttr *SeiAttr);
```

Sets or reads a user-data SEI message (a 16-byte UUID and up to 128 bytes of data) that the encoder writes into the stream before intra pictures or before every picture.

**Returns:** 0 on success, -1 for an invalid or not created channel, a JPEG channel, a NULL pointer, or a missing UUID or data pointer when the mode is not `NONE`.

A `userDataSize` above 128 is cut to 128 in your structure (and logged). The mode `ALL` writes the SEI before every picture, `INTRA` and any other non-zero value before intra pictures only. OpenIMP copies the UUID and data, so your buffers can change afterwards. Get returns the stored attribute.

**SoC:** T40 only; the T41 vendor library has no such call.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | · |

Tested (tool, date, camera, what was checked):

- **T40**: apitest t40pass 2026-11-04 .184

**Difference from the vendor library:** On IDR pictures of T40 the SEI may be left out, because the header area holds the parameter sets twice.

### IMP_Encoder_InsertUserData

```c
int IMP_Encoder_InsertUserData(int encChn, void *data, uint32_t size);
```

Inserts user data into the stream before the next picture, as a user_data_unregistered SEI message (H.264 channels only).

**Parameters**

- `data`: Bytes to insert.
- `size`: Length in bytes.

**Returns:** 0 on success; -1 for a NULL pointer, a size of 0 or more than 1024 bytes, a channel that does not exist or is not H.264 (T20, T21, T23, T30).

The data goes into the channel's user-data cache (the number and size of the payloads come from `userData.maxUserDataCnt` / `maxUserDataSize` in the channel attribute, two payloads in the vendor library) and is written in front of the next picture; the application finds it in the next frames of the stream. Checked with the API test on T10, T20, T21 and T23.

**SoC:** T10, T20, T21, T23, T32, T33 (#480)

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231 ; b62 2026-11-12: H.265 vendor finds the SEI, open did not (#399); b63 2026-11-12 (libimp 0c3ea363 with claude/t30-399): H.264 and H.265 PASS on open (prefix SEI found in the next 30 frames) ...

### IMP_Encoder_Get/Setframelossthd

```c
int IMP_Encoder_Getframelossthd(int encChn, uint32_t *framelossthd);
int IMP_Encoder_Setframelossthd(int encChn, uint32_t framelossthd);
```

Reads or sets the frame loss threshold in bytes (T23). The value is kept for the getter.

**Returns:** 0 on success, -1 for an invalid or not created channel or a NULL pointer.

**SoC:** T23

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T23**: apitest case fisheye (FISHEYE_LOSSTHD) 2026-11-12 T23 Jooan A6M (sc1a4t, open stack, OpenIMP native Helix libimp from /tmp), 640x360 CBR 512 kbit/s [15,45], GOP 40, 90 pictures: Setframelossthd 6740 -> 0, Get 6740 ...

### IMP_Encoder_SetMultiSectionMode

```c
int IMP_Encoder_SetMultiSectionMode(int mode, int size, int cnt);
```

Splits the encoder memory into `cnt` sections of `size` KiB. Kept only on T23: the values are recorded, nothing is allocated differently.

**Returns:** 0 on success, -1 for mode 0, a size or count of 0 or less, and (as the vendor library) -1 once the encoder module is initialised, i.e. after the first encoder group or channel was created. Modes above 2 count as 1.

**SoC:** T23

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T23**: apitest case multisection_t23 2026-11-12 .30

### IMP_Encoder_GetH264Vui

```c
/* IMP_Encoder_GetH264Vui: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the VUI fields of an H.264 channel's sequence parameter set (aspect ratio, timing, video signal type, bitstream restriction).

**Returns:** 0 on success; 0x80040001 for a channel of 16 or more, 0x80040010 for a NULL pointer, 0x80040008 for a channel that does not exist. On an H.265 channel 0 and the structure is left alone.

After SetH264Vui the getter shows the new values only from the next IDR picture on, as vendor libimp 2.0.2.1.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_SetAutoVui

```c
/* IMP_Encoder_SetAutoVui: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Switches the automatic VUI video signal on or off: while on, the encode loop follows the ISP colour gamut of the frames and updates the VUI of the channel when it changes.

**Returns:** 0 on success; 0x80040001 for a channel of 16 and more, 0x80040008 for a channel that is not created.

On a gamut change (first frame included) the VUI is read, video_signal_type_present 1, full range 1 unless the gamut is a limited one, colour_description_present 1, matrix 5 (BT601) / 9 (BT2020) / 1 are set (colour primaries and transfer 1 on the first update) and written back as by SetH264Vui / SetH265Vui, i.e. effective at the next IDR. T32 only; the T32 SPS now carries the colour description (the T33 2.0.2.1 vendor library does not write it).

**SoC:** T32

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

See also: [`IMP_Encoder_SetH264Vui`](#imp_encoder_seth264vui), [`IMP_Encoder_SetH265Vui`](#imp_encoder_seth265vui)

### IMP_Encoder_SetH264Vui

```c
/* IMP_Encoder_SetH264Vui: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the VUI of an H.264 channel; it goes into the SPS of the next IDR picture.

**Returns:** As GetH264Vui.

As vendor libimp 2.0.2.1 (QEMU stream comparison, #480): the aspect ratio comes from `sar_width`/`sar_height` (both set: written with the table index, e.g. 4:3 = 14, else 255 and the SAR; the flag and idc fields are not used); format and full range are taken while `video_signal_type_present_flag` is set and the signal type is written when they differ from the default (format 5, limited range); the colour description is never written; `bitstream_restriction_flag` writes the restriction with max_dec_frame_buffering 1. Timing stays the channel's frame rate.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_GetH265Vui

```c
/* IMP_Encoder_GetH265Vui: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the VUI fields of an H.265 channel's sequence parameter set.

**Returns:** As GetH264Vui; on an H.264 channel 0 and the structure is left alone.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_SetH265Vui

```c
/* IMP_Encoder_SetH265Vui: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the VUI of an H.265 channel; it goes into the SPS of the next IDR picture (aspect ratio flag and idc as given, video signal type, bitstream restriction; no colour description), as vendor libimp 2.0.2.1.

**Returns:** As GetH264Vui.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_GetSrdCfg

```c
/* IMP_Encoder_GetSrdCfg: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the static-scene bitrate reduction (SRD) setting of an H.265 channel.

**Returns:** 0 on success; 0x80040001, 0x80040010 (NULL), 0x80040008 (no channel), 0x80040080 on an H.264 or JPEG channel.

OpenIMP stores the setting (the getter shows it from the next IDR on, as the vendor); the HERA engine is not programmed with it yet.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_SetSrdCfg

```c
/* IMP_Encoder_SetSrdCfg: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the static-scene bitrate reduction (SRD) of an H.265 channel (enable, level 0 to 3).

**Returns:** As GetSrdCfg; the level is not checked (as the vendor).

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_GetMotionQuality

```c
/* IMP_Encoder_GetMotionQuality: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the motion-quality optimisation setting (enable, level 0 to 3).

**Returns:** 0 on success; 0x80040001, 0x80040010 (NULL), 0x80040008 (no channel), 0x80048000 when SetMotionQualityEnable was not called before CreateChn (the structure is left alone).

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_SetMotionQuality

```c
/* IMP_Encoder_SetMotionQuality: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the motion-quality optimisation; stored only (not applied to the encoder yet).

**Returns:** As GetMotionQuality; 0x80040002 for a level above 3.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_SetChnQpgAI

```c
/* IMP_Encoder_SetChnQpgAI: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Hands an AI foreground/background map to the channel's QP generation; stored only (not applied to the encoder yet).

**Returns:** 0 on success; 0x80040001, 0x80040010 (NULL), 0x80040008 (no channel), 0x80048000 without SetChnQpgAIEnable before CreateChn, 0x80040080 on a JPEG channel.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_GetPskipCfg

```c
/* IMP_Encoder_GetPskipCfg: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the adaptive P-skip setting (enable, maximum skip frames, bitrate threshold in percent).

**Returns:** 0 on success; 0x80040001, 0x80040010 (NULL), 0x80040008 (no channel).

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_SetPskipCfg

```c
/* IMP_Encoder_SetPskipCfg: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the adaptive P-skip mode. T32 / T33: applied to the H.264 encoder like the vendor (threshold from the bit rate, enable, request, maximum frames); H.265 skipped pictures are not coded yet.

**Returns:** As GetPskipCfg; 0x80040002 (setting kept) for a maximum below 1 or a negative threshold; enable 0 switches it off and keeps the other fields.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_RequestPskip

```c
/* IMP_Encoder_RequestPskip: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Asks for a P-skip picture; on T32 / T33 the request is taken and cleared by the next H.264 picture (H.265 not yet).

**Returns:** 0 on success; 0x80040001, 0x80040008 (no channel).

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

## JPEG

### IMP_Encoder_Get/SetJpegeQl

```c
int IMP_Encoder_GetJpegeQl(int encChn, IMPEncoderJpegeQl *attr);
int IMP_Encoder_SetJpegeQl(int encChn, IMPEncoderJpegeQl *attr);
```

Sets or reads the user quantisation table level of a JPEG channel.

**Returns:** 0 on success, -1 for an invalid channel or a NULL pointer.

On T21, T23, T30 and T41 the setting is passed to the running JPEG encoder and also kept for channels created later; elsewhere it is only stored. Get returns the stored value.

**SoC:** not in the vendor API of T31, T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | · | · | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T41**: apitest t41pass 2026-11-04 .34

### IMP_Encoder_SetAvpuJpegQp

```c
int IMP_Encoder_SetAvpuJpegQp(int encChn, int jpegQp);
```

Sets the JPEG quality (0 to 100) of a JPEG channel from the next picture on (T41).

**Returns:** 0 on success. The vendor codes 0x80040001 (channel 8 or more), 0x80040002 (quality above 100, or the channel is not a JPEG channel) and 0x80040008 (channel not created).

**SoC:** T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

Tested (tool, date, camera, what was checked):

- **T41**: apitest t41pass 2026-11-04 .34

### IMP_Encoder_Get/SetJpegQp

```c
int IMP_Encoder_GetJpegQp(int encChn, int *jpegQp);
int IMP_Encoder_SetJpegQp(int encChn, int jpegQp);
```

Sets or reads the quantiser of a JPEG channel (T32).

**Parameters**

- `encChn`: Channel number.
- `jpegQp`: Quantiser 0 to 98, higher means better quality. `Get` receives the stored value.

**Returns:** 0 on success, -1 for an invalid channel, a NULL pointer (`Get`) or a value outside 0 to 98 (`Set`).

The value is used for pictures coded after the call. A picture that does not fit the stream buffer is coded again with a lower quality.

**SoC:** T32

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_SetJpegBsSize

```c
int IMP_Encoder_SetJpegBsSize(uint32_t jpegBsSize);
```

Sets the stream buffer size used for JPEG channels created afterwards (T32).

**Parameters**

- `jpegBsSize`: Size in bytes, rounded up to a multiple of 4096. 0 selects the default, which scales with the picture area.

**Returns:** Always 0.

A buffer size given in the channel attributes takes precedence. Channels that already exist keep their buffer.

**SoC:** T32

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_InputJpege

```c
int IMP_Encoder_InputJpege(uint8_t *src, uint8_t *dst, int src_w, int src_h, int q, int *stream_length);
```

Encodes one NV12 picture to a baseline JPEG without an encoder channel. The chroma plane follows directly after the `src_w * src_h` luma bytes.

**Parameters**

- `src`: Source picture, NV12, luma plane followed by the interleaved chroma plane.
- `dst`: Output buffer. There is no capacity argument, so it must hold the worst case.
- `src_w`: Width. T41: multiple of 32. T23: even.
- `src_h`: Height. T41: multiple of 8. T23: even.
- `q`: Quality 1 to 100; any other value gives 75.
- `stream_length`: Receives the JPEG size in bytes (0 on failure).

**Returns:** 0 on success, -1 for a NULL pointer, a size outside the limits above, or an encoder failure.

On T41 the picture is coded by the software JPEG encoder; the vendor library ignores `q` there, OpenIMP honours it. On T23 the Helix hardware codes the picture, with the software encoder as a fallback, and the quality scales the quantisation tables.

**SoC:** T23, T32, T33, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | · | ✅ |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30
- **T41**: apitest t41pass 2026-11-04 .34

Used by: timps.

## Unbound encoding of own frames (YUV interface)

The encoder can be used without FrameSource: `YuvInit` creates an encoder context, `YuvEncode` encodes one frame
you supply, `YuvExit` frees the context. The `_Ex` variants use an integer handle instead of a pointer.

### IMP_Encoder_InputJpege_Ex

```c
int IMP_Encoder_InputJpege_Ex(uint8_t *src, uint8_t *dst, int src_w, int src_h, int q, int *stream_length);
```

Client side of the multi-process JPEG request (T32, T33; queue 0x12354645): a picture in reserved memory is encoded by the server process.

**Returns:** 0 with `*stream_length` set; -1 without a server or when the server fails (the OpenIMP multi-process server still answers failed on T32/T33; the in-process `InputJpege` encodes).

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

Tested (tool, date, camera, what was checked):

- **T41**: apitest t41pass 2026-11-04 .34 .32

### IMP_Encoder_YuvInit

```c
int IMP_Encoder_YuvInit(void **h, int inWidth, int inHeight, IMPEncoderYuvIn *encIn);
```

Creates an encoder context for frames supplied by the application, without a FrameSource channel.

**Parameters**

- `h`: Receives the context handle.
- `inWidth`: Frame width. T40/T41: multiple of 16. T23: even (the native T23 encoder also needs a multiple of 16).
- `inHeight`: Frame height. T40/T41: multiple of 8. T23: even.
- `encIn`: Codec type, rate control, frame rate and GOP length (`IMPEncoderYuvIn`). T23 accepts H.264 only.

**Returns:** 0 on success, -1 for a NULL argument, an unsupported size or type, no free context, or when the encoder cannot be created. T40/T41 provide a limited number of simultaneous contexts.

On T40 and T41 the context runs the same codec as a bound channel, so rate control and GOP behave the same. On T41 a user buffer given in `encIn` has to come from `VbmAlloc`.

**SoC:** T23, T32, T33, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: timps.

**Difference from the vendor library:** 
See [Beyond the Vendor](Beyond-the-Vendor): [Extensions an application can use or detect](Beyond-the-Vendor#extensions-an-application-can-use-or-detect).

### IMP_Encoder_YuvEncode

```c
int IMP_Encoder_YuvEncode(void *h, IMPFrameInfo frame, IMPEncoderYuvOut *encOut);
```

Encodes one frame with the context and copies the finished stream into the caller's buffer.

**Parameters**

- `h`: Context from `YuvInit`.
- `frame`: Frame description with physical and virtual address of an NV12 picture (`IMPFrameInfo`, passed by value).
- `encOut`: Output buffer `outAddr`; on entry `outLen` is the capacity (0 = unchecked on T40/T41), on return the length of the access unit.

**Returns:** 0 on success, -1 for an invalid handle, a missing output buffer, a frame the encoder cannot use, an encode failure, no stream within 2 seconds (T40/T41), or a stream larger than the given capacity. `outLen` is 0 after a failure on T40/T41.

Use frame memory from `VbmAlloc` where possible. On T40/T41 a frame outside reserved memory, or whose chroma plane follows a luma plane of exactly `width * height` bytes, is copied into the layout the encoder reads. On T23 the frame size and dimensions must match the context, and `outLen` must be non-zero on entry.

**SoC:** T23, T32, T33, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: timps.

**Difference from the vendor library:** A picture that does not fit the output buffer fails with -1 and `outLen` 0, instead of writing past the buffer.

### IMP_Encoder_YuvExit

```c
int IMP_Encoder_YuvExit(void *h);
```

Destroys the context and frees its resources.

**Returns:** 0 on success, -1 for an invalid or NULL handle.

**SoC:** only in the vendor API of T23, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: timps.

### IMP_Encoder_YuvRequestIDR

```c
int IMP_Encoder_YuvRequestIDR(void *h);
```

Makes the next frame of the context a key frame.

**Returns:** 0 on success, -1 for a NULL handle or when the encoder refuses the request.

**SoC:** T23

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30

Used by: timps.

### IMP_Encoder_YuvGetCrop

```c
int IMP_Encoder_YuvGetCrop(void *h, IMPEncoderCropCfg *cfg);
```

Reads the crop of a context (T23).

**Returns:** 0 on success, -1 for a NULL handle or pointer or when the crop cannot be read.

**SoC:** T23

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30

### IMP_Encoder_YuvSetCrop

```c
int IMP_Encoder_YuvSetCrop(void *h, IMPEncoderCropCfg *cfg);
```

Sets a crop rectangle on a context (T23). All values must be even and the rectangle inside the picture; the margins between rectangle and the 16-aligned picture edge must stay below 510 pixels.

**Returns:** 0 on success, -1 for a NULL handle or pointer, an odd value, a rectangle outside the picture, a margin of 510 pixels or more, or when the encoder refuses it.

**SoC:** T23

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30

### IMP_Encoder_YuvInit_Ex

```c
int IMP_Encoder_YuvInit_Ex(int *h, int inWidth, int inHeight, IMPEncoderYuvIn *encIn);
```

Same as `YuvInit`, but returns a small integer handle (0 to 7) instead of a pointer. In OpenIMP it works only in the process that owns the encoder.

**Returns:** 0 on success, -1 on the errors of `YuvInit`, when all 8 handles are in use, or in a process without the encoder (errno ENOTSUP).

T32 and T33: a client of the multi-process encoder server (`MultiProcessInit` in another process, System V message queue 0x24861357); -1 when no server runs. The OpenIMP server still answers these requests with "failed"; use the in-process calls on T32/T33.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

Tested (tool, date, camera, what was checked):

- **T41**: apitest t41pass 2026-11-04 .34 .32

### IMP_Encoder_YuvEncode_Ex

```c
int IMP_Encoder_YuvEncode_Ex(int h, IMPFrameInfo frame, IMPEncoderYuvOut *encOut);
```

Same as `YuvEncode` with an integer handle.

**Returns:** The result of `YuvEncode`; -1 for an unknown handle or in a process without the encoder (errno ENOTSUP).

T32 and T33: see `YuvInit_Ex`.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

Tested (tool, date, camera, what was checked):

- **T41**: apitest t41pass 2026-11-04 .34 .32

### IMP_Encoder_YuvExit_Ex

```c
int IMP_Encoder_YuvExit_Ex(int h);
```

Same as `YuvExit` with an integer handle; the handle is free for reuse afterwards.

**Returns:** The result of `YuvExit`; -1 for an unknown handle or in a process without the encoder (errno ENOTSUP).

T32 and T33: see `YuvInit_Ex`.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

Tested (tool, date, camera, what was checked):

- **T41**: apitest t41pass 2026-11-04 .34 .32

### IMP_Encoder_VbmAlloc

```c
void *IMP_Encoder_VbmAlloc(uint32_t size, uint32_t align);
```

Allocates a physically contiguous buffer from reserved memory that the YUV and JPEG interfaces can read.

**Parameters**

- `size`: Size in bytes.
- `align`: Alignment in bytes: 0 or a power of two up to 4096.

**Returns:** Pointer to the buffer, or NULL for a size of 0, a larger alignment, a non-power-of-two alignment, or when no memory is left.

**SoC:** only in the vendor API of T23, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: timps.

### IMP_Encoder_VbmFree

```c
void IMP_Encoder_VbmFree(void *vaddr);
```

Frees a buffer from `VbmAlloc`. A NULL pointer is ignored.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

**SoC:** only in the vendor API of T23, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: timps.

### IMP_Encoder_VbmV2P

```c
intptr_t IMP_Encoder_VbmV2P(intptr_t vaddr);
```

Converts a virtual address of such a buffer to its physical address. Returns 0 for an address the allocator does not own.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

**SoC:** only in the vendor API of T23, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: timps.

### IMP_Encoder_VbmP2V

```c
intptr_t IMP_Encoder_VbmP2V(intptr_t paddr);
```

Converts the physical address of a `VbmAlloc` buffer back to the virtual one. Returns 0 for a physical address of 0.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

**SoC:** only in the vendor API of T23, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

### IMP_Encoder_VbmAlloc_Ex

```c
void *IMP_Encoder_VbmAlloc_Ex(uint32_t size, uint32_t align);
```

Allocation for the secondary-process interface. In OpenIMP the same as `VbmAlloc`, but only in the process that owns the encoder; elsewhere it returns NULL (errno ENOTSUP).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

T32 and T33: a client of the multi-process server (queue 0x12345678): NULL when no server runs; the server allocates with `VbmAlloc` and frees the buffers of a client process that ended.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

Tested (tool, date, camera, what was checked):

- **T41**: apitest t41pass 2026-11-04 .34 .32

### IMP_Encoder_VbmFree_Ex

```c
void IMP_Encoder_VbmFree_Ex(void *vaddr);
```

Free for the secondary-process interface. In OpenIMP the same as `VbmFree`, but only in the process that owns the encoder; elsewhere it does nothing.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

T32 and T33: see `VbmAlloc_Ex`; nothing happens without a server.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

Tested (tool, date, camera, what was checked):

- **T41**: apitest t41pass 2026-11-04 .34 .32

### IMP_Encoder_MultiProcessInit

```c
/* IMP_Encoder_MultiProcessInit: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Starts the multi-process encoder server in this process (T32, T33): reserved-memory allocation for client processes (`VbmAlloc_Ex`), release of the buffers of ended clients, and the YUV / JPEG request queues.

**Returns:** 0 on success, 0x80040080 after `IMP_System_Init` (call it before), 0x80042000 when a server thread cannot start.

YUV and JPEG requests are still answered failed by this server; the in-process `YuvInit` / `InputJpege` work on T32/T33.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

See also: [`IMP_Encoder_MultiProcessExit`](#imp_encoder_multiprocessexit)

### IMP_Encoder_MultiProcessExit

```c
/* IMP_Encoder_MultiProcessExit: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Stops the server threads of `MultiProcessInit`.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_SetChnQpgAI_Yuv

```c
/* IMP_Encoder_SetChnQpgAI_Yuv: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Hands a QP-grouping (QpgAI) map to the unbound YUV encoder context.

**Parameters**

- `h`: Context handle from `YuvInit`.
- `q`: Map size and mode (`IMPEncoderQpgAICfg`); the map is copied.

**Returns:** 0 on success (also for a context that is neither H.264 nor H.265, as the vendor); 0x80040010 for a NULL handle; 0x80040002 for a NULL map with a size or a foreign handle.

T32 / T33: the map is stored per handle but, as on bound channels, not applied to the macroblock QP yet.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_SetChnQpgAIEnable_Yuv

```c
/* IMP_Encoder_SetChnQpgAIEnable_Yuv: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

The same flag for the unbound YUV encoder (no return value).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_SetMotionQualityEnable_Yuv

```c
/* IMP_Encoder_SetMotionQualityEnable_Yuv: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

The motion-quality flag of the unbound YUV encoder (no return value).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_SetMotionQuality_Yuv

```c
/* IMP_Encoder_SetMotionQuality_Yuv: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Motion-quality mode of the unbound YUV encoder (mode 2 selects the strong setting).

**Returns:** Always 0.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

## Memory, buffer sharing and pools

### IMP_Encoder_Get/SetMaxStreamCnt

```c
int IMP_Encoder_GetMaxStreamCnt(int encChn, int *cnt);
int IMP_Encoder_SetMaxStreamCnt(int encChn, int cnt);
```

Sets or reads how many output streams a channel may hold.

**Parameters**

- `channel`: Channel number.
- `count`: 1 to 16.

**Returns:** -1 for an invalid channel or a count outside 1 to 16. On T31, T40 and T41 the setter also fails with -1 once the channel is created.

Call the setter before `CreateChn` on T31, T40 and T41.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T10**: apitest agg63 2026-10-31 .31
- **T20**: apitest agg63 2026-10-31 .107
- **T21**: apitest agg63 2026-10-31 .24
- **T23**: apitest agg47 2026-10-26 .30
- **T30**: apitest T30X lab 2026-11-03 .231
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor.

### IMP_Encoder_Get/SetStreamBufSize

```c
int IMP_Encoder_GetStreamBufSize(int encChn, int *size);
int IMP_Encoder_SetStreamBufSize(int encChn, int size);
```

Sets or reads the size, in bytes, of the stream buffer of a channel.

**Returns:** -1 for an invalid channel, a size of 0 or less, or a channel that is already created.

Set it before `CreateChn`; it should hold several key frames at your bitrate.

**SoC:** T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

### IMP_Encoder_SetbufshareChn

```c
int IMP_Encoder_SetbufshareChn(int encChn, int shareChn);
```

Records which channel a JPEG channel should share its buffers with.

**Parameters**

- `shareChn`: The video channel to share with.

**Returns:** 0 on success; an error code for a channel or share channel number that is out of range.

In OpenIMP the value is only stored; a channel always has its own buffers. When the JPEG channel is created and the share channel does not hold a video encoder yet, OpenIMP logs a warning (the vendor library fails there) and goes on.

**SoC:** T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: prudynt, raptor.

### IMP_Encoder_SetAvpuBsShare

```c
int IMP_Encoder_SetAvpuBsShare(bool enAvpuBs, uint32_t avpuBsSize);
```

Switches one shared bitstream buffer for all H.264 and H.265 channels created while it is on, instead of a private stream buffer per channel.

**Returns:** 0, except an allocation failure (error code 0x80040100). A channel whose stream buffer does not fit in the shared one fails at `CreateChn` with 0x80048008.

Call it with `enAvpuBs` set before `CreateChn`; `avpuBsSize` is the buffer size in bytes (0 selects the default of about 2.3 MB). Turn it off after the channels are destroyed. While it is on, each channel keeps 2 streams by default and the pictures are handed out from heap copies (`phyAddr` is 0).

**SoC:** T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

Tested (tool, date, camera, what was checked):

- **T41**: apitest t41pass 2026-11-04 .34 .32

### IMP_Encoder_SetRdBufShare

```c
int IMP_Encoder_SetRdBufShare(int encChn, int enable);
```

Stores the flag for sharing the reference/reconstruction buffer ring of a channel (set before creating the channel).

**Returns:** 0 on success, -1 for an invalid channel or a channel that already exists.

Kept only: the T23 hardware encoder follows the environment variable `OPENIMP_REF_SHARE` (unset means on, the vendor default).

**SoC:** T23

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅rt | · | · | · | · |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg62 2026-10-31 .30 (API round trip, no visible effect expected)

### IMP_Encoder_SetIvpuBsSize

```c
int IMP_Encoder_SetIvpuBsSize(uint32_t ivpuBsSize);
```

Sets the size of the bitstream buffer of the second hardware unit (T41). OpenIMP encodes JPEG on the CPU, so the value only limits the size of the JPEG that `InputJpege` returns.

**Returns:** 0 on success, 0x80040002 for a size of 0, 0x80040040 when called after the system was initialised (`IMP_System_Init`).

Call it before `IMP_System_Init`.

**SoC:** T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

Tested (tool, date, camera, what was checked):

- **T41**: apitest t41pass 2026-11-04 .34 .32

### IMP_Encoder_SetPoolSize

```c
int IMP_Encoder_SetPoolSize(int size);
```

Sets the size of the encoder bitstream pool. On T30 it sets the bitstream buffer (1920 * 1080 bytes unless set); on the other SoCs the value is only kept.

**Returns:** 0 on success, -1 for a size of 0 or less.

### IMP_Encoder_Get/SetPool

```c
int IMP_Encoder_GetPool(int encChn);
int IMP_Encoder_SetPool(int encChn, int poolId);
```

Records which memory pool the channel is bound to, or reads it back (-1 = none).

**Parameters**

- `encChn`: Channel number.
- `poolId`: Pool id, or -1 for none.

**Returns:** The setter returns 0, or -1 for an invalid channel or an id below -1; the getter returns the id, or -1 for an invalid channel.

**SoC:** T23, T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | ✅ | ✅ |

Tested (tool, date, camera, what was checked):

- **T23**: apitest agg47 2026-10-26 .30
- **T31**: apitest rc3gaps2 2026-10-27 .26
- **T40**: apitest t40pass 2026-11-04 .184
- **T41**: apitest t41pass 2026-11-04 .34

Used by: raptor.

**Difference from the vendor library:** In OpenIMP a pool is a name only: every channel takes its buffers from the one common memory arena, so the id changes nothing about where buffers come from.

### IMP_Encoder_ClearPoolId

```c
int IMP_Encoder_ClearPoolId(int encChn);
```

Removes the pool binding (`SetPool`) from every encoder channel; the channel number argument is unused.

**Returns:** 0.

**SoC:** T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | · | · |

Tested (tool, date, camera, what was checked):

- **T31**: apitest agg61 2026-10-31 .26

### IMP_Encoder_SetJpegMultiSectionMode

```c
/* IMP_Encoder_SetJpegMultiSectionMode: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Lets the JPEG encoder write its bitstream in sections (mode < 4, section size); only before `IMP_System_Init`.

**Returns:** 0 on success; 0x80040080 after `IMP_System_Init`, 0x80040002 for a mode of 4 or more.

T32 / T33: applied like the vendor: mode on = the JPEG engine stops at section boundaries, mode off = one buffer of `SetJpegBsSize` bytes and a picture over that limit is dropped with an error (the vendor aborts the process).

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

## Other

### IMP_Encoder_KernEnc_Stop

```c
/* IMP_Encoder_KernEnc_Stop: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Kernel encoder (T32, T33): stops it through `/dev/kern_enc`. No kernel module of the T32/T33 cameras creates that node.

**Returns:** 0 on success, 0x80048000 when `/dev/kern_enc` cannot be opened or refuses the request.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_KernEnc_GetStatus

```c
/* IMP_Encoder_KernEnc_GetStatus: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Kernel encoder: whether the channel is enabled (`*enable`).

**Returns:** 0 on success, 0x80048000 without `/dev/kern_enc` or when it refuses.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_KernEnc_Release

```c
/* IMP_Encoder_KernEnc_Release: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Kernel encoder: releases the streams of a channel.

**Returns:** 0 on success, 0x80040001 for a channel of 16 or more, 0x80048000 without `/dev/kern_enc`.

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_KernEnc_GetStream

```c
/* IMP_Encoder_KernEnc_GetStream: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Kernel encoder: the next stream of a channel.

**Returns:** 0x80040001 for a channel of 16 or more, 0x80048000 without `/dev/kern_enc`; behind an existing node OpenIMP does not map the kernel stream buffer yet (0x80048000).

**SoC:** T32, T33

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

### IMP_Encoder_Get/SetFisheyeEnableStatus

```c
int IMP_Encoder_GetFisheyeEnableStatus(int encChn, int *enable);
int IMP_Encoder_SetFisheyeEnableStatus(int encChn, int enable);
```

Sets or reads the fisheye flag of a channel. On T10 and T20 the flag changes how the encoder treats its region of interest: the ROI table of every picture is cleared (an application ROI from `SetChnROI` is lost) and on IDR pictures and at every whole second of the frame rate the top-left 64x32 pixels are coded at QP 15 or better. On the other SoCs the flag is stored only.

**Returns:** 0 on success, -1 for an invalid channel, a NULL pointer (Get), or (Set) a channel that has already been created.

Set it before the channel is created; `CreateChn` hands it to the encoder. T10/T20 (docs/T20_FISHEYE.md): the region follows the vendor encoder; OpenIMP keeps the H.264 limit of 25 between neighbouring macroblock QPs, so at a slice QP above 40 the region QP is raised to the slice QP minus 25.

**SoC:** T10 to T31 and T40 (effect on T10 and T20, none by design on T21); the T41 vendor library has no such call.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest case fisheye 2026-11-02 .31 (vendor library and OpenIMP on the same camera, 6 scenarios of 100 pictures; region QPs equal per picture in the FixQP and ROI scenarios, see note)
- **T20**: apitest case fisheye 2026-11-12 .107 (vendor 3.12.0 and OpenIMP, FixQP 30, GOP 10, 40 pictures, 640x360): the vendor's own detector (check_watermark ...
- **T21**: apitest case fisheye 2026-11-02 .24 (vendor library 1.0.33 and OpenIMP on the same camera, 7 scenarios of 100 pictures: no region and no ROI effect with the flag in either library; the vendor T21 hardware path never reads the i264e table, see note) ...
- **T23**: apitest case fisheye 2026-11-12 T23 Jooan A6M (sc1a4t, open stack, OpenIMP native Helix libimp from /tmp), 640x360 FixQP 30, GOP 40, 15 fps, 100 pictures per scenario, macroblock QPs from the dump (tools/fisheye_mbqp.py): flag on: Set before CreateChn 0 ...
- **T30**: apitest enc T30X b62 2026-11-10 and b65 2026-11-11 (vendor 1.0.5 and OpenIMP): Set on a created channel -1 (stock refuses), idle channel set 1 -> get 1, set 0 -> get 0, identical on both ...
- **T31**: 2026-11-12 .26: devcheck 4000/4000 byte-exact on the camera CPU (vendor 1.1.6 5.4.0 build); apitest case fisheye with OpenIMP: avpu_watermark runs on every IDR (trace: frame 0 and 5, 640x368 plane) ...
- **T40**: 2026-11-12 .184: devcheck 4000/4000 byte-exact on the camera CPU (vendor 1.3.1, fused madd.s); no stream run

**Difference from the vendor library:** T21 (docs/T21_FISHEYE.md): the vendor library builds the same table, but its T21 hardware path never reads it, so the stream shows no region; OpenIMP's T21 does the same: no region 0, and the application's ROI table is dropped while the flag is set. Channel numbers of 6 and above are -1 on T21, as the vendor.

### IMP_Encoder_EnableAllNCUDenoise

```c
int IMP_Encoder_EnableAllNCUDenoise(void);
```

NCU denoise exists on CPU ids 3..5 only and needs the NCU parameter set of the tuning bin; on T23 and T30 the call logs and fails, the NCU path itself is not implemented (#144, #416).

**Returns:** -1 on T23, T30 (as the vendor, T30X b67), T21, T20 and T10.

**SoC:** not in the vendor API of T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅○ | ✅○ | ✅○ | ✅○ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: RE 2026-11-16 (#629, vendor libimp 3.12.0, T10 = T20 binary md5 da38e940): IMP_Encoder_EnableAllNCUDenoise (0x4e000) returns -1 unless get_ncu_params() (0x55638) holds a parameter set; that set is loaded only by init_ncu_params() (0x57c00 ...
- **T20**: RE 2026-11-16 (#629, vendor libimp 3.12.0, T10 = T20 binary md5 da38e940): IMP_Encoder_EnableAllNCUDenoise (0x4e000) returns -1 unless get_ncu_params() (0x55638) holds a parameter set; that set is loaded only by init_ncu_params() (0x57c00 ...
- **T21**: vendor T21 1.0.33 (0x4c6a0): the NCU denoise exists for CPU ids 3..5 only; on a T21 both calls log and return -1, as OpenIMP (#629): vendor no-op, matched.
- **T23**: vendor T23 1.3.0: both calls return -1 (no NCU), as OpenIMP (#629): vendor no-op, matched.
- **T30**: apitest/extras T30X b68 2026-11-13 (audit/t30/b68, one power cycle, vendor 1.0.5 stack then OpenIMP next c3319ab1 libimp + b67 ko, no flash, 0 oopses in su/encx): encx enchelp_t23: vendor -1 and open -1 (no ncu_sc4236.bin, stock behaviour) ...

### IMP_Encoder_DisableAllNCUDenoise

```c
int IMP_Encoder_DisableAllNCUDenoise(void);
```

NCU denoise exists on CPU ids 3..5 only and needs the NCU parameter set of the tuning bin; on T23 and T30 the call logs and fails, the NCU path itself is not implemented (#144, #416).

**Returns:** -1 on T23, T30 (as the vendor, T30X b67), T21, T20 and T10.

**SoC:** not in the vendor API of T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅○ | ✅○ | ✅○ | ✅○ | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: RE 2026-11-16 (#629, vendor libimp 3.12.0, T10 = T20 binary md5 da38e940): IMP_Encoder_DisableAllNCUDenoise (0x4e1cc) returns -1 unless get_ncu_params() (0x55638) holds a parameter set; that set is loaded only by init_ncu_params() (0x57c00 ...
- **T20**: RE 2026-11-16 (#629, vendor libimp 3.12.0, T10 = T20 binary md5 da38e940): IMP_Encoder_DisableAllNCUDenoise (0x4e1cc) returns -1 unless get_ncu_params() (0x55638) holds a parameter set; that set is loaded only by init_ncu_params() (0x57c00 ...
- **T21**: vendor T21 1.0.33 (0x4c6a0): the NCU denoise exists for CPU ids 3..5 only; on a T21 both calls log and return -1, as OpenIMP (#629): vendor no-op, matched.
- **T23**: vendor T23 1.3.0: both calls return -1 (no NCU), as OpenIMP (#629): vendor no-op, matched.
- **T30**: apitest/extras T30X b68 2026-11-13 (audit/t30/b68, one power cycle, vendor 1.0.5 stack then OpenIMP next c3319ab1 libimp + b67 ko, no flash, 0 oopses in su/encx): encx enchelp_t23: vendor -1 and open -1 (no ncu_sc4236.bin, stock behaviour) ...

### IMP_Encoder_PadFrame

```c
/* IMP_Encoder_PadFrame: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Hands a processed copy of a captured frame (with a release callback) to the encoder. While pad frames are enabled with `SetPadFrameAttr`, every captured frame is encoded from the pad frame that matches it instead, and a captured frame without one is not encoded.

**Returns:** 0 when the frame was queued (also for a channel that is registered and started but not created, as stock). -1, with the release callback called, for an invalid channel, a NULL frame, a channel that is not registered or not started, pad frames not enabled, or a full queue after one frame interval.

The pad frame uses the encoder input layout (luma width x height rounded up to 16, chroma behind it). Matching follows the stock arithmetic: in time-stamp mode a pad frame is taken when its time stamp is within the tolerance of the capture, a newer one waits, an older one is released. The time stamp sits at +0x28 of the frame on T23 and at +0x20 on T10, T20 and T21. Device-tested on T10, T20 and T21: free mode encodes the pad frames (a black pad frame cost 26 to 51 bytes against 1000 to 8000 for the scene), stale frames in time-stamp mode are refused and released, nothing stays in flight after `DestroyChn`.

**SoC:** T10, T20, T21, T23, T32, T33 (#480)

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅rt | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest t2xcov 2026-10-29 .31 (case padframe_t23: free mode encodes the pad frames, scene 1032 B, black pad frames 51 B; stale frames in time-stamp mode are refused and released)
- **T20**: apitest t2xcov 2026-10-29 .107 (case padframe_t23: free mode encodes the pad frames, scene 3120 B, black pad frames 39 B; stale frames in time-stamp mode are refused and released)
- **T21**: apitest t2xcov 2026-10-29 .24 (case padframe_t23: free mode encodes the pad frames, scene 8132 B, black pad frames 26 B; stale frames in time-stamp mode are refused and released)
- **T23**: apitest agg62 2026-10-31 .30 (API round trip, no visible effect expected)
- **T30**: apitest T30X b67 2026-11-12 (vendor 1.0.5 and OpenIMP on the same camera, one power cycle, 0 oopses): padframe_t23: vendor and open PASS; difference by design: stock vendor hands pad frames back (0 black pad frames encoded, 99 released) ...

### IMP_Encoder_SetPadFrameAttr

```c
/* IMP_Encoder_SetPadFrameAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Switches pad frames on or off for an H.264 channel and stores the 32-byte attribute: word 1 selects time-stamp matching (0 takes the next pad frame), words 2 and 3 are the tolerance.

**Returns:** 0 on success, -1 for an invalid channel (6 or more on T10, T20 and T21, 9 or more on T23).

**SoC:** T10, T20, T21, T23, T32, T33 (#480)

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅rt | ✅ | · | · | · |

Tested (tool, date, camera, what was checked):

- **T10**: apitest t2xcov 2026-10-29 .31 (case padframe_t23: free mode encodes the pad frames, scene 1032 B, black pad frames 51 B; stale frames in time-stamp mode are refused and released)
- **T20**: apitest t2xcov 2026-10-29 .107 (case padframe_t23: free mode encodes the pad frames, scene 3120 B, black pad frames 39 B; stale frames in time-stamp mode are refused and released)
- **T21**: apitest t2xcov 2026-10-29 .24 (case padframe_t23: free mode encodes the pad frames, scene 8132 B, black pad frames 26 B; stale frames in time-stamp mode are refused and released)
- **T23**: apitest agg62 2026-10-31 .30 (API round trip, no visible effect expected)
- **T30**: T30X b61 2026-11-12 (T30X lab camera, one power cycle, vendor stack then open stack by runtime swap, open-tx-isp 0fdfacb4 + OpenIMP 4aa7e40a, apitest padframe_t23): free mode on / time-stamp mode on / off: ret 0 0 0 on vendor and open ...

### IMP_Encoder_GetChnEvalInfo

```c
int IMP_Encoder_GetChnEvalInfo(int encChn, void *info);
```

Reads the evaluation record of the most recent picture of an H.264 channel on T31: bytes of the picture, six hardware picture counters, then the slice QP and the lowest and highest QP used.

**Parameters**

- `encChn`: Channel number.
- `info`: Buffer of at least 36 bytes (8 for a JPEG channel); lay it over `IMPEncoderStreamInfo` (`IMPEncoderJpegInfo` for JPEG).

**Returns:** 0 on success, -1 for an invalid channel, a NULL pointer or a channel that was not created (errno ENOTSUP on the SoCs that do not have it). The record is 36 bytes (8 bytes for a JPEG channel) and is refreshed with every stream the encoder finishes.

Checked on a T31 camera with an AVC channel: `iNumBytes` 3993 for a 4003-byte access unit, QP 20/20/23; and a JPEG channel with 40209 bytes at quality 75.

**SoC:** T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | · | · |

Tested (tool, date, camera, what was checked):

- **T31**: apitest enc 2026-10-27 .26 (OpenIMP eb6aedda): IMPEncoderStreamInfo header layout (vendor record is shifted by 4 bytes), iNumBytes 3993 of 4003, counters sum to 640x368, QP 20/20/23; JPEG size + quality 75

Used by: raptor.

**Difference from the vendor library:** The record has the layout of `IMPEncoderStreamInfo` in the header: `iNumBytes` (entropy bytes of the picture) at offset 0, the six counters at 4 to 27, slice, minimum and maximum QP at 28, 30 and 32. The vendor 1.1.6 library copies the same data one 32-bit word later (no `iNumBytes`, every field 4 bytes earlier). This is a deliberate difference: do not apply a 4-byte compensation for the vendor shift with OpenIMP. A JPEG channel returns 8 bytes: `iNumBytes` (JPEG size) at 0 and the quality factor at 4.
