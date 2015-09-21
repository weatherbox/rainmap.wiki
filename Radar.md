1kmメッシュ全国合成レーダー
======
1kmメッシュ 降水強度 10分間隔

[１ｋｍメッシュ全国合成レーダー](http://www.jmbsc.or.jp/hp/online/f-online3f.html)

[配信資料に関する技術情報第１６２号](http://www.data.jma.go.jp/add/suishin/jyouhou/pdf/162.pdf)


# 利用可能
http://database.rish.kyoto-u.ac.jp/arch/jmadata/synthetic-original.html

# データ
1 data = 8 bit

ランレングス圧縮

1°x1° = 80 * 120 = 9600 points

## wgrib2

使い方  
http://fujin.geo.kyushu-u.ac.jp/~hayasaki/Linux_tips/how2use_wgrib2

    wgrib2 Z__C_RJTD_20150821130000_RDR_JMAGPV_Ggis1km_Prr10lv_ANAL_grib2.bin -order we:ns -no_header -ieee out.bin

-> 33MB 4byte * 2560 * 3360


## Level Values Packing (5.200)
http://www.nco.ncep.noaa.gov/pmb/docs/grib2/grib2_temp5-200.shtml

## Run Length Encoding

配信資料に関する技術情報 (気象編) 第 108 号 補足資料その２  
http://www.data.jma.go.jp/add/suishin/jyouhou/pdf/108.pdf


# JavaScript Binary

https://github.com/ukyo/binary-websocket-samples/blob/master/README.md

http://www.html5rocks.com/ja/tutorials/webgl/typed_arrays/
