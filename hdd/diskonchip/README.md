# M-Systems DiskOnChip 2000 and Millennium firmware

The files of M-Systems' DOS utilities, unchanged. 86Box puts the selected one
on a new DiskOnChip; from then on the firmware is in the chip's image, where
M-Systems' `DUPDATE` and `DFORMAT` can replace it.

`doc2000_v<version>_<processor>.bin`: the driver is for that processor or a
better one. The ones with a `p` at the end are Phoenix compatible: they have a
customized mount sequence for BIOSes such as Phoenix's.

| Version | Original names | From |
|---|---|---|
| 1.21 | `DOC121.EXB`, `DOC121P.EXB` | `DOC_V1.21.zip`, digital-circuitry.com |
| 1.23 | `DOC123.EXB`, `DOC123P.EXB`, `DOC123.086`, `DOC123P.086` | `DOC_V1.23.zip`, digital-circuitry.com |
| 4.2 | `doc42.exb`, `doc42p.exb`, `doc42.086`, `doc42p.086` | `DOC_V4.20.zip`, digital-circuitry.com |
| 5.1.4 | `DOC514.EXB`, `DOC514P.EXB` | `DOC_V5.14.zip`, digital-circuitry.com |

## The boot code

`doc2000_ipl.bin` is the boot code (IPL) that the DiskOnChip 2000 has in its
mask ROM: two parts of 64 bytes, which the chip repeats in the first and the
second 2 KB of its window. It needs an 80186 or better. The Millennium has
none: it loads its boot code from the flash.

It is derived from M-Systems' own tools for making and testing the chips,
which have these 128 bytes to compare a chip with:

| Tool | From | Offset in the file |
|---|---|---|
| `DOCPMAP.EXE` | `DOC_V1.23.zip` | F45Ch |
| `DOCPADC.EXE` | `DOC_V1.23.zip` | FB94h |
| `DOCPMAP.EXE` | `DOC_V4.20.zip` | F69Eh |
| `DOCPADC.EXE` | `DOC_V4.20.zip` | FDD6h |

`DOCPMAP` reads the first 4 KB of the window and takes any difference for a
fault of the chip. These versions are for the DiskOnChip 2000 of up to 288 MB. A
dump of a real chip has the same bytes:
<https://github.com/sergev/vak-opensource>, `dos/diskonchip/b.hexdump`.
