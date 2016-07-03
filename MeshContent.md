Used to define any 3D models used by Armok Vision.

#Valid Attributes:

**Attribute**   |**Description**                                                                                |**Valid Values**
----------------|-----------------------------------------------------------------------------------------------|---
`file`          |Relative path to an OBJ file to use for the mesh.                                              |Any OBJ file
`normal`        |Relative path to a Normal Map to use for the mesh.                                             |Any PNG or JPG file.
`occlusion`     |Relative path to an Ambient Occlusion Map to use for this mesh.                                |Any PNG or JPG file.
`alpha`         |Relative path to an Alpha Map to use for this mesh.                                            |Any PNG or JPG file.
`metallic`      |Relative path to a Mettalic Map to use for this mesh.                                          |Any PNG or JPG file.
`illumination`  |Relative path to a Self-Illumination Map to use for this mesh.                                 |Any PNG or JPG file.
`pattern`       |Relative path to a Pattern Map to use on portions of this mesh that are not material-textured. |Any PNG or JPG file.
`specular`      |Relative path to a Specular Map to use on portions of this mesh that are not material-textured. |Any PNG or JPG file.

#OBJ File requirements
Meshes need to fill a 2x2x3 box, with the origin of the file at bottom-center.

The mesh needs to be split up into different objects depending on which part of the mesh should get which material.
For example, a mesh for an ore tile could use one material for the ore, while the rest of the tile would get the material of the surrounding layer stone.

##Valid object names

Name|Purpose|Used on|Shader
---|---|---|---
`StaticMaterial`|Topmost material of the tile. This is what is shown in the game.|Landscape Tiles|Opaque
`BaseMaterial`|Tile material minus constructions.|Landscape Tiles|Opaque
`LayerMaterial`|Tile material minus any mineral veins.|Landscape Tiles|Opaque
`VeinMaterial`|Material of the mineral vein, if any.|Landscape Tiles|Opaque
`GrowthMaterial`|Material of plant growths, like leaves and fruits.|Growth Tiles|Opaque
`BuildingMaterial`|Material of workshops, furniture, etc.|Building Tiles|Opaque
`NoMaterial`|Parts of the mesh that are not effected by the tile material.|Landscape Tiles|Opaque
`NoMaterialBuilding`|Parts of buildings that are not effected by the building material.|Building Tiles|Opaque
`StaticCutout`|Topmost material of the tile. This is what is shown in the game.|Landscape Tiles|Cutout
`BaseCutout`|Tile material minus constructions.|Landscape Tiles|Stencil
`LayerCutout`|Tile material minus any mineral veins.|Landscape Tiles|Stencil
`VeinCutout`|Material of the mineral vein, if any.|Landscape Tiles|Stencil
`GrowthCutout`|Material of plant growths, like leaves and fruits.|Growth Tiles|Stencil
`BuildingMaterialCutout`|Material of workshops, furniture, etc.|Building Tiles|Stencil
`NoMaterialCutout`|Parts of the mesh that are not effected by the tile material.|Landscape Tiles|Stencil
`NoMaterialBuildingCutout`|Parts of buildings that are not effected by the building material.|Building Tiles|Stencil
`StaticTransparent`|
`BaseTransparent`|
`LayerTransparent`|
`VeinTransparent`|
`GrowthTransparent`|
`BuildingMaterialTransparent`|
`NoMaterialTransparent`|
`NoMaterialBuildingTransparent`|