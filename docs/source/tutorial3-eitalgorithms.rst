Tutorial 3 - EIT Algorithms
=============================

Introduction: 
^^^^^^^^^^^^^^^^

Electrical Impedance Tomography results can be highly varied and depends on a few basic things like the number of electrodes you are using, the order of measurements(adjacent versus opposition method), how you baseline the data, and of course which algorithm you use. 

Step 1: Algorithm Overview
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

There are three algorithms in this project, chosen on the Imaging tab: ``greit`` (the Graz consensus, GREIT), ``jac`` (Gauss-Newton, the Jacobian method) and ``bp`` (back projection). Each has its own pros and cons and can be tuned. The Imaging tab also chooses 8, 16 or 32 electrodes, and its **Baseline** button sets the reference the image is compared against. With the current firmware the image updates about 6 times a second at 16 electrodes, up to about 30 a second at 8, and every 0.8 s at 32.
The Spectra kit is using a python port of EIDORS called pyEIT. This means that you can used most of EIDORS functionality in python. 

For more detail on pyEIT start with the readme here - `<https://github.com/OpenEIT/pyEIT>`_ 

For more detail on EIDORS and tutorials see - `<http://eidors3d.sourceforge.net/tutorial/tutorial.shtml>`_   

**Saving data for pyEIT and EIDORS.** Every recording made with the dashboard's **Record** button can be reconstructed outside the dashboard: in Python with pyEIT (the recording's text file, read by ``offline.py``) and, for imaging recordings, in MATLAB or Octave with EIDORS (the ``_eidors.mat`` file saved beside it). See Tutorial 5.

Something this project would really benefit from, if you felt like contributing, is a D-Bar algorithm implementation in python, potentially added to pyEIT. Here is a link to the matlab code and documentation for it - `<https://blog.fips.fi/tomography/eit/the-d-bar-method-for-electrical-impedance-tomography-simulated-data/>`_   





.. image:: ./images/EIT_Description.png
  :width: 400
  :alt: 32 electrode EIT

.. image:: ./images/eit32.jpeg
  :width: 400
  :alt: 32 electrode EIT

.. image:: ./images/software.png
  :width: 400
  :alt: Software View

.. image:: ./images/gestures.png
  :width: 400
  :alt: 32 electrode EIT

.. image:: ./images/picturegrid.png
  :width: 400
  :alt: 32 electrode EIT  

.. image:: ./images/LungscomparedtoCTScan.png
  :width: 400
  :alt: 32 electrode EIT  






