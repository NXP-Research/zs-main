Build, flash and debug with MCUXpresso for VS Code
==================================================

This page is the extension version of
:doc:`Flashing your Zephyr application <../flashing_the_board>`. You build
``hello_world`` for the FRDM-MCXA156, flash it, see its output and start your
first debug session.

Prerequisites
-------------

- :doc:`installation`
- :doc:`import_workspace`
- The board is connected with a USB-C cable to the **MCU-Link** port (J21).

Import hello_world as a project
-------------------------------

1. In the MCUXpresso view, open the **Quickstart Panel** and click
   **Import Example from Repository**.
2. Fill in the fields:

   .. list-table::
      :widths: 35 65

      * - Repository
        - your imported ``zephyr-workdir``
      * - Board
        - ``frdm_mcxa156/mcxa156``
      * - Template
        - ``hello_world``
      * - Application type
        - **Repository application** (see :doc:`import_workspace`)
      * - Zephyr SDK
        - the SDK installed by the setup script, or the one from the
          MCUXpresso Installer

3. Click **Import**. The project appears in the **Projects** view.

.. TODO: add screenshot _static/images/mcux_import_example.webp

Build
-----

In the **Projects** view, click the **Build** button of the project. The
build output and the memory usage report appear in the terminal panel, exactly
as with ``west build``.

.. note::

   The extension keeps the build directory inside the project, not in
   ``zephyr-workdir/build``. When an exercise page tells you to open
   ``build/zephyr/.config``, look for the same file in the build folder that
   the extension shows in the build output.

.. TODO: confirm the build directory location for repository applications.

Open the serial console
-----------------------

The board prints its messages on the MCU-Link virtual COM port. The extension
installs the **Serial Monitor** from Microsoft, so you can see them directly
in VS Code:

1. In the bottom panel, click the **Serial Monitor** tab. If you do not see
   it, right-click the panel tab bar and enable **Serial Monitor**.
2. Select the port **MCU-Link VCom Port (COMx)**. The number depends on your
   PC.
3. Set the baud rate to **115200**, keep the other defaults.
4. Click **Start Monitoring**.

.. image:: ../_static/images/mcux/Training-zephyr-mcxn947-start-serial-monitor.png
   :align: center
   :alt: Serial Monitor with the port, baud rate and Start Monitoring button.

Keep it open, and start it **before** you start debugging, so you also see
the boot banner. When you are done, click **Stop Monitoring**.

.. admonition:: MCUXpresso for VS Code reference
   :class: seealso

   - :mcux:`Serial Monitor <Debug-Common-Operations>`

Debug
-----

Debugging is the main thing the extension adds to the workshop.

1. In the **Projects** view, click the **Debug** button of the project.
2. Choose the **MCU-Link** probe in the list of detected probes. The extension
   remembers this choice for the next sessions.
3. The extension flashes the application and stops at ``main()``. You do
   not need a separate flash step: **Debug** always flashes the latest build.
   The Serial Monitor shows:

   .. code-block:: none

      *** Booting Zephyr OS build v4.4.2 ***

Now try:

- **F10** steps over the next line. Step over the ``printf()`` call and watch
  the text appear in the serial console.
- Click left of a line number to set a **breakpoint**. **F5** runs until the
  next breakpoint.
- The **Variables** view shows local, global and static variables, and the
  CPU registers.
- **Shift+F5** ends the debug session.

.. TODO: add screenshot _static/images/mcux_debug_main.webp

.. admonition:: MCUXpresso for VS Code reference
   :class: seealso

   - :mcux:`Debug <Debug>`
   - :mcux:`Common debug operations <Debug-Common-Operations>`
   - :mcux:`Debug views <Debug-Views>`
