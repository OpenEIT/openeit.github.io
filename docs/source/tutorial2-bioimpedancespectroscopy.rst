Tutorial 2 - Bioimpedance Spectroscopy
===========================================

Introduction: 
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Bioimpedance Spectroscopy is similar to the time series measurement in how it is setup, but instead of measuring at a single frequency we sweep through 15 frequencies from 200 Hz to 70 kHz to get different frequency responses for different materials. This is useful if you want to distinguish between types of material between the electrodes. 

Step 1: Device Set Up
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For bioimpedance spectroscopy measurement we skip the multiplexer section of the board and just run from the headers. Below is a diagram showing where to plug you 0.1" cable into. 

.. image:: ./images/timeseries_setup.png
  :width: 400
  :alt: Time Series Device Set Up

Once you are plugged in, make sure you have some electrodes on the other end of your cable. I recommend gold plated electrodes, and in general everything usually works better with electrode gel. If you want a dry connection you should try it(often this is great for large signals) but if you want to measure something more subtle give an conductive gel connection a go to make sure you are getting the most information you can out of the device. 

.. image:: ./images/time_series_after_setup.png
  :width: 200
  :alt: Time Series After Set Up

.. image:: ./images/time_series_aftersetup.png
  :width: 200
  :alt: Time Series After Set Up

Step 2: Attachment
^^^^^^^^^^^^^^^^^^^^^^^^^^
This is going to depend on what area you are interested in measuring, but the theory that the current should pass through the object of interest so the send electrodes(A+,A- should be on one side, and the sense electrode V+,V- on the other). Try putting the send electrodes at a greater distance appart than the sense one which are ideally located near the part you are interested in measuring. 

.. image:: ./images/bioimpedance_spectroscopy_mode.jpg
  :width: 500
  :alt: Fruit spectrums


Step 3: Gather Data and Experiment!
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Charge the battery, plug the board in with its USB cable and turn it on. Start the dashboard (see the
installation section), and connect to the board on the **Control** tab.

Now open the **Spectroscopy** tab: it puts the board in spectroscopy mode by itself, and you should see your data.

.. image:: ./images/bioimpedance_spectroscopy_software.png
  :width: 600
  :alt: Impedance Spectroscopy

The tab draws each sweep once it is complete, about once a second. You can record the sweeps by pressing the **Record** button (see Tutorial 5).

.. image:: ./images/bioimpedance_spectroscopy_apples_vs_oranges.png
  :width: 500
  :alt: Impedance Spectroscopy 

The example above is using fruit. You can see each fruit has a slightly different dielectric spectrum, but you could just as easily replace fruit with your arm or other part of your body. Below shows a simple classification algorithm being run based on obtain spectrums and doing EIT at the same time. It's interesting as you can see where particular materials are located in the water bath. 

.. image:: ./images/multifrequency_material_separation.png
  :width: 500
  :alt: Impedance Spectroscopy 

Congratulations! You can now do this on any conductive material you want to see the spectrum of. 



