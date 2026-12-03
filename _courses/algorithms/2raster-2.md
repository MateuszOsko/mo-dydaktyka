---
layout: default
title: Raster - Algebra mapowa
course_id: algorithms
order: 3
---

## Raster - algebra mapowa

**Dane do ćwiczeń**

<ul>
    <li>
        <a href="{{ '/dane/raster/jelenia_gora.zip' | relative_url }}" download>
            Zobrazowanie wielokanałowe (Sentinel-2) fragmentu Jeleniej Góry
        </a>
    </li>
    <li>
        <a href="{{ '/dane/raster/DEM_kotlina_klodzka.tif' | relative_url }}" download>
            DEM obszaru Kotliny Kłodzkiej (z poprzedniego bloku)
        </a>
    </li>
</ul>

<small>*Źródło danych: https://www.quickmaptools.com/download-satellite-imagery + opracowanie własne*</small>

**1. Jak wykonywać operacje matematyczne na rastrach?**

Przed rozpoczęciem analiz, jak zawsze chcielibyśmy przyjrzeć się nowym danym - wyświetlmy je już znanymi nam sposobami:

```python
import numpy as np
import rasterio
import matplotlib.pyplot as plt

path = "../dane/raster/sentinel-2-l2a_2026-08-27_S2B_MSIL2A_20260827T100019_R122_T33UWS_20260827T135233/sentinel-2-l2a_2026-08-27_S2B_MSIL2A_20260827T100019_R122_T33UWS_20260827T135233_"

with rasterio.open(path + "B04.tif") as src:
    red = src.read(1)

with rasterio.open(path + "B03.tif") as src:
    green = src.read(1)

with rasterio.open(path + "B02.tif") as src:
    blue = src.read(1)


rgb_stacked = np.stack([red, green, blue])
raster_rgb = np.moveaxis(rgb_stacked, 0, -1)

raster_rgb1 = raster_rgb / raster_rgb.max() * 255
raster_rgb1 = raster_rgb1.astype(np.uint8)

raster_rgb2 = raster_rgb.astype(float).copy()
for i in range(3):
    low = np.percentile(raster_rgb2[:, :, i], 2)
    high = np.percentile(raster_rgb2[:, :, i], 98)

    raster_rgb2[:, :, i] = np.clip(
        (raster_rgb2[:, :, i] - low) / (high - low),
        0,
        1
    )

plt.imshow(raster_rgb2)
plt.axis("off")
plt.show()
```

Na poszczególnych kanałach rastrów wykonywać możemy proste operacje matematyczne:

```python
# Na każdym kanale możemy wykonywać operacje na tablicach numpy:
red1 = red + 10
red2 = np.add(red, 10) #Tożsame z poprzednią linią

print(red[0:5])
print(red1[0:5])
print(red2[0:5])

# Analogicznie inne operacje:

print(red[0:5, 0:5] - 1000)
print(red[0:5, 0:5] / 1000)
print(red[0:5, 0:5] * 1000)
print(np.sqrt(red[0:5, 0:5]))
# I tak dalej, i tak dalej...
```

**2. Jak wykonywać operacje na wielu warstwach - na przykładzie algorytmu obliczającego NDVI**

Analogicznie do operacji na 1 warstwie wykonywać możemy operacje na wielu. Prosty przykład na obliczenie NDVI na podstawie kanałów czerwieni (RED) i podczerwieni (NIR):

```python
# Kanał bliskiej podczerwieni
with rasterio.open(path + "B08.tif") as src:
    nir = src.read(1).astype(float)

# Obliczamy wskaźnik NDVI zgodnie ze wzorem:
ndvi = (nir - red) / (nir + red)

plt.imshow(ndvi, cmap="RdYlGn", vmin=-1, vmax=1)
plt.colorbar(label="NDVI")
plt.axis("off")
plt.show()
```

**3. Jak dokonywać prostej klasyfikacji na podstawie warunków?**

Klasyfikacja za pomocą np.where():

```python
from matplotlib.colors import ListedColormap

# Do prostej reklasyfikacji użyć można funkcji np.where(), poznanej na poprzednim bloku, który umożliwia przepisanie rastra na wartości 0/1:
classification1 = np.where(ndvi > 0.4, 1, 0)

# Wyświetlenie wyników:
unique = np.unique(classification1)
cmap = ListedColormap(plt.cm.RdYlGn(np.linspace(0, 1, len(unique))))

plt.imshow(classification1, cmap=cmap)
plt.colorbar(ticks=unique)
plt.axis("off")
plt.show()
```

Do bardziej rozbudowanej klasyfikacji warto jednak użyć np.select(). Przykład użycia:

```python
# Definiujemy warunki klasyfikacji
conditions = [
    ndvi < 0,
    (ndvi >= 0) & (ndvi < 0.2),
    (ndvi >= 0.2) & (ndvi < 0.5),
    ndvi >= 0.5
]

# Tworzymy klasy, a następnie samą klasyfikację:
classes = [1, 2, 3, 4]

classification2 = np.select(conditions, classes)

# Wyświetlenie wyników:
unique2 = np.unique(classification2)
cmap2 = ListedColormap(plt.cm.RdYlGn(np.linspace(0, 1, len(unique2))))

plt.imshow(classification2, cmap=cmap2)
plt.colorbar(ticks=unique2)
plt.axis("off")
plt.show()
```

Dodatkowo do klasyfikacji możemy używać więcej niż 1 kanału na raz. Poniżej przykład w którym biorąc pod uwagę kanał czerwony, zielony i niebieski klasyfikujemy obszar na podstawie tego jaki jest dominujący:

```python
# Klasyfikacja na podstawie dominującego kanału RGB
conditions = [
    (red > green) & (red > blue),
    (green > red) & (green > blue),
    (blue > red) & (blue > green)
]

# 0 - czerwony, 1 - zielony, 2 - niebieski
classification_rgb = np.select(conditions, [0, 1, 2])

# Wyświetlenie wyników:
cmap = ListedColormap(["red", "green", "blue"])

plt.imshow(classification_rgb, cmap=cmap, vmin=0, vmax=3)
plt.colorbar(ticks=[1, 2, 3])
plt.axis("off")
plt.show()
```

**4. Jak tworzyć pochodne modeli wysokościowych?**

Dla znanego nam już z poprzedniego bloku DEM obszaru Kotliny Kłodzkiej obliczymy 3 pochodne modele:
* Nachylenie (slope)
* Ekspozycja (aspect)
* Zacienienie (hillshade)

Przypomnienie prezentacji danych:

```python
from rasterio.enums import Resampling
from rasterio.warp import calculate_default_transform, reproject

path = "../dane/raster/"

with rasterio.open(path+"DEM_kotlina_klodzka.tif") as src:

    # Wczytanie + reprojekcja rastra na układ metryczny:

    dem_src = src.read(1, masked=True)

    transform, width, height = calculate_default_transform(
        src.crs, "EPSG:2180",
        src.width, src.height,
        *src.bounds
    )

    dem = np.full((height, width), np.nan, dtype=np.float32)

    reproject(
        source=dem_src,
        destination=dem,
        src_transform=src.transform,
        src_crs=src.crs,
        dst_transform=transform,
        dst_crs="EPSG:2180",
        src_nodata=src.nodata,
        dst_nodata=np.nan,
        resampling=Resampling.bilinear
    )

    xres = transform.a # Szerokość komórki rastra - przyda się później
    yres = abs(transform.e) # Wysokość komórki rastra - przyda się później

plt.imshow(dem, cmap="terrain")
plt.colorbar(label="Wysokość [m]")
plt.title("DEM")
plt.show()
```

Pochodne:

```python
# Gradient - potrzebny do dalszych obliczeń

dz_dy, dz_dx = np.gradient(dem, yres, xres)

# Nachylenie (slope)

slope = np.degrees(np.arctan(np.hypot(dz_dx, dz_dy)))

plt.imshow(slope, cmap="YlOrRd")
plt.colorbar(label="Nachylenie [°]")
plt.title("Slope")
plt.show()

# Ekspozycja (aspect)

aspect = np.degrees(np.arctan2(-dz_dx, dz_dy)) % 360

plt.imshow(aspect, cmap="twilight", vmin=0, vmax=360)
plt.colorbar(label="Kierunek [°]")
plt.title("Aspect")
plt.show()

# Zacienienie (hillshade)

azimuth = np.radians(180)  # Światło z południa
altitude = np.radians(45)  # Wysokość światła 45°

slope_rad = np.radians(slope)
aspect_rad = np.radians(aspect)

hillshade = (
    np.sin(altitude) * np.cos(slope_rad) +
    np.cos(altitude) * np.sin(slope_rad) *
    np.cos(azimuth - aspect_rad)
)

hillshade = np.clip(hillshade, 0, 1)

plt.imshow(hillshade, cmap="gray")
plt.colorbar(label="Oświetlenie")
plt.title("Hillshade")
plt.show()
```

**5. Jak wykorzystywać okna analityczne i operacje lokalne?**

```python
from scipy.ndimage import median_filter, gaussian_filter
import matplotlib.pyplot as plt

path = "../dane/raster/"
with rasterio.open(path+"DEM_kotlina_klodzka.tif") as src:
    height = src.height
    width = src.width

    dem = src.read(
        1,
        window=((height // 2, height), (width // 2, width)),
        masked=True
    )
    # Co zmienia powyższy parametr 'window'?


# Różne metody przeliczania po lokalnym oknie: median_filter , gaussian_filter:
dem_median = median_filter(dem, size=30)
dem_gaussian = gaussian_filter(dem, sigma=6)

# Wizualizacja
fig, axes = plt.subplots(1, 3, figsize=(18, 7))

results = [
    (dem, "Oryginalny DEM"),
    (dem_median, "Median Filter 30x30"),
    (dem_gaussian, "Gaussian Filter sigma=6")
]

for ax, (data, title) in zip(axes, results):
    ax.imshow(data, cmap="terrain", vmin=dem.min(), vmax=dem.max())
    ax.set_title(title)
    ax.axis("off")

plt.tight_layout()
plt.show()
```

Na koniec zaiplementujemy własny algorytm wykorzystujący **zmienne** okno lokalne.
Dla obszarów o dużym nachyleniu zastosujemy mniejsze okna lokalne, dla obszarów o małym nachyleniu - większe.
Implementacja:

```python
# Obliczenie slope:
dem_data = dem.filled(np.nan)
dy, dx = np.gradient(dem_data, yres, xres) # Rozdzielczość z poprzednich wyliczeń (już w metrach)
slope = np.degrees(
    np.arctan(np.sqrt(dx**2 + dy**2))
)

# Kryteria okna w zależności od nachylenia:
window_map = np.zeros(slope.shape, dtype=np.uint8)
window_map[slope < 10] = 45 # Łagodny teren – duże okno
window_map[(slope >= 10) & (slope < 25)] = 30 # Umiarkowane nachylenie – średnie okno
window_map[slope >= 25] = 15 # Strome tereny – małe okno

# Okna lokalne:
dem_15 = median_filter(dem_data, size=15)
dem_30 = median_filter(dem_data, size=30)
dem_45 = median_filter(dem_data, size=45)

# Wybór odpowiedniego okna:
dem_smoothed = dem_15.copy()
dem_smoothed[window_map == 30] = dem_30[window_map == 30]
dem_smoothed[window_map == 45] = dem_45[window_map == 45]

# Przywrócenie maski NoData
dem_smoothed = np.ma.array(
    dem_smoothed,
    mask=np.ma.getmaskarray(dem)
)

# Wizualizacja:
fig, axes = plt.subplots(1, 2, figsize=(16, 7))

vmin = dem.min()
vmax = dem.max()

axes[0].imshow(dem, cmap="terrain", vmin=vmin, vmax=vmax)
axes[0].set_title("Oryginalny DEM")

axes[1].imshow(dem_smoothed, cmap="terrain", vmin=vmin, vmax=vmax)
axes[1].set_title("DEM po wygładzeniu – zmienne okno")

for ax in axes:
    ax.axis("off")

plt.tight_layout()
plt.show()

# Jak możemy zinterpretowac wyniki tego wygładzania?
```

**6. Problemy do samodzielnego rozwiązania:**

<ol type="a">
    <li>Dla pobranego przez siebie dowolnego rastra oblicz i wyświetl mapę wskaźnika NDVI</li>
    <li>Dla DEM kotliny kłodzkiej stwórz klasyfikację z 4 klasami: tereny z nachyleniem 0-5°, 5-15°, 15-30°, powyżej 30° ; wyświetl zobrazowanie</li>
    <li>Zmodyfikuj algorytm zmiennego okna lokalnego aby zamiast nachylenia brał pod uwagę wysokość terenu (progi wedle swojego uznania)</li>
</ol>

**7. Rozbudowa RasterTools::**

W ramach rozbudowy raster tools dodajmy 2 nowe funkcje:
* Klasyfikacja rastra RGB (3 klasy, decyduje którego koloru jest najwięcej)
* Wygładzanie rastra (z parametrem okna lokalnego, użycie dem_median)
