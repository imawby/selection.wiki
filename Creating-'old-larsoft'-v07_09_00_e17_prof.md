This is an incredibly useful [resource](https://nusoft.fnal.gov/larsoft/doxsvn/html/TotallyCheatTracks_README.html) for understanding the `class_def.xml` and `classes.h` files

First, create a local larsoft directory

```
kinit imawby@FNAL.GOV
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
setup larsoft v07_09_00 -q e17:prof
mrb newDev
source localProducts_larsoft_v07_09_00_e17_prof/setup
```

# dunetpc 

```
cd srcs
mrb g dunetpc
cd dunetpc
git checkout tags/v07_09_00
```

*don't build at this stage, just to save time*

# larcorobj

```
cd srcs
mrb g larcoreobj
git checkout tags/LARSOFT_SUITE_v07_09_00
```

In order to read 'new' reco files, need to add the GeometryConfigurationInfo class. I think this essentially checks whether the geometry of the root file matches the geometry in the fcl file - so be prepared to have to modify the reco fcl to match.

Copy `larcoreobj/SummaryData/GeometryConfigurationInfo.h` and `larcoreobj/SummaryData/GeometryConfigurationInfo.cxx` from the v09_22_03 larsoft version into the corresponding v07_09_00 directory. We then need to add this class to the class definition files. 

Open `larcoreobj/SummaryData/classes.h` and add 

```
#include "larcoreobj/SummaryData/GeometryConfigurationInfo.h"
```

Then open larcoreobj/SummaryData/class_def.xml and, to the appropriate places, add

```
<class name="sumdata::GeometryConfigurationInfo" ClassVersion="10">
  <version ClassVersion="10" checksum="3103669775"/>
</class>
```
```
<class name="art::Wrapper<sumdata::GeometryConfigurationInfo>"/>
```

The checksum is normally added during the first new build after the addition of a class definition however, to save you having to rebuild when this happens I've given you it.. I know, so kind... Now, we can build larsoft, update the cmake lists via

```mrb uc```

and then move to the build directory and do 

```
mrbsetenv
mrb i --generator ninja *go watch your favourite netflix show*
```
you may hit a version error with cmake so do

```
unsetup cmake
setup cmake v3_19_6 *or appropriate version... 
```

Hopefully all will run smoothly, if you see linker errors then cry for a bit as you're going to have to zap that build. Why? because larsoft hates you. So do 
```
mrb z
mrb uc
mrbsetenv
mrb i --generator
```
*go practice that juggling*

# lardataobj
 
```
mrb g lardatobj
git checkout tags/LARSOFT_SUITE_v07_09_00
```

This is the painful one... So here we need to change several `doubles` to `Double32_t` so that we can read the `recob::Trajectory` objects in the root files. There is probably a snazzier way to do this. But in `lardataobj/RecoBase/TrackingTypes.h` change the following:

`using Coord_t = double;` -> `using Coord_t = Double32_t`

`using Point_t = geo::Point_t` -> `using Point_t = ROOT::Math::PositionVector3D<ROOT::Math::Cartesian3D<Coord_t>, ROOT::Math::GlobalCoordinateSystemTag>;`

` using Vector_t = geo::Vector_t;` -> `using Vector_t = ROOT::Math::DisplacementVector3D <ROOT::Math::Cartesian3D<Coord_t>, ROOT::Math::GlobalCoordinateSystemTag>;`

the obvious block ->

```   using SMatrixSym22 = ROOT::Math::SMatrix<Double32_t,2,2,ROOT::Math::MatRepSym<Double32_t,2> >;
    using SMatrixSym33 = ROOT::Math::SMatrix<Double32_t,3,3,ROOT::Math::MatRepSym<Double32_t,3> >;
    using SMatrixSym55 = ROOT::Math::SMatrix<Double32_t,5,5,ROOT::Math::MatRepSym<Double32_t,5> >;
    using SMatrixSym66 = ROOT::Math::SMatrix<Double32_t,6,6,ROOT::Math::MatRepSym<Double32_t,6> >;
    using SMatrix65    = ROOT::Math::SMatrix<Double32_t,6,5>;
    using SMatrix56    = ROOT::Math::SMatrix<Double32_t,5,6>;
    using SMatrix55    = ROOT::Math::SMatrix<Double32_t,5,5>;
    using SMatrix66    = ROOT::Math::SMatrix<Double32_t,6,6>;
    using SVector6     = ROOT::Math::SVector<Double32_t,6>;
    using SVector5     = ROOT::Math::SVector<Double32_t,5>;
    using SVector3     = ROOT::Math::SVector<Double32_t,3>;
    using SVector2     = ROOT::Math::SVector<Double32_t,2>;```

now we need to add the `ROOT::Math::PositionVector3D` and `ROOT::Math::DisplacementVector3D` objects to the class definition xmls. So, to classes_def.xml, add 

```
<class name="std::vector<ROOT::Math::PositionVector3D<ROOT::Math::Cartesian3D<Double32_t>, ROOT::Math::GlobalCoordinateSystemTag>>"/>
<class name="std::vector<ROOT::Math::DisplacementVector3D <ROOT::Math::Cartesian3D<Double32_t>, ROOT::Math::GlobalCoordinateSystemTag>>"/>
```

i'm not sure that a version number is needed? who knows?

okay so now we've now changed several larsoft objects as they have `Point_t` etc. member variables. The build fail with error messages such as 

```
INFO: class 'recob::Slice' has a different checksum for ClassVersion 14. Incrementing ClassVersion to 15 and assigning it to checksum 1252584213
```

The classes_def.xml should hopefully have updated the version numbers of these objects. Build again (with crossed fingers).

Gah, `lardataobj_RecoBase` takes an age to build doesn't it?

# nusimdata

Okay, last module I promise. 

```
mrb g nusimdata
git checkout tags/v1_14_01
```

This is another case of 'just copy in a .h file'. So copy `nusimdata/SimulationBase/MCGeneratorInfo.h` from the v09_22_03 larsoft version into the corresponding v07_09_00 directory. 

Again, add to `classes.h`

```
#include "nusimdata/SimulationBase/MCGeneratorInfo.h"
```

and to `classes_def.xml`, add

```
<struct name="simb::MCGeneratorInfo" ClassVersion="10">
 <version ClassVersion="10" checksum="180171425"/>
</struct>
```

# nusystematics

JUST KIDDING

```
mrb g nusystematics
git checkout remotes/origin/TDRSensProd
```

To match some annoying version clash, open `ups/product_deps` and change `nutools v2_24_07` to `nutools v2_24_05` 

# systematicstools

We now need to also have a local version of `systematicstools` so...

```
mrb g systematicstools
git checkout remotes/origin/TDRSensProd
```

Okay, now before you rebuild it is going to go wrong. I think it is because the CMakeLists.txt points to a library that is no longer defined. I fixed this bu just deleting the library from the CMakeLists.txt. Specifically, you want to delete `SYSTOOLS` in 

```
# nusystematics
cet_find_library(  
```




