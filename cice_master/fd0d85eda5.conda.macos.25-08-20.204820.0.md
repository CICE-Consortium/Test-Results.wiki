- repo = **https://github.com/cice-consortium/CICE** : **main**
- hash = fd0d85eda573bd19e25105a0e1248b71900fc4b5
- hash created by Tony Craig <apcraig@users.noreply.github.com> Wed Aug 20 13:05:56 2025 -0700
- vers = CICE_6.6.2
- tested by tcraig, 2025-08-20 20:48:20 UTC
- conda : Generic conda setup
- macos : (NOTE: may vary) GNU Fortran 7.3.0, clang 9.0.1, openmpi 4.0.2, netcdf 4.5.2
- 6 total tests: 6 pass, 0 fail
- 6 total regressions: 0 pass, 6 fail, 0 other

|Bld|Run|Test| Regr | Compare | Timing | Case |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| ![#AAAAAA](images/AAAAAA.png) | ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#F00000](images/F00000.png) cice 3ba4042bfa 241119-013820 | ![#AAAAAA](images/AAAAAA.png)  | ![#00C000](images/00C000.png)  TL=22.61(25.73) Dyn=4.12(4.18) Col=10.89(15.28) | conda macos restart gx3 1x2 |
| ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#F00000](images/F00000.png) cice 3ba4042bfa 241119-013820 | ![#AAAAAA](images/AAAAAA.png)  | ![#00C000](images/00C000.png)  TL=25.06(26.79) Dyn=3.82(3.80) Col=12.01(16.86) | conda macos restart gx3 2x1 |
| ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#F00000](images/F00000.png) cice 3ba4042bfa 241119-013820 | ![#AAAAAA](images/AAAAAA.png)  | ![#00C000](images/00C000.png)  TL=26.73(27.42) Dyn=9.89(9.61) Col=10.46(11.82) | conda macos smoke gx3 1x1 debug run1day |
| ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#F00000](images/F00000.png) cice 3ba4042bfa 241119-013820 | ![#AAAAAA](images/AAAAAA.png)  | ![#00C000](images/00C000.png)  TL=9.30(9.60) Dyn=1.65(1.58) Col=4.42(5.73) | conda macos smoke gx3 1x2 run2day |
| ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#F00000](images/F00000.png) cice 3ba4042bfa 241119-013820 | ![#00C000](images/00C000.png) conda macos smoke gx3 1x2 run2day | ![#00C000](images/00C000.png)  TL=11.15(10.13) Dyn=1.54(1.51) Col=4.77(6.53) | conda macos smoke gx3 2x1 run2day thread |
| ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#F00000](images/F00000.png) cice 3ba4042bfa 241119-013820 | ![#AAAAAA](images/AAAAAA.png)  | ![#00C000](images/00C000.png)  TL=11.06(10.10) Dyn=3.18(3.14) Col=3.52(4.07) | conda macos smoke gx3 2x2 debug run1day |

--------

