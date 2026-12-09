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

1. Install the build tools, following the guide in the Firmware repository: `gcc/README.md <https://github.com/OpenEIT/Firmware/blob/main/gcc/README.md>`_.
2. Connect the J-Link to the board. Power the board from its battery and **unplug the USB cable**: the J-Link
   and the USB serial port can't be used at the same time.
3. Run the one-time install, as described in
   `bootloader/README.md <https://github.com/OpenEIT/Firmware/blob/main/bootloader/README.md#one-time-install-j-link>`_::

    cd bootloader
    make flash-full

   On Windows, add the J-Link path and Python name, for example
   ``make flash-full JLINK="/c/Program Files/SEGGER/JLink_V998/JLink.exe" PYTHON=python``.
4. Unplug the J-Link, plug in the USB cable, and connect on the Control tab. The line under the buttons now
   shows the firmware version, and the red box is gone.

Step 3: Update over USB
^^^^^^^^^^^^^^^^^^^^^^^^^

From now on you don't need the J-Link.

1. Build the firmware for the bootloader, in the Firmware repository's ``gcc`` folder::

    make BOOTLOADER=1

   This makes ``gcc/build_app/openeit.hex``.
2. On the dashboard's **Control** tab, in the **Firmware update** section, drop that file in the box (or choose
   it). The dashboard checks the file and refuses one built without ``BOOTLOADER=1``.
3. Press **Update firmware**. The dashboard disconnects, updates the board (erase, write, CRC check), then
   reconnects and puts the board back in the mode it was in.

If an update is interrupted (a cable pulled out, the window closed), the board waits in its bootloader. Press
**Update firmware** again to finish.

You can also update from a terminal, with the dashboard closed: ``make BOOTLOADER=1 upload`` in the ``gcc``
folder finds the board's port and sends the firmware.

Congratulations! Your board now has the current firmware, and future updates take a few seconds over USB.
