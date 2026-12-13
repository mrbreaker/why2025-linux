# Boot-shim watchdog: hardware test plan

Status: **written, not run.** Nothing in this change has touched a
badge yet. What was checked off-hardware: the shim builds cleanly
against ESP-IDF v5.5.3 (both the 10 s build and the opt-out build), and
0036 was generated against the driver as 0019 + 0034 leave it. The
kernel side has not been compiled.

## What changed

- `linux-native/main/main.c`: `boot_shim_arm_wdt()` is the first call in
  `app_main`. It ungates the TIMG0 APB clock, arms MWDT0 with stage 0 =
  system reset after 10 s (prescaler 40000, i.e. the same 1 kHz tick the
  kernel uses), clears flashboot mode, and logs
  `MWDT0 armed: 10000 ms, stage0 = system reset (WDT_EN=1)`. The shim
  feeds once more right before `do_boot()`, so the kernel leg gets the
  full 10 s.
- `patches/linux/0036-watchdog-esp32p4-mwdt-shim-takeover.patch`: the
  kernel driver feeds before it rewrites the config (no window where a
  running counter meets a smaller freshly latched hold), and probe logs
  `taking over MWDT armed by the boot shim (stage0=3)` when it finds
  `WDT_EN` already set. Probe then re-arms with its own 30 s, as before.

Coverage after the change, from power-on:

| Window | Guard |
|---|---|
| ROM, 2nd-stage bootloader, IDF startup | RTC WDT from the bootloader (9 s), disabled by IDF just before `app_main` |
| Scheduler start to `app_main` | none (a few hundred µs) |
| Shim: C6 kick, flash to PSRAM copy, DTB patch, jump | MWDT0, 10 s |
| Kernel from entry to `esp32p4_wdt` probe (~0.3 s) | MWDT0, 10 s (shim's arm, fed just before the jump) |
| Probe onward | MWDT0, 30 s, fed by the watchdog core then userspace |

## Risks this plan has to rule out

1. **Spurious reset during a healthy boot.** Shim time plus kernel time to
   probe must stay well under 10 s on every boot, warm and cold.
2. **Takeover does not latch.** If the kernel's re-arm silently failed,
   a later freeze would reset at 10 s instead of 30 s, and a healthy
   system would be fine only because the core keeps feeding. Test 5
   catches this.
3. **TIMG0 bus clock.** IDF's `esp_perip_clk_init()` gates the TIMG0 APB
   clock on power-on and most reset reasons. The kernel has always
   worked anyway, so something re-enables it, but the shim now ungates
   it explicitly. A cold boot (test 6) is the path where this matters.
4. **Boot loop on a kernel that does not take over.** Any kernel without
   `CONFIG_ESP32P4_WDT=y` or without the `watchdog@500c2000` DT node, and
   the bare-metal `linux-native/stub/` kernel, will now reset every 10 s.
   Intended, but worth knowing before flashing an experimental kernel.

## Setup

Build the shim and a kernel with 0036 as usual, flash P4 then C6, power
cycle (README "Installing"). Keep the previous release images at hand to
roll back. Capture with `tools/bootcap.py` or `tools/freezetest.py`.

Record for every test: build commit, card in or out, warm (RTS) or cold
(cable), and the raw capture.

## Tests

### 1. Healthy boot, handover visible

`python3 tools/bootcap.py 40 > t1.log`

Pass when all of these hold:

- Shim prints `MWDT0 armed: 10000 ms ... (WDT_EN=1)`. `WDT_EN=0` means
  the write never landed (bus clock gated or write protect still on):
  stop here. `WDT_EN=1` only proves the write, not that the timer
  runs; tests 3 and 4 prove that.
- dmesg has `esp32p4-wdt 500c2000.watchdog: taking over MWDT armed by
  the boot shim (stage0=3)`.
- Exactly one ROM banner in the capture (a second `rst:` line means a
  reset happened mid-boot).
- Login prompt reached.

Measure the budget: IDF log timestamp of `Jumping to 0x48000000` minus
that of `MWDT0 armed`, plus the kernel timestamp of the takeover line.
Expect roughly 2 to 4 s in total. Anything above 5 s halves the margin:
raise `BOOT_SHIM_WDT_TIMEOUT_MS` before going further.

### 2. No spurious resets over a campaign

`python3 tools/freezetest.py 30` with the SD card **out** (so the known
`mmcblk0: p1` freeze class does not muddy the count), then 30 with the
card in.

Pass: the success rate is no worse than the last recorded rates in
`KNOWN-ISSUES.md`, and no capture has a second ROM banner before the
login prompt. Grep every capture for `rst:` and count per cycle.

This campaign also doubles as the card-out data point the
`mmcblk0: p1` entry asks for.

### 3. A freeze inside the shim is recovered

Temporary shim build, never committed: add right after
`boot_shim_arm_wdt();` in `app_main`

```c
ESP_LOGW(TAG, "TEST: hanging in shim");
portDISABLE_INTERRUPTS();
for (;;) { }
```

Pass: the badge resets about 10 s after the `TEST` line and repeats.
Note the reset reason the ROM banner prints on the second boot
(expected a TG0 watchdog reason, something like `TG0_WDT_HPSYS`;
record what it actually says, and compare with a capture of a known
kernel-side MWDT reset).

### 4. A freeze in the kernel before the probe is recovered

This is the gap the change exists for. Temporary kernel patch, never
committed:

```c
/* e.g. at the bottom of drivers/watchdog/esp32p4_wdt.c */
static int __init wdt_test_early_hang(void)
{
	pr_emerg("TEST: hanging before subsys_initcall\n");
	local_irq_disable();
	for (;;)
		cpu_relax();
	return 0;
}
early_initcall(wdt_test_early_hang);
```

Pass: reset about 10 s after the shim's `Jumping` line, then the same
again on every boot. Optional baseline: the same kernel with the old
shim stays dead until a power cycle, which proves the gap was real.

If the `TEST` line never shows (console not up yet), judge by the time
between `Jumping` and the next ROM banner.

### 5. The kernel's 30 s really replaced the shim's 10 s

Same as test 4 but register the hang with `late_initcall`, which runs
after the probe and before userspace. With interrupts off the watchdog
core's feeder never runs again, so the hardware timeout alone decides
when the reset comes:

```c
static int __init wdt_test_late_hang(void)
{
	pr_emerg("TEST: hanging after probe\n");
	local_irq_disable();
	for (;;)
		cpu_relax();
	return 0;
}
late_initcall(wdt_test_late_hang);
```

Pass: the reset comes about **30 s** after the `TEST` line. A reset at
about 10 s means the takeover did not latch the new hold: 0036 or the
shim's config needs another look before shipping.

### 6. Cold boots

Ten cable plug-in cold boots (both chips powered from zero). Same pass
criteria as test 1 on every one. This is the power-on reset path where
IDF gates the TIMG0 bus clock, so a `WDT_EN=0` line or a missing
takeover line here and not in test 1 points straight at risk 3.

### 7. Reboot and the restart handler

From the shell: `reboot`. Pass: clean restart into the shim, single
ROM banner, normal boot. Then `echo V > /dev/watchdog` (magic close)
and wait 60 s. Pass: nothing happens, the system stays up (the driver
stopped the hardware as before).

### 8. Opt-out build

Build the shim with `BOOT_SHIM_WDT_TIMEOUT_MS` set to `0`. Pass: no
`MWDT0 armed` line, no takeover line in dmesg, normal boot. This is the
escape hatch for bisecting kernels that lack the driver.

## After the run

- All pass: move the "Related gap" paragraph in `KNOWN-ISSUES.md` to the
  resolved list with the campaign numbers, mark 0036 as
  hardware-verified in `patches/linux/README.md`, and delete this file
  or reduce it to the results.
- Test 1 budget over 5 s: raise the timeout, rerun 1 and 2.
- Test 5 resets at 10 s: do not ship. Capture `WDTCONFIG0..2` after
  probe over `/dev/mem` (`0x500c2048`, `0x500c204c`, `0x500c2050`) to
  see what actually latched.
