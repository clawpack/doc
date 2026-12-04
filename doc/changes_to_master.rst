:orphan:

.. _changes_to_master:

===============================
Changes to master since v5.14.0
===============================


Follow the links to see changes that have been made to the master branch of
each repository since the last release (v5.14.0) on January 26, 2026.

These changes should appear in the next release.  If you need them now,
see :ref:`developers` for instructions on cloning and installing from the
master branch. 

To see documentation that has already been developed to accompany any new
features listed below, click on the "dev" branch of the documentation, in
the menu on the left hand side of this page.

Changes that are not backward compatible
----------------------------------------

- **NetCDF input units are now required, and recognized units are converted
  automatically (geoclaw).**  NetCDF input variables must declare a CF
  ``units`` attribute.  A variable already in the contract unit (topo/dtopo
  ``m``, wind ``m/s``, pressure ``Pa``) passes through unchanged; a
  *recognized* non-contract unit (e.g. ``km``/``cm``, ``hPa``/``mbar``,
  ``knots``, or a ``"hours since ..."`` time axis) is now **converted
  automatically** -- Python resolves it to a multiplicative scale factor that
  Fortran applies on read.  An **unrecognized** unit raises a ``ValueError``
  rather than being silently misread.  A **missing** ``units`` attribute on a
  topography or deformation variable is read as meters, with a warning (as
  v5.14.0 did, but now said); for met forcing it falls back to the storm
  format's documented unit when there is one (e.g. NWS13/OWI pressure
  ``mbar``) and raises otherwise.  Pass ``assume_units`` (``Topography.read``,
  ``DTopography.read``, or ``MetInspector(assume_units={...})``) to state the
  unit of a file that omits the attribute.
  A resolved field is also magnitude-checked: a pressure field mislabeled
  ``Pa`` but really ``hPa``/``mbar`` is auto-corrected with a warning, and a
  physically implausible field raises (bypass with ``skip_sanity_check``).
  Met NetCDF forcing requires a CF *absolute* datetime time axis; a bare
  numeric time axis with no reference date is rejected.  See
  :ref:`netcdf_input`.

- **topo.data and dtopo.data have a new format; regenerate them with**
  ``make data`` **(geoclaw).**  Every line is now ``value =: key`` and
  Fortran checks each key, so a ``topo.data`` or ``dtopo.data`` written by
  v5.14 stops the run with a message asking you to run ``make data``, rather
  than being misread.  ``setrun.py`` files need no change.  See
  :ref:`topodata_format`.

- **topofiles and dtopofiles entries are** ``TopoFile`` **and**
  ``DTopoFile`` **(geoclaw).**  The ``[topo_type, path]`` and
  ``[dtopo_type, path]`` list forms still work.  A ``Topography`` or
  ``DTopography`` object in these lists now raises ``TypeError``; use
  ``TopoFile(path, topo_type, crop_extent=..., ...)`` instead.  See
  :ref:`setrun_topo`.


General changes
---------------


Changes to classic
------------------


See `classic diffs
<https://github.com/clawpack/classic/compare/v5.14.0...master>`_

Changes to clawutil
-------------------


See `clawutil diffs
<https://github.com/clawpack/clawutil/compare/v5.14.0...master>`_

Changes to visclaw
------------------

 
See `visclaw diffs
<https://github.com/clawpack/visclaw/compare/v5.14.0...master>`_

Changes to riemann
------------------


See `riemann diffs
<https://github.com/clawpack/riemann/compare/v5.14.0...master>`_

Changes to amrclaw
------------------


See `amrclaw diffs
<https://github.com/clawpack/amrclaw/compare/v5.14.0...master>`_

Changes to geoclaw
------------------

- **Overview of changes related to topo and dtopo files**
  See :ref:`topochanges`.

- **Crop, coarsen and shift settings per file:** ``TopoFile`` **and**
  ``DTopoFile``.  Each entry in ``topofiles`` is a
  :class:`~clawpack.geoclaw.topotools.TopoFile` carrying eight settings
  (``crop_extent``, ``coarsen``, ``buffer``, ``align``, ``x_shift``,
  ``y_shift``, ``z_shift``, ``negate_z``) that Fortran applies when it loads
  the file, so one large DEM can be cropped and coarsened as needed, or listed
  several times.  Values are checked when set, and a misspelled setting
  raises.  ``TopoFile.read()`` returns the grid Fortran will load.
  :class:`~clawpack.geoclaw.dtopotools.DTopoFile` does the same for
  ``dtopofiles`` (Fortran applies the shifts and ``negate_z`` for dtopo so
  far).  :meth:`~clawpack.geoclaw.topotools.Topography.read` takes the same
  settings as keywords.  See :ref:`setrun_topo_preprocessing` and
  :ref:`topotools`.

- **CF-aware NetCDF reading.**
  NetCDF topography files (``topo_type=4``) are now read via
  :class:`~clawpack.geoclaw.netcdf_utils.TopoInspector`, which auto-detects
  coordinate variable names using CF conventions (``standard_name``, ``axis``,
  and common fallback names).  Files with non-standard coordinate names and
  non-standard dimension orders are handled automatically.
  :meth:`~clawpack.geoclaw.topotools.Topography.read_header` also uses CF
  detection for type-4 files, enabling a lazy-load pattern where coordinates
  are available without loading the elevation array.
  See :ref:`topotools` for an example.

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
  ignored by Fortran before.  See :ref:`topodata_format`.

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

See `geoclaw diffs <https://github.com/clawpack/geoclaw/compare/v5.14.0...master>`_


Changes to PyClaw
------------------


See `pyclaw diffs <https://github.com/clawpack/pyclaw/compare/v5.14.0...master>`_

===========================
Other Clawpack Repositories
===========================

The repositories below are not included in the Clawpack tarfile or pip
install, but changes to these repositories may also be of interest.

- `apps diffs
  <https://github.com/clawpack/apps/compare/v5.14.0...master>`_

- `doc diffs
  <https://github.com/clawpack/doc/compare/v5.13.x...dev>`_

- `docker-files diffs
  <https://github.com/clawpack/docker-files/compare/v5.14.0...master>`_
