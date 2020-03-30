
# Configure work environment on Windows

Platforms: Windows 10, 64-bit
Verion: Python 3.7

## Dependencies:

1. GDAL‑3.0.4‑cp37‑cp37m‑win_amd64.whl
2. Fiona‑1.8.13‑cp37‑cp37m‑win_amd64.whl
3. pyproj‑2.6.0‑cp37‑cp37m‑win_amd64.whl
4. Rtree‑0.9.4‑cp37‑cp37m‑win_amd64.whl

## Steps:
1. Download the files that match the platforma nd verions from https://www.lfd.uci.edu/~gohlke/pythonlibs/

2. Install packages (stick with the order)

   a). 'C:\Users\...\Python\Python37\Scripts>pip3.7 install  C:\...\GDAL‑3.0.4‑cp37‑cp37m‑win_amd64.whl'

   b). 'C:\Users\...\Python\Python37\Scripts>pip3.7 install C:\...\Fiona‑1.8.13‑cp37‑cp37m‑win_amd64.whl'

   c). 'C:\Users\...\Python\Python37\Scripts>pip3.7 install C:\...\pyproj‑2.6.0‑cp37‑cp37m‑win_amd64.whl'

   d). 'C:\Users\...\Python\Python37\Scripts>pip3.7 install C:\...\Rtree‑0.9.4‑cp37‑cp37m‑win_amd64.whl'


3. Given no erros, now it's good to go

   `C:\Users\...\Python\Python37\Scripts>pip3.7.exe intall geopandas`

4. Test it with IDEL (version 3.7.4)

   '>>> import geopandas as pdg'
   '>>>' 