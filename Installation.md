## Installation
### Install Nextflow
Install Nextflow by using the following command:
```
curl -s https://get.nextflow.io | bash 
```
### Install m6APipe
```
git clone https://github.com/kingzhuky/m6APipe.git
```
### Build environment by conda or  docker
#### Build environment by docker
Using the following command for buildind envrionment:
```
docker pull kingzhuky/m6apipe
```
#### Build environment by conda
Using the following command for buildind envrionment:
```
cd m6APipe && \
conda env create -f environment.yml && \
conda activate nf-core-m6APipe-1.0dev
```
Waiting for the conda environment of m6APipe to be built.
##### Install MATK
MATK  is one of the PeakCalling tools which arranged by m6APipe. ( options )
```
wget http://matk.renlab.org/download/MATK-1.0.jar
```
##### Install MeTPeak
MeTPeak is one of the PeakCalling tools which arranged by m6APipe. ( options )
```
git clone https://github.com/compgenomics/MeTPeak.git && \
    R CMD build MeTPeak/ && \
    R CMD INSTALL MeTPeak_1.0.0.tar.gz && \
    rm -rf MeTPeak*
```
##### Install QNB
QNB is one of the methylation analysis methods which arranged by m6APipe. ( options )
```
wget https://cran.r-project.org/src/contrib/Archive/QNB/QNB_1.1.11.tar.gz && \
    R CMD INSTALL QNB_1.1.11.tar.gz && \
    rm QNB_1.1.11.tar.gz
```
##### Install MeTDiff
MeTDiff is one of the methylation analysis methods which arranged by m6APipe. ( options )
```
git clone https://github.com/compgenomics/MeTDiff.git && \
    R CMD build MeTDiff/ && \
    R CMD INSTALL MeTDiff_1.0.tar.gz && \
    rm -rf MeTDiff*
```

##### install MSPC
Download [MSPC](https://github.com/Genometric/MSPC) and Add it into enviroment variable $PATH
```
wget -O mspc.zip "https://github.com/Genometric/MSPC/releases/download/v4.0.0/linux-x64.zip" && \
    unzip mspc.zip -d mspc
chmod +x mspc/mspc
echo "export PATH=`pwd`/mspc:\$PATH" >> ~/.bashrc
```