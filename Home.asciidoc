欢迎使用 mapbox-offline-server 百科，在这里将为大家提供地图调测资源!

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/qmjy/mapbox-offline-server)

# 1. 常见瓦片地址

## 1.1 高德地图
* 高德卫星影像：https://webst01.is.autonavi.com/appmaptile?style=6&x={x}&y={y}&z={z}
* 高德大字体电子地图：http://wprd04.is.autonavi.com/appmaptile?lang=zh_cn&size=1&style=7&x={x}&y={y}&z={z}
* 高德路网：https://wprd01.is.autonavi.com/appmaptile?x={x}&y={y}&z={z}&lang=zh_cn&size=1&scl=2&style=8<ype=11
* 高德路网带地名：https://wprd01.is.autonavi.com/appmaptile?lang=zh_cn&size=1&scale=1&style=8&x={x}&y={y}&z={z}

## 1.2 腾讯地图
* 腾讯电子地图：https://rt1.map.gtimg.com/tile?z={z}&x={x}&y={y}&styleid=0&version=256

## 1.3 天地图
* 天地图路网：https://t0.tianditu.gov.cn/cia_w/wmts?tk=xxx&layer=cia&style=default&tilematrixset=w&Service=WMTS&Request=GetTile&Version=1.0.0&Format=tiles&TileMatrix={z}&TileCol={x}&TileRow={y}
* 天地图底图：https://t0.tianditu.gov.cn/img_w/wmts?tk=xxx&layer=img&style=default&tilematrixset=w&Service=WMTS&Request=GetTile&Version=1.0.0&Format=tiles&TileMatrix={z}&TileCol={x}&TileRow={y}

## 1.4 Arcgis
* 冷色主题：

https://services.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Light_Gray_Base/MapServer/WMTS/tile/1.0.0/Canvas_World_Light_Gray_Base/default/default028mm/{z}/{y}/{x}/

* 暗黑主题：

https://services.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Dark_Gray_Base/MapServer/WMTS/tile/1.0.0/Canvas_World_Dark_Gray_Base/default/default028mm/{z}/{y}/{x}/

* 地形渲染：  

https://services.arcgisonline.com/ArcGIS/rest/services/NatGeo_World_Map/MapServer/tile/{z}/{y}/{x}
https://services.arcgisonline.com/ArcGIS/rest/services/USA_Topo_Maps/MapServer/tile/{z}/{y}/{x}

* 海洋渲染：

https://server.arcgisonline.com/ArcGIS/rest/services/Ocean/World_Ocean_Base/MapServer/tile/{z}/{y}/{x}

## 1.5 Openstreetmap(Arcgis)
https://esri.maps.arcgis.com/apps/View/index.html?appid=d6b18a2e774c4959ba855f6ac90952a2
https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png


# 2. 地图样式
地图配色可以参考如下开源项目 
https://github.com/NatEvatt/awesome-mapbox-gl-styles

# 3. 字体文件
* korywka fonts: https://github.com/korywka/fonts.pbf  
* osm-seed-visor: https://github.com/developmentseed/osm-seed-visor/tree/master/fonts  
* SimSun Regular（宋体）：https://pan.baidu.com/s/1lv69EP5QlaUnlKZlH4-qlA  
* Microsoft YaHei Regular（雅黑）：https://pan.baidu.com/s/1-tJr-PpKSFRxlfhWwtc0Kw  
* Microsoft YaHei Bold：https://pan.baidu.com/s/1Ls1hgLIbcu5impJ086x5DQ  
* Arial Regular：https://pan.baidu.com/s/102-e8pYKB2CO9bvP3LvWug  

# 4. 底图在线预览

https://map.wemapgis.com/
