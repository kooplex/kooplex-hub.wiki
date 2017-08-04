### Build modul for python2.7
```
DIR=/vol/python27/
FULLDIR=$DIR/condaenvs/python27

mkdir -p $DIR/condaenvs
conda create -p $FULLDIR python=2.7 ipykernel
source activate $FULLDIR

$CONDA_DIR/bin/conda install --quiet --yes pandas numpy scipy matplotlib seaborn plotly  bokeh pymysql sqlite ujson
$CONDA_DIR/bin/conda install --quiet --yes -c conda-forge  igraph lifelines folium
$CONDA_DIR/bin/conda install --quiet --yes -c conda-forge jupyter_dashboards; jupyter dashboards quick-setup --sys-prefix
$CONDA_DIR/bin/conda install --quiet --yes -c conda-forge jupyter_cms; jupyter cms quick-setup --sys-prefix

$CONDA_DIR/bin/conda install --quiet --yes -c conda-forge geopy
$CONDA_DIR/bin/conda install --quiet --yes biopython jinja2 
$CONDA_DIR/bin/conda install --quiet --yes -c bioconda ete3 
 

cd /tmp
if [ ! -d 'ipywidgets' ]; then
  git clone https://github.com/jupyter-widgets/ipywidgets.git 
fi
cd /tmp/ipywidgets/
pip install -e .
#jupyter nbextension enable --py widgetsnbextension --sys-prefix

echo "export CONDA_ENV_DIR=\$CONDA_ENV_DIR:$DIR/condaenvs" > $DIR/bashrc
```
### Build module for python3.6
```
DIR=/vol/python36/
FULLDIR=$DIR/condaenvs/python36

mkdir -p $DIR/condaenvs
conda create -p $FULLDIR python=3.6 ipykernel
source activate $FULLDIR

$CONDA_DIR/bin/conda install --quiet --yes pandas numpy scipy matplotlib seaborn plotly  bokeh pymysql sqlite ujson
$CONDA_DIR/bin/conda install --quiet --yes -c conda-forge  igraph lifelines folium
$CONDA_DIR/bin/conda install --quiet --yes -c conda-forge jupyter_dashboards; jupyter dashboards quick-setup --sys-prefix
$CONDA_DIR/bin/conda install --quiet --yes -c conda-forge jupyter_cms; jupyter cms quick-setup --sys-prefix

$CONDA_DIR/bin/conda install --quiet --yes -c conda-forge geopy
$CONDA_DIR/bin/conda install --quiet --yes biopython jinja2 
$CONDA_DIR/bin/conda install --quiet --yes -c bioconda ete3 
 

cd /tmp
if [ ! -d 'ipywidgets' ]; then
  git clone https://github.com/jupyter-widgets/ipywidgets.git
fi
cd /tmp/ipywidgets/
pip install -e .
#jupyter nbextension enable --py widgetsnbextension --sys-prefix

echo "export CONDA_ENV_DIR=\$CONDA_ENV_DIR:$DIR/condaenvs" > $DIR/bashrc
```
### Build module for R
```
DIR=/vol/r_env/
FULLDIR=$DIR/condaenvs/r_env

mkdir -p $DIR/condaenvs
conda create -p $FULLDIR python=2.7 ipykernel
source activate $FULLDIR

conda create -p $DIR/condaenvs  -c r r-essentials

echo "export CONDA_ENV_DIR=\$CONDA_ENV_DIR:$DIR/condaenvs" > $DIR/bashrc

```
