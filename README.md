# Analog IC Design Labs

Design work from the Technion Analog Circuit Design course (2025 to 2026, final grade 94). I designed, simulated and laid out 7 analog blocks in Cadence Virtuoso on a 180nm CMOS process (1.8 V supply): current mirrors, single- and multi-stage amplifiers, an OTA, a Miller-compensated amplifier, common-mode feedback and a bandgap reference. Labs were done in pairs.

**Results at a glance:** folded-cascode OTA with about 70 dB DC gain against a 55 dB spec and about 80 dB CMRR. Every device sized with gm/ID across tt, ss and ff corners.

This repo shows my design method and results. It does not include the course assignments or graded solutions.

## Method: gm/ID sizing

Every block was sized with the gm/ID method. I first characterized the NMOS and PMOS devices across process corners (tt, ss, ff): ID vs VGS, gm, output resistance, fT, intrinsic gain and current density vs gm/ID. Then each transistor got a gm/ID target from its job in the circuit (input pair, load, tail source, cascode), and its width came straight from the current-density curves.

![gm/ID design curves](images/gm-id-design-curves.png)

## Blocks

**Current mirrors.** Simple, cascode and Wilson mirrors. I derived the minimum output voltage for each, then swept W and L to trade headroom (Vmin < 0.5 V) against output resistance.

![Current mirror array](images/current-mirror-array.png)

**Five-transistor OTA.** Sized for at least 30 dB differential gain and 60 dB CMRR within 0.5 mW at 1.8 V, driving 0.5 pF. Signal-path devices at gm/ID ≈ 13 (moderate inversion), tail source with longer L for higher output resistance and better CMRR.

![Five-transistor OTA](images/five-transistor-ota.png)

**Folded-cascode OTA with common-mode feedback.** PMOS input pair, cascode branches and a CMFB loop to set the output common mode. DC operating point checked so every device sits in saturation.

![Folded-cascode OTA operating point](images/folded-cascode-ota-op.png)

Results against the spec:

| Metric | Spec | Simulated |
|---|---|---|
| DC open-loop gain | ≥ 55 dB | ≈ 70 dB |
| CMRR | | ≈ 80 dB |

![Folded-cascode OTA gain and phase](images/folded-cascode-ota-bode.png)

**Also in the course:** a Miller-compensated amplifier and a bandgap reference, sized with small-signal, noise and stability analysis (phase margin, pole-zero).

## Layout

In layout I applied matching for paired devices, then ran parasitic extraction and IR-drop checks.

## What I learned

- gm/ID gives a direct link between power, speed and gain, so sizing becomes a few lookups instead of guesswork.
- Every gain or CMRR number traces back to one or two devices. Knowing which ones tells you what to change.
- Checking the operating point and corners first saves time later in AC and transient runs.

## Tools

Cadence Virtuoso (schematic, layout, ADE, Spectre), PEX.
