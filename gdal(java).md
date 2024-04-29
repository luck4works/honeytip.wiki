# 놀랍게도 레퍼런스 문서가 없다!
정확히는 있는데 설명 없이 이름만 있다!

# 세팅(윈도우)
1. maven repo를 받아서는 안됨
> * native lib(*.dll)이 필요하며, 기타 등등도 필요하다.
> * https://www.gisinternals.com/status.php 에 있는 아래 이름의 전체 패키지를 받을 것
> * MSVC 2022 x64 [release-????-x64-gdal-?-?-mapserver-?-?] 
> * 라이브러리 꼬이니 maven repo는 사용하지 말고, 전체 패키지의 gdal.jar 또는 gdal-버전.jar를 외부 라이브러리 추가로 사용할 것
2. 환경변수 설정
> *  GDAL_DATA : ~\bin\gdal-data
> *  PROJ_LIB : ~\bin\proj9\share (proj.db 경로)
> *  PATH : ~\bin\gdal\java (실질적으로 프로젝트에서 사용할 jar파일 및 gdalalljni.dll), ~\bin (native lib 경로)

# org.gdal.gdal
> * 간단히 말해서 raster 데이터를 다룰 때 사용
> * input 데이터의 형태는 dataset이다.
> * band의 개념은 래스터에서만 쓰는듯
```java
//초기화
gdal.AllRegister();

//gdal.RasterizeLayer의 옵션, 대상 지정 시 놀랍게도 FIELD가 아니라 ATTRIBUTE를 사용한다.
Vector<String> options = new Vector<String>();
options.add("ATTRIBUTE=대상컬럼");

//데이터셋을 만든 후 다시 조정해야 한다...
Dataset rasterDataset = gdal.GetDriverByName("GTiff").Create(outputPath, xCor, yCor, 1, gdalconst.GDT_Int16);
rasterDataset.SetGeoTransform(new double[] { extent[0] - 2.5, pixel_size, 0, extent[2] - 2.5, 0, pixel_size });
```

# org.gdal.ogr
> * 간단히 말해서 vector 데이터를 다룰 때 사용
> * input 데이터의 형태는 datasource 이다.
> * layer의 개념은 벡터에서만 쓰는듯
```java
//초기화
ogr.RegisterAll(); 

//레이어 생성
Layer shpLayer = ogr.GetDriverByName("ESRI Shapefile").CreateDataSource(outputShpPath).CreateLayer(layerName, srs, ogr.wkbPoint);

//레이어에 피처 생성(험난하다...)

//feature정의..를 한다...
FeatureDefn featureDef = new FeatureDefn();
featureDef.SetGeomType(1);
featureDef.AddFieldDefn(cd);
featureDef.AddFieldDefn(cu);

//점 형태의 지오메트리를 만들고, 점 배열을 추가한다...
Geometry geo = new Geometry(1);
geo.AddPoint(csvFeature.GetFieldAsInteger("x-coord"), csvFeature.GetFieldAsInteger("y-coord"));

//feature의 지오메트리(=geom)와 필드값을 설정한다...
Feature feature = new Feature(featureDef);
feature.SetGeometry(geo);
feature.SetField("cd", csvFeature.GetFieldAsDouble("Cd"));
feature.SetField("cu", csvFeature.GetFieldAsDouble("Cu"));

//레이어에 피처를 생성한다...
shpLayer.CreateFeature(feature);
```
