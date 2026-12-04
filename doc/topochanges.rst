.. _topochanges:

*****************************************************************
Changes to topo and dtopo handling (planned for v5.15.0)
*****************************************************************

Many changes are being implemented in the way topo and dtopo
files are handled, in both the Python tools and the Fortran code.


.. warning :: Some of this work is still being debugged and code
   on the master branch may not work as advertised.  Interfaces
   and parameter names are still evolving.  Please test this code
   but be aware of these warnings.

.. seealso::
   - :ref:`topotools`
   - :ref:`topodata_format`
   - :ref:`netcdf_input`
   - :ref:`topotools_module`
   - :ref:`topo_order`
   - :ref:`dtopo`
   - :ref:`dtopotools_module`
   - The file `$CLAW/geoclaw/dev/design/topo_input_roadmap.md`

Major changes to topo file handling
===================================

New classes `TopoFile` and `DTopoFile`
--------------------------------------

New Python classes `geoclaw.topotools.TopoFile`
and `geoclaw.dtopotools.DTopoFile`
have been introduced to distinguish the files containing data
about topo or dtopo files
from the objects of class `geoclaw.topotools.Topography` or
`geoclaw.dtopotools.DTopography` that are used from Python
objects that are read in from a file,
or created by other means. Check the documentation for changes
to functions (and their arguments) and other attributes now
available for these four classes.

Cropping and coarsening or minor adjustments to a topo DEM
----------------------------------------------------------

In the Fortran GeoClaw code, rather than specifying a list of
topo files in `setrun.py`, we now list a set of topo grids to
create in Fortran.

Each topography grid comes from a particular file, but has
additional parameters indicating if the DEM in the file should
be cropped or coarsened to create the topo grid (along with
other options, such as shifting the longitude by 360 degrees
or shifting the values vertically).  

This has several advantages:

- A single large topo DEM can be dynamically cropped and coarsened
  as needed, rather than potentially needing to make many smaller
  files with different extents or resolutions.  The same DEM can
  be used multiple times in the `setrun.py` to specify different
  topo grids with different extents and coarsening factors, if
  desired.

- If the same topo file is needed sometimes in latitude W (e.g.
  in modeling a nearfield tsunami on the US West Coast) and sometimes
  in longitude E (e.g. when modeling a farfield tsunami from Japan),
  you no longer need two versions of the large file with only one
  change in the header.

In ``setrun.py`` each topo grid is a
:class:`~clawpack.geoclaw.topotools.TopoFile`, for example
``TopoFile('gebco.nc', 4, crop_extent=[-100., -60., 10., 50.], coarsen=2)``,
and dtopo files are listed the same way with
:class:`~clawpack.geoclaw.dtopotools.DTopoFile`.  

See :ref:`topotools_module` for more examples,
:ref:`setrun_topo_preprocessing` for a full table of the settings with types
and defaults, and non-obvious behavior notes, and :ref:`topodata_format` for
how they are recorded in ``topo.data`` and ``dtopo.data``.

NetCDF file handling
--------------------

Improvements have also been made in how netCDF files are used
in both Python and Fortran.  See :ref:`netcdf_input`.


Ordering of topo DEM priorities
-------------------------------

When creating grid cell topo values, normally the topo grids specified
are used with the finest available grid having highest priority.
However, this can be over-ridden as is sometime necessary as described
in :ref:`topo_order`.  Previously the ordering was figured out in the
Fortran code. Now the ordering is figured out in Python, in the process
of generating `topo.data` from `setrun.py`, and the order the grids
are listed in `topo.data` is exactly the order that will be used in
the Fortran code. This should make it easier for the user to confirm
the desired ordering is being used.


Major changes to dtopo file handling
====================================

NetCDF file handling
--------------------

Improvements have also been made in allowing use of netCDF files for
dtopo files. Like topo files, these can now be provided directly to the
Fortran code. 
See :ref:`netcdf_input`.



Copied from :ref:`release_5_15_0`
====================================


- **Specifying topo or dtopo operations in setrun.**
  Rather than having to preprocess DEMs to create topofiles that are cropped,
  subsampled, or otherwise modified before passing them to the GeoClaw Fortran
  code, many operations can now be specified in `setrun.py`. In addition to
  still supporting adding lists of the form `[topo_type, topo_path]` to
  `rundata.topo_data` in `setrun.py`, it is now possible to add objects of
  class `geoclaw.topotools.TopoFile` that have attributes `topo_type` and `topo_path` but also several others: `crop_extent`, `coarsen`, `buffer`,
  `align`, `x_shift` (e.g. to shift longitude by 360 from W to E), `z_shift`,
  and `negate_z`.  These control how the data is processed as it is read in
  to Python, and also how it will be processed as it is read into the Fortran
  code when these are specified in `setrun.py`. Objects of class
  `geoclaw.dtopotools.DTopoFile` support a subset of these attributes.
  See the documentation and :ref:`setrun_topo_preprocessing`.

- **NetCDF support.** 
  NetCDF versions of topo files or dtopo files can now be read directly
  in Fortran (if you have netCDF properly installed), by specifying
  `topo_type==4` or `dtopo_type==4` respectively.  Python objects of class
  `geoclaw.topotools.Topography` or `geoclaw.dtopotools.DTopography` can
  also be written out in this format.


- **CF-aware NetCDF reading.**
  NetCDF topography files (``topo_type=4``) are now read via
  :class:`~clawpack.geoclaw.netcdf_utils.TopoInspector`, which auto-detects
  coordinate variable names using
  `Climate and Forecast (CF) Conventions <https://cfconventions.org/>`_ 
  (``standard_name``, ``axis``,
  and common fallback names).  Files with non-standard coordinate names and
  non-standard dimension orders are handled automatically.
  :meth:`~clawpack.geoclaw.topotools.Topography.read_header` also uses CF
  detection for type-4 files, enabling a lazy-load pattern where coordinates
  are available without loading the elevation array.
  See :ref:`topotools` for an example.  Units are also supported.

- **Remote-DEM fetch helper;** ``read_netcdf`` **deprecated.**
  :func:`~clawpack.geoclaw.topotools.fetch_remote_topo` resolves a nickname
  (a key of ``topotools.remote_topo_urls``), URL, or local path and reads it
  through the ``topo_type=4`` path, returning a
  :class:`~clawpack.geoclaw.topotools.Topography` with the requested
  ``crop_extent``/``coarsen``/``buffer``/``align`` applied.  The older
  :func:`~clawpack.geoclaw.topotools.read_netcdf` is now a thin shim over it
  that emits a ``DeprecationWarning``.  In ``etopotools``,
  :func:`~clawpack.geoclaw.etopotools.fetch_etopo` is a convenience wrapper for
  the etopo netCDF datasets, and
  :func:`~clawpack.geoclaw.etopotools.etopo1_download` now always returns a
  ``Topography``.  Because ``fetch_remote_topo`` uses the ``topo_type=4``
  reader, the elevation variable must be in meters (or supply ``assume_units``
  via ``nc_params``).  See :ref:`topo`.

- **Unified coarsening and alignment;** ``stride`` **deprecated.**
  :meth:`~clawpack.geoclaw.topotools.Topography.read` now accepts
  ``crop_extent``, ``coarsen``, ``buffer`` and ``align`` directly as keyword
  arguments; passing one is equivalent to setting the attribute of the same
  name before calling ``read()``.  ASCII (``topo_type`` 2 or 3) and NetCDF
  (``topo_type=4``) reads of the same data now return identical ``x``, ``y``
  and ``Z`` for the same ``coarsen`` and ``align``: both drive off a single
  shared index computation, so the type-4 lazy hyperslab (including files that
  store latitude north-to-south) and
  :meth:`~clawpack.geoclaw.topotools.Topography.crop` agree by construction.
  Previously the NetCDF-only ``stride`` argument silently did nothing for ASCII
  reads and used a different alignment convention, so the two paths could
  disagree by a fraction of a coarsened cell.

  ``stride`` is deprecated in favor of the scalar ``coarsen`` and emits a
  ``DeprecationWarning``.  Per-axis striding is no longer supported and raises
  ``ValueError``, as does passing both ``stride`` and a conflicting ``coarsen``.

  .. warning::

     This changes NetCDF behavior when no alignment is requested.  ``align=None``
     (the default) starts the coarsened grid at the requested ``crop_extent``,
     matching ASCII, ``crop()`` and the old ``read_netcdf``.  The old ``stride``
     instead snapped the grid to the file's first cell.  A script that relied on
     that implicit snap can now get a grid offset by up to ``coarsen - 1``
     native cells; pass ``align`` to pin the lattice explicitly.

  Passing ``align=[x, y]`` locks the coarsened grid to that lattice regardless
  of where the file's first cell falls.  This matters for DEM tiles that carry a
  few cells outside their nominal edge -- some NCEI CUDEM tiles extend slightly
  beyond the quarter-degree square they cover -- where coarsening should follow
  the quarter-degree lattice rather than an unknown offset::

      topo = Topography()
      topo.read('tile.nc', topo_type=4, crop_extent=[-124.2, -124.0, 47.1, 47.3],
                coarsen=3, align=[-124.25, 47.0])

  If the file's own grid does not contain the requested lattice point, alignment
  selects the nearest native point instead of landing on the lattice exactly, so
  the coarsened grid can sit up to half a native cell off.  It is still
  deterministic and independent of ``crop_extent``: every crop of a given file
  coarsens onto the same grid, which is the property that makes neighboring
  tiles line up.  See :ref:`topotools` and :ref:`setrun_topo_preprocessing`.

- **Remote NetCDF URL fix.**
  :class:`~clawpack.geoclaw.netcdf_utils.NetCDFInspector` no longer passes
  remote ``scheme://`` URLs through ``pathlib.Path``, which collapsed
  ``https://`` to ``https:/`` and prepended the working directory, breaking
  OPeNDAP/THREDDS reads.

- **Python-owned priority ordering.**
  Topography files in ``topo.data`` are now sorted entirely in Python by
  :meth:`~clawpack.geoclaw.data.TopographyData._compute_priority_order`
  before writing.  Files are written coarsest-first (finest last), matching
  the traditional GeoClaw listing order; the last file listed in ``topo.data``
  is assigned rank 1 (highest priority) by Fortran, with no Fortran-side
  sorting.  ``rundata.topo_data.override_order = True`` preserves
  user-specified list order; when used, the finest (highest-resolution) file
  should be listed last.  See :ref:`topo_order`.
 
- **topo_type=1 deprecated.**
  Reading and writing ``topo_type=1`` (``x y z`` one-point-per-line ASCII)
  now emit a ``DeprecationWarning``.  Passing any crop or shift setting
  when reading a type-1 file raises ``NotImplementedError``.  To convert::

      topo = Topography()
      topo.read('old.tt1', topo_type=1)   # gives DeprecationWarning
      topo.write('new.tt2', topo_type=2)

- **New** ``topo.data`` **and** ``dtopo.data`` **format.**
  Every line is ``value =: key``, and Fortran checks each key, so a file
  from a different GeoClaw version stops the run instead of being misread.
  Each file block records its settings (11 lines); a netCDF file adds
  ``nc_`` lines naming its variables and recording its units.  Unset values
  are written as ``None``.  This also fixes ``align = [0, 0]``, which was
  ignored by Fortran before.  
  If a topofile is used more than
  once (e.g. with different `crop_extent` or `coarsen` parameters),
  then the file appears more than once in `topo.data`. 
  See :ref:`topodata_format` for the complete format specification.

- **dtopo NetCDF (**\ ``dtopo_type=4``\ **).**
  :class:`~clawpack.geoclaw.dtopotools.DTopography` reads and writes
  CF-compliant NetCDF dtopo files.  The optional ``time_reference`` attribute
  selects a CF datetime time axis (``units = "seconds since <ref>"``) that a
  plain ``xarray.open_dataset`` decodes to ``datetime64``; without it a bare
  ``units = "seconds"`` (simulation-relative) axis is written.  The reader
  scales the time axis by its CF ``units``, fixing an earlier bug where a
  ``"hours"``/``"minutes"`` axis was misread as seconds.  Fortran reads the
  time axis from the file and logs each file's start time, end time and time
  step to ``fort.geo``.  Simulation t = 0 is set by ``DTopoFile.time_reference``
  if given; otherwise a duration axis is used as written, a GeoClaw-written
  dated axis keeps its times, and any other dated axis starts at its first
  time.  See :ref:`netcdf_input` and :ref:`dtopo_formats`.

- **Met forcing settings are checked like topo and dtopo.**
  ``GriddedMetForcing`` (``storm.gridded``) checks ``crop_extent`` and the
  shifts when they are set and refuses a name that is not one of its
  settings.  On ``Storm``, a name that looks like a typo of a setting
  (``storm.crop_exent``) raises instead of being silently ignored.

- **NetCDF write dtype control.**
  ``Topography.write(topo_type=4, z_dtype=...)`` and
  ``DTopography.write(dtopo_type=4, dz_dtype=...)`` override the on-disk
  elevation/deformation dtype (default ``"float32"``; pass ``"float64"`` for
  full double precision).

- **Robust NetCDF file opening.**
  A NetCDF backend engine is now selected explicitly, so a valid file opens
  even when its name uses a non-standard extension (e.g. ``.dtt3``) that
  xarray's extension-based engine guessing would not recognize.

