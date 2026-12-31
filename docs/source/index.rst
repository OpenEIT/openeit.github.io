Documentation and Tutorials for OpenEIT
========================================

Buy a Spectra EIT kit!
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Support this effort by getting your own kit! 

`Spectra: open-source EIT and bioimpedance spectroscopy system <https://mindseyelabs.org/products/spectra-eit-kit?utm_source=openeit_docs&utm_medium=referral>`_

.. image:: ./images/spectra-whitebackground.png
  :height: 250
  :align: center
  :alt: Spectra Kit
  :target: https://mindseyelabs.org/products/spectra-eit-kit?utm_source=openeit_docs&utm_medium=referral

Get updates
^^^^^^^^^^^
Hear about new firmware, software and tutorials for Spectra and OpenEIT, no more than once every month or two. `Sign up for the Mindseye Labs newsletter <https://mindseyelabs.org/?utm_source=openeit_docs&utm_medium=referral&utm_campaign=newsletter>`_ (the signup form is on the homepage).

Donate!
^^^^^^^^^
This project took lots of time and effort. If you'd like to see it maintained and a next revision come out, we'd love and need your support! Imagine a world where everyone had access to medical imaging! You can make a difference - every little bit counts. 

.. raw:: html
  :file: donatebutton.html



Ways to Contribute
^^^^^^^^^^^^^^^^^^^

Send us examples of how you use EIT or bioimpedance spectroscopy, or pick up an open task. See :doc:`contribute`.

Save Your Data for pyEIT and EIDORS
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Press **Record** in the dashboard and every measurement is saved in two formats:

- a text file of everything the board sent, which ``offline.py`` reconstructs in Python with `pyEIT <https://github.com/OpenEIT/pyEIT>`_, the toolbox the dashboard itself uses;
- for imaging, an EIDORS ``.mat`` file with the frames and stimulation patterns, ready for `EIDORS <https://eidors3d.sourceforge.net/>`_ in MATLAB or Octave.

See Tutorial 5 (Collecting Raw Data) for how.

Project Presentations
^^^^^^^^^^^^^^^^^^^^^^
Have a listen to the Amp Hour Podcast for a pleasant conversational piece on the project.

`Amp Hour Podcast <https://theamphour.com/448-an-interview-with-jean-rintoul/>`_

`Hackaday Project write up <https://hackaday.io/project/159737-spectra-open-biomedical-imaging>`_

`Hackaday Blog Post <https://hackaday.com/2019/04/06/tomography-through-an-infinite-grid-of-resistors/>`_

`IEEE Brain Poster <https://openeit.github.io/docs/html/_images/poster.png>`_

`Talk at 34C3 <https://media.ccc.de/v/34c3-8948-low_cost_non-invasive_biomedical_imaging>`_

`Talk at DEFCON 2019 Biohacking Village <https://www.youtube.com/watch?v=gzMQWzYwJrs>`_

`Talk at Hackaday Superconference <https://hackaday.com/2019/01/07/towards-low-cost-biomedical-imaging/>`_

`Talk at HDDG35 <https://www.youtube.com/watch?v=bbg2i7uiquA>`_

`NeurotechX Webinar <https://youtu.be/wUPrBr_ZqGQ>`_

`Hackster Interview <https://www.youtube.com/watch?v=7Pgiw6_FV2o>`_

`Hackster Blogpost <https://blog.hackster.io/spectra-an-open-source-two-square-inch-biomedical-imager-f3a3111a36d2>`_


Install the Software
^^^^^^^^^^^^^^^^^^^^^^

The OpenEIT dashboard runs on Windows, macOS and Linux with Python 3.13. Download it from GitHub, install its
requirements and start it; it opens in your web browser::

    git clone https://github.com/OpenEIT/OpenEIT.git
    cd OpenEIT
    pip install -r requirements.txt
    python app.py

Then open `<http://127.0.0.1:8050/>`_. Click on 'installation' in the left menu for the full steps.

.. image:: ./images/software.png
  :height: 250
  :align: center
  :alt: phantom example

Join the Community Technical Discussion List
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Ask questions, or talk with others about ideas you might want to try. 

`Developer Mailing List <https://groups.google.com/group/OpenBiomedicalImaging/boxsubscribe>`_

.. image:: ./images/picturegrid.png
  :height: 300
  :alt: phantom example

.. image:: ./images/LungscomparedtoCTScan.png
  :height: 300
  :alt: Rotating Item and Recreating an Image


Guide
^^^^^


.. toctree::
   :maxdepth: 4
   :caption: Contents:

   introduction
   installation
   tutorial1-timeseries
   tutorial2-bioimpedancespectroscopy
   tutorial3-eitalgorithms
   tutorial4-firmwareupdate
   tutorial5-rawdata
   faq
   contribute
   license
   help


Indices and tables
==================

* :ref:`genindex`
* :ref:`modindex`
* :ref:`search`
