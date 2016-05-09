All of the content in Armok Vision is set by a set of XML and TXT files found under `Armok Vision_Data\StreamingAssets`

Each XML file contains one type of configuration, set by the root XML element, while each TXT file acts as an index for which XML files to load.

Armok Vision starts with `Armok Vision_Data\StreamingAssets\index.txt`, and loads loads the file referenced on each line. This is an example of what it can look like:

    #This is a comment line, and is skipped.
    #Testfolder/index.txt
    Colors/index.txt
    MaterialTextures/index.txt
    TileTextures/index.txt
    TileMeshes/index.txt
    BuildingMeshes/index.txt
    