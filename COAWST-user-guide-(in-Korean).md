양신일(forshoo9@gmail.com) 작성, 2021년 7월 25일

# 설치 준비

## 구성

- 접합 툴(Coupler): `Model Coupling Toolkit (MCT) v 2.6.0`
- 해양 모델(Ocean): `Regional Ocean Modeling System (ROMS) 3.9`
- 대기 모델(Atmosphere): `Weather Research and Forecasting Model (WRF) v 4.2.2`
- 파랑 모델(Wave): `Simulating Waves Nearshore (SWAN) v 41.31`, `WAVEWATCH III (WW3) v 7.12`, & `Infragravity wave model (InWave) v 2.0`
- 침전/수송 모델(Sediment Transport): `Community Sediment Transport Modeling Systems (CSTMS)`

> COAWST 논문: `Warner, J.C., Armstrong, B., He, R., and Zambon, J.B., 2010, Development of a Coupled Ocean-Atmosphere-Wave-Sediment Transport (COAWST) modeling system: Ocean Modeling, v. 35, no. 3, p. 230-244.`

## 다운로드

- 계정발급(생략)

    ```
    ID: siyang
    PW: ID하나둘셋넷다섯
    ```

- 다운로드

    ```bash
    $ mkdir ~/COAWSTv3.6/latest
    $ cd ~/COAWSTv3.6/latest
    $ svn checkout --username siyang <https://coawstmodel.sourcerepo.com/coawstmodel/COAWST> .
    ```

## 슈퍼컴 환경설정

- 컴파일러 및 필수 라이브러리 불러오기

    ```bash
    $ module load PrgEnv-cray
    $ module load cray-hdf5
    $ module load cray-netcdf
    ```

- 환경변수 선언

    ```bash
    $ export NETCDF_INCDIR=$NETCDF/include
    $ export NETCDF_LIBDIR=$NETCDF/lib
    $ export NETCDF_CONFIG=$NETCDF/bin/nc-config
    $ export MCT_INCDIR=$HOME/mpich2/mct/include
    $ export MCT_LIBDIR=$HOME/mpich2/mct/lib
    ```