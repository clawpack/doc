
.. _topotools_module:

topotools module for working with topography data
=================================================

.. warning ::  Many changes are being implemented in the way topo and dtopo
  files are handled, in both the Python tools and the Fortran code.
  See :ref:`topochanges` for a summary.
  
.. seealso::
   - :ref:`topo`
   - :ref:`netcdf_input`


Reading with crop, coarsen and shift settings
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Class :class:`~clawpack.geoclaw.topotools.Topography` objects are used to store
topography arrays within Python.

The new class :class:`~clawpack.geoclaw.topotools.TopoFile` has been
introduced in v5.15.0 to contain information that should be used when
reading a topofile into Python.  This class can also be used within `setrun.py`
to specify how a file should be read into the Fortran GeoClaw code, and
what preprocessing should be applied before allocating Fortran arrays and
actually storing the *topography grid* that will be used for setting
topography values in computational cells.  Examples of both usages are
given below.

The `TopoFile` class supports seven
preprocessing attributes that are applied automatically when the file is read,
in this order:

1. ``negate_z`` — flip sign of Z
   (independent of the old ``topo_type < 0`` kludge).
2. ``z_shift`` — add a constant to all non-missing Z values.
3. ``x_shift`` — add a constant to all x coordinates.
4. ``crop_extent``, ``buffer``, ``align``, ``coarsen`` — crop and subsample,
   similar to what is done by
   :meth:`~clawpack.geoclaw.topotools.Topography.crop`.

Set them before calling ``read()``, e.g.::

   from clawpack.geoclaw import topotools

   topofile = topotools.TopoFile()
   topofile.path = 'bathymetry.nc'
   topofile.topo_type = 4
   topofile.crop_extent = [-100., -60., 10., 50.]
   topofile.coarsen = 2     # subsample original grid resolution
   topofile.z_shift = 10.0  # adjust sea level
   topofile.x_shift = 360   # convert to Longitude E
   topo = topofile.read()

This will create a new object `topo` of class
:class:`~clawpack.geoclaw.topotools.Topography`.
This object will have attributes appropriate to the actual topography array
`topo.Z` (with coordinates `topo.X` and `topo.Y`).  In particular:

- `topo.extent` will be the extent of the based on `topo.X` and `topo.Y`,
  possibly `[260, 300, 10, 50]` (since longitude was shifted by 360 degrees),
  or slightly smaller, depending on the grid registration.

- `topo.delta` will be `(dx,dy)`, the grid spacing after the coarsening by 2.

A ``Topography`` holds the data that was read, not these settings: setting
``topo.crop_extent`` raises ``AttributeError``.  For a file listed in
``setrun.py``, the settings live on a
:class:`~clawpack.geoclaw.topotools.TopoFile`, and ``TopoFile.read()``
returns the ``Topography`` that Fortran will load, which is useful for
checking a crop or plotting it::

   from clawpack.geoclaw.topotools import TopoFile

   entry = TopoFile('bathymetry.nc', 4, crop_extent=[-100., -60., 10., 50.],
                    coarsen=2)
   rundata.topo_data.topofiles.append(entry)
   topo = entry.read()        # the grid GeoClaw will use

``align`` deserves particular note.  The default ``align=None`` starts the
coarsened grid at the requested ``crop_extent``.  Supplying ``align=[x, y]``
instead pins the coarsened grid to that lattice, regardless of where the
file's own first cell falls.  This is useful for DEM tiles that extend a few
cells past their nominal edge, where the coarsened grid should follow, say,
the quarter-degree lattice rather than an unknown offset::

   topo.read('tile.nc', topo_type=4, crop_extent=[-124.2, -124.0, 47.1, 47.3],
             coarsen=3, align=[-124.25, 47.0])

See :ref:`setrun_topo_preprocessing` for a table of the settings with types
and defaults, and notes on non-obvious behavior.


.. _topotools_deprecated_args:

Deprecated arguments
~~~~~~~~~~~~~~~~~~~~~

The vocabulary for cropping and subsampling was unified in this release.  The
old spellings still work but emit a ``DeprecationWarning``:

.. list-table::
   :header-rows: 1
   :widths: 24 24 52

   * - Deprecated
     - Use instead
     - Where
   * - ``filter_region=``
     - ``crop_extent=``
     - :meth:`~clawpack.geoclaw.topotools.Topography.read`,
       :meth:`~clawpack.geoclaw.topotools.Topography.crop`
   * - ``extent=`` (as a crop input)
     - ``crop_extent=``
     - :meth:`~clawpack.geoclaw.topotools.Topography.interp_unstructured`
   * - ``stride=``
     - ``coarsen=`` (a single scalar)
     - :meth:`~clawpack.geoclaw.topotools.Topography.read`
   * - :func:`~clawpack.geoclaw.topotools.read_netcdf`
     - :func:`~clawpack.geoclaw.topotools.fetch_remote_topo`
     - ``topotools``
   * - ``return_topo=``
     - nothing; a ``Topography`` is always returned
     - :func:`~clawpack.geoclaw.etopotools.etopo1_download`
   * - ``topo_type=1``
     - ``topo_type`` 2, 3 or 4
     - reading and writing; see :ref:`topodata_format`

Passing both ``crop_extent`` and one of its deprecated spellings raises
``TypeError``; passing ``stride`` together with a conflicting ``coarsen``
raises ``ValueError``, as does a per-axis ``stride``, which is no longer
supported.

.. note::

   ``Topography.extent`` itself is *not* deprecated.  It remains the read-only
   property giving the spatial bounds of the already-loaded data.  What is
   deprecated is its use as a *crop input*; the crop you request is
   ``crop_extent``.  Keeping the two distinct is the point of the rename — see
   the "Region terminology" section of the
   :class:`~clawpack.geoclaw.topotools.Topography` docstring.

**Reading via `topotools.Topography.read()`:**

For convenience and backward compatibility, you can also read in a file in
Python with the same preprocessing as above by specifying them as arguments
to `topotools.Topography.read()`, e.g.::

   topo = topotools.Topography(path='bathymetry.nc',
                               topo_type=4,
                               crop_extent=[-100., -60., 10., 50.],
                               coarsen=2,
                               z_shift=10.,
                               x_shift=360)

**Using in setrun:**

The `TopoFile` class can also be used in `setrun.py`: Set up a 
`TopoFile` object and then add it to the list `rundata.topo_data.topofiles`
of files to be read in by the Fortran, e.g.::

   topofile = topotools.TopoFile()
   topofile.path = 'bathymetry.nc'
   topofile.topo_type = 4
   topofile.crop_extent = [-100., -60., 10., 50.]
   topofile.coarsen = 2     # subsample original grid resolution
   topofile.z_shift = 10.0  # adjust sea level
   topofile.x_shift = 360   # convert to Longitude E
   rundata.topo_data.topofiles.append(topofile)

Note that one can also still add simple lists (or tuples) of the form
`[topo_type, topo_path]` to `rundata.topo_data.topofiles` (so this should
be backward compatible for old `setrun.py` files).  For example, in addition
to the above we could add::

   rundata.topo_data.topofiles.append([3, 'topofile2.asc'])

**Format of `topo.data`:** 
The format of the `topo.data` file that is created by executing `setrun.py`
(e.g. via `make data`) and that is then read into Fortran has changed to
include parameters that will now be needed by the Fortran to process the
the data as it is read in, so that the topography grids stored in Fortran
will agree with what you would see in Python if the `topofile.read()` function
is used.

Note the following:
- If the old style `[topo_type, topo_path]` is used to specify a topofile
  then the entire file will be read and used in Fortran,
  without any preprocessing.
- With the new `TopoFile` approach, the same `topo_path` can be used multiple
  times, e.g. if it should be cropped in two different ways to create two
  smaller topo grids in Fortran from the same large DEM.
- Currently it is required that `topofile.crop_extent` is contained within
  the actual extent of data in the file specified by `topofile.path`,
  and if not an exception is raised when the file is read.
  (This may be relaxed in the future to support automatic
  cropping to the intersection of the specified `crop_extent` and the file's
  extent.)


**Include an example of `topo.data` and more discussion.**


Reading just the header
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To determine the extent and resolution of a topo file, for example, you
can read the header (or netCDF data attributes) using the method
`:meth:`~clawpack.geoclaw.topotools.TopoFile.read_header`, e.g. ::

   topofile = topotools.TopoFile()
   topofile.path = 'bathymetry.nc'
   topofile.topo_type = 4

   topo = topofile.read_header()

This quickly sets attributes such as `topo.extent` and `topo.delta`
without reading all the data.  But note that if you try to access `topo.Z`,
the entire data file will be read in order to set this (or at least the
specified subset if you previously set `topofile.crop_extent`).

Reading headers is used internally when generating `topo.data` from `setrun.py`,
for example, to check extents and
by ``TopographyData._compute_priority_order`` to check resolutions, for example.

For NetCDF files (``topo_type=4``),
:meth:`~clawpack.geoclaw.topotools.Topography.read_header` uses
:class:`~clawpack.geoclaw.netcdf_utils.TopoInspector` to detect coordinate
variable names via CF conventions (``standard_name``, ``axis``, or common
fallback names such as ``lon``/``lat``, ``x``/``y``). 

**NEEDS UPDATING BELOW**

Vertical datum metadata
~~~~~~~~~~~~~~~~~~~~~~~~~

:class:`~clawpack.geoclaw.topotools.Topography` and
:class:`~clawpack.geoclaw.dtopotools.DTopography` carry an optional ``datum``
attribute recording the vertical reference of the elevation/deformation data
(e.g. ``'MSL'`` or ``'NAVD88'``).  It defaults to ``None``, is populated from a
NetCDF ``vertical_datum`` (or ``datum``) attribute on read, and is written
back out on NetCDF write (``topo_type=4`` / ``dtopo_type=4``).  ASCII formats
have no datum field, so the value is not persisted for types 1/2/3.

The datum is **informational only** -- GeoClaw performs no vertical-datum
transformation and always uses the Z values as given.  As a guard, both
:meth:`~clawpack.geoclaw.data.TopographyData.write` (when producing
``topo.data``) and :meth:`~clawpack.geoclaw.data.DTopoData.write` (``dtopo.data``)
issue a warning if the files they are given carry more than one distinct
datum, since mixing vertical references without converting between them is a
likely error.


.. deprecated::
   ``topo_type=1`` (three-column ``x y z`` ASCII, one point per line) is
   deprecated.  Reading emits a ``DeprecationWarning``; writing also emits a
   ``DeprecationWarning``; setting any preprocessing attribute before reading
   raises ``NotImplementedError``.

   To convert a type-1 file::

       topo = Topography()
       topo.read('old.tt1', topo_type=1)   # DeprecationWarning
       topo.write('new.tt2', topo_type=2)  # save as type 2

   Genuinely unstructured (scattered) point data cannot be converted this
   way.  Either grid it externally (e.g. ``scipy.interpolate``, GMT) or use
   :meth:`~clawpack.geoclaw.topotools.Topography.interp_unstructured` (see
   `Gridding unstructured (scattered) data`_ below).


Gridding unstructured (scattered) data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

GeoClaw's solvers require topography on a regular, logically rectangular grid
(Cartesian x-y in meters, or lon-lat -- see ``coordinate_system`` in
:ref:`setrun_geoclaw`), but survey or sounding data often comes as scattered
``(x, y, z)`` points.  A
:class:`~clawpack.geoclaw.topotools.Topography` constructed with
``unstructured=True`` holds such points in its ``x``, ``y``, and ``z``
arrays, and
:meth:`~clawpack.geoclaw.topotools.Topography.interp_unstructured`
interpolates them onto a regular grid, optionally filling gaps from one or
more coarser (structured or unstructured) "fill" topographies:

.. code-block:: python

   from clawpack.geoclaw.topotools import Topography

   # Scattered survey points (x, y, z)
   survey = Topography(unstructured=True)
   survey.x = x_points
   survey.y = y_points
   survey.z = z_values

   # A coarser regional DEM used to fill gaps between survey points
   regional = Topography(path='regional.tt3', topo_type=3)
   regional.read()

   survey.interp_unstructured(regional, extent=[x1, x2, y1, y2],
                              proximity_radius=100.0)
   survey.unstructured        # now False -- it holds a regular grid
   survey.write('combined.tt3', topo_type=3)

The grid spacing is taken from the minimum spacing of the scattered points
(bounded below by ``delta_limit`` meters) unless set explicitly with
``delta``.  A fill point is used only where it lies inside ``extent``, carries
valid data, and is more than ``proximity_radius`` meters from every scattered
point, so the higher-resolution survey data is preferred wherever it exists.
Missing fill values (``NaN`` in memory, or a numeric ``no_data_value``) are
dropped.  See
:meth:`~clawpack.geoclaw.topotools.Topography.interp_unstructured` for the
full set of parameters.


The notebook
`topotools_examples <http://www.clawpack.org/gallery/_static/notebooks/geoclaw/topotools_examples.html>`__
illustrates how to use some of the tools. **Needs to be updated.**


The file `$CLAW/geoclaw/tests/test_topotools.py` contains some tests of these
tools.  Looking at these test routines may also give some ideas on 
how to use them.  **Needs to be updated.**


Documentation auto-generated from the module docstrings
--------------------------------------------------------

.. automodule:: clawpack.geoclaw.topotools
   :members:

