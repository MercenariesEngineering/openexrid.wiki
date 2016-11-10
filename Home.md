## NEW, format version 2

The file format is now in version 2. The files are standard EXR deep images with the R,G,B,A,Z. The extra Id channel is still the index in the name table.

## How does it work

In an OpenEXR/Id file, each pixel is a list of RGBAZ values per object. Each object has an id (uint32) which is an index in a table of strings. OpenEXR/Id uses the deep slice of OpenEXR 2.0 to store such lists.

To reconstruct an image, the plug-in builds an automata with all the user regular expressions using RE2. The plug-in matches every object names against the automata. Then, for every pixel, the plug-in accumulates the samples of the matching ids.

## OpenEXR Id file format

The EXR/Id file format is now in version 2. (EXRIdVersion = 2)

The EXR/Id file is an EXR 2.0 file using deep slices. 

The EXR header must contain the following attributes : 
* "EXRIdVersion" (optional) integer, if present must be 2
* "EXRIdNames" string, the string array (C strings concatenated with their ending \0) of the object names compressed using zlib deflate.

The deep part is composed of : 
* A mandatory alpha half deep slice ("A")
* Optional deep slices ("R", "G", "B", etc..). If R,G or B is not present, the plug-in generates only masks.
* A mandatory Z deep slice ("Z")
* A mandatory uint32 id deep slice ("Id")
* Optional AOVs color slices (like "Specular.R", "Specular.G", "Specular.B") for futur use. They are not used right now by the OpenFX plug-in, but the idea is to propose to merge an AOV list directly from the plug-in.

Each pixel contains a deep fragment per object. The "Id" slice stores the object id in the string array stored in the EXRIdNames attribute.

## There is room for improvement

Help is welcome here :)

* ~~Propose a patch for OpenEXR (see Compatibility with OpenEXR).~~
* Make the OpenFX plug-in directly merge the AOVs.
* ~~Make a native Nuke reader plug-in to behave like other Nuke readers.~~
* Support the "%04d" frame tag style. Only # are supported right now in the OFX plug-in.
* Modify the openexrid::Builder interface to add a weight to the samples. The progressive/adaptive sample values need to be normalized at the end of the render.
* Add compression schemes to the openexrid::Builder interface. It could be "minimal coverage" or "max objects per pixels" or both. The samples that can't be created in their own Id in the pixel would be averaged in a remaining Id, something like Id=0, Name="".
* ~~And for the craziest : study if it is possible to make a Nuke deep reader and keep the OpenEXR/Id raw data in the Nuke's data flow.~~

## Naming convention

It's up to the renderer to craft the string to assign at each Id. For exemple, Guerilla Render crafts a Maya style full path without the ending shape, like "root|parent|transform".

Thanks to the regexp, the user will be able to isolate any level of hierarchy :

* "$root"
* "$root|parent"
* "$root|parent|child"

## Compatibility

OpenEXR/Id has been successfully tested on :
* Nuke 7 windows
* Nuke 8 windows & linux
* Nuke 10 windows & linux
* Natron windows & linux
* Fusion Studio 8 windows

Let us know if you run it on other platforms.

## Compatibility with OpenEXR

OpenEXR/Id files are not directly readable through the OpenEXR::RgbaInputFile interface. The OpenEXR library thinks OpenEXR/Id files are deep images and fails to composite them. 

We will propose a patch for OpenEXR to composite the OpenEXR/Id images, as it is done for the deep images. The applications recompiled with this patch will be able to display OpenEXR/Id files through the OpenEXR::RgbaInputFile interface.

The idea is to introduce an OpenEXR attribute called DeepCompositingMode, which tells OpenEXR how to composite the deep fragments. This attribute would take the "default" or "additive" values.
