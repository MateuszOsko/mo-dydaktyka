---
layout: default
title: Raster - Integracja z wektorem
course_id: algorithms
order: 4
---

## Raster - integracja z wektorem

**Dane do ćwiczeń**

<ul>
    <li>
        <a href="{{ '/dane/NMT_geoportal.zip' | relative_url }}" download>
            Sześć przykładowych arkuszy NMT (Geoportal)
        </a>
    </li>
    <li>
        <a href="{{ '/dane/A03_Granice_gmin.zip' | relative_url }}" download>
            Gminy w Polsce (PRG)
        </a>
    </li>
</ul>

<small>*Źródło danych: https://dane.gov.pl +
https://mapy.geoportal.gov.pl + opracowanie własne*</small>


**1. Jak łączyć różne rastry ze sobą w jeden obraz?**

W folderze NMT_geoportal mamy łącznie 6 sąsiadujących ze sobą arkuszy. Poniżej połączymy je w 1 zobrazowanie oraz finalnie w 1 plik.

```python

import rasterio
from rasterio.merge import merge
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.colors import LinearSegmentedColormap
import os

path_to_files = "../dane/NMT_geoportal/"

# Wczytanie rastrów:
raster_files = [
    os.path.join(path_to_files, file)
    for file in os.listdir(path_to_files)
    if file.endswith(".asc")
]

rasters = []

for file in raster_files:
    src = rasterio.open(file, masked=True)
    rasters.append(src)

    print(file, src.shape)

# Połączenie rastrów:
mosaic, transform = merge(rasters)

print(mosaic.shape)

profile = rasters[0].profile.copy()

profile.update(
    driver="GTiff",
    height=mosaic.shape[1],
    width=mosaic.shape[2],
    transform=transform,
    crs="EPSG:2180",
    nodata=-9999
)

# Wyświetlenie rastra:
plt.imshow(np.ma.masked_equal(mosaic[0], -9999), cmap="terrain")
plt.colorbar(label="Wysokość [m n.p.m.]")
plt.title("Połączony NMT")
plt.axis("off")
plt.show()

# Wyświetlania rastra - alternatywna kolorsytyka:
colors = [
    "#006837", # ciemna zieleń
    "#31a354",
    "#78c679",
    "#addd8e",
    "#d9e09a",
    "#c0c04b" # jasny żółty
]
dem_cmap = LinearSegmentedColormap.from_list(
    "dem_green_yellow",
    colors
)

plt.imshow(np.ma.masked_equal(mosaic[0], -9999), cmap=dem_cmap)
plt.colorbar(label="Wysokość [m n.p.m.]")
plt.title("Połączony NMT (2)")
plt.axis("off")
plt.show()
# Jaka kolorystyka wydaje się lepsza? Do jakiego zastosowania?

# Zapis do pliku:
with rasterio.open(
    "NMT_merged.tif",
    "w",
    **profile
) as dst:
    dst.write(mosaic)
```

**2. Jak próbkować wartości rastra po punktach?**

Na potrzeby tego zadania warto wyklikać własne punkty kontrolne (np w qgisie) lub stworzyć nową warstwę punktową za pomocą geopandas.
Dla potrzeb dydaktyki za dane pokazowe posłuży nam folder /extra/ w pobranych danych NMT.

```python
import geopandas as gpd

points = gpd.read_file(path_to_files + "/extra/punkty.geojson")

# Pobranie współrzędnych punktów:
coordinates = [(point.x, point.y) for point in points.geometry]

# Próbkowanie rastra:
with rasterio.open("NMT_merged.tif") as src:
    values = list(src.sample(coordinates))

points["wysokosc"] = [value[0] for value in values]

# Wyświetlenie wyników:
print(points[["id", "geometry", "wysokosc"]])

# Wizualizacja:
points.plot(
    column="wysokosc",
    cmap="copper",
    legend=True,
    markersize=100
)
plt.title("Wysokość terenu w punktach")
plt.show()
```

**3. Jak próbkować wartości rastra po linii?**



**4. Jak przycinać raster do wektora?**



**5. Jak liczyć statystyki rastra dla obszarów poligonów?**



**6 Jak dokonać wektoryzacji rastra oraz rasteryzacji wektora?**



**7. Problemy do samodzielnego rozwiązania:**



**8. Rozbudowa RasterTools:**


