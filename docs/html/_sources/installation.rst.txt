Installation
=============

Below are text and picture installation directions, and a video which takes you from unpacking a Spectra EIT and Bioimpedance device through to EIT image reconstructions. The video shows an earlier version of the software: where they differ, follow the text.

.. raw:: html

    <iframe width="560" height="315" src="https://www.youtube.com/embed/Ssm7BgsbbWI" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>


Step 1: Install the Software
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
The dashboard is a Python program that runs on Windows, macOS and Linux and shows its pages in your web browser.
You need Python 3.13. Download the dashboard from GitHub and install the Python modules it uses::

    git clone https://github.com/OpenEIT/OpenEIT.git
    cd OpenEIT
    pip install -r requirements.txt

The README has more detail, including installing in a virtual environment: `<https://github.com/OpenEIT/OpenEIT>`_

On Windows the board's USB serial driver (VCP) is normally installed automatically. If the board doesn't
appear as a COM port, install it from `<https://ftdichip.com/drivers/vcp-drivers/>`_.

Start the dashboard::

    python app.py

and open `<http://127.0.0.1:8050/>`_ in your browser.

Congratulations! You should see the software running and it will look like this:

.. image:: ./images/software.png
  :width: 500
  :alt: Dashboard Screenshot

Step 2: Device Set Up
^^^^^^^^^^^^^^^^^^^^^^

Charge the battery first. Plug the board into your computer with its micro USB cable and turn the switch to the
'ON' position. You can also put some water in the tank, just enough so that the electrodes are under water.

.. image:: ./images/on_switch.png
  :width: 300
  :alt: The ON switch

.. image:: ./images/spectra_kit_with_fruit.jpg
  :width: 300
  :alt: Spectra kit

Step 3: Gather Data and Experiment
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
On the **Control** tab, choose the board's port from the dropdown and press **Connect**. If you plugged the
board in after starting the dashboard, press **Refresh ports** first. The line under the buttons shows the
board's mode and firmware version. If a red box says the board has the original firmware, see Tutorial 4 to
update it.

.. image:: ./images/dashboard_control.png
  :width: 500
  :alt: The Control tab

Each of the other tabs puts the board in its own mode when you open it. Go to the **Imaging** tab, choose 8, 16
or 32 electrodes, and move an object around the tank: you should see its outline in the image. Press
**Baseline** to compare against the tank as it is now. You can also try time series data for looking at
impedance changes over time, spectroscopy to see dielectric spectra, and the Raw tab to look at single
measurements in detail.

.. image:: ./images/picturegrid.png
  :width: 400
  :alt: Rotating Item and Recreating an Image

Congratulations! 
^^^^^^^^^^^^^^^^

You have done your first biomedical imaging experiment! This is the same method used in multi-million dollar CATSCANS, except without any harmful radiation, and can be used to see difference over time of any conductive body. Let's try some more tutorials next to get more ideas of what you can do with it. 

As you go further you are welcome to edit the code, and improve upon what is already here. You can find issues listed in the github respository, or submit pull requests with your updates. We love hearing feedback about interesting experiments and applications people are investigating, so please feel free to email: contact@mindseyebiomedical.com