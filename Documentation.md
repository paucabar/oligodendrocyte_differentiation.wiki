# **Download**
1. Access the [Oligodendrocyte_Differentiation](https://github.com/paucabar/Oligodendrocyte_Differentiation) GitHub repository
2. Click on the _Clone or download_ dropdown menu
3. _Download ZIP_
4. Unzip files
# **Preprocess**
Preprocessing steps of the bioimage analysis workflow are performed using the _Oligodendrocyte_Differentiation_preprocessing_ ImageJ macro (IJM). The main steps of the preprocessing workflow are: i) rename the files, ii) create a flat-field image per coverslip and channel*, iii) correct non-uniform illumination*, iv) reduce dimensions (3D -> 2D), v) normalize and vi) subtract background.

_(*) Only when applying illumination correction (NOT RECOMENDED, unless validated in the image dataset). Please install the [BaSiC plugin](https://www.helmholtz-muenchen.de/icb/research/groups/quantitative-single-cell-dynamics/software/basic/index.html) [4] in order to enable the illumination correction steps. It can be done by adding the BaSiC update site to the ImageJ Updater (Help > Update...)_

1. Start ImageJ2/FIJI [1-3]
2. Drag and drop the _Oligodendrocyte_Differentiation_preprocessing.ijm_ file into the ImageJ bar
3. Run the macro

![dialogue box 1](https://user-images.githubusercontent.com/39589980/58370631-1f6a3c80-7f09-11e9-9a12-658428af14f4.png)

**Figure 1.** Initial dialogue box

# **References**
1. Schneider CA, Rasband WS, Eliceiri KW (2012). [NIH Image to ImageJ: 25 years of image analysis](https://www.nature.com/articles/nmeth.2089). Nat Methods. 9(7): 671-675.
2. Rueden CT, Schindelin J, Hiner MC, DeZonia BE, Walter AE, Arena ET, Eliceiri KW (2017). [ImageJ2: ImageJ for the next generation of scientific image data](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-017-1934-z). BMC Bioinformatics. doi: 10.1186/s12859-017-1934-z.
3. Schindelin J, Arganda-Carreras I, Frise E, Kaynig V, Longair M, Pietzsch T, Preibisch S, Rueden C, Saalfeld S, Schmid B, Tinevez JY, White DJ, Hartenstein V, Eliceiri K, Tomancak P, Cardona A.(2012). [Fiji: an open-source platform for biological-image analysis](https://www.nature.com/articles/nmeth.2019). Nat Methods. doi: 10.1038/nmeth.2019
4. Peng T, Thorn K, Schroeder T, Wang L, Theis FJ, Marr C, Navab N (2017). [A BaSiC tool for background and shading correction of optical microscopy images.](https://www.nature.com/articles/ncomms14836) Nat Commun. doi: 10.1038/ncomms14836.