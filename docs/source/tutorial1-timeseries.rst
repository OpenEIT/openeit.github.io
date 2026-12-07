Tutorial 1 - Time Series
==========================

Introduction: 
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Time series measurements can be used to measure a change at a single frequency at a faster time resolution. This can let you see things like the volume of air you intake into your lungs, the amount of blood pumping through your heart valves(impedance cardiography) and other physical changes such as stomach or bladder fullness and more! Think of any change in your body you'd like to monitor, or even in a cellular assay and give it a go! 

Here is me breathing. You can see the volume of air I take into my lungs! 

.. raw:: html

    <iframe width="560" height="315" src="https://www.youtube.com/embed/wD7cW758K70" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>


Step 1: Device Set Up
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For time series measurement we skip the multiplexer section of the board and just run from the headers. Below is a diagram showing where to plug you 0.1" cable into. 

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

Step 2: Body Attachment
^^^^^^^^^^^^^^^^^^^^^^^^^^
This is going to depend on what area you are interested in measuring, but the theory is the same as it is for impedance cardiography(mechanical heart valve measurement). The current should pass through the object of interest so the send electrodes(A+,A- should be on one side, and the sense electrode V+,V- on the other)

.. image:: ./images/application_sensor_icg.png
  :width: 500
  :alt: Application for impedance cardiography


Step 3: Gather Data and Experiment!
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Charge the battery, plug the board in with its USB cable and turn it on. Start the dashboard (see the
installation section), and connect to the board on the **Control** tab.

Now open the **Time Series** tab: it puts the board in time series mode by itself, and you should see your data.

.. image:: ./images/timeseriesexample.png
  :width: 600
  :alt: Time series data of lungs and heart.

You will see the raw signal, a filtered signal (a 3 Hz low pass) and the power spectrum of your data. The titles
give the sample rate, Fs: with the current firmware the board sends 100 impedance values a second, so the
spectrum reaches 50 Hz, enough to follow the shape of a heartbeat. The graph shows the last 20 seconds. Advanced
users can change the rate from the Control tab's command box with ``m t=<values a second>`` (1 to 500); with
the original firmware it is about 25 a second. If you are having any troubles getting a good signal try
experimenting with electrode position.

A little note on what you are seeing. It's quite different though correlated with the ECG signal. ICG is actually measuring the mechanical movement of blood through your heart valves(indeed it can do this on any other part of the body).

.. image:: ./images/impedance_cardiography.png
  :width: 400
  :alt: Impedance Cardiography Waveform

Congratulations! You can now do this to any part of the body you are interested in measuring a change in. 



