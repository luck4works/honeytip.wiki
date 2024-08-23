### wms 사용 시 gwc 캐싱 설정
* 캐시 기본 설정 메뉴에서 다음을 체크
> * GeoServer WMS와 직접적인 통합 사용
> * 명시적으로 TILED 파라미터 설정
* 캐싱 작업 수행
* openlayers 호출
```js
const layers = [
  new TileLayer({
    source: new OSM(),
  }),
  new TileLayer({
    extent: [-13884991, 2870341, -7455066, 6338219],
    source: new TileWMS({
      url: 'https://ahocevar.com/geoserver/wms',
      params: {'LAYERS': 'topp:states', 'TILED': true}, //tiled:true를 명시
      serverType: 'geoserver',
      // Countries have transparency, so do not fade tiles:
      transition: 0,
    }),
  }),
];
const map = new Map({
  layers: layers,
  target: 'map',
  view: new View({
    center: [-10997148, 4569099],
    zoom: 4,
  }),
});
```
### 참고사항: openlayers에서 사용 시
* 일반 WMS
> * ImageLayer from 'ol/layer.js';
> * ImageWMS from 'ol/source/ImageWMS.js';
* tiled(gwc cached)
> * TileLayer from 'ol/layer/WebGLTile.js';
> * TileWMS from 'ol/source/TileWMS.js';
* 의문점 타일레이어의 종류는 2개다?
> * tileLayer from 'ol/layer.js';
> * tileLayer from 'ol/layer/WebGLTile.js';
### 제대로 동작하지 않는 듯한 기분이 들 때
* 원인: openlayers의 요청이 지오서버 기본 grid셋(256x256)에 정확히 맞지 않아 다시 일반 wms으로 생성하는 것으로 보임
* 해결방안1: tiledwms 레이어 생성 시 params에 높이, 너비를 직접 256x256으로 지정
```js
 params: {
            'LAYERS': 'AREA35:AREA35', 'TILED': true, 'VERSION': '1.3.0',
            'FORMAT': 'image/png8', 'WIDTH': 256, 'HEIGHT': 256, 'CRS': 'EPSG:27700'
        },
```
* 해결방안2: map 생성 시 pixelRatio 옵션을 설정
```js
const map = new Map({
  layers: layers,
  target: 'map',
  view: new View({
    center: [-10997148, 4569099],
    zoom: 4,
  }),
  pixelRatio: 1,
});
```
* 2번 방안이 제일 깔끔하고, 이 외에 FORMAT_OPTION이나 TILEGRID를 직접 설정하는 방법도 있는 것으로 보임
* 출처: https://gis.stackexchange.com/questions/328364/geoserver-not-caching-tiles-when-using-wms-with-direct-integration-enabled-and-c