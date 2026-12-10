# Evidence: file hashes (SHA-256)

Every claim about versions in the main guide comes from comparing these hashes. "Before" = copied off the SD card before any change. "After" = the official release file.

| File | Before (SHA-256) | After (SHA-256) | Matches official release before? | Matches after? |
|---|---|---|---|---|
| `atmosphere/package3` | `3cc9d6ca5688e403c36974bced1089397ef8b36a4252f720207ae3d41a6eb557` | `946bb5a85c35b1204dfeae230ad3415803e0848745bb41f8e0ccee4ff27a96f9` | Atmosphere 1.12.0 (yes) | Atmosphere 1.12.2 (yes) |
| `atmosphere/stratosphere.romfs` | `c42867d7ff7d81e2cb0b7ae41458092cb3a8b6ed7e83938afb3ed457dcc24486` | `fddb8a4285d061bfc320eb48bce1c4615353c9eaa905e7620d0d74aa7ad82b8f` | Atmosphere 1.12.0 (yes) | Atmosphere 1.12.2 (yes) |
| `atmosphere/hbl.nsp` | `853df8526557b82c6b2018a8a102d22e8306687415e49653530dfd9a1d603b32` | `853df8526557b82c6b2018a8a102d22e8306687415e49653530dfd9a1d603b32` | Atmosphere 1.12.0 (same in every release since 1.10) | Atmosphere 1.12.2 (yes) |
| `switch/daybreak.nro` | `fb38f4a79c932dffbfa7979070c3e0ea27c82394f027ab0971c06457566696e4` | `cf8a958baffbd9a306d29b2cba62133c25bd5ab7fcedf841523c7590f90593ba` | Atmosphere 1.12.0 (yes) | Atmosphere 1.12.2 (yes) |
| `switch/haze.nro` | `f4f90dfdbf28291c18ecb069026573125e35216f5656f216992b862e2b0dabf6` | `b3b9943874f448ecc5b129cde87418b65ea5f5590eeb63be31cec89589b48f04` | Atmosphere 1.12.0 (yes) | Atmosphere 1.12.2 (yes) |
| `switch/reboot_to_payload.nro` | `942205f38253e434b2a96debbc58cc909ba299e0051e3bfdcc573a0a236869b5` | `7472ef269efa7bf9dcd19fd74260f5a0fb5654cbaef26985cdd078c5aceca113` | Atmosphere 1.12.0 (yes) | Atmosphere 1.12.2 (yes) |
| `hbmenu.nro` | `6cf6d130515723ebe0041c2479420caf9726895087439ff7b2e528c2ed39c100` | `6cf6d130515723ebe0041c2479420caf9726895087439ff7b2e528c2ed39c100` | Atmosphere 1.12.0 (same in every release since 1.10) | Atmosphere 1.12.2 (yes) |
| `bootloader/sys/nyx.bin` | `441d4ca58099f277de76c90c172f2804e9a809ec1db44ca6a011b0a92b93a4f4` | `309f58f934b50c4ae990f8dbb02b7106c16b9391bb1e516d66f1aa48871d1e6d` | not matched to a published release | hekate 6.5.5 / Nyx 1.9.5 (yes) |
| `bootloader/update.bin` | `9d318ee81d1643ef352877bbcf3500106c4a2bb794f3d2e0edcc9fdae182e785` | `09752abd207803708add6e22151e94b71ffbaaff769d1bad759584b76ef6f05e` | not matched to a published release | hekate 6.5.5 / Nyx 1.9.5 (yes) |
| `bootloader/sys/emummc.kipm` | `fe4e96486e2bb4518358b0260da89071a511714485280ed4d0e54a524ecd829d` | `a0154fcbd43dad6ef5d076e5565ed4a8216686aeab89b3107878f33d33a63d22` | not matched to a published release | hekate 6.5.5 / Nyx 1.9.5 (yes) |
| `bootloader/sys/l4t/sc7exit_b01.bin` | `2d8629e4e8fe8e7973b1cf5f0d0fa2e3614ede96a3e939f5508e5d807d8c7786` | `39361cb53efff5b85cc3b97d89610cbb76dbf6d3110afe879d0e87e32a672f59` | not matched to a published release | hekate 6.5.5 / Nyx 1.9.5 (yes) |

## Official digests published by the projects (for the "after" files)

- Atmosphere 1.12.2 zip: `57d0019ff430af4b712899ff58fd341da8d9ed38159c51ade8e29fd42ecb2dda`
- `fusee.bin` (1.12.2, re-issued 2026-11-13): `e8b8d926d5b9d68719a60c2ed40de7c0d9564417b366bdabe9975c2af9956d65`
- `hekate_ctcaer_6.5.5.bin`: `09752abd207803708add6e22151e94b71ffbaaff769d1bad759584b76ef6f05e`
- `hekate_ctcaer_6.5.5_Nyx_1.9.5.zip`: `e3c6613fc9e099d00683063855812a6059247da6e9d75f2caa203f9e78e5df56`

## The standalone hekate file that was on the card root

`hekate_ctcaer_6.5.4.bin` before: `95f6e933e32e028f3ae90f0b0857ff47800e834bdace38a0ab019d8ed35a8c24`. Official 6.5.4 digest from GitHub: `95f6e933e32e028f3ae90f0b0857ff47800e834bdace38a0ab019d8ed35a8c24`. Equal: **True**.
