:warning: This is a work in progress

## Introduction

Methods such as diffraction contrast tomography (DCT) provides 3D polycrystal maps.  Neper can read in such maps and process them in different ways.  Most notably, it can generate the *optimal tessellation* (made of convex cells) that corresponds to such a data set. The tessellation can be meshed (for FEM simulations). This is described step by step in the following.

## Creating a tesr from raw data files

Polycrystal volumes are generally written as a binary file that contains, for each voxel, the id of the corresponding grain.  The grains ids can have any strictly positive values, while 0 represents empty voxels.  The data file produced at the Materials science beamline of ESRF (ID11) generally is a 16-bit `.dat` binary file.  Let us consider a polycrystal volume that has 200 x 200 x 100 voxels of size 5 microns, and the file is named `foo.dat`. The data can be read in Neper as a tesr file, named e.g. `foo.tesr`, with the following content:

```
***tesr
 **format
   2.1
 **general
   3
   200 200 100
   5e-6 5e-6 5e-6
 **data
   binary16
  *file foo.dat
***end
```

It is possible to make the tesr file a standalone file that includes the data previously read from `foo.dat`, as follows:

```
$ neper -S -loadtesr foo.tesr -for tesr
```

The data can be encoded as ASCII or binary (e.g. 16-bit) using `-tesrformat ascii` or `-tesrformat binary16`, respectively.

:mega: Binary files are lighter and faster to parse.

## Visualizing a tesr

The tesr can then be visualized using `-V`.  It is generally useful to hide voxel edges using `-datavoxedgerad 0`:

```
$ neper -V foo.tesr -datacellcol id -datavoxedgerad 0 -print foo
```

The above command generates an "isoparametric" view of the tesr.  It is also possible to get views along the coordinate axes as follows (in these cases, we use an orthographic camera projection):

```
$ neper -V foo.tesr -datacellcol id -datavoxedgerad 0 -cameraproj orthographic -cameracoo 7:y:z -print foo-x
$ neper -V foo.tesr -datacellcol id -datavoxedgerad 0 -cameraproj orthographic -cameracoo x:7:z -print foo-y
$ neper -V foo.tesr -datacellcol id -datavoxedgerad 0 -cameraproj orthographic -cameracoo x:y:7 -print foo-z
```

:mega: See options starting by `-camera` to fine-tune the visualization.
:mega: Voxels can be colored based on the identifiers using `-datacellcol id` or their orientations using `-datacellcol ori`.
:mega: This will be useful later, for defining the domain.

## Cleaning a tesr

> A tesr can be processed by loading it using `-loadtesr` and applying transformation using `-transform` (see the [PDF documentation](https://neper.info/docs/neper.pdf) for the full list of transformations). It is generally a good idea to write to a different file, using `-o`.

### Trimming the raster and renumbering cells

At this point, a tesr generally contains a relatively large empty volume around the tessellation (which leads to a larger file), and the cells may not by numbered contiguously from 1 (in the `**data` field). This can be fixed as follows:

```
$ neper -T -loadtesr foo.tesr -transform autocrop,renumber
```

:mega: `autocrop` generates a `**general/*origin` section, thanks to which the voxel coordinates are retained.

:mega: `renumber` makes it so that the cells are numbered contiguously from 1 in the `*data` section, but the actual identifiers are recorded in the `**cell/*id` section.

### Cropping the tesr

In the case where the tesr shows irregular shapes at its surface, it may be useful to further trim it.  Sometimes, this may be simply used to make the top and bottom surfaces perfectly flat.  This can be done as follows (to trim the tesr using a cube):

```
$ neper -T -loadtesr foo.tesr -transform "crop(cube(xmin,xmax,ymin,ymax,zmin,zmax))"
```

where `xmin`, etc. are actual, physical coordinates.

:mega: `crop` can use other primitives, and it sets all voxels out of the specified primitive to 0.

:mega: Rerun `-transform autocrop,renumber` to get a well-formatted file (see above).

### Cleaning further the tesr

Several other transformations can be used:

- `grow` grows all cells until they fit the entire domain (assuming the tesr should fit the entire domain; if it should fit a different volume, see below);
- `rmsat` removes the cell "satellites", i.e. parts that are disconnected from the cell bulk (DCT generally does not generate satellites).

### Defining the domain (if different from the whole raster)

> A tesr is generally contained within a volume smaller than the whole raster (e.g., a cylinder), in which case it is necessary to define its domain. This is necessary to clean the tesr further (make it fill its actual domain), and it will also be necessary to generate a `tess` file from the tesr. This is certainly the most tedious part of the whole process.

:mega: At this stage, the domain must be convex. A non-convex domain can be obtained later.

A good first guess for a cubic domain can be obtained from the sizes of the tesr along the coordinate axes (and the origin). These can be obtained using `-stattesr rastersizex,rastersizey,rastersizez,originx,originy,originz` or, simply, from the top lines of the `tesr` file.
A domain with this size (at at this position) can be obtained as follows:
```
$ neper -T -n 1 -domain "cube(...,...,...):translate(...,...,...)" -o domain
```
where the ellipses must be replaced by numerical values.

An image of the domain can be generated as follows:
```
$ neper -V domain.tess -datacelltrs 0.5 -print domain
```

It is possible to superimpose the tesr and the domain as follows.

1. Print the domain at the `pov:objects` format:
```
$ neper -V domain.tess -datacelltrs 0.5 -imageformat pov:objects -print domain
```

2. Print both the tesr and the domain as a single PNG:
```
$ neper -V foo.tesr -datacellcol id -datavoxedgerad 0 -includepov domain.pov -print foo
$ neper -V foo.tesr -datacellcol id -datavoxedgerad 0 -includepov domain.pov -cameraproj orthographic -cameracoo 7:y:z -print foo-x
$ neper -V foo.tesr -datacellcol id -datavoxedgerad 0 -includepov domain.pov -cameraproj orthographic -cameracoo x:7:z -print foo-y
$ neper -V foo.tesr -datacellcol id -datavoxedgerad 0 -includepov domain.pov -cameraproj orthographic -cameracoo x:y:7 -print foo-z
```

From the different views, it should be possible for you to adjust the domain size and position. The domain should closely fit the tesr.