高解像度降水ナウキャスト 画像タイル
=====

http://www.jma.go.jp/jp/highresorad/


# data
```
equirectangular projection (正距円筒図法) L.Projection.LonLat

origin: 100°E 61°N

bounds:
  lon(x) 100-170E 70°
  lat(y) 7-61N° 54°

zoom: 2,4,6

tile size: 256px
```


ref. http://www.jma.go.jp/jp/highresorad/table/jquery.jmanowcast.properties.xml

# url

ex. http://www.jma.go.jp/jp/highresorad/highresorad_tile/HRKSNC/201505131635/201505131635/zoom2/2_1.png

````
/201505131635/201505131635/zoom2/2_1.png
/{refTime}/{imgTime}/zoom{z}/{x}_{y}.png
```

+ refTime 初期時刻
+ imgTime 画像が表す時刻
+ z ズーム(2,4,6のみ)
+ x
+ y


# L.TileLayer.JMANowcast

extends L.TileLayer

getTileUrl()

## override

project to spherical mercator

+ _update
+ _tileShouldBeLoaded
+ _getTilePos
+ _getTileSize
+ _createTile

[タイル計算](https://docs.google.com/spreadsheets/d/1zBlUaj4UyQX5yu0nsbENQ9bfLYQhaWFXevfBbYDaifI/edit?usp=sharing)