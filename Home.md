The project is in a beta phase. The exrid file format should not change any more before the version 1.0.

# EXR/Id file format

The EXR/Id file is an EXR 2.0 with a single deep part. 

The EXR header must contain the following attributes : 
* "EXRIdVersion" integer, must be 1
* "EXRIdNames" string, a concatenated string of the object names compressed using zlib.

The deep part is composed of : 
* An alpha half deep slice ("A")
* The half colors deep slices ("R", "G", "B")
* An uint32 id deep slice ("Id")
* Optional AOVs color slices (like "Specular.R", "Specular.G", "Specular.B") for futur use.

Each pixel contains a deep fragment per object. The "Id" slice stores the object id in the EXRNames array.