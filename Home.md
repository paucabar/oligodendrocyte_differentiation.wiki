Welcome to the Oligodendrocyte_Differentiation wiki!

# **Download**
1. Access the [Oligodendrocyte_Differentiation](https://github.com/paucabar/Oligodendrocyte_Differentiation) GitHub repository
2. Click on the _Clone or download_ dropdown menu
3. _Download ZIP_
4. Unzip files
# **Preprocess**
Preprocessing steps of the bioimage analysis workflow are performed using the _Oligodendrocyte_Differentiation_preprocessing_ ImageJ macro (IJM). The main steps of the preprocessing workflow are: i) rename the files, ii) create a flat-field image per coverslip and channel*, iii) correct non-uniform illumination*, iv) reduce dimensions (3D -> 2D), v) normalize and vi) subtract background.

_(*) Only when applying illumination correction (NOT RECOMENDED, unless validated in the image dataset). Please install the [BaSiC plugin](https://www.helmholtz-muenchen.de/icb/research/groups/quantitative-single-cell-dynamics/software/basic/index.html) in order to enable the illumination correction steps. It can be done by adding the BaSiC update site to the ImageJ Updater (Help > Update...)_

1. Start ImageJ
2. Drag and drop the _Oligodendrocyte_Differentiation_preprocessing.ijm_ file into the ImageJ bar
3. Run the macro