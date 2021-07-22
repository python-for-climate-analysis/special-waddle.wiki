### 슈퍼컴 환경설정

 * 컴파일러 및 필수 라이브러리 불러오기

   ```bash
   $ module load PrgEnv-cray
   $ module load cray-hdf5
   $ module load cray-netcdf

   ```

 * 환경변수 선언

   ```bash
   $ module load PrgEnv-cray
   $ module load cray-hdf5
   $ module load cray-netcdf

   ```


### COAWST 다운로드

 * 계정발급(생략)
    * ID: siyang
    * PW: ID하나둘셋넷다섯

 * 다운로드
   ```bash
   $ mkdir ~/COAWSTv3.6/latest
   $ cd ~/COAWSTv3.6/latest
   $ svn checkout --username siyang https://coawstmodel.sourcerepo.com/coawstmodel/COAWST .
   ```