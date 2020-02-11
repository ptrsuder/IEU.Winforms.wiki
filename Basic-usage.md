On first launch specify ESRGAN main directory path in Settings tab.
You can also specify folders for input and output images. By default it will be *"esrgan-path/IEU_input"* and *"esrgan-path/IEU_output

**Take your images and put them in *"esrgan-path/IEU_input"*.** You can do this manually or by drag'n'droping files/folders to application form.
When ready click [SPLIT] button. Tiles will be created from input images in *"esrgan-path/LR"* directory. Tile resolution will be calculated from *MaxTileResolution* value (biggest possible). Each time old tiles will be deleted from folder.
 **You always need to run [SPLIT] before ESRGAN, because it will convert images to png, put them in LR folder, separate alpha channels etc.**
 
Check one or more models from the tree view, select preferred output mode (only two last modes are available if more than single model is selected).
Click [RUN ESRGAN] button to start ESRGAN script. 

When ESRGAN is finished, results will be in *"results-path"* folder, *"results-path/models"* or *"results-path/images"* folders, depending on which output mode you selected earlier.

To merge resulted tiles back click [MERGE] button.

**Notice: Don't delete images from input directory before you finished working with them.**

Notice: Don't delete images from input directory before you finished working with them.