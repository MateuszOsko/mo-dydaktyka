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


**5. Jak wykorzystywać okna analityczne i operacje lokalne?**


**6. Problemy do samodzielnego rozwiązania:**


**7. Rozbudowa RasterTools::**

