FAQ
========


Question 1:
^^^^^^^^^^^^^^
**How do I insert and remove the flex PCB cable?** 


.. raw:: html

    <iframe width="560" height="315" src="https://www.youtube.com/embed/Xu2VkoUc4vU" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

Question 2: 
^^^^^^^^^^^^^^    
**I wish to run it with a battery - how do I do that?**

The following battery will fit perfectly within the case, and should be connected to the white connecter. `Link to battery here <https://www.mouser.com/ProductDetail/SparkFun/PRT-13854?qs=%2Fha2pyFaduhhffVdrtA13QFmgMgxqz4D6Ok5h%2FDT9uAKN5KRgjnjIA%3D%3D>`_ 

Question 3: 
^^^^^^^^^^^^^^  

**I appreciate the IEC60601-1 compliance for biomedical applications, as it ensures safe use and small currents. However, I have a non-biological application where I'd like to remove the DC filters, how can I do it?**

The IEC filters can be bypassed by adding jumpers. Below I show three pictures, one of example 2.54mm suitable jumpers from Digikey, a second picture of the board without jumpers, and a third picture of the board with jumpers correctly in place. Now, Spectra is operating without the IEC compliant filters enabling you to change the current, and also get the most accurate phase measurement(the capacitor in the IEC filter slightly alters the phase). Do remember that you accept all risk for using your Spectra. 

.. image:: ./images/IEC_jumper.jpg
  :width: 150
  :alt: Example jumpers

.. image:: ./images/IEC_compliant_jumper_PCB.jpg
  :width: 150
  :alt: Spectra is in IEC compliant mode. 

.. image:: ./images/IEC_jumper_PCB.jpg
  :width: 150
  :alt: Dashboard Screenshot

 

Question 4: 
^^^^^^^^^^^^^^  
**Where is the code kept and how can I contribute to it?**

Below is a link to the repositories. If you'd like to collaborate on this project, have a look at the issues existing in each of the repositories and create a pull request to solve one, or create an issue of your own. 

`Code <https://github.com/openeit>`_ 


Question 5: 
^^^^^^^^^^^^^^  
**Where can I get a J-Link to install the current firmware?**

A board with the original firmware needs a SEGGER J-Link once, to install the current firmware and the USB bootloader (see Tutorial 4); after that, firmware updates go over the USB cable. The J-Link has to support SWD. For non-profit educational, hobby and personal use, the low-cost `J-Link EDU Mini <https://www.segger.com/products/debug-probes/j-link/models/j-link-edu-mini/>`_ does SWD and is sold to students, hobbyists and private users through `SEGGER's web shop <https://shop-us.segger.com/product-category/debug-probes/>`_. Its licence does not allow commercial use: for that, use one of SEGGER's commercial J-Link models. Check that the J-Link's cable fits the board's programming header, or get an adapter for it.
