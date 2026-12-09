Tutorial 4 - Updating the Firmware
====================================

Introduction:
^^^^^^^^^^^^^^

The firmware is the program that runs on Spectra. New versions make measurements faster and quieter and add
features to the dashboard, such as the Raw tab and the time series sample rate. Once your board has the current
firmware and its USB bootloader, you can update it from the dashboard over the same USB cable you use for data.

The firmware and its full instructions are here: `<https://github.com/OpenEIT/Firmware>`_

Step 1: Check Which Firmware Your Board Has
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Connect to your board on the **Control** tab. The line under the buttons shows the firmware version, for example
``firmware 2.15.0``.

If instead a red box says **This board has the original firmware**, your board still runs the firmware it
shipped with. It works with the dashboard (Imaging, Time Series and Spectroscopy), but slowly, and the Raw tab,
the measurement settings and Firmware update need the current firmware. Go to Step 2 once; after that, every
update is Step 3.

.. image:: ./images/dashboard_control.png
  :width: 600
  :alt: The Control tab

Step 2: One-Time Install with a J-Link
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

A board with the original firmware has no USB bootloader, so the first install needs a SEGGER J-Link
programmer that supports SWD, connected to the board's programming header. It writes the current firmware
and the bootloader in one go.

**Where to buy one:** for non-profit educational, hobby and personal use, the low-cost
`J-Link EDU Mini <https://www.segger.com/products/debug-probes/j-link/models/j-link-edu-mini/>`_ does SWD.
Buy it from `SEGGER's web shop <https://shop-us.segger.com/product-category/debug-probes/>`_. Its licence does
not allow commercial use; for that, use one of SEGGER's commercial J-Link models. Check that its cable fits the
board's programming header, or get an adapter. The FAQ (question 5) has the same details.

1. Download ``spectra-full-<version>-jlink.hex`` (the bootloader and the firmware together) from the
   `latest firmware release <https://github.com/OpenEIT/Firmware/releases/latest>`_, and install
   `J-Link Software <https://www.segger.com/downloads/jlink/>`_ from SEGGER.
2. Connect the J-Link to the board. Power the board from its battery and **unplug the USB cable**: the J-Link
   and the USB serial port can't be used at the same time.
3. In the folder with the downloaded file, open J-Link Commander and load it (use the file's full name)::

    JLink.exe -device ADuCM350 -if SWD -speed 4000 -autoconnect 1
    r
    h
    loadfile spectra-full-2.15.0-jlink.hex
    r
    g
    qc

   If you'd rather build it yourself, install the build tools
   (`gcc/README.md <https://github.com/OpenEIT/Firmware/blob/main/gcc/README.md>`_) and run ``make flash-full`` in the
   Firmware repository's ``bootloader`` folder, as described in
   `bootloader/README.md <https://github.com/OpenEIT/Firmware/blob/main/bootloader/README.md#one-time-install-j-link>`_.
4. Unplug the J-Link, plug in the USB cable, and connect on the Control tab. The line under the buttons now
   shows the firmware version, and the red box is gone.

Step 3: Update over USB
^^^^^^^^^^^^^^^^^^^^^^^^^

From now on you don't need the J-Link.

1. Download ``openeit-<version>-usb-update.hex`` from the
   `latest firmware release <https://github.com/OpenEIT/Firmware/releases/latest>`_. (To build it yourself instead, run ``make BOOTLOADER=1`` in the
   Firmware repository's ``gcc`` folder, which makes ``gcc/build_app/openeit.hex``.)
2. On the dashboard's **Control** tab, in the **Firmware update** section, drop that file in the box (or choose
   it). The dashboard checks the file and refuses one that isn't made for the bootloader.
3. Press **Update firmware**. The dashboard disconnects, updates the board (erase, write, CRC check), then
   reconnects and puts the board back in the mode it was in.

If an update is interrupted (a cable pulled out, the window closed), the board waits in its bootloader. Press
**Update firmware** again to finish.

You can also update from a terminal, with the dashboard closed: ``make BOOTLOADER=1 upload`` in the ``gcc``
folder finds the board's port and sends the firmware.

Congratulations! Your board now has the current firmware, and future updates take a few seconds over USB.
