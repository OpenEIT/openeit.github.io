Tutorial 5 - Collecting Raw Data
==================================

Introduction:
^^^^^^^^^^^^^^

The dashboard shows images, time series and spectra as they arrive, but you may want the data itself: to
analyse it in Python, MATLAB or Octave, to try other reconstruction algorithms, or to check your electrodes and
cables. There are three ways to get it: record what the board sends, capture single measurements in full detail
on the Raw tab, or read the board's serial port from your own program.

Step 1: Record from the Dashboard (pyEIT and EIDORS formats)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Recordings are saved in two formats: a text file for Python and pyEIT, and an EIDORS file for MATLAB or Octave.

Open the tab you want to record (Imaging, Time Series or Spectroscopy), press **Record** in the top bar, and
later **Stop Recording**. While recording, the board stays in its mode and the other tabs are greyed out.

The recording is saved in the ``data`` folder of the OpenEIT dashboard:

- ``recording_<date>_<time>.txt``: every line the board sent.
- ``recording_<date>_<time>_eidors.mat``, for imaging recordings: the frames, ready for
  `EIDORS <https://eidors3d.sourceforge.net/>`_ in MATLAB or Octave. It holds the frames (``data``, one column
  per frame), their times (``t``), the EIDORS stimulation patterns (``stimulation``), the number of electrodes
  (``n_elec``) and which Spectra electrode each EIDORS electrode is (``mux_channel``).

The imaging values have no sign, so use difference imaging: compare later frames against a reference frame.
For example, with EIDORS started::

    d = load('data/recording_20261206_095539_eidors.mat');
    imdl = mk_common_model('c2c2', double(d.n_elec));
    imdl.fwd_model.stimulation = d.stimulation;
    if isfield(imdl.fwd_model, 'meas_select')
        imdl.fwd_model = rmfield(imdl.fwd_model, 'meas_select');
    end
    vh = mean(d.data(:, 1:5), 2);                 % reference
    img = inv_solve(imdl, vh, d.data(:, end));    % last frame against it
    show_fem(img);

The dashboard's `README <https://github.com/OpenEIT/OpenEIT#recordings-and-eidors-files>`__ lists everything in
the file.

**In Python with pyEIT:** ``offline.py`` in the dashboard folder reads a recording's text file and reconstructs
it with pyEIT, the same toolbox (and the same ``jac``, ``greit`` and ``bp`` algorithms) the dashboard uses. Set
the file name and the number of electrodes at its top, and pick the reference frame and the frame to compare.

Step 2: Look at One Measurement on the Raw Tab
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The **Raw** tab shows one measurement in full: the raw samples the board's converter took of the drive current
and of the voltage, their spectrum, and a table with the amplitude, phase, DC offset, noise, the drive current
in microamperes, and the value imaging would report. Use it to check electrodes, cables and signal levels. It
needs the current firmware (see Tutorial 4).

1. Choose the two drive electrodes and the two voltage electrodes (1 to 32), or pick a **Preset**.
2. Choose what to capture: one imaging measurement (current, then voltage, as imaging takes it), or a longer
   recording of the voltage or the current (up to 2048 samples) for a closer look at noise.
3. Press **Capture**.
4. Press **Save CSV** to keep the samples: the file goes in the ``data`` folder.

.. image:: ./images/dashboard_raw.png
  :width: 600
  :alt: The Raw tab

When you open another tab, the board goes back to imaging.

Step 3: Read the Board from Your Own Program
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Close the dashboard first: only one program can use the port at a time. Open the board's USB serial port at
**115200 baud** (from Python with pyserial, or with a terminal such as CoolTerm or PuTTY). Send a mode letter
and a newline to choose what it measures: ``a`` time series, ``b`` spectroscopy, ``c``, ``d`` or ``e`` imaging
with 8, 16 or 32 electrodes. The board then sends one line per result:

=================================== ==========================================================
Line                                What it is
=================================== ==========================================================
``magnitudes: 382.3,223.3,...``      One imaging frame
``397.6875``                         One time series value (100 a second)
``magnitudes:200; 84.0625``          One spectroscopy frequency (Hz) and its value
``#OpenEIT fw=... mode=d n=192``     Status: firmware version, mode, values per line
=================================== ==========================================================

Lines that start with ``#`` are status and settings lines; skip them when reading data. The Firmware
repository's `README <https://github.com/OpenEIT/Firmware#using-the-firmware>`__ describes every command and line.

Congratulations! You now have your measurements to analyse any way you like.
