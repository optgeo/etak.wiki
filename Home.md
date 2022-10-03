# optgeo/etak

## Who We Are
We are DWG7 Objective 4 of the UN Open GIS Initiative owned by Santosh. Hidenori is providing this material for the team. 

## Objective
Demonstrate how Hidenori creates vector tiles from multiple layers. 

## Specifications
### Software Used
#### OGR
OGR can usually be installed by `apt install gdal-bin`.

#### Tippecanoe
https://github.com/felt/tippecanoe

#### Charites
https://github.com/unvt/charites

### Hosting environment
- GitHub Pages

### Source Data
[Estonian Basic Map](https://geoportaal.maaamet.ee/eng/Maps-and-Data/Estonian-Basic-Map/Download-Basic-Map-p663.html) from Land Board, Republic of Estonia. We convert the following layers for demonstratiion: 

1. E203 (line) for watercourse (5,629 features)
1. E204 (line) for coastline (137,762 features)
1. Korgus (line) for contour lines (238,427 features)

## Steps
### Clone this repository
```zsh
git clone https://github.com/optgeo/etak
cd etak
```

### Download the source data
```zsh
curl -o shp.zip "https://geoportaal.maaamet.ee/index.php?lang_id=2&plugin_act=otsing&andmetyyp=pohikaart&dl=1&f=ETAK_Eesti_pohikaart_2022_SHP.zip&page_id=663"
unzip shp.zip
```
This took about 2 hours to download the data from Japan. The data size was about 1.8GB. 

### Check the contents of the source data
```zsh
ogrinfo
```

### See the contents of each layer as GeoJSON Text Sequence
```zsh
ogrinfo -al
```

### Decide the names of layers
1. `e203` for E203 (line)
1. `e204` for E204 (line)
1. `korgus` for Korgus (line)
