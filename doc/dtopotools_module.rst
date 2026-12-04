
.. _dtopotools_module:

dtopotools module for moving topography
=======================================

.. warning ::  Many changes are being implemented in v5.15.0 that change
  the way topo and dtopo
  files are handled, in both the Python tools and the Fortran code.
  See :ref:`topochanges` for a summary.
  
.. seealso::
   - :ref:`dtopo`
   - :ref:`netcdf_input`


See also :ref:`okada` for a discussion of the subfault parameters required
for the Okada model of seafloor deformation resulting from slip on a
specified fault plane.

The notebook `dtopotools_examples.ipynb
<http://www.clawpack.org/gallery/_static/notebooks/geoclaw/dtopotools_examples.html>`_
illustrates how to use some of the tools.

The notebook `Okada.ipynb
<http://www.clawpack.org/gallery/_static/notebooks/geoclaw/Okada.html>`_
illustrates the Okada model using some of these tools.

The file `$CLAW/geoclaw/tests/test_dtopotools.py` contains some tests of these
tools.  Looking at these test routines may also give some ideas on 
how to use them.

Documentation auto-generated from the module docstrings
--------------------------------------------------------

.. automodule:: clawpack.geoclaw.dtopotools
   :members:

