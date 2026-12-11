Infrastructure
==============

This page contains a list of guides that'll help you prepare your environment
for development. To get started, choose your operating system from the list
below [#]_ and follow the provided setup steps.

.. list-table::
   :header-rows: 1
   :widths: 30 30
   :align: center

   * - Operating system
     - Setup steps

   * - Linux
     - See :ref:`here <linux-setup>`

   * - Windows
     - See :ref:`here <windows-setup>`

.. tip::

   After the setup for your operating system, you can optionally install
   :doc:`MCUXpresso for VS Code <../mcuxpresso/installation>` to build, flash
   and debug from VS Code.


.. toctree::
   :hidden:

   installing_linkserver
   linux
   windows

.. [#] ARM-based macOS is not officially supported by this workshop's infrastructure.
       However, Zephyr should, theoretically, support it. Follow the steps from
       `here <https://docs.zephyrproject.org/latest/develop/getting_started/index.html>`__.
