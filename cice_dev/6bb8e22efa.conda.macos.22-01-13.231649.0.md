- repo = **https://github.com/apcraig/CICE** : **ompC**
- hash = 6bb8e22efa8fec5846d5434c519d5274996a9a6e
- hash created by apcraig <anthony.p.craig@gmail.com> Thu Jan 13 02:35:25 2022 +0000
- vers = CICE_6.3.0
- tested by tcraig, 2022-01-13 23:16:49 UTC
- conda : Generic conda setup
- macos : (NOTE: may vary) GNU Fortran 7.3.0, clang 9.0.1, openmpi 4.0.2, netcdf 4.5.2
- 6 total tests: 6 pass, 0 fail
- 6 total regressions: 0 pass, 0 fail, 6 other

|Bld|Run|Test| Regr | Compare | Timing | Case |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| ![#AAAAAA](images/AAAAAA.png) | ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#AAAAAA](images/AAAAAA.png)  | ![#AAAAAA](images/AAAAAA.png)  | ![#AAAAAA](images/AAAAAA.png)  TL=26.29() Dyn=4.74() Col=16.98() | conda macos restart gx3 1x2 |
| ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#AAAAAA](images/AAAAAA.png)  | ![#AAAAAA](images/AAAAAA.png)  | ![#AAAAAA](images/AAAAAA.png)  TL=28.52() Dyn=4.36() Col=19.40() | conda macos restart gx3 2x1 |
| ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#AAAAAA](images/AAAAAA.png)  | ![#AAAAAA](images/AAAAAA.png)  | ![#AAAAAA](images/AAAAAA.png)  TL=27.75() Dyn=8.94() Col=12.82() | conda macos smoke gx3 1x1 debug run1day |
| ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#AAAAAA](images/AAAAAA.png)  | ![#AAAAAA](images/AAAAAA.png)  | ![#AAAAAA](images/AAAAAA.png)  TL=10.61() Dyn=1.89() Col=6.82() | conda macos smoke gx3 1x2 run2day |
| ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#AAAAAA](images/AAAAAA.png)  | ![#00C000](images/00C000.png) conda macos smoke gx3 1x2 run2day | ![#AAAAAA](images/AAAAAA.png)  TL=11.31() Dyn=1.67() Col=7.64() | conda macos smoke gx3 2x1 run2day thread |
| ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#00C000](images/00C000.png) | ![#AAAAAA](images/AAAAAA.png)  | ![#AAAAAA](images/AAAAAA.png)  | ![#AAAAAA](images/AAAAAA.png)  TL=9.56() Dyn=2.91() Col=4.40() | conda macos smoke gx3 2x2 debug run1day |

--------

