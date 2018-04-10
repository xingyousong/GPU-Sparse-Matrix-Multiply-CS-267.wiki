
## Instructions


#### Already installed Blocksparse?
Try:
```
module load python
source activate projenv
```



### To install BlockSparse for the first time:

```
module load python
conda create --name projenv
source activate projenv
conda install pip
source deactivate
source activate projenv
pip install blocksparse
```



A demo of expected output here:






```
manar@cori07:~> module load python
manar@cori07:~> conda create --name projenv
Solving environment: done


==> WARNING: A newer version of conda exists. <==
  current version: 4.4.7
  latest version: 4.5.0

Please update conda by running

    $ conda update -n base conda



## Package Plan ##

  environment location: /global/homes/m/manar/.conda/envs/projenv


Proceed ([y]/n)? y

Preparing transaction: done
Verifying transaction: done
Executing transaction: done
#
# To activate this environment, use:
# > source activate projenv
#
# To deactivate an active environment, use:
# > source deactivate
#

manar@cori07:~> source activate projenv

(projenv) manar@cori07:~> which pip
/usr/common/software/python/2.7-anaconda-4.4/bin/pip
(projenv) manar@cori07:~> conda install pip
Solving environment: done


==> WARNING: A newer version of conda exists. <==
  current version: 4.4.7
  latest version: 4.5.0

Please update conda by running

    $ conda update -n base conda



## Package Plan ##

  environment location: /global/homes/m/manar/.conda/envs/projenv

  added / updated specs: 
    - pip


The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    wheel-0.30.0               |   py36hfd4bba0_1          67 KB
    sqlite-3.22.0              |       h1bed415_0         1.5 MB
    python-3.6.4               |       hc3d631a_3        29.1 MB
    libgcc-ng-7.2.0            |       hdf63c60_3         6.1 MB
    setuptools-38.5.1          |           py36_0         525 KB
    certifi-2018.1.18          |           py36_0         144 KB
    pip-9.0.1                  |           py36_5         2.2 MB
    libstdcxx-ng-7.2.0         |       hdf63c60_3         2.5 MB
    ------------------------------------------------------------
                                           Total:        42.2 MB

The following NEW packages will be INSTALLED:

    ca-certificates: 2017.08.26-h1d4fec5_0
    certifi:         2018.1.18-py36_0     
    libedit:         3.1-heed3624_0       
    libffi:          3.2.1-hd88cf55_4     
    libgcc-ng:       7.2.0-hdf63c60_3     
    libstdcxx-ng:    7.2.0-hdf63c60_3     
    ncurses:         6.0-h9df7e31_2       
    openssl:         1.0.2n-hb7f436b_0    
    pip:             9.0.1-py36_5         
    python:          3.6.4-hc3d631a_3     
    readline:        7.0-ha6073c6_4       
    setuptools:      38.5.1-py36_0        
    sqlite:          3.22.0-h1bed415_0    
    tk:              8.6.7-hc745277_3     
    wheel:           0.30.0-py36hfd4bba0_1
    xz:              5.2.3-h55aa19d_2     
    zlib:            1.2.11-ha838bed_2    

Proceed ([y]/n)? y


Downloading and Extracting Packages
wheel 0.30.0: ############################################################################################################################################ | 100% 
sqlite 3.22.0: ########################################################################################################################################### | 100% 
python 3.6.4: ############################################################################################################################################ | 100% 
libgcc-ng 7.2.0: ######################################################################################################################################### | 100% 
setuptools 38.5.1: ####################################################################################################################################### | 100% 
certifi 2018.1.18: ####################################################################################################################################### | 100% 
pip 9.0.1: ############################################################################################################################################### | 100% 
libstdcxx-ng 7.2.0: ###################################################################################################################################### | 100% 
Preparing transaction: done
Verifying transaction: done
Executing transaction: done
(projenv) manar@cori07:~> 
(projenv) manar@cori07:~> source deactivate
manar@cori07:~> source activate projenv
(projenv) manar@cori07:~> which pip
/global/homes/m/manar/.conda/envs/projenv/bin/pip
(projenv) manar@cori07:~> pip install blocksparse
Collecting blocksparse
  Using cached blocksparse-1.0.0-py2.py3-none-any.whl
Collecting scipy (from blocksparse)
  Downloading scipy-1.0.1-cp36-cp36m-manylinux1_x86_64.whl (50.0MB)
    100% |################################| 50.0MB 30kB/s 
Collecting numpy (from blocksparse)
  Downloading numpy-1.14.2-cp36-cp36m-manylinux1_x86_64.whl (12.2MB)
    100% |################################| 12.2MB 131kB/s 
Installing collected packages: numpy, scipy, blocksparse
Successfully installed blocksparse-1.0.0 numpy-1.14.2 scipy-1.0.1
You are using pip version 9.0.1, however version 9.0.3 is available.
You should consider upgrading via the 'pip install --upgrade pip' command.
(projenv) manar@cori07:~> 


```