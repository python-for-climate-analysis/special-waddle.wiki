# Preparation of environment with Conda

## Installing Conda

1. In your browser, download a Conda installer for Linux: 

* anaconda2 (https://docs.anaconda.com/anaconda/install/linux/)
   > Anaconda Individual Edition is a free, easy-to-install package manager, environment manager, and Python distribution with a collection of 1,500+ open source packages with free community support. Anaconda is platform-agnostic, so you can use it whether you are on Windows, macOS, or Linux.

* miniconda (https://docs.conda.io/en/latest/miniconda.html)
   >Miniconda is a free minimal installer for conda. It is a small, bootstrap version of Anaconda that includes only conda, Python, the packages they depend on, and a small number of other useful packages, including pip, zlib, and a few others. Use the conda install command to install 720+ additional conda packages from the Anaconda repository.

2. In your terminal, run the installer:
* anaconda2 (https://docs.anaconda.com/anaconda/install/linux/)
   ```bash
   bash Anaconda3-2020.02-Linux-x86_64.sh
   ```

* miniconda (https://docs.conda.io/en/latest/miniconda.html)
   ```bash
   bash Miniconda3-latest-Linux-x86_64.sh
   ```

3. Follow the prompts on the installer screens.

4. If you are unsure about any setting, accept the defaults. You can change them later.

5. To make the changes take effect, close and then re-open your terminal window.

6. Test your installation. In your terminal or Anaconda Prompt, run the command conda list. A list of installed packages appears if it has been installed correctly.

## Create a new environment with Conda

After the installation, create a new clean environment with conda:
```bash
conda create -n xesmf_env python=3.7
``` 

Once the conda environment is created, you must activate conda environment:
```bash
conda activate xesmf_env
echo "conda activate xesmf_env" >> .~/.bashrc
```

## Installing python packages

You can continue to install other packages in this environment:

* [wrf-python](https://wrf-python.readthedocs.io/en/latest/):

   > A collection of diagnostic and interpolation routines for use with output from the Weather Research and Forecasting (WRF-ARW) Model. This package provides over 30 diagnostic calculations, several interpolation routines, and utilities to help with plotting via cartopy, basemap, or PyNGL. The functionality is similar to what is provided by the NCL WRF package.

   Required dependencies: ```Python 3.5+, numpy 1.11+, wrapt 1.10+, and setuptools 38.0+```

   Highly recommended packages: ```xarray 0.7.0+, PyNIO 1.4.3+, and netcdf4 1.2.0+```

   Plotting packages: ```PyNGL 1.4.3+, matplotlib 1.4.3+, cartopy 0.13+, and basemap 1.0.8+```

   Installing via Conda:
   ```bash
   conda install -c conda-forge wrf-python xarray pynio netcdf4 pyngl matplotlib cartopy basemap
   ```

   The following packages will be downloaded:

   ```
    package                    |            build
    ---------------------------|-----------------
    _libgcc_mutex-0.1          |      conda_forge           3 KB  conda-forge
    _openmp_mutex-4.5          |            1_gnu          22 KB  conda-forge
    ca-certificates-2021.5.30  |       ha878542_0         136 KB  conda-forge
    certifi-2021.5.30          |   py37h89c1867_0         141 KB  conda-forge
    libblas-3.9.0              |       9_openblas          11 KB  conda-forge
    libcblas-3.9.0             |       9_openblas          11 KB  conda-forge
    libgcc-ng-9.3.0            |      h2828fa1_19         7.8 MB  conda-forge
    libgfortran-ng-9.3.0       |      hff62375_19          22 KB  conda-forge
    libgfortran5-9.3.0         |      hff62375_19         2.0 MB  conda-forge
    libgomp-9.3.0              |      h2828fa1_19         376 KB  conda-forge
    liblapack-3.9.0            |       9_openblas          11 KB  conda-forge
    libopenblas-0.3.15         |pthreads_h8fe5266_1         9.2 MB  conda-forge
    numpy-1.19.5               |   py37h038b26d_2         5.3 MB  conda-forge
    openssl-1.1.1k             |       h7f98852_0         2.1 MB  conda-forge
    pandas-1.0.5               |   py37h0da4684_0        10.1 MB  conda-forge
    python-dateutil-2.8.2      |     pyhd8ed1ab_0         240 KB  conda-forge
    python_abi-3.7             |          2_cp37m           4 KB  conda-forge
    pytz-2021.1                |     pyhd8ed1ab_0         239 KB  conda-forge
    six-1.16.0                 |     pyh6c4a22f_0          14 KB  conda-forge
    wrapt-1.12.1               |   py37h5e8e339_3          47 KB  conda-forge
    wrf-python-1.3.2.6         |   py37h4536401_0         5.1 MB  conda-forge
    xarray-0.18.2              |     pyhd8ed1ab_0         599 KB  conda-forge
    ------------------------------------------------------------
                                           Total:        43.4 MB
   ```

   Installing extra packages:
   ```bash
   conda install -c conda-forge pynio netcdf4 pyngl matplotlib cartopy basemap
   ```


* [xESMF](https://xesmf.readthedocs.io/en/latest/index.html) (python>=3.5) for regridding:

   >It uses ESMF/ESMPy as backend and can regrid between general curvilinear grids with all ESMF regridding algorithms, such as a bilinear, conservative and nearest neighbor.

   Highly recommended packages: ```xarray, dask, netCDF4, matplotlib, cartopy, scipy, and jupyterlab```

   Getting xESMF is as simple as:
   ```bash
   conda install -c conda-forge xesmf
   ```

   Some platforms you might get
   >ImportError: Regrid(filename) requires PIO and does not work if ESMF has not been built with MPI support. 

   So, I highly recommend to install ESMPy version as below:
   ```bash
   conda install -c conda-forge xesmf esmpy=7.1.0 dask scipy jupyterlab
   ```

* [pyroms](https://github.com/ESMG/pyroms) for ROMS (Regional Ocean Modeling System):

   The following are required and are all available from Conda-Forge.

    * Python >= 3.4 (Python 3.8 currently recommended for new environments)
    * numpy
    * scipy
    * matplotlib
    * basemap
    * netcdf4
    * **cftime**
    * **lpsolve55**
    * **pip**

    The following is optional: Pyroms can be built and run without it but some of the functionality will be missing.

    * scrip, a Python implementation of [SCRIP](https://github.com/SCRIP-Project/SCRIP), the Spherical Coordinate Remapping and Interpolation Package. This is used by the pyroms module. The Python scrip code (a rather old version) is [bundled in pyroms](https://github.com/ESMG/pyroms/tree/python3/pyroms/external/scrip) and can be built and installed separately as described below. 
    * In future we plan to move from the bundled scrip code to a stand-alone package like [ESMF/ESMPy](https://www.earthsystemcog.org/projects/esmpy/) or PySCRIP.

    The following is optional and provides high-resolution coastlines for basemap:

    * **basemap-data-hires**

    ```bash
    conda install -c conda-forge cftime lpsolve55 pip
    ```


* Extra packages

   ```bash
   conda install -c conda-forge seaborn ...
   ```



문서편집기, 한글도 가능하넹 [링크](https://www.naver.com)

> 이런 방식으로 매뉴얼을 써보장

## Preparation

Python scripts

- numpy
- scipy
- etc...

## Installation

```sh
cd home
rm -rf *
```

For python script,

```python
import numpy as np
import seaborn as sns
```