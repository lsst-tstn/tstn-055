###############################################
Storing reprocessed telemetry in Sasquatch/EFD.
###############################################

.. abstract::

   We have recently uncovered a use case for storing reprocessed metrics derived from CSC telemetry into a database.
The initial idea was to have this included as part of CSC telemetry, however this poses some critical issues related to the overall architecture of the system.
We have also found that ConsDB is also not a viable option, as it stores mostly visit-based information and this dataset is essentially derived time series metrics.
Our proposed solution is to create a metric producer that will generate metrics and store them in a separate namespace in Sasquatch.

Add content here
================

See the `Documenteer documentation <https://documenteer.lsst.io/technotes/index.html>`_ for tips on how to write and configure your new technote.
