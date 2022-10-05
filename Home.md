# optgeo/etak
This document is available at https://github.com/optgeo/etak/wiki.

## Who We Are
We are DWG7 (Domain Working Group 7 - Smart Maps) Objective 4 of the UN Open GIS Initiative owned by Santosh. Hidenori (@hfu) is providing this material for the team. 

## Objective
Demonstrate how Hidenori creates vector tiles from multiple layers. 

## Specifications
### Software Used
#### OGR - geospatial data conversion
OGR can usually be installed by `apt install gdal-bin`.

#### Tippecanoe - vector tile production
https://github.com/felt/tippecanoe

#### Charites - style.json 
https://github.com/unvt/charites

#### budo - HTTP hosting for development
https://github.com/mattdesl/budo

`npm install -g budo`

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
This took about 40 minutes to download the data from Japan. The data size was about 1.8GB. 

```zsh
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current                                                                               
                                 Dload  Upload   Total   Spent    Left  Speed                                                                                 
100 1768M  100 1768M    0     0   707k      0  0:42:41  0:42:41 --:--:-- 1011k 
```

### Check the contents of the source data

```zsh
$ ogrinfo ETAK_Eesti_pohikaart_2022_SHP/Kihid/E_203_vooluveekogu_j.shp 
INFO: Open of `ETAK_Eesti_pohikaart_2022_SHP/Kihid/E_203_vooluveekogu_j.shp'
      using driver `ESRI Shapefile' successful.
1: E_203_vooluveekogu_j (3D Line String)
$ ogrinfo ETAK_Eesti_pohikaart_2022_SHP/Kihid/E_204_kaldajoon_j.shp 
INFO: Open of `ETAK_Eesti_pohikaart_2022_SHP/Kihid/E_204_kaldajoon_j.shp'
      using driver `ESRI Shapefile' successful.
1: E_204_kaldajoon_j (3D Line String)
$ ogrinfo ETAK_Eesti_pohikaart_2022_SHP/Kihid/Korgus_j.shp 
INFO: Open of `ETAK_Eesti_pohikaart_2022_SHP/Kihid/Korgus_j.shp'
      using driver `ESRI Shapefile' successful.
1: Korgus_j (Line String)
```

### See the contents of each layer as GeoJSON Text Sequence

```zsh
ogr2ogr -f GeoJSONSeq /vsistdout/ ETAK_Eesti_pohikaart_2022_SHP/Kihid/E_203_vooluveekogu_j.shp
ogr2ogr -f GeoJSONSeq /vsistdout/ ETAK_Eesti_pohikaart_2022_SHP/Kihid/E_204_kaldajoon_j.shp
ogr2ogr -f GeoJSONSeq /vsistdout/ ETAK_Eesti_pohikaart_2022_SHP/Kihid/Korgus_j.shp
```

### Decide the names of layers

1. `e203` for E203 (line)
1. `e204` for E204 (line)
1. `korgus` for Korgus (line)

### Create a single GeoJSON Text Sequence from these 3 layers, adding `tippecanoe` properties

The `tippecanoe` properties, documented in https://github.com/felt/tippecanoe#geojson-extension, are to control the layer name, minzoom, and maxzoom of each feature. 

Let's set `minzoom` and `maxzoom` to 12 for the first run.

I created a small Ruby script named `filter.rb` for this. 

```ruby
require 'json'

def filter(f, layer, minzoom, maxzoom)
  f[:tippecanoe] = {
    :layer => layer,
    :minzoom => minzoom,
    :maxzoom => maxzoom
  }
  f
end

[
  { :f => 'E_203_vooluveekogu_j', :l => 'e203', :minzoom => 12, :maxzoom => 12 }, 
  { :f => 'E_204_kaldajoon_j', :l => 'e204', :minzoom => 12, :maxzoom => 12 },
  { :f => 'Korgus_j', :l => 'korgus', :minzoom => 12, :maxzoom => 12 }
].each {|r|
  cmd = <<-EOS
ogr2ogr -dim 2 -f GeoJSONSeq /vsistdout/ ETAK_Eesti_pohikaart_2022_SHP/Kihid/#{r[:f]}.shp
  EOS
  IO.popen(cmd, 'r+') {|io|
    io.each {|l|
      f = filter(JSON.parse(l), r[:l], r[:minzoom], r[:maxzoom])
      print "\x1e#{JSON.dump(f)}\n"
    }
  }
}
```

`ruby filter.rb` returns a stream of a single GeoJSON Text Sequence containing 3 layers. This will be an input to Tippecanoe.

### check if the filter works properly.
```zsh
$ ruby filter.rb | head                                                                                                                            
Warning 1: The output driver does not natively support Date type for field muutmisaeg. Misconversion can happen. -mapFieldType can be used to control field ty
pe conversion.                                                                                                                                                
Warning 1: The output driver does not natively support Date type for field geom_muutm. Misconversion can happen. -mapFieldType can be used to control field ty
pe conversion.                                                                                                                                                
Warning 1: The output driver does not natively support Date type for field valjavote. Misconversion can happen. -mapFieldType can be used to control field typ
e conversion.                                                                                                                                                 
{"type":"Feature","properties":{"etak_id":2214657,"kood":203,"kood_t":"Vooluveekogu","tyyp":50,"tyyp_t":"Kraav","telje_tyyp":10,"telje_ty00":"Maa-pealne telg"
,"laius":10,"laius_t":"1-2 m","telje_staa":10,"telje_st00":"Põhitelg","kkr_kood":null,"knr_id":null,"nimetus":null,"mps_id":null,"markused":null,"vajalik":30,
"vajalik_t":"Korras","andmeallik":46,"korgusalli":999,"ruumikujua":46,"muutmisaeg":"2019-03-12","geom_muutm":"2019-03-12","valjavote":"2022-01-03"},"geometry"
:{"type":"LineString","coordinates":[[24.5588739,59.4221152,26.625],[24.5567289,59.4226134,26.627],[24.5552116,59.4229498,26.665],[24.5534525,59.4233418,27.22
7],[24.5509919,59.4238704,26.991],[24.5507131,59.4239285,26.987],[24.5506114,59.4239188,27.207]]},"tippecanoe":{"layer":"e203","minzoom":12,"maxzoom":12}}    
{"type":"Feature","properties":{"etak_id":2293811,"kood":203,"kood_t":"Vooluveekogu","tyyp":50,"tyyp_t":"Kraav","telje_tyyp":10,"telje_ty00":"Maa-pealne telg"
,"laius":10,"laius_t":"1-2 m","telje_staa":10,"telje_st00":"Põhitelg","kkr_kood":null,"knr_id":null,"nimetus":null,"mps_id":null,"markused":null,"vajalik":30,
"vajalik_t":"Korras","andmeallik":46,"korgusalli":999,"ruumikujua":46,"muutmisaeg":"2019-03-12","geom_muutm":"2019-03-12","valjavote":"2022-01-03"},"geometry"
:{"type":"LineString","coordinates":[[24.4682289,59.3187991,32.126],[24.4702091,59.3184374,32.248],[24.4704354,59.3183487,32.358],[24.4706431,59.318257,32.122
],[24.4714886,59.3178392,32.323],[24.4723094,59.3173777,32.173],[24.4723859,59.3173484,32.161],[24.472453,59.3173371,32.152],[24.4724992,59.3173201,32.147],[2
4.4725233,59.3173027,32.14]]},"tippecanoe":{"layer":"e203","minzoom":12,"maxzoom":12}}                                                                        
{"type":"Feature","properties":{"etak_id":2296355,"kood":203,"kood_t":"Vooluveekogu","tyyp":50,"tyyp_t":"Kraav","telje_tyyp":10,"telje_ty00":"Maa-pealne telg"
,"laius":10,"laius_t":"1-2 m","telje_staa":10,"telje_st00":"Põhitelg","kkr_kood":null,"knr_id":null,"nimetus":null,"mps_id":null,"markused":null,"vajalik":30,
"vajalik_t":"Korras","andmeallik":46,"korgusalli":999,"ruumikujua":46,"muutmisaeg":"2019-03-12","geom_muutm":"2019-03-12","valjavote":"2022-01-03"},"geometry"
:{"type":"LineString","coordinates":[[24.4697477,59.3138198,32.194],[24.4693391,59.3136792,32.045],[24.4683374,59.3134324,31.532]]},"tippecanoe":{"layer":"e20
3","minzoom":12,"maxzoom":12}}
...
```

```zsh
$ ruby filter.rb | wc -l
Warning 1: The output driver does not natively support Date type for field muutmisaeg. Misconversion can happen. -mapFieldType can be used to control field type conversion.
Warning 1: The output driver does not natively support Date type for field geom_muutm. Misconversion can happen. -mapFieldType can be used to control field type conversion.
Warning 1: The output driver does not natively support Date type for field valjavote. Misconversion can happen. -mapFieldType can be used to control field type conversion.
Warning 1: The output driver does not natively support Date type for field muutmisaeg. Misconversion can happen. -mapFieldType can be used to control field type conversion.
Warning 1: The output driver does not natively support Date type for field geom_muutm. Misconversion can happen. -mapFieldType can be used to control field type conversion.
Warning 1: The output driver does not natively support Date type for field valjavote. Misconversion can happen. -mapFieldType can be used to control field type conversion.
 1276780
```

### Create vector tiles from the sequence using Tippecanoe

```zsh
mkdir -p docs/zxy
ruby filter.rb | tippecanoe --no-tile-compression --minimum-zoom=12 --maximum-zoom=12 -f -e docs/zxy
```

### Check `metadata.json`

```zsh
$ cat docs/zxy/metadata.json                                                                                                                       
{                                                                                                                                                             
"name": "docs/zxy",                                                                                                                                           
"description": "docs/zxy",                                                                                                                                    
"version": "2",                                                                                                                                               
"minzoom": "12",                                                                                                                                              
"maxzoom": "12",                                                                                                                                              
"center": "27.026367,57.727612,12",                                                                                                                           
"bounds": "21.764535,57.509190,28.421874,59.822014",                                                                                                          
"type": "overlay",                                                                                                                                            
"format": "pbf",                                                                                                                                              
"generator": "tippecanoe v2.1.0",                                                                                                                             
"generator_options": "tippecanoe '--minimum-zoom=12' '--maximum-zoom=12' -f -e docs/zxy",                                                                     
"json": ...
```

### Copy `optbv-intl` HTML files as scaffold

```
curl -o docs/index.html https://optgeo.github.io/optbv-intl/example.html
```

### Test the scaffold

```
budo -d docs
```

https://localhost:9966 should work as below: 

![ 2022-10-04 6 13 49](https://user-images.githubusercontent.com/18297/193683883-9adbe958-38c4-4634-8909-5d653f9a1f95.jpg)

### Create `style.yml` for Charites

```yaml
version: 8
name: etak

sources: 
  v: 
    type: vector
    minzoom: 12
    maxzoom: 12
    tiles:
      - >-
        http://localhost:9966/zxy/{z}/{x}/{y}.pbf
    attribution: Estonian Land Board 2018

layers:
  - id: e204 # coastline
    type: line
    source: v
    source-layer: e204 
    paint: 
      line-color: rgb(20, 90, 255)
  - id: e203 # watercourse
    type: line
    source: v
    source-layer: e203
    paint: 
      line-color: rgb(0, 176, 236)
  - id: korgus # contour
    type: line
    source: v
    source-layer: korgus
    paint: 
      line-color: rgb(200, 160, 60)
```

### Convert `style.yml` to `docs/style.json`

```zsh
charties build style.yml docs/style.json
```

### Check the location of Tallinn, Estonia
latitude: 59.447846, longitude: 24.774427.

### Rewrite `docs/index.html`
Update `style`, `center`, and `zoom`.

```html
<!doctype html>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
<link rel="stylesheet" href="https://unpkg.com/maplibre-gl@latest/dist/maplibre-gl.css"/>
<script src="https://unpkg.com/maplibre-gl@latest/dist/maplibre-gl.js"></script>
</head>
<body>
<style>
body { margin:0; padding:0; font-family: 'Roboto', sans-serif; color: #333333}
#map { top:0; height: 100vh; width: 100vw; position: fixed; z-index: 0; }
</style>
<div id="map"></div>
<script>
const map = new maplibregl.Map({
  container: "map",
  style: "style.json",
  hash: true, 
  center: [24.774, 59.448],
  zoom: 12,
  maxZoom: 22
})
map.addControl(new maplibregl.NavigationControl())
map.addControl(new maplibregl.ScaleControl({
  maxWidth: 200, unit: "metric"
}))
</script>
</body>
```

### Run `budo` again

```zsh
budo -d docs
```

![ 2022-10-04 21 47 44](https://user-images.githubusercontent.com/18297/193823241-52204850-6980-4c84-8654-2ffb83ccd074.jpg)

It works. 

### Rewrite `style.yml` for GitHub Pages

```yaml
version: 8
name: etak

sources: 
  v: 
    type: vector
    minzoom: 12
    maxzoom: 12
    tiles:
      - >-
        https://optgeo.github.io/etak/zxy/{z}/{x}/{y}.pbf
    attribution: Estonian Land Board 2018

layers:
  - id: e204 # coastline
    type: line
    source: v
    source-layer: e204 
    paint: 
      line-color: rgb(20, 90, 255)
  - id: e203 # watercourse
    type: line
    source: v
    source-layer: e203
    paint: 
      line-color: rgb(0, 176, 236)
  - id: korgus # contour
    type: line
    source: v
    source-layer: korgus
    paint: 
      line-color: rgb(200, 160, 60)
```

```zsh
charites build style.yml docs/style.json
```

### Push to GitHub

```zsh
git add .
git commit -m update
git push orgin main
```

### Available in GitHub Pages

https://optgeo.github.io/etak
