# Welcome to the kooplex-hub wiki!

### "Don't do"-s
- Don't edit notebooks in $HOME/share folder. The created .ipynb_checkpoints folder will be locked for other users and might create conflict if they want to edit notebooks in the same folder. 
Instead edit in your home folders or create a personal folder under $HOME/share

### Ipywidgets

- To display all features of ipywidgets you will need the display function. If you invoke 
`%pylab inline` for example, then you will override this display function. So make sure that the ordering is right!
'''
%pylab inline
from IPython.display import display, HTML
```

### Conda environments

You can install pakcages into
- ~/.conda/envs
- /vol/$volname/condaenvs

you can do it e.g. 
conda create -p /vol/testvolume/qwpy35 python=3.5 ipykernel^C

then it will appear among the kernels as `Environment (conda_qwpy35)` and will have python3.5 kernel in it