# Creative Sound Blaster DSP firmware

Original Creative firmware for MCU execution in 86Box. These files are
not patched, and do not include the modified 4.13 or custom 4.17 images.
Copyright remains with the respective owners, as stated in the repository LICENSE.

| DSP | Filename | Bytes | CRC32 | SHA256 |
| --- | --- | ---: | --- | --- |
| 2.02 | `sbv202.bin` | 4096 | `001ad348` | `ca043adee25ca2414d810fe5678d1c08522ab2035b466dc5ecad072a6d133cf2` |
| 3.02 | `v302_4k_4701c5fc.bin` | 4096 | `4701c5fc` | `796cfa6a173b2c1db9dcb644bf655657b1447177f011586bfa59022f51343605` |
| 4.04 | `v404-8k_49fc3869.bin` | 8192 | `49fc3869` | `4d59a4ea1aa416cb774d07ab1ef11a5806433f0b4709dd5e23709ceaf5062348` |
| 4.05 | `v405-8k_e51aff23.bin` | 8192 | `e51aff23` | `40cca2ff1a8caea58c0348bc6fa4191ed98bd31de8301719e6223b45ee4f22ab` |
| 4.11 | `v411-8k_4d75e821.bin` | 8192 | `4d75e821` | `7f091b9d2e9b837d11d5c203e582e6aab685f66b0ae3d8950c62f11a02f76395` |
| 4.12 | `v412-8k_e5d3a248.bin` | 8192 | `f69d1672` | `eda7a09a32a7fbba5f4d85ec0c9ee535f7a7fa9756b2d9fd5685eb015c0454db` |
| 4.13 | `v413-8k_e22e9001.bin` | 8192 | `e22e9001` | `6cff63bc296f69fe153133fb1c528b3f3c5094d63dce149689c6432d8b8b7aaa` |
| 4.16 | `v416-8k_b15514ef.bin` | 8192 | `b15514ef` | `119665c05515477e0178f3b2fc7f3271c36b84b3dc64c32d60048894d39a9912` |

## Sources

- 2.02: assembled from [TubeTime original disassembly](https://github.com/TubeTimeUS/sb-firmware/blob/a45580807f0aaec4469977e6b8a9d32f060319c9/sbv202.asm).
- 3.02: assembled from [S95Sedan CT1341 disassembly](https://github.com/S95Sedan/CT1741_DSP/blob/c64cff9a7730a6071f5166872c55b9a91640ac08/assembly/v302_4k_4701c5fc.asm).
- 4.04, 4.05, 4.11, 4.12, 4.13 and 4.16: original decrypted binaries from
  [S95Sedan firmware archive](https://github.com/S95Sedan/CT1741_DSP/tree/c64cff9a7730a6071f5166872c55b9a91640ac08/firmware).

The 2.02 and 3.02 sources were assembled using AS31 Intel HEX output.
The files contain the physical 0000h-0FFFh ROM address range. The 3.02
source emits an extra FFh at 1000h, outside its 4 KiB ROM; it is not part
of the supplied 4096-byte image. Its in-range CRC32 matches the source filename.

The 4.12 archive filename contains a stale CRC. The actual CRC32 is
`f69d1672`, and the binary is byte-identical to the archive initial upload at
[7f91e1c9482c23194ce203276816989fab31157f](https://github.com/S95Sedan/CT1741_DSP/commit/7f91e1c9482c23194ce203276816989fab31157f).
The historical filename is retained to match the loader; the contents were not changed.
