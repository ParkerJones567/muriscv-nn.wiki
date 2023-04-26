## Setup

### Simulator

- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)

### Toolchains

- **Scalar:** Self compiled on `master` branch of [riscv-gnu-toolchain](https://github.com/riscv-collab/riscv-gnu-toolchain)
- **Packed:** Self compiled using patches found in https://github.com/riscv-collab/riscv-gcc/pull/258 and https://github.com/riscvarchive/riscv-binutils-gdb/pull/257
- **Vector:** Self compiled using this working-branch: [`riscv-gcc-rvv-next`](https://github.com/riscv-collab/riscv-gcc/tree/riscv-gcc-rvv-next)

### Models

- [MLPerfTiny](https://github.com/mlcommons/tiny) Benchmark

### Package Versions

- MLonMCU : 2ab749d3747c04f3b01973ef955bda5be0964f0f
- TFLM :  f050eec7e32a0895f7658db21a4bdbd0975087a5
- TVM :  Nightly Pre-Build 
- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2


### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes

### Frameworks

Benchmarks exist for integration with TensorFlow Lite for Microcontrollers (TFLM) and TVM.

## TFLite for Microcontrollers

Comparing reference kernel implementations (`Default`) with `cmsis-nn` optimized kernels and linkage with `libmuriscvnn.a`.


### Audio Wake Words (`aww`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN | Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- | ---------- | ---------- |
| 153529267 | 9.898836860161385 | 144687 | 0.9148835268229759 | 36192 | 0.9997790055248619 | 63653 | 79826 | 0 |  Default |  |
| 15509829 | 1.0 | 158148 | 1.0 | 36200 | 1.0 | 63656 | 93284 | 0 |  muRISCV-NN |  |
| 9026170 | 0.581964507796959 | 157944 | 0.998710069049245 | 36208 | 1.0002209944751381 | 63652 | 93088 | 64 |  muRISCV-NN | VEXT |
| 2135130 | 0.13766302645889905 | 157944 | 0.998710069049245 | 36208 | 1.0002209944751381 | 63652 | 93088 | 1024 |  muRISCV-NN | VEXT |
| 6103815 | 0.3935449578457635 | 202066 | 1.277701899486557 | 36344 | 1.0039779005524863 | 70740 | 126330 | 0 |  muRISCV-NN | PEXT |
 

### Visual Wake Words (`vww`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN | Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- | ---------- | ---------- |
| 433523791 | 9.321081331442645 | 418411 | 0.9688310425311203 | 134508 | 0.9999405275208897 | 337293 | 79910 | 0 |  Default |  |
| 46510032 | 1.0 | 431872 | 1.0 | 134516 | 1.0 | 337296 | 93368 | 0 |  muRISCV-NN |  |
| 27212603 | 0.5850910401437694 | 431668 | 0.9995276378186129 | 134524 | 1.0000594724791103 | 337292 | 93172 | 64 |  muRISCV-NN | VEXT |
| 8775554 | 0.18868088501852676 | 431668 | 0.9995276378186129 | 134524 | 1.0000594724791103 | 337292 | 93172 | 1024 |  muRISCV-NN | VEXT |
| 20123576 | 0.432671729832394 | 475782 | 1.1016736440426793 | 134660 | 1.0010705046239852 | 344380 | 126406 | 0 |  muRISCV-NN | PEXT |
 


### Image Classification (`resnet`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN | Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- | ---------- | ---------- |
| 687851073 | 11.00218466242028 | 184423 | 0.9591377158310797 | 68956 | 1.0001160294714857 | 102485 | 80730 | 0 |  Default |  |
| 62519499 | 1.0 | 192280 | 1.0 | 68948 | 1.0 | 102488 | 88584 | 0 |  muRISCV-NN |  |
| 37856218 | 0.6055105783877123 | 192866 | 1.0030476388599958 | 68956 | 1.0001160294714857 | 102500 | 89162 | 64 |  muRISCV-NN | VEXT |
| 6058820 | 0.09691088535434361 | 192866 | 1.0030476388599958 | 68956 | 1.0001160294714857 | 102500 | 89162 | 1024 |  muRISCV-NN | VEXT |
| 28073840 | 0.4490413462846207 | 238938 | 1.242656542542126 | 69092 | 1.0020885304867437 | 109572 | 124370 | 0 |  muRISCV-NN | PEXT |
 

### Anomaly Detection (`toycar`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN | Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- | ---------- | ---------- |
| 3434813 | 1.7884993491278314 | 347340 | 0.9926041928625318 | 19392 | 1.0 | 280872 | 65260 | 0 |  Default |  |
| 1920500 | 1.0 | 349928 | 1.0 | 19392 | 1.0 | 280872 | 67848 | 0 |  muRISCV-NN |  |
| 729214 | 0.3797000781046602 | 349838 | 0.9997428042340138 | 19396 | 1.0002062706270627 | 280868 | 67766 | 64 |  muRISCV-NN | VEXT |
| 538790 | 0.2805467326217131 | 349838 | 0.9997428042340138 | 19396 | 1.0002062706270627 | 280868 | 67766 | 1024 |  muRISCV-NN | VEXT |
| 788434 | 0.41053579796927886 | 394176 | 1.1264488694817218 | 19536 | 1.0074257425742574 | 287956 | 101224 | 0 |  muRISCV-NN | PEXT |
 

## TVM

Using CMSIS-NN BYOC feature and linkage with `libmuriscvnn.a`.

Extension mapping:
- `VEXT -> cortex-m55`
- `PEXT -> cortex-m7`

Used data/kernel layouts:
- Untuned: `NHWC` (TFLite default)
- Tuned: `NCHW` (Converted using TVM)

### Audio Wake Words (`aww`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN |  Layout   | Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- | --------- | ---------- | ---------- |
| 31435272 | 2.0471029527259086 | 117272 | 1.1771224379178127 | 59448 | 3.1059561128526645 | 56212 | 61044 | 0 | NCHW | Default |  |
| 29580732 | 1.9263330637315235 | 111594 | 1.1201292835203662 | 59448 | 3.1059561128526645 | 56212 | 55366 | 0 | NHWC | Default |  |
| 15699726 | 1.0223851554899133 | 110752 | 1.1116776745026398 | 51276 | 2.6789968652037617 | 56212 | 54524 | 0 | NCHW | Autotuned |  |
| 29576111 | 1.9260321386196126 | 111724 | 1.1214341637725092 | 59448 | 3.1059561128526645 | 56212 | 55496 | 0 | NHWC | Autotuned |  |
| 15355980 | 1.0 | 99626 | 1.0 | 19140 | 1.0 | 36644 | 62966 | 0 |  | muRISCV-NN |  |
| 10091110 | 0.6571452945367212 | 99576 | 0.999498122979945 | 23604 | 1.233228840125392 | 36644 | 62916 | 64 |  | muRISCV-NN | VEXT |
| 3987654 | 0.2596808539735009 | 99576 | 0.999498122979945 | 23604 | 1.233228840125392 | 36644 | 62916 | 1024 |  | muRISCV-NN | VEXT |
| 6755351 | 0.4399166318268193 | 106780 | 1.0718085640294701 | 20292 | 1.0601880877742946 | 36400 | 70304 | 0 |  | muRISCV-NN | PEXT |
 

### Visual Wake Words (`vww`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN |  Layout   | Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- | --------- | ---------- | ---------- |
| 90828165 | 2.0036512279312375 | 550218 | 1.6512847907900818 | 180968 | 2.1144085619479367 | 462932 | 87270 | 0 | NCHW | Default |  |
| 86102169 | 1.8993966975375196 | 530776 | 1.592936501743666 | 180968 | 2.1144085619479367 | 462932 | 67828 | 0 | NHWC | Default |  |
| 46356353 | 1.022611913505727 | 531550 | 1.5952593890866311 | 180968 | 2.1144085619479367 | 462932 | 68602 | 0 | NCHW | Autotuned |  |
| 86102172 | 1.899396763716922 | 530780 | 1.5929485063294178 | 180968 | 2.1144085619479367 | 462932 | 67832 | 0 | NHWC | Autotuned |  |
| 45331325 | 1.0 | 333206 | 1.0 | 85588 | 1.0 | 266324 | 66866 | 0 |  | muRISCV-NN |  |
| 26022364 | 0.5740481664720808 | 333458 | 1.0007562889023607 | 85588 | 1.0 | 266324 | 67118 | 64 |  | muRISCV-NN | VEXT |
| 7585315 | 0.16733053798890724 | 333448 | 1.0007262774379813 | 85588 | 1.0 | 266324 | 67108 | 1024 |  | muRISCV-NN | VEXT |
| 18904383 | 0.4170269234353948 | 340622 | 1.0222565019837577 | 85588 | 1.0 | 266080 | 74466 | 0 |  | muRISCV-NN | PEXT |
 

### Image Classification (`resnet`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN |  Layout   | Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- | --------- | ---------- | ---------- |
| 138976677 | 2.2333217352524524 | 226522 | 1.5416161918632347 | 108360 | 1.9544044441238007 | 163156 | 63350 | 0 | NCHW | Default |  |
| 115540068 | 1.8567010719140045 | 217372 | 1.4793450298765465 | 108360 | 1.9544044441238007 | 163156 | 54200 | 0 | NHWC | Default |  |
| 56900335 | 0.9143746824414708 | 220454 | 1.500319862799276 | 92176 | 1.662506312675853 | 163156 | 57282 | 0 | NCHW | Autotuned |  |
| 115536141 | 1.856637965969585 | 217472 | 1.480025589023942 | 108360 | 1.9544044441238007 | 163156 | 54300 | 0 | NHWC | Autotuned |  |
| 62228686 | 1.0 | 146938 | 1.0 | 55444 | 1.0 | 87332 | 59590 | 0 |  | muRISCV-NN |  |
| 37562250 | 0.6036163129010952 | 147640 | 1.0047775252147164 | 55444 | 1.0 | 87332 | 60292 | 64 |  | muRISCV-NN | VEXT |
| 5764852 | 0.09263978352363089 | 147640 | 1.0047775252147164 | 55444 | 1.0 | 87332 | 60292 | 1024 |  | muRISCV-NN | VEXT |
| 27766118 | 0.4461948304677364 | 156898 | 1.0677836910805918 | 55444 | 1.0 | 87088 | 69734 | 0 |  | muRISCV-NN | PEXT |


### Anomaly Detection (`toycar`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN |  Layout   | Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- | --------- | ---------- | ---------- |
| 3134840 | 1.7202268949664197 | 589618 | 1.814667085233813 | 5492 | 1.1705029838022165 | 537988 | 51614 | 0 | NCHW | Default |  |
| 3134840 | 1.7202268949664197 | 589618 | 1.814667085233813 | 5492 | 1.1705029838022165 | 537988 | 51614 | 0 | NHWC | Default |  |
| 2041108 | 1.120047235945413 | 617982 | 1.9019629568075638 | 6804 | 1.4501278772378516 | 537988 | 79978 | 0 | NCHW | Autotuned |  |
| 2041108 | 1.120047235945413 | 617982 | 1.9019629568075638 | 6804 | 1.4501278772378516 | 537988 | 79978 | 0 | NHWC | Autotuned |  |
| 1822341 | 1.0 | 324918 | 1.0 | 4692 | 1.0 | 273924 | 50978 | 0 |  | muRISCV-NN |  |
| 626114 | 0.34357675100324253 | 324964 | 1.0001415741817936 | 4692 | 1.0 | 273924 | 51024 | 64 |  | muRISCV-NN | VEXT |
| 435690 | 0.23908258662895693 | 324968 | 1.0001538849802103 | 4692 | 1.0 | 273924 | 51028 | 1024 |  | muRISCV-NN | VEXT |
| 680159 | 0.3732336593425709 | 327564 | 1.0081435931527338 | 4692 | 1.0 | 273680 | 53808 | 0 |  | muRISCV-NN | PEXT |



## Code size compared to CMSIS-NN

**WIP**