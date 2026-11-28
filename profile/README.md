# What is `ecp5dsp`?

This is an umbrella org for trying to improve DSP tile support on ECP5 FPGAs in [nextpnr](https://github.com/YosysHQ/nextpnr) and by extension, [oss-cad-suite](https://github.com/YosysHQ/oss-cad-suite-build). This is a solo project with no association to any of the projects mentioned, although we are extremely grateful they exist.

In short, while the ECP5 series has pretty complete multiplier support in nextpnr (`MULT18X18D`), the ECP5 has a lot more stuff available inside its DSP 'halves' which cannot be used in the open tools yet - specifically:

- `ALU54B`: An ALU with dynamic opcodes (add/sub/and/or/not type operations, rounding, multiply-accumulate and so on).
- `PRADD18A`: A 'pre-adder' for adding things before the multipliers
- `MULT9X9D`, `PRADD9A`, `ALU24B`: More granular multipliers/adders/alus where roughly 2 of each can be instantiated for every 1 of the above 'larger' versions.
- Pipeline registers: there are a lot of extra accumulator/pipeline registers which can be switched on between all of the above blocks, to improve timing. There's also a 'HIGHSPEED' switch which can be used for fast multiplexing of the DSP tiles between multiple sources.

For gruesome details, I recommend reading Lattice' datasheet which covers the architecture of the ECP5's DSP tiles, called `ECP5 and ECP5-5G sysDSP User Guide`.

# Why?

The above hard DSP blocks represent a lot of logic, which the open tools can't currently take advantage of.
For (extremely) DSP-heavy designs, being able to use these primitives can represent a LUT/area saving of up to 50%, alongside >2x achievable speed.
This opens up a lot more applications, especially on the lower-end ECP5 parts.

# Goals

The goal of these repos is to:
 - Make it possible to instantiate (manually) and use all parts of the ECP5 DSP tiles mentioned above
   - Currently no interest in automatic inference in yosys, as I'd rather place these myself.
 - Create an accurate simulation model of all of the above blocks, verify the sim model matches hardware on every ECP5 size (-25, -45, -85), with random fuzzing across all configuration flags.

# Status

The new cells above are verified working on -25, -45 and -85 parts in every location in the FPGA. This was checked with a massive suite of /extra/ fuzzing scripts (not the prjtrellis fuzzing scripts), which randomly generate dsp designs alongside a model of the design, and verified the model matched the hardware as probed by an ILA. Mostly this was different FIR/FFT architectures fuzzed across all possible configuration flags of the DSP tile. These hardware fuzzing scripts are NOT included here, as they are an absolute mess, and are quite board-specific.

NOTE: These repositories currently do NOT include simulation models. If you need them, suggest using the ones included with Diamond.

# Installing / Using

See https://github.com/ecp5dsp/ecp5dsp-build

# LLM Disclosure / Upstreaming / Support

Some of the changes in these repositories are LLM-assisted. As I know how frustrating it can be to receive AI PRs, and considering YosysHQ's AI Policy, I have no intention of trying to upstream this, instead intending this project exist as a friendly fork.
