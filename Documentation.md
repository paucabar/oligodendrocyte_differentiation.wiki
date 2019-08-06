# **Installation**

1. Start [ImageJ2](https://imagej.nih.gov/ij/?)/[FIJI](https://fiji.sc/) [1-3]
2. Start the ImageJ Updater [Help>Update...]
3. Click on _Manage update sites_
4. Click on _Add update site_ (see Figure 1)
5. A _New_ row is to be created at the bottom of the update sites list
6. Type **NeuroMol Lab** in the _Name_ column
7. Type **http://sites.imagej.net/Paucabar/** in the _URL_ column
8. _Close_ the _Manage update sites_ window
9. _Apply changes_
10. Restart ImageJ2/FIJI
11. Check if _NeuroMol Lab_ appears now in the _Plugins_ dropdown menu (note that the plugins from the update sites are placed at the bottom of the dropdown menu)

![Snag_29e5797f](https://user-images.githubusercontent.com/39589980/58595799-27f8a500-8272-11e9-8c32-1c72b591c702.png)

**Figure 1.** _Manage update sites_ window. An update site is a web space used by the _ImageJ Updater_ which enables users to share their macros, scripts and plugins. By adding an update site the macros, scripts and plugins maintained there will be installed and updated just like core ImageJ plugins.

# **Pre-processing**
1. Start [ImageJ2](https://imagej.nih.gov/ij/?)/[FIJI](https://fiji.sc/) [1-3]
2. Run _pre-CellProfiler_ (Plugins>NeuroMol Lab>OPC-diff>pre-CellProfiler)
3. A dialog window is to pop-up
4. Browse the **directory** containing the image dataset to be pre-processed
5. _OK_
6. Wait until the macro is done (it may take a few minuts, depending on the dataset size)
7. Find the output folder in the parent directory of the original folder. It will be named after the original folder adding the sufix '_pre-processed'

# **References**
1. Schneider CA, Rasband WS, Eliceiri KW (2012). [NIH Image to ImageJ: 25 years of image analysis](https://www.nature.com/articles/nmeth.2089). Nat Methods. 9(7): 671-675.
2. Rueden CT, Schindelin J, Hiner MC, DeZonia BE, Walter AE, Arena ET, Eliceiri KW (2017). [ImageJ2: ImageJ for the next generation of scientific image data](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-017-1934-z). BMC Bioinformatics. doi: 10.1186/s12859-017-1934-z.
3. Schindelin J, Arganda-Carreras I, Frise E, Kaynig V, Longair M, Pietzsch T, Preibisch S, Rueden C, Saalfeld S, Schmid B, Tinevez JY, White DJ, Hartenstein V, Eliceiri K, Tomancak P, Cardona A.(2012). [Fiji: an open-source platform for biological-image analysis](https://www.nature.com/articles/nmeth.2019). Nat Methods. doi: 10.1038/nmeth.2019