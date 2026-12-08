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
    markersize=100,
    edgecolor="black",
    linewidth=0.5
)
plt.title("Wysokość terenu w punktach")
plt.show()
```

**3. Jak próbkować wartości rastra po linii?**

Podobnie jak w poprzednim punkcie - obiekt liniowy który będzie przekrojem naszego DEM'a warto stworzyć samemu.
Dla potrzeb dydaktyki za dane pokazowe posłuży nam folder /extra/ w pobranych danych NMT.

```python
# Wczytanie i wyświetlenie profilu:
profile = gpd.read_file(path_to_files + "/extra/profil.geojson")

with rasterio.open("NMT_merged.tif") as src:
    dem = src.read(1, masked=True)

    # Wyświetlenie
    fig, ax = plt.subplots(figsize=(10, 8))

    ax.imshow(
        dem,
        cmap=dem_cmap,
        extent=[
            src.bounds.left,
            src.bounds.right,
            src.bounds.bottom,
            src.bounds.top
        ]
    )

    profile.plot(
        ax=ax,
        color="red",
        linewidth=2
    )

    ax.set_title("Profil wysokościowy - lokalizacja")
    plt.show()
```

Przygotujemy teraz algorytm wyliczający i tworzacy wykres profilu wysokościowego na przykładzie powyższych danych.
Dzięki opakowaniu go w metodę, będziemy w stanie puścić go wielkokronie na różnych parametrach:

```python
def generate_elevation_profile(profile_path, dem_path, sampling_interval):

    profile = gpd.read_file(profile_path)
    line = profile.geometry.iloc[0]

    with rasterio.open(dem_path) as src:

        distances = np.arange(0, line.length, sampling_interval)
        distances = np.append(distances, line.length)
        # Dlaczego do distances po np.arrange wykonujemy jeszcze np.append? Co to oznacza?

        # Wykorzystanie funkcji interpolate:
        sample_points = [
            line.interpolate(distance)
            for distance in distances
        ]

        coordinates = [(point.x, point.y) for point in sample_points]
        values = list(src.sample(coordinates, masked=True))
        elevations = [
            value[0] if not np.ma.is_masked(value[0]) else np.nan
            for value in values
        ]

    # Wyświetlenie profilu:
    plt.figure(figsize=(12, 5))
    plt.plot(distances, elevations)

    plt.title(f"Profil wysokościowy - próbka co {sampling_interval} m.") # Co oznacza "f" przed stringiem?
    plt.ylabel("Wysokość [m n.p.m.]")
    plt.grid()
    plt.show()

#####################################################

generate_elevation_profile(path_to_files+"/extra/profil.geojson", "NMT_merged.tif", 500)
generate_elevation_profile(path_to_files+"/extra/profil.geojson", "NMT_merged.tif", 50)
generate_elevation_profile(path_to_files+"/extra/profil.geojson", "NMT_merged.tif", 5)
```

**4. Jak przycinać raster do wektora?**

Jako warstwę poligonową wykorzystamy warstwę gmin z PRG.

```python
gminy = gpd.read_file(path_to_files + "/extra/gminy.shp")


fig, ax = plt.subplots(figsize=(10, 8))
gminy.plot(
    ax=ax,
    facecolor="none",
    edgecolor="black"
)
ax.set_title("Granice gmin")
plt.show()
```

Nim przytniemy raster gminami, zróbmy najpierw czynność odwrotną - przytnijmy cały plik do zasięgu rastra i zobaczmy jak wyglądają w jego obrębie poligony.

```python
with rasterio.open("NMT_merged.tif") as src:
    dem = src.read(1, masked=True)
    raster_bounds = src.bounds

    # Przycięcie gmin do zasięgu rastra:
    gminy = gminy.to_crs(src.crs)
    gminy_clip = gpd.clip(gminy, raster_bounds)

    gminy_clip["powierzchnia"] = ( gminy_clip.geometry.area / 1000000 ).round(2) #m2 na km2
    gminy_clip = gminy_clip.sort_values(by="powierzchnia", ascending=False)
    print(gminy_clip[["JPT_NAZWA_", "powierzchnia"]])

    # Wyświetlenie:
    fig, ax = plt.subplots(figsize=(10, 8))

    ax.imshow(
        dem,
        cmap=dem_cmap,
        extent=[
            src.bounds.left,
            src.bounds.right,
            src.bounds.bottom,
            src.bounds.top
        ]
    )

    # Nałożenie przyciętych gmin:
    gminy_clip.boundary.plot(
        ax=ax,
        color="black",
        linewidth=1
    )

    ax.set_title("Gminy w zasięgu NMT")
    plt.show()
```

Teraz możemy już finalnie poprzycinać raster według zasięgów poligonów gmin:

```python
import os
from rasterio.mask import mask

output_folder = "output/"
os.makedirs(output_folder, exist_ok=True) # Co oznacza parametr exist_ok ?

with rasterio.open("NMT_merged.tif") as src:

    # Minimum i maksimum dla całego rastra - przydatne potem do jednolitego wyświetlania:
    full_dem = src.read(1, masked=True)
    vmin = full_dem.min()
    vmax = full_dem.max()

    for name, geometry in zip(gminy_clip["JPT_NAZWA_"], gminy_clip.geometry):

        out_image, out_transform = mask(src, [geometry], crop=True)

        # Aktualizacja metadanych:
        out_meta = src.meta.copy()
        out_meta.update({
            "height": out_image.shape[1],
            "width": out_image.shape[2],
            "transform": out_transform
        })

        # Zapis:
        output_path = output_folder + f"{name}.tif"

        with rasterio.open(output_path, "w", **out_meta) as dst:
            dst.write(out_image)

        # Wyświetlenie:
        dem = np.ma.masked_equal(out_image[0], src.nodata)

        west, south, east, north = rasterio.transform.array_bounds(
            out_image.shape[1],
            out_image.shape[2],
            out_transform
        )

        plt.figure(figsize=(8, 6))
        plt.imshow(
            dem,
            cmap=dem_cmap,
            extent=[west, east, south, north],
            vmin=vmin,
            vmax=vmax
        )
        plt.title(f"NMT - {name}")
        plt.colorbar(label="Wysokość [m n.p.m.]")
        plt.show()
```

**5. Jak liczyć statystyki rastra dla obszarów poligonów?**



**6 Jak dokonać wektoryzacji rastra oraz rasteryzacji wektora?**



**7. Problemy do samodzielnego rozwiązania:**



**8. Rozbudowa RasterTools:**


