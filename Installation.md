## Conda
```
git clone https://github.com/kingzhuky/m6APipe.git && \
cd m6APipe && \
conda env create -f environment.yml && \
conda activate nf-core-m6APipe-1.0dev
```
Waiting for the conda environment of m6APipe to be built.
### Install MATK
```
wget http://matk.renlab.org/download/MATK-1.0.jar
```
### Install QNB
```
wget https://cran.r-project.org/src/contrib/Archive/QNB/QNB_1.1.11.tar.gz && \
    R CMD INSTALL QNB_1.1.11.tar.gz && \
    rm QNB_1.1.11.tar.gz
```
### Install MeTDiff
```
git clone https://github.com/compgenomics/MeTDiff.git && \
    R CMD build MeTDiff/ && \
    R CMD INSTALL MeTDiff_1.0.tar.gz && \
    rm -rf MeTDiff*
```
### install MeTPeak
```
git clone https://github.com/compgenomics/MeTPeak.git && \
    R CMD build MeTPeak/ && \
    R CMD INSTALL MeTPeak_1.0.0.tar.gz && \
    rm -rf MeTPeak*
```
### install MSPC
Download [MSPC](https://github.com/Genometric/MSPC) and [.NET Core Runtime](https://dotnet.microsoft.com/download/dotnet-core/2.1)
```
wget https://github.com/Genometric/MSPC/releases/download/v3.3.1/mspc_v3.3.1.zip && \
    unzip mspc_v3.3.1.zip -d mspc_dir
# .NET Core Runtime(x64)
wget https://download.visualstudio.microsoft.com/download/pr/7085b86a-0888-49b5-a272-6cd317abc4d3/1d5d8107d575e7fc8b14e9ace9f7667b/dotnet-runtime-2.1.13-linux-x64.tar.gz && \
    mkdir dotnet-2.1.13 && \
    tar -zxvf dotnet-runtime-2.1.13-linux-x64.tar.gz -C dotnet-2.1.13 && \
    export PATH="$(pwd)/dotnet-2.1.13":$PATH
```
## Docker
```
docker pull ninomoriaty/m6apipe
```