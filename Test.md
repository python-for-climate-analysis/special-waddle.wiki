# Preparation of environment with Conda

## Installation of the Conda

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

Activate the environment:
```bash
conda activate xesmf_env
echo "conda activate xesmf_env" >> .~/.bashrc
```

## Python-3 packages for modeling and analysis

* [xESMF](https://xesmf.readthedocs.io/en/latest/index.html) (python>=3.5) for regridding:

   >It uses ESMF/ESMPy as backend and can regrid between general curvilinear grids with all ESMF regridding algorithms, such as a bilinear, conservative and nearest neighbor.

   Getting xESMF is as simple as:
   ```bash
   conda install -c conda-forge xesmf
   ```

   Some platforms you might get
   >ImportError: Regrid(filename) requires PIO and does not work if ESMF has not been built with MPI support. 

   So, I highly recommend to install ESMPy version as below:
   ```bash
   conda install -c conda-forge xesmf esmpy=7.1.0.
   ```

* Extra packages

   * [matplotlib](https://matplotlib.org/) (>=3.4) for plotting:

      Matplotlib is a comprehensive library for creating static, animated, and interactive visualizations in Python.

   * dask
   * netCDF4
   * cartopy

   * pandas
   * xarray
   * numpy
   * scipy
   * ...

* compiler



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