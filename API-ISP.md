# API reference: ISP (including ISP tuning)

The ISP module opens the image signal processor, registers the camera sensor and exposes the tuning interface:
exposure, white balance, colour, noise reduction, flip, crop, day/night and the statistics the ISP collects. The
calls named `IMP_ISP_Tuning_*` change the picture while the stream runs; they only work between `EnableTuning` and
`DisableTuning`.

**Typical start-up order:** `IMP_ISP_Open`, `IMP_ISP_AddSensor`, `IMP_ISP_EnableSensor`, `IMP_System_Init`, create and
enable the FrameSource channels, `IMP_ISP_EnableTuning`, then the tuning calls. Shut down in reverse order:
`DisableTuning`, `DisableSensor`, `DelSensor`, `IMP_ISP_Close`.

Many calls exist twice in the vendor library family: a plain form and a `_Sec` form (and `ISP_MultiCamera_` prefix) for
the second sensor of a dual-sensor SoC (T23, and T40 and T41 with their own `_VI` forms). The second-sensor forms are
not described separately; they take the same arguments.

**Signatures differ between SoC families.** The declarations on this page are those of the OpenIMP header, which follows
the T10 to T31 form. On T40 and T41 most tuning calls take the video input (`IMPVI_NUM num`, normally `IMPVI_MAIN`) as an
extra first argument, and the one-byte picture controls (brightness, contrast, sharpness, saturation, hue) take a pointer
to the value; check the vendor header of the SoC you build for. On T10 to T31 a failed call returns -1; T40 and T41
return their own negative codes for some failures (for example -4 for a video input number that is out of range).
On T10 to T31 every `Tuning` call made outside the `EnableTuning` / `DisableTuning` window returns -1.

Status columns: T10 T20 T21 T23 T30 T31 T40 T41. As of 2026-10-26. Part of the [API reference](API-Reference).

## Contents

- [Open, sensor and tuning session](#open-sensor-and-tuning-session) (15)
- [Exposure (AE)](#exposure-ae) (26)
- [White balance (AWB)](#white-balance-awb) (19)
- [Colour, contrast and sharpness](#colour-contrast-and-sharpness) (19)
- [Noise reduction, defog and dynamic range](#noise-reduction-defog-and-dynamic-range) (15)
- [Day/night, scene and running mode](#daynight-scene-and-running-mode) (8)
- [Flip, crop and zoom](#flip-crop-and-zoom) (12)
- [Wide dynamic range](#wide-dynamic-range) (7)
- [Autofocus statistics](#autofocus-statistics) (7)
- [Statistics and reading the ISP state](#statistics-and-reading-the-isp-state) (15)
- [OSD, masks and drawing](#osd-masks-and-drawing) (16)
- [Lens correction, bypass and raw](#lens-correction-bypass-and-raw) (9)
- [Board hooks and internals](#board-hooks-and-internals) (18)

Status symbols are those of the [feature matrix](https://lu-fi.github.io/openimp/feature-matrix.html) (API coverage tables):

- `✅` works, device-tested
- `✅+` works, device-tested, better than the vendor
- `✅rt` API round trip on device, no visible effect expected
- `✅r` works: called by the streamer on fleet cameras of this SoC that passed the fleet soak
- `✅○` vendor no-op, OpenIMP matches that
- `🔧h` implemented, host tests only (no camera run yet)
- `🔧a` really connected per static audit, no device test tracked
- `🔧+` API round trip in QEMU, no camera
- `⚠c` value only stored and read back, nothing applied
- `⚠s` returns 0 without any effect
- `❌e` exported but fails or has a known defect
- `❌` not exported by OpenIMP
- `·` function does not exist on this SoC (not in that SoC's vendor API; not a gap)
- `?` state not determined
- `📋` no OpenIMP build for this SoC yet (planned)

## Open, sensor and tuning session

### IMP_ISP_Open

```c
int IMP_ISP_Open(void);
```

Opens the ISP device (`/dev/tx-isp`, on T20 `/dev/v4l-subdev0`). Has to be the first ISP call.

**Returns:** 0 on success, -1 if the device cannot be opened (driver not loaded). On T40 and T41 a second call while the device is open returns 0.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

See also: [`IMP_ISP_Close`](#imp_isp_close)

### IMP_ISP_Close

```c
int IMP_ISP_Close(void);
```

Closes the ISP device. The sensor has to be disabled and deleted first.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

On T40 and T41 the call returns -1 while a sensor is still added or enabled or while tuning is enabled.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

See also: [`IMP_ISP_Open`](#imp_isp_open)

### IMP_ISP_AddSensor

```c
int IMP_ISP_AddSensor(IMPSensorInfo *pinfo);
```

Registers a sensor with the ISP driver and selects it. The `IMPSensorInfo` structure names the sensor and its control bus.

**Parameters**

- `pinfo`: Sensor description (`IMPSensorInfo`), with the sensor name that the driver knows (for example `gc2053`). On T40 and T41 the first argument is the video input (`IMPVI_NUM`, normally `IMPVI_MAIN`).

**Returns:** 0 on success, -1 on a NULL argument, when the ISP device is not open, when a sensor is already running (call `DisableSensor` first), when the driver refuses the registration, or when no sensor of that name is known to the driver. On T40 and T41 a second `AddSensor` without `DelSensor` also returns -1.

The sensor driver module has to be loaded first. Dual-sensor SoCs also have `IMP_ISP_AddSensor_VI(vi, pinfo)` for the second input.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

See also: [`IMP_ISP_EnableSensor`](#imp_isp_enablesensor), [`IMP_ISP_DelSensor`](#imp_isp_delsensor)

### IMP_ISP_DelSensor

```c
int IMP_ISP_DelSensor(IMPSensorInfo *pinfo);
```

Removes a registered sensor from the ISP driver.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

See also: [`IMP_ISP_AddSensor`](#imp_isp_addsensor)

### IMP_ISP_EnableSensor

```c
int IMP_ISP_EnableSensor(void);
```

Powers up the registered sensor and starts its data stream into the ISP.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Do it before `IMP_System_Init` (the usual start-up order of the vendor samples). The `_VI` form selects the sensor input on dual-sensor SoCs.

Details not yet verified.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

See also: [`IMP_ISP_DisableSensor`](#imp_isp_disablesensor)

### IMP_ISP_DisableSensor

```c
int IMP_ISP_DisableSensor(void);
```

Stops the sensor stream and powers the sensor down.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

See also: [`IMP_ISP_EnableSensor`](#imp_isp_enablesensor)

### IMP_ISP_EnableTuning

```c
int IMP_ISP_EnableTuning(void);
```

Starts the tuning session, which allows all `IMP_ISP_Tuning_*` calls.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

The vendor samples call it after the FrameSource channels are enabled. On T10 to T31 every tuning call made before it returns -1.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

See also: [`IMP_ISP_DisableTuning`](#imp_isp_disabletuning)

### IMP_ISP_DisableTuning

```c
int IMP_ISP_DisableTuning(void);
```

Ends the tuning session.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

### IMP_ISP_Tuning_Get/SetSensorFPS

```c
int IMP_ISP_Tuning_GetSensorFPS(uint32_t *fps_num, uint32_t *fps_den);
int IMP_ISP_Tuning_SetSensorFPS(uint32_t fps_num, uint32_t fps_den);
```

Sets or reads the frame rate of the sensor as a fraction.

**Parameters**

- `fps_num`: Numerator, for example 25.
- `fps_den`: Denominator, for example 1.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

On T40 and T41 the arguments are the video input and a frame-rate structure instead of two integers. Whether the sensor driver rounds the value to a supported rate was not checked, so read the value back.

Details not yet verified.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

See also: [`IMP_FrameSource_Get/SetChnAttr`](#imp_framesource_getsetchnattr)

### IMP_ISP_Tuning_GetSensorAttr

```c
int IMP_ISP_Tuning_GetSensorAttr(IMPISPSENSORAttr *attr);
```

Reads the description of the registered sensor (name, resolution, bus, frame rate range).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | ✅ | ✅ |

Used by: raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SetVideoDrop

```c
/* IMP_ISP_Tuning_SetVideoDrop: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Installs a callback that the library calls when the stream has stalled: no frame for 2 seconds, then again after 4 and 6 seconds (at most three times in a row, a new count starts when frames return).

**Parameters**

- `cb`: Callback without arguments (`void (*)(void)`); use it to restart the stream or to reboot the camera. Pass NULL to remove it.

**Returns:** 0 on success, -1 if tuning is not enabled or the monitor thread cannot start.

OpenIMP counts the frames its FrameSource hands out, and only while a channel is streaming and has a reader; a stream that was stopped on purpose is not reported. The callback runs in a library thread.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅rt | ✅rt | ✅rt | ✅rt | ? | ✅rt | ✅rt | ✅rt |

Used by: raptor.

### IMP_ISP_Get/SetDefaultBinPath

```c
/* IMP_ISP_GetDefaultBinPath: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_SetDefaultBinPath: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads the path of the ISP tuning binary (`.bin`) that the library loads at start-up.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Set it before `IMP_ISP_AddSensor`. The default directory is `/etc/sensor`.

Details not yet verified.

**SoC:** only in the vendor API of T23, T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | ✅rt | ✅ |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SwitchBin

```c
/* IMP_ISP_Tuning_SwitchBin: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Loads another tuning binary while running (for example a night set).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ❌e | · | · | ✅ | ✅rt |

Used by: prudynt.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Get/SetFrameDrop

```c
/* IMP_ISP_GetFrameDrop: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_SetFrameDrop: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads a frame drop pattern, which makes the ISP skip frames.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | ✅rt | ✅ |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Get/SetSensorRegister

```c
/* IMP_ISP_GetSensorRegister: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_SetSensorRegister: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Writes or reads a register of the sensor directly through the ISP.

**Parameters**

- `reg`: Sensor register address.
- `value`: Value to write, or the output for the read.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

For debugging and tuning only; the sensor driver does not know about changes made this way.

Details not yet verified.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅rt | ✅rt | ✅rt | ✅rt | ? | ✅ | ✅rt | ✅ |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

## Exposure (AE)

The auto exposure chooses integration time and gains to reach a brightness target. These calls read what it chose, limit it, or take it over.

### IMP_ISP_Tuning_Get/SetExpr

```c
int IMP_ISP_Tuning_GetExpr(IMPISPExpr *expr);
int IMP_ISP_Tuning_SetExpr(IMPISPExpr *expr);
```

Reads the exposure mode and integration time in use, or overrides them. `IMPISPExpr` holds the mode (auto or manual) and the integration time, in lines or in microseconds.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

A manual setting stops the auto exposure; set the mode back to auto to resume. The structure carries no gain fields. Details of the clamping were not checked.

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| 🔧a | 🔧a | ✅ | ✅ | ? | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

See also: [`IMP_ISP_Tuning_GetEVAttr`](#imp_isp_tuning_getevattr), [`IMP_ISP_Tuning_Get/SetAeComp`](#imp_isp_tuning_getsetaecomp)

### IMP_ISP_Tuning_GetEVAttr

```c
int IMP_ISP_Tuning_GetEVAttr(IMPISPEVAttr *attr);
```

Reads the exposure state into `IMPISPEVAttr`, an array of six 32-bit values. The order of the values follows the vendor library of the SoC.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Use it for telemetry; to see how bright the scene is, read `GetTotalGain`.

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | · | · |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetAeComp

```c
int IMP_ISP_Tuning_GetAeComp(int *pcomp);
int IMP_ISP_Tuning_SetAeComp(int comp);
```

Moves the brightness target of the auto exposure up or down (exposure compensation).

**Parameters**

- `comp`: Compensation. The vendor library recommends 0 to 255; 128 is the default. Higher values give a brighter picture. Measured picture brightness for comp 0, 128 and 255: 56, 105 and 245 on T20, 55, 100 and 160 on T31.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

The AE reacts slowly: on T31 allow about 30 seconds after a change. The vendor T40 and T41 libraries have no `AeComp` call; there the same effect is the `AeTargetComp` field of `Get/SetAeScenceAttr` (0 to 255, 128 neutral).

**SoC:** not in the vendor API of T21, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | · | ✅ | ? | ✅ | · | · |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

**Difference from the vendor library:** 
See [Beyond the Vendor](Beyond-the-Vendor): [New in RC1 (since the 2026-10-06 state)](Beyond-the-Vendor#new-in-rc1-since-the-2026-10-06-state).

### IMP_ISP_Tuning_Get/SetMaxAgain

```c
/* IMP_ISP_Tuning_GetMaxAgain: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
int IMP_ISP_Tuning_SetMaxAgain(uint32_t gain);
```

Limits the analogue gain the auto exposure may use.

**Parameters**

- `gain`: Maximum analogue gain in the gain unit of the ISP. The vendor T21 documentation gives 0 for 1x and 32 for 2x, which suggests a logarithmic scale; other SoCs were not checked.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Lowering it reduces noise in the dark at the price of a darker picture or longer integration time.

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | · | · |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetMaxDgain

```c
/* IMP_ISP_Tuning_GetMaxDgain: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
int IMP_ISP_Tuning_SetMaxDgain(uint32_t gain);
```

Limits the digital gain the auto exposure may use.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | · | · |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

See also: [`IMP_ISP_Tuning_Get/SetMaxAgain`](#imp_isp_tuning_getsetmaxagain)

### IMP_ISP_Tuning_Get/SetBacklightComp

```c
int IMP_ISP_Tuning_GetBacklightComp(uint32_t *pstrength);
int IMP_ISP_Tuning_SetBacklightComp(uint32_t strength);
```

Sets the strength of backlight compensation.

**Parameters**

- `strength`: Strength; the scale was not verified.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

On T41 the open driver answers -EOPNOTSUPP (the call fails instead of being accepted without effect). On T40 the value is only stored.

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetHiLightDepress

```c
int IMP_ISP_Tuning_GetHiLightDepress(uint32_t *pstrength);
int IMP_ISP_Tuning_SetHiLightDepress(uint32_t strength);
```

Sets how strongly very bright areas are held down.

**Parameters**

- `strength`: 0 switches the function off; the vendor T21 documentation gives 0 to 10 as the range.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

On T41 the open driver answers -EOPNOTSUPP. On T40 the value is only stored.

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | · | · |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetAntiFlickerAttr

```c
/* IMP_ISP_Tuning_GetAntiFlickerAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
int IMP_ISP_Tuning_SetAntiFlickerAttr(IMPISPAntiflickerAttr attr);
```

Selects the mains-flicker avoidance of the exposure control.

**Parameters**

- `attr`: On T10 to T31: `IMPISP_ANTIFLICKER_DISABLE` (0), `IMPISP_ANTIFLICKER_50HZ` (1) or `IMPISP_ANTIFLICKER_60HZ` (2), passed by value; other values return -1. On T40 and T41: the video input and a pointer to a structure with `mode` and `freq`.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Set it to the frequency of the local mains so the integration time is a multiple of the light period; with the wrong value the picture shows moving bands.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetIntegrationTime

```c
/* IMP_ISP_Tuning_GetIntegrationTime: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetIntegrationTime: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads the exposure integration time, either as a value or as a range for the auto exposure.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T21, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | · | ? | · | · | · |

Used by: timps.

**Difference from the vendor library:** On T21 the range part (upper limit of the auto exposure time) is honoured by OpenIMP; the vendor library ignores it.
See [Beyond the Vendor](Beyond-the-Vendor): [Behaviour that differs from the vendor (better or deviating on purpose)](Beyond-the-Vendor#behaviour-that-differs-from-the-vendor-better-or-deviating-on-purpose).

### IMP_ISP_Tuning_Get/SetAeAttr

```c
int IMP_ISP_Tuning_GetAeAttr(void *ae_attr);
int IMP_ISP_Tuning_SetAeAttr(void *ae_attr);
```

Reads or changes the AE attributes block (targets, speed, exposure limits) in one structure.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: prudynt, raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetAeExprInfo

```c
/* IMP_ISP_Tuning_GetAeExprInfo: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAeExprInfo: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the exposure parameter block of the AE on the newer SoCs.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | 🔧a |

### IMP_ISP_Tuning_Get/SetAeScenceAttr

```c
/* IMP_ISP_Tuning_GetAeScenceAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAeScenceAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the AE scene attributes (metering mode, target brightness and limits for a scene).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | 🔧a |

### IMP_ISP_Tuning_Get/SetAeSpeed

```c
/* IMP_ISP_Tuning_GetAeSpeed: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAeSpeed: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads how fast the auto exposure converges to a new target.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | · |

### IMP_ISP_Tuning_Get/SetAeConvergeStep

```c
/* IMP_ISP_Tuning_GetAeConvergeStep: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAeConvergeStep: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads the step size of the AE convergence.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ⚠c |

**Difference from the vendor library:** The value is stored and returned; it does not change the convergence.

### IMP_ISP_Tuning_Get/SetAeStrategy

```c
int IMP_ISP_Tuning_GetAeStrategy(IMPISPAeStrategy *strategy);
int IMP_ISP_Tuning_SetAeStrategy(IMPISPAeStrategy strategy);
```

Chooses how the exposure control splits a change between integration time and gain (`IMPISPAeStrategy`: balanced or integration-time priority).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T21, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| 🔧h | ✅ | ✅ | · | 🔧h | · | · | · |

### IMP_ISP_Tuning_Get/SetAeMin

```c
/* IMP_ISP_Tuning_GetAeMin: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAeMin: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads the lower limit of the exposure (minimum integration time and gain) of the auto exposure.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T21, T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | ✅ | ✅ | · | ✅ | · | · |

Used by: prudynt, raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetAeTargetList

```c
int IMP_ISP_Tuning_GetAeTargetList(IMPISPAETargetList *at_list);
int IMP_ISP_Tuning_SetAeTargetList(IMPISPAETargetList *at_list);
```

Sets or reads the table that maps total gain to the AE brightness target, so the target can fall in the dark.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetAeWeight

```c
/* IMP_ISP_Tuning_GetAeWeight: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAeWeight: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads the metering weights of the AE grid; zones with a higher weight count more.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetAeHist

```c
/* IMP_ISP_Tuning_GetAeHist: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAeHist: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the histogram parameters of the AE (bin thresholds and weights).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | · | · |

Used by: prudynt, raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetAeExpList

```c
/* IMP_ISP_Tuning_GetAeExpList: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAeExpList: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the exposure table (list of integration time and gain steps) the AE walks through.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | 🔧h | ✅rt |

### IMP_ISP_Tuning_AE_Get/SetROI

```c
/* IMP_ISP_Tuning_AE_GetROI: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_AE_SetROI: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads a region of interest for the exposure metering.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅rt | ✅ | ✅ | ✅ | ? | ✅ | · | · |

Used by: prudynt, raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_GetAE_IT_MAX

```c
/* IMP_ISP_Tuning_GetAE_IT_MAX: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the upper limit of the AE integration time.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: prudynt.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SetAe_IT_MAX

```c
/* IMP_ISP_Tuning_SetAe_IT_MAX: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the upper limit of the AE integration time. A short limit reduces motion blur and raises gain instead.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | 🔧a | · | 🔧a | · | · |

Used by: prudynt, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SetAeFreeze

```c
/* IMP_ISP_Tuning_SetAeFreeze: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Freezes the current exposure (non-zero) or releases it (zero).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅rt | · | ✅rt | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_SetAeAlgoFunc

```c
/* IMP_ISP_SetAeAlgoFunc: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Registers an application-supplied auto exposure algorithm, which then replaces the built-in AE. The application receives the statistics and writes exposure values back.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

The `_close` and `_internal` entries are helpers of the same registration in the vendor library.

Details not yet verified.

**SoC:** only in the vendor API of T23, T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | 🔧a | · | 🔧a | ❌ | ❌ |

### IMP_ISP_Tuning_Get/SetFaceAe

```c
/* IMP_ISP_Tuning_GetFaceAe: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetFaceAe: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the face-priority exposure, which meters on a face rectangle given by the application.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | 🔧h | ✅ |

## White balance (AWB)

### IMP_ISP_Tuning_Get/SetWB

```c
int IMP_ISP_Tuning_GetWB(IMPISPWB *wb);
int IMP_ISP_Tuning_SetWB(IMPISPWB *wb);
```

Reads or sets the white balance mode and, for manual mode, the red and blue gains.

**Parameters**

- `wb`: `IMPISPWB`: `mode` (`IMPISP_WB_MODE_AUTO` or `IMPISP_WB_MODE_MANUAL`; the field also takes the other values of the driver's white-balance mode enum, which are fixed presets), `rgain` and `bgain`. On T20 the gains are Q7 (128 is 1.0) and only the low 8 bits count.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Manual mode needs the gains in the structure; auto mode ignores them.

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| 🔧a | ✅ | ✅ | ✅ | ? | ✅ | · | · |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

**Difference from the vendor library:** On T21, auto mode could show a magenta picture in one test; open.

See also: [`IMP_ISP_Tuning_GetWB_Statis`](#imp_isp_tuning_getwb_statis)

### IMP_ISP_Tuning_GetWB_Statis

```c
int IMP_ISP_Tuning_GetWB_Statis(IMPISPWB *wb);
```

Reads the colour temperature and gains that the AWB currently uses.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_GetWB_GOL_Statis

```c
int IMP_ISP_Tuning_GetWB_GOL_Statis(IMPISPWB *wb);
```

Reads the global AWB statistics (mean R, G, B of the picture).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T21, T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | ✅ | ✅ | · | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SetWB_ALGO

```c
/* IMP_ISP_Tuning_SetWB_ALGO: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Selects the AWB algorithm variant.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ❌e | · | ✅ | · | · |

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetAwbAttr

```c
/* IMP_ISP_Tuning_GetAwbAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAwbAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the AWB attribute block of the newer SoCs.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | 🔧a |

### IMP_ISP_Tuning_Get/SetAwbWeight

```c
/* IMP_ISP_Tuning_GetAwbWeight: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAwbWeight: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads the weights of the AWB zones.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

On T23 and T31 the stock driver treats this as a no-op, and OpenIMP matches that.

Details not yet verified.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅○ | ? | ✅○ | ✅ | ✅ |

Used by: prudynt, raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetAwbZoneWeight

```c
/* IMP_ISP_Tuning_GetAwbZoneWeight: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAwbZoneWeight: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads the AWB zone weights as a zone table.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | · | · |

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetAwbHist

```c
/* IMP_ISP_Tuning_GetAwbHist: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAwbHist: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the AWB histogram parameters.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

A no-op on T23 and T31, like the stock driver.

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅○ | ? | ✅○ | · | · |

Used by: prudynt, raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetAwbClust

```c
/* IMP_ISP_Tuning_GetAwbClust: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAwbClust: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the colour clusters of the AWB (the set of grey points it accepts).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetAwbCtTrend

```c
/* IMP_ISP_Tuning_GetAwbCtTrend: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAwbCtTrend: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the trend curve that links colour temperature and the red/blue ratio.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetAwbCtTrendOffset

```c
/* IMP_ISP_Tuning_GetAwbCtTrendOffset: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAwbCtTrendOffset: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets an offset of the colour temperature trend, to shift the white balance warmer or cooler.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

### IMP_ISP_Tuning_Get/SetAwbConvergeStep

```c
/* IMP_ISP_Tuning_GetAwbConvergeStep: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAwbConvergeStep: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets how fast the AWB follows a light change.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

### IMP_ISP_Tuning_GetAWBCt

```c
/* IMP_ISP_Tuning_GetAWBCt: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the colour temperature the AWB has estimated, in Kelvin.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: prudynt, raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SetAwbCt

```c
/* IMP_ISP_Tuning_SetAwbCt: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the colour temperature for the manual white balance.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅rt | · | ✅rt | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Awb_Get/SetRgbCoefft

```c
/* IMP_ISP_Tuning_Awb_GetRgbCoefft: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_Awb_SetRgbCoefft: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the red, green and blue correction coefficients of the white balance.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Awb_Get/SetCwfShift

```c
int IMP_ISP_Tuning_Awb_GetCwfShift(IMPISPWB *isp_wb_attr);
int IMP_ISP_Tuning_Awb_SetCwfShift(IMPISPWB *isp_wb_attr);
```

Reads or sets the shift of the cool white fluorescent reference point of the AWB.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅rt | ✅rt | · | · | 🔧h | · | · | · |

### IMP_ISP_Tuning_AwbSync

```c
/* IMP_ISP_Tuning_AwbSync: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Copies the AWB result of one sensor to the other on dual-sensor boards.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_SetAwbAlgoFunc

```c
/* IMP_ISP_SetAwbAlgoFunc: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Registers an application-supplied auto white balance algorithm that replaces the built-in AWB.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | 🔧a | · | 🔧a | ❌ | ❌ |

### IMP_ISP_Tuning_Get/SetFaceAwb

```c
/* IMP_ISP_Tuning_GetFaceAwb: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetFaceAwb: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the face-priority white balance, which uses a face rectangle supplied by the application.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | 🔧h | · |

## Colour, contrast and sharpness

Simple picture controls. Brightness, contrast, saturation and sharpness are one byte; 128 is the default and the byte goes unchanged to the ISP driver (above 128 increases the effect, below decreases it).

### IMP_ISP_Tuning_Get/SetBcshHue

```c
int IMP_ISP_Tuning_GetBcshHue(unsigned char *phue);
int IMP_ISP_Tuning_SetBcshHue(unsigned char hue);
```

Sets or reads the hue rotation (one byte). The scale was not verified.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

On T40 and T41 the call takes the video input and a pointer to the byte.

Details not yet verified.

**SoC:** only in the vendor API of T23, T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | ✅rt | ✅ |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetContrast

```c
int IMP_ISP_Tuning_GetContrast(unsigned char *pcontrast);
int IMP_ISP_Tuning_SetContrast(unsigned char contrast);
```

Sets or reads the contrast, one byte, 128 is the default.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

The byte goes unchanged to the ISP driver. On T40 and T41 the call takes the video input and a pointer to the byte, and the getter returns the value the application set last (it does not read the driver).

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetSaturation

```c
int IMP_ISP_Tuning_GetSaturation(unsigned char *psat);
int IMP_ISP_Tuning_SetSaturation(unsigned char sat);
```

Sets or reads the colour saturation, one byte, 128 is the default.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

The byte goes unchanged to the ISP driver; below 128 reduces the colour. On T40 and T41 the call takes the video input and a pointer to the byte, and the getter returns the value the application set last.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅rt | ✅ | ✅rt | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SetBrightness

```c
int IMP_ISP_Tuning_SetBrightness(unsigned char bright);
```

Sets the brightness, one byte, 128 is the default.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

The byte goes unchanged to the ISP driver. On T40 and T41 the call takes the video input and a pointer to the byte.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅+ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

**Difference from the vendor library:** On T21 the value scales the AE target by value/128, so brightness acts through the exposure control (beyond the vendor, whose T21 call changes nothing). Better than the vendor on T21.

### IMP_ISP_Tuning_GetBrightness

```c
int IMP_ISP_Tuning_GetBrightness(unsigned char *pbright);
```

Reads the brightness value.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

On T40 and T41 the getter returns the value the application set last (default 128) and does not read the driver.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

**Difference from the vendor library:** The T40 getter returned -1 in the RC1 test; it now returns the per-input cached value like the vendor library.

### IMP_ISP_Tuning_SetSharpness

```c
int IMP_ISP_Tuning_SetSharpness(unsigned char sharpness);
```

Sets the sharpness, one byte, 128 is the default.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

The byte goes unchanged to the ISP driver. On T40 and T41 the call takes the video input and a pointer to the byte.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅○ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

**Difference from the vendor library:** On T21 and one other SoC the value has no visible effect in our tests, as with the vendor library.

### IMP_ISP_Tuning_GetSharpness

```c
int IMP_ISP_Tuning_GetSharpness(unsigned char *psharpness);
```

Reads the sharpness value.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

On T40 and T41 the getter returns the value the application set last (default 128).

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetColorfxMode

```c
int IMP_ISP_Tuning_GetColorfxMode(IMPISPColorfxMode *pmode);
int IMP_ISP_Tuning_SetColorfxMode(IMPISPColorfxMode mode);
```

Selects a colour effect: auto (normal), black and white, sepia, negative or vivid.

**Parameters**

- `mode`: `IMPISP_COLORFX_MODE_AUTO` (0), `_BW` (1), `_SEPIA` (2), `_NEGATIVE` (3) or `_VIVID` (9).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T21, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅+ | · | ? | · | · | · |

Used by: timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

**Difference from the vendor library:** Sepia works on T21 although the vendor library has no effect there. Better than the vendor on T21.

### IMP_ISP_Tuning_Get/SetGamma

```c
/* IMP_ISP_Tuning_GetGamma: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetGamma: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads the gamma curve table.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

A curve that falls anywhere is rejected. On T23 the new curve is applied at once.

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅+ | ? | ✅ | · | · |

Used by: prudynt, raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

**Difference from the vendor library:** Applied at once on T23, where the stock behaviour is to wait. Better than the vendor on T23.

### IMP_ISP_Tuning_Get/SetGammaAttr

```c
/* IMP_ISP_Tuning_GetGammaAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetGammaAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the gamma attribute block (curve and mode) on the newer SoCs.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

Used by: prudynt, raptor.

### IMP_ISP_Tuning_Get/SetCCMAttr

```c
/* IMP_ISP_Tuning_GetCCMAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetCCMAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the colour correction matrix.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | 🔧a | · | 🔧a | ✅ | ✅rt |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetCsc_Attr

```c
/* IMP_ISP_Tuning_GetCsc_Attr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetCsc_Attr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the colour space conversion (RGB to YUV) matrix and range.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅rt | · | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetISPCSCAttr

```c
/* IMP_ISP_Tuning_GetISPCSCAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetISPCSCAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the colour space conversion of the newer SoCs.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

### IMP_ISP_Get/SetCsccrMode

```c
/* IMP_ISP_GetCsccrMode: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_SetCsccrMode: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the mode of the chroma conversion stage.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ❌ |

### IMP_ISP_Tuning_Get/SetModule_Ratio

```c
/* IMP_ISP_Tuning_GetModule_Ratio: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetModule_Ratio: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets how strongly individual ISP blocks work, as a ratio.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | 🔧a |

### IMP_ISP_Tuning_Get/SetModuleControl

```c
int IMP_ISP_Tuning_GetModuleControl(IMPISPModuleCtl *ispmodule);
int IMP_ISP_Tuning_SetModuleControl(IMPISPModuleCtl *ispmodule);
```

Switches individual ISP processing blocks on or off (bypass bits).

**Parameters**

- `ispmodule`: Bit field with one bit per processing block (`IMPISPModuleCtl`).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Useful to find out which block causes an artefact. On T41 the driver may refuse the control.

Details not yet verified.

**SoC:** not in the vendor API of T10, T20, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | 🔧h | 🔧a | · | ✅ | ✅ | ✅ |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_GetBlcAttr

```c
/* IMP_ISP_Tuning_GetBlcAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the black level correction attributes.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

The stock T23 module has no such control; the call returns -1 there.

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅○ | · | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SetFixedContraster

```c
/* IMP_ISP_Tuning_SetFixedContraster: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Fixes the contrast ratio.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | 🔧h | · |

### IMP_ISP_SetFixedContraster

```c
/* IMP_ISP_SetFixedContraster: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Fixes the contrast ratio at library level.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

## Noise reduction, defog and dynamic range

### IMP_ISP_Tuning_SetDPStrength

```c
int IMP_ISP_Tuning_SetDPStrength(uint32_t ratio);
```

Sets the strength of the dead pixel correction.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T21, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | · | 🔧h | · | · | · |

### IMP_ISP_Tuning_Get/SetDPC_Strength

```c
/* IMP_ISP_Tuning_GetDPC_Strength: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
int IMP_ISP_Tuning_SetDPC_Strength(uint32_t ratio);
```

Sets or reads the strength of the dead pixel correction, as a percentage.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetDRC_Strength

```c
int IMP_ISP_Tuning_GetDRC_Strength(uint32_t *ratio);
int IMP_ISP_Tuning_SetDRC_Strength(uint32_t ratio);
```

Sets or reads the strength of the dynamic range compression (it brings out dark areas).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T21, T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | ✅ | ✅ | · | ✅ | · | · |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_EnableDRC

```c
int IMP_ISP_Tuning_EnableDRC(IMPISPTuningOpsMode mode);
```

Switches the dynamic range compression block on or off.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetRawDRC

```c
int IMP_ISP_Tuning_GetRawDRC(IMPISPDrcAttr *attribute);
int IMP_ISP_Tuning_SetRawDRC(IMPISPDrcAttr *attribute);
```

Reads or sets the DRC attributes of the raw stage.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T21, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅rt | ✅○ | · | ? | · | · | · |

Used by: prudynt.

### IMP_ISP_Tuning_Get/SetDefog_Strength

```c
/* IMP_ISP_Tuning_GetDefog_Strength: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
int IMP_ISP_Tuning_SetDefog_Strength(uint8_t *ratio);
```

Sets or reads the defog strength.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

**Difference from the vendor library:** 
See [Beyond the Vendor](Beyond-the-Vendor): [Extensions an application can use or detect](Beyond-the-Vendor#extensions-an-application-can-use-or-detect).

### IMP_ISP_Tuning_EnableDefog

```c
/* IMP_ISP_Tuning_EnableDefog: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Switches defog on or off.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

**Difference from the vendor library:** Takes the enable flag as the vendor does; the earlier stub always switched it on.

### IMP_ISP_Tuning_SetAntiFogAttr

```c
int IMP_ISP_Tuning_SetAntiFogAttr(int attr);
```

Sets the anti-fog attribute.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Accepted, no picture change on T21 in our tests, as with the vendor library.

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T21, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅○ | · | 🔧h | · | · | · |

### IMP_ISP_Tuning_Get/SetSinterDnsAttr

```c
int IMP_ISP_Tuning_GetSinterDnsAttr(IMPISPSinterDenoiseAttr *attribute);
int IMP_ISP_Tuning_SetSinterDnsAttr(IMPISPSinterDenoiseAttr *attribute);
```

Reads or sets the spatial (2D) noise reduction attributes.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T21, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | · | 🔧+ | · | · | · |

Used by: prudynt.

### IMP_ISP_Tuning_Get/SetTemperDnsAttr

```c
int IMP_ISP_Tuning_GetTemperDnsAttr(IMPISPTemperDenoiseAttr *attribute);
int IMP_ISP_Tuning_SetTemperDnsAttr(IMPISPTemperDenoiseAttr *attribute);
```

Reads or sets the temporal (3D) noise reduction attributes.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T21, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | · | 🔧+ | · | · | · |

Used by: prudynt.

### IMP_ISP_Tuning_SetTemperDnsCtl

```c
int IMP_ISP_Tuning_SetTemperDnsCtl(IMPISPTemperDenoiseAttr *attribute);
```

Sets the control word of the temporal noise reduction.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T21, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅rt | ✅rt | ✅rt | · | ⚠c | · | · | · |

### IMP_ISP_Tuning_SetSinterStrength

```c
int IMP_ISP_Tuning_GetSinterStrength(uint32_t *ratio);
int IMP_ISP_Tuning_SetSinterStrength(uint32_t ratio);
```

Sets the strength of the spatial (2D) noise reduction as a ratio.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | 🔧a | ✅ | ✅ | ? | ✅ | · | · |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SetTemperStrength

```c
int IMP_ISP_Tuning_GetTemperStrength(uint32_t *ratio);
int IMP_ISP_Tuning_SetTemperStrength(uint32_t ratio);
```

Sets the strength of the temporal (3D) noise reduction as a ratio.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | 🔧a | 🔧a | 🔧a | ? | 🔧a | · | · |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SetMeshShadingScale

```c
int IMP_ISP_Tuning_SetMeshShadingScale(IMPISPMeshShadingScale scale);
```

Selects the scale of the lens shading (vignette) correction.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | 🔧h | · | · | · | · | · | · |

### IMP_ISP_Tuning_Get/SetTmoCurve

```c
/* IMP_ISP_Tuning_GetTmoCurve: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetTmoCurve: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the tone mapping curve.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

## Day/night, scene and running mode

### IMP_ISP_Tuning_Get/SetISPRunningMode

```c
int IMP_ISP_Tuning_GetISPRunningMode(IMPISPRunningMode *pmode);
int IMP_ISP_Tuning_SetISPRunningMode(IMPISPRunningMode mode);
```

Switches the ISP between day mode and night mode, or reads the mode.

**Parameters**

- `mode`: `IMPISP_RUNNING_MODE_DAY` (0) or `IMPISP_RUNNING_MODE_NIGHT` (1).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

The IR-cut filter and the IR LEDs are not switched by this call (it is a user-space and driver call only); the application drives them. A common sequence for night is IR-cut off, LEDs on, then this call.

Details not yet verified.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅ | ✅ |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

See also: [`IMP_ISP_Tuning_Get/SetSceneMode`](#imp_isp_tuning_getsetscenemode)

### IMP_ISP_Tuning_Get/SetISPCustomMode

```c
int IMP_ISP_Tuning_GetISPCustomMode(IMPISPTuningOpsMode *mode);
int IMP_ISP_Tuning_SetISPCustomMode(IMPISPTuningOpsMode mode);
```

Selects a custom ISP mode (an extra tuning set that the application can switch to).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅rt | · | ✅rt | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetSceneMode

```c
int IMP_ISP_Tuning_GetSceneMode(IMPISPSceneMode *pmode);
int IMP_ISP_Tuning_SetSceneMode(IMPISPSceneMode mode);
```

Selects a scene preset (auto, indoor, outdoor and so on).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T21, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅○ | · | ? | · | · | · |

Used by: timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

**Difference from the vendor library:** The vendor T21 kernel module ignores the call; OpenIMP matches that.

### IMP_ISP_Tuning_SetFWFreeze

```c
/* IMP_ISP_Tuning_SetFWFreeze: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Freezes the ISP firmware loop (AE, AWB and the other adaptive steps) while the picture stays, or resumes it.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T21, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅rt | ✅rt | ✅rt | · | ? | · | · | · |

### IMP_ISP_Tuning_SetISPProcess

```c
/* IMP_ISP_Tuning_SetISPProcess: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Switches the ISP processing of the frames on or off.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T21, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅rt | ✅rt | ✅rt | · | 🔧+ | · | · | · |

### IMP_ISP_Tuning_EnableMovestate

```c
/* IMP_ISP_Tuning_EnableMovestate: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Tells the ISP that the camera is moving. It loads the moving-scene limits from `/etc/sensor/<sensor>move.txt` into the exposure control.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

The stock T31 driver ignores the control, so there the visible effects are a key-frame request on channel 0 and the return value (-1 without tuning, otherwise 0). On T10 and T20 the driver applies the block (shorter integration time, manual 2D noise reduction while moving).

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅rt | ✅rt | ✅rt | ✅○ | ? | ✅rt | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_DisableMovestate

```c
/* IMP_ISP_Tuning_DisableMovestate: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Ends the moving state: the exposure settings captured by `EnableMovestate` are restored (if the running mode has not changed) and a key frame is requested on channel 0.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅rt | ✅rt | ✅rt | ✅○ | 🔧+ | ✅rt | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_StartNightMode

```c
/* IMP_ISP_StartNightMode: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Starts the night mode sequence of the ISP firmware.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ❌ |

## Flip, crop and zoom

### IMP_ISP_Tuning_Get/SetHVFLIP

```c
int IMP_ISP_Tuning_GetHVFLIP(IMPISPHVFLIP *hvflip);
int IMP_ISP_Tuning_SetHVFLIP(IMPISPHVFLIP hvflip);
```

Sets or reads the horizontal and vertical flip as one value (normal, mirror, flip, both).

**Parameters**

- `hvflip`: `IMPISP_FLIP_NORMAL_MODE` (0), `_H_MODE` (1), `_V_MODE` (2) or `_HV_MODE` (3).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Flipping mirrors the sensor read-out or the ISP output. After a flip the Bayer pattern changes, the library and driver adjust it.

Details not yet verified.

**SoC:** only in the vendor API of T23, T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅rt | · | ✅rt | 🔧h | ✅ |

Used by: raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_GetHVFlip

```c
int IMP_ISP_Tuning_GetHVFlip(IMPISPHVFLIP *hvflip);
```

Reads the combined flip, spelling used by the newer library.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | ✅ | ✅ |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetISPHflip

```c
/* IMP_ISP_Tuning_GetISPHflip: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
int IMP_ISP_Tuning_SetISPHflip(IMPISPTuningOpsMode mode);
```

Sets or reads the horizontal mirror of the ISP output.

**Parameters**

- `mode`: Enable or disable.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅rt | · | · |

Used by: prudynt, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetISPVflip

```c
/* IMP_ISP_Tuning_GetISPVflip: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
int IMP_ISP_Tuning_SetISPVflip(IMPISPTuningOpsMode mode);
```

Sets or reads the vertical flip of the ISP output.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅rt | · | · |

Used by: prudynt, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetISPHVflip

```c
int IMP_ISP_Tuning_GetISPHVflip(IMPISPTuningOpsMode *phmode, IMPISPTuningOpsMode *pvmode);
int IMP_ISP_Tuning_SetISPHVflip(IMPISPTuningOpsMode hmode, IMPISPTuningOpsMode vmode);
```

Sets or reads both ISP flips at once.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | · | · | 🔧h | · | · | · |

### IMP_ISP_Tuning_Get/SetSensorHflip

```c
/* IMP_ISP_Tuning_GetSensorHflip: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetSensorHflip: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads the horizontal flip done by the sensor itself.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | 🔧a | · | · | · | · |

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetSensorVflip

```c
/* IMP_ISP_Tuning_GetSensorVflip: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetSensorVflip: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads the vertical flip done by the sensor itself.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | 🔧a | · | · | · | · |

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetFrontCrop

```c
int IMP_ISP_Tuning_GetFrontCrop(IMPISPFrontCrop *ispfrontcrop);
int IMP_ISP_Tuning_SetFrontCrop(IMPISPFrontCrop *ispfrontcrop);
```

Crops the picture at the ISP input, before scaling, so a smaller window of the sensor is used.

**Parameters**

- `ispfrontcrop`: Enable flag, position and size of the window.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Changes the picture area, so FrameSource sizes have to be compatible. The window is aligned to the sensor pattern.

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

**Difference from the vendor library:** 
See [Beyond the Vendor](Beyond-the-Vendor): [New in RC1 (since the 2026-10-06 state)](Beyond-the-Vendor#new-in-rc1-since-the-2026-10-06-state).

### IMP_ISP_Tuning_SetAutoZoom

```c
/* IMP_ISP_Tuning_SetAutoZoom: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets a crop window and scaler output for a smooth digital zoom (auto zoom).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅rt | · | ✅ | ✅rt | ✅rt |

Used by: prudynt, raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_GetAutoZoom

```c
/* IMP_ISP_Tuning_GetAutoZoom: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the auto zoom window.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | ✅ | ✅ |

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SetScalerLv

```c
/* IMP_ISP_Tuning_SetScalerLv: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the scaler level of the ISP.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Not handled by the stock T23 module either, answers -1 there.

Details not yet verified.

**SoC:** only in the vendor API of T23, T31, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅○ | · | ✅ | · | ✅rt |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_SetScalerLv

```c
/* IMP_ISP_SetScalerLv: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the scaler level (library-level entry for the same control).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | 🔧h | · |

## Wide dynamic range

### IMP_ISP_Tuning_Get/SetWDRAttr

```c
int IMP_ISP_Tuning_GetWDRAttr(IMPISPTuningOpsMode *pmode);
int IMP_ISP_Tuning_SetWDRAttr(IMPISPTuningOpsMode mode);
```

Switches the wide dynamic range processing on or off, or reads the state.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | · | · | 🔧h | · | · | · |

### IMP_ISP_Tuning_Get/SetWdrOutputMode

```c
/* IMP_ISP_Tuning_GetWdrOutputMode: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetWdrOutputMode: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Chooses how the WDR frame is delivered (fusion in the ISP or the long/short frames).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅○ |

**Difference from the vendor library:** The stock T41 driver has no handler for it; the call returns -1 there.

### IMP_ISP_Tuning_Get/SetWdr_OutputMode

```c
/* IMP_ISP_Tuning_GetWdr_OutputMode: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetWdr_OutputMode: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Same as `WdrOutputMode` under the older spelling.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅rt | · | · |

Used by: raptor.

### IMP_ISP_WDR_ENABLE

```c
/* IMP_ISP_WDR_ENABLE: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Turns the WDR block on (driver control).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T31, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | ✅rt | ✅ |

Used by: raptor.

### IMP_ISP_WDR_ENABLE_GET

```c
/* IMP_ISP_WDR_ENABLE_GET: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads whether WDR is on.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

Used by: raptor.

### IMP_ISP_WDR_ENABLE_Get

```c
/* IMP_ISP_WDR_ENABLE_Get: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads whether WDR is on (older spelling).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | ✅ | · | · |

### IMP_ISP_WDR_OPEN

```c
/* IMP_ISP_WDR_OPEN: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Opens the WDR path of the ISP.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | 🔧h | ❌ |

## Autofocus statistics

### IMP_ISP_Tuning_Get/SetAfHist

```c
/* IMP_ISP_Tuning_GetAfHist: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAfHist: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the AF histogram parameters.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

The AF statistics chain is off by default on T23.

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetAfWeight

```c
/* IMP_ISP_Tuning_GetAfWeight: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetAfWeight: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads the weights of the AF zones.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** not in the vendor API of T10, T20, T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | ✅ | ✅ | · | ✅ | ✅ | ✅ |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_GetAFMetrices

```c
/* IMP_ISP_Tuning_GetAFMetrices: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the AF sharpness metrics.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T21, T23, T30, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | ✅ | ✅ | ? | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_GetAFMetricesInfo

```c
/* IMP_ISP_Tuning_GetAFMetricesInfo: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the AF metrics information block.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ❌ |

### IMP_ISP_Tuning_GetAfStatistics

```c
/* IMP_ISP_Tuning_GetAfStatistics: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the AF statistics.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ❌ |

### IMP_ISP_Tuning_GetAfZone

```c
/* IMP_ISP_Tuning_GetAfZone: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the AF value per zone.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SetAFThreshold

```c
int IMP_ISP_Tuning_SetAFThreshold(uint32_t threshold);
```

Sets the AF threshold.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

## Statistics and reading the ISP state

### IMP_ISP_Tuning_WaitFrame

```c
int IMP_ISP_Tuning_WaitFrame(IMPISPWaitFrameAttr *attr);
```

Blocks until the ISP has finished a frame or the timeout has expired, and reports the frame-done counter.

**Parameters**

- `attr`: `timeout` (in, milliseconds) and `cnt` (out, 64-bit count of finished frames; also filled after a timeout on T20 and T21).

**Returns:** 0 on success, non-zero (-1) on timeout or error.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_WaitFrameDone

```c
/* IMP_ISP_Tuning_WaitFrameDone: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Frame-done wait of the newer SoCs (`IMPVI_NUM` and the same attribute structure as `WaitFrame`). On T41 a timeout returns -1 with `errno` ETIMEDOUT and leaves the structure unchanged.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | 🔧h | ✅ |

### IMP_ISP_Tuning_GetAeLuma

```c
int IMP_ISP_Tuning_GetAeLuma(int *luma);
```

Reads the mean luma of the picture as seen by the AE.

**Returns:** 0 on success, -1 on error. The value is written to the output argument.

Details not yet verified.

**SoC:** only in the vendor API of T21, T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | ✅ | ✅ | · | ✅ | · | · |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_GetAeState

```c
/* IMP_ISP_Tuning_GetAeState: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads whether the AE has converged.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_GetAeZone

```c
/* IMP_ISP_Tuning_GetAeZone: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the per-zone luma values of the AE grid.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** not in the vendor API of T30, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅○ | ✅○ | ✅ | ✅ | · | ✅ | · | · |

Used by: prudynt, raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

**Difference from the vendor library:** Not served by the stock T10/T20 kernel module, so on T10 and T20 the call is a no-op that returns success.

### IMP_ISP_Tuning_GetAeHist_Origin

```c
/* IMP_ISP_Tuning_GetAeHist_Origin: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the unprocessed AE histogram.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | ✅ | · | · |

Used by: prudynt, raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_GetAeStatistics

```c
/* IMP_ISP_Tuning_GetAeStatistics: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the AE statistics block (histogram and zone data) of the last frame.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

### IMP_ISP_Tuning_GetAEEvList

```c
/* IMP_ISP_Tuning_GetAEEvList: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the list of EV values of the AE.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

### IMP_ISP_Tuning_GetAeEvList

```c
/* IMP_ISP_Tuning_GetAeEvList: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Same as `GetAEEvList` with the spelling the newer library uses.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

### IMP_ISP_Tuning_GetAeAtList

```c
/* IMP_ISP_Tuning_GetAeAtList: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the AE target list (brightness targets per gain step) in use.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ✅ |

### IMP_ISP_Tuning_GetAwbZone

```c
int IMP_ISP_Tuning_GetAwbZone(IMPISPAWBZone *awb_zone);
```

Reads the per-zone AWB statistics (average R/G and B/G of each zone).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T10, T20, T23, T31

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | · | ✅ | · | ✅ | · | · |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_GetAwbGlobalStatistics

```c
/* IMP_ISP_Tuning_GetAwbGlobalStatistics: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the global AWB statistics of the last frame.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

### IMP_ISP_Tuning_GetAwbStatistics

```c
/* IMP_ISP_Tuning_GetAwbStatistics: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the per-zone AWB statistics of the newer SoCs. Takes the sensor input as first argument.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

Used by: timps.

### IMP_ISP_Tuning_GetTotalGain

```c
/* IMP_ISP_Tuning_GetTotalGain: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the total gain (analogue and digital together) used by the exposure.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** not in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| ✅ | ✅ | ✅ | ✅ | ? | ✅ | · | · |

Used by: prudynt, raptor, timps.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetStatisConfig

```c
/* IMP_ISP_Tuning_GetStatisConfig: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetStatisConfig: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the configuration of the statistics blocks (zones, thresholds).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | ✅ |

## OSD, masks and drawing

Overlays that the ISP or the mscaler draws into the picture. The software OSD of the `IMP_OSD` module is the usual choice; these calls are the lower level used on some SoCs.

### IMP_ISP_Tuning_Get/SetMask

```c
/* IMP_ISP_Tuning_GetMask: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetMask: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets or reads the privacy mask (a rectangle filled with a colour).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31, T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅○ | · | ✅ | ✅ | · |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SetMaskBlock

```c
/* IMP_ISP_Tuning_SetMaskBlock: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the mask using the block table of the newer SoCs.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | 🔧h | · | · | · | ✅ |

Used by: raptor.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_GetMaskBlock

```c
/* IMP_ISP_Tuning_GetMaskBlock: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the mask block table.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | 🔧h | · | · | · | 🔧h |

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetDrawBlock

```c
/* IMP_ISP_Tuning_GetDrawBlock: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetDrawBlock: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the block table the ISP draws (rectangles).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ❌e | · | · | · | ❌ |

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Get/SetDrawAttr

```c
/* IMP_ISP_GetDrawAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_SetDrawAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the drawing attributes.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | 🔧h | · |

### IMP_ISP_Get/SetOSDAttr

```c
/* IMP_ISP_GetOSDAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_SetOSDAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the ISP OSD attributes.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | 🔧h | · |

### IMP_ISP_Get/SetSingleOSDAttr

```c
/* IMP_ISP_GetSingleOSDAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_SetSingleOSDAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the attributes of one OSD region.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | · |

### IMP_ISP_Tuning_Get/SetOSDAttr

```c
/* IMP_ISP_Tuning_GetOSDAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetOSDAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the mscaler OSD attribute bytes.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | · | 🔧h |

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_Get/SetOSDBlock

```c
/* IMP_ISP_Tuning_GetOSDBlock: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetOSDBlock: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the mscaler OSD block table.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | · | 🔧h |

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_CreateOsdRgn

```c
/* IMP_ISP_Tuning_CreateOsdRgn: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Creates an OSD region that the ISP draws (T40 and T41 only; the other SoCs do not support it and the call fails).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | ✅ | ✅ |

Used by: raptor.

### IMP_ISP_Tuning_DestroyOsdRgn

```c
/* IMP_ISP_Tuning_DestroyOsdRgn: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Removes an ISP OSD region.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | ✅ | ✅ |

Used by: raptor.

### IMP_ISP_Tuning_SetOsdRgnAttr

```c
/* IMP_ISP_Tuning_SetOsdRgnAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the attributes of an ISP OSD region.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | ✅ | ✅ |

Used by: raptor.

**Difference from the vendor library:** 
See [Beyond the Vendor](Beyond-the-Vendor): [Behaviour that differs from the vendor (better or deviating on purpose)](Beyond-the-Vendor#behaviour-that-differs-from-the-vendor-better-or-deviating-on-purpose).

### IMP_ISP_Tuning_GetOsdRgnAttr

```c
/* IMP_ISP_Tuning_GetOsdRgnAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the attributes of an ISP OSD region.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | ✅ | 🔧h |

### IMP_ISP_Tuning_ShowOsdRgn

```c
/* IMP_ISP_Tuning_ShowOsdRgn: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Shows or hides an ISP OSD region.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | ✅ | ✅ |

Used by: raptor.

### IMP_ISP_Tuning_SetOsdPoolSize

```c
/* IMP_ISP_Tuning_SetOsdPoolSize: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the size of the memory pool for ISP OSD regions.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T40, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | ✅ | · | · | ✅ | ✅ |

Used by: raptor.

### IMP_ISP_OSD_Alloc

```c
/* IMP_ISP_OSD_Alloc: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Allocates the memory for ISP OSD data.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | · |

## Lens correction, bypass and raw

### IMP_ISP_Get/SetISPBypass

```c
/* IMP_ISP_GetISPBypass: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_SetISPBypass: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the bypass of the whole ISP with the per-VI interface of T41. Reported as not working.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ❌e |

Used by: prudynt.

### IMP_ISP_Tuning_SetISPBypass

```c
int IMP_ISP_Tuning_SetISPBypass(IMPISPTuningOpsMode enable);
```

Switches the ISP bypass bits on or off, to skip the processing blocks.

**Parameters**

- `enable`: Enable or disable.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** not in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| 🔧a | 🔧a | ✅rt | ❌e | ? | 🔧a | ✅rt | · |

Used by: prudynt, raptor.

### IMP_ISP_Tuning_GetISPBypass

```c
/* IMP_ISP_Tuning_GetISPBypass: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the bypass state.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | · |

### IMP_ISP_Bypass_Bind

```c
/* IMP_ISP_Bypass_Bind: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Binds a bypass output (raw frames straight from the sensor) to a FrameSource channel.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | · |

### IMP_ISP_GetRaw

```c
/* IMP_ISP_GetRaw: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Captures one raw frame.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | 🔧h | · |

### IMP_ISP_Tuning_Get/SetHLDCAttr

```c
/* IMP_ISP_Tuning_GetHLDCAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_Tuning_SetHLDCAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the hardware lens distortion correction.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | 🔧h | · |

### IMP_ISP_Tuning_SetISPLDC

```c
/* IMP_ISP_Tuning_SetISPLDC: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Switches the lens distortion correction on or off.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T30

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | ❌ | · | · | · |

### IMP_ISP_LDC_Get/SetAttr

```c
/* IMP_ISP_LDC_GetAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
/* IMP_ISP_LDC_SetAttr: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads or sets the lens distortion correction attributes.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ❌ |

### IMP_ISP_LDC_INIT

```c
/* IMP_ISP_LDC_INIT: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Initialises the lens distortion correction.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | · | ❌ |

## Board hooks and internals

GPIO, camera input selection and helper entries of the vendor library that are exported for binary compatibility. Applications seldom call them.

### IMP_ISP_GetCameraInputMode

```c
/* IMP_ISP_GetCameraInputMode: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads how the camera input is wired (single, dual or switched).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅ | · |

Used by: raptor.

### IMP_ISP_SetCameraInputMode

```c
/* IMP_ISP_SetCameraInputMode: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets how the camera input is wired.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | 🔧a | · | · | 🔧h | · |

### IMP_ISP_SetCameraInputSelect

```c
/* IMP_ISP_SetCameraInputSelect: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Chooses which sensor input is active in a switched dual input setup.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | ✅rt | · |

Used by: raptor.

### IMP_ISP_Tuning_SetSharpness_internal

```c
/* IMP_ISP_Tuning_SetSharpness_internal: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Internal helper of the vendor library for the sharpness call, exported for compatibility.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SetContrast_internal

```c
/* IMP_ISP_Tuning_SetContrast_internal: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Internal helper of the vendor library for the contrast call, exported for compatibility.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_Tuning_SetShading

```c
/* IMP_ISP_Tuning_SetShading: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Selects the lens shading table.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

### IMP_ISP_SetAeAlgoFunc_close

```c
/* IMP_ISP_SetAeAlgoFunc_close: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Unregisters the custom AE algorithm again (helper of `SetAeAlgoFunc`).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

### IMP_ISP_SetAeAlgoFunc_internal

```c
/* IMP_ISP_SetAeAlgoFunc_internal: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Internal registration entry behind `SetAeAlgoFunc`; exported for compatibility.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

### IMP_ISP_SetAwbAlgoFunc_close

```c
/* IMP_ISP_SetAwbAlgoFunc_close: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Unregisters the custom AWB algorithm again (helper of `SetAwbAlgoFunc`).

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

### IMP_ISP_SetAwbAlgoFunc_internal

```c
/* IMP_ISP_SetAwbAlgoFunc_internal: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Internal registration entry behind `SetAwbAlgoFunc`; exported for compatibility.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

### IMP_ISP_SET_GPIO_INIT_OR_FREE

```c
/* IMP_ISP_SET_GPIO_INIT_OR_FREE: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Claims or releases the GPIO pins that the ISP firmware uses for IR-cut or sensor switching.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | 🔧a | · | 🔧a | · | ❌ |

### IMP_ISP_SET_GPIO_STA

```c
/* IMP_ISP_SET_GPIO_STA: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the level of such a GPIO pin.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23, T31, T41

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | 🔧a | · | 🔧a | · | ❌ |

### IMP_ISP_SetSwitchgpio

```c
/* IMP_ISP_SetSwitchgpio: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Selects the GPIO that switches between two sensors on a multi-camera board.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | 🔧h | · | · | · | · |

Multi-sensor variants (T23): `_Sec` suffix (second sensor) and `ISP_MultiCamera_` prefix.

### IMP_ISP_SetPreDqtime

```c
/* IMP_ISP_SetPreDqtime: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Sets the time the ISP waits before it releases the first frames of a stream.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T40

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | · | · | · | 🔧h | · |

### IMP_ISP_SetStreamOut

```c
/* IMP_ISP_SetStreamOut: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Switches the ISP frame output on or off.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | 🔧a | · | · | · | · |

### IMP_ISP_StreamCheck

```c
/* IMP_ISP_StreamCheck: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Checks that the sensor stream arrives.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

**SoC:** only in the vendor API of T23

| T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|
| · | · | · | 🔧a | · | · | · | · |

### IMP_ISP_Tuning_GetNCUAlloc

```c
/* IMP_ISP_Tuning_GetNCUAlloc: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the size of the NCU (neural compute) buffer reserved by the ISP. Internal entry kept for compatibility.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.

### IMP_ISP_Tuning_GetNCUInfo

```c
/* IMP_ISP_Tuning_GetNCUInfo: exported by libimp; declared in the vendor SDK header, not in the OpenIMP include directory */
```

Reads the NCU buffer information. Internal entry kept for compatibility.

**Returns:** 0 on success, non-zero on error (mostly -1; T40 and T41 return their own error codes for some failures).

Details not yet verified.
