.. _mcuxpresso:

MCUXpresso for VS Code (optional)
=================================

`MCUXpresso for VS Code <https://www.nxp.com/design/microcontrollers-developer-resources/mcuxpresso-for-visual-studio-code:MCUXPRESSO-VSC>`__
is an NXP extension for Visual Studio Code. It turns VS Code into an embedded
development environment for NXP microcontrollers: you can import Zephyr
workspaces, build, flash and **debug** applications from the editor, without
typing ``west`` commands.

The extension does **not** replace the workshop setup. You still run the
setup script from the :doc:`infrastructure guide <../infrastructure/index>`,
and you still work in the same ``zephyr-workdir`` folder. The extension sits
on top of it, so every path and command on the exercise pages stays valid.
You can mix both ways at any time: for example, build with ``west build`` in a
terminal and debug with the extension.

.. note::

   Using the extension is optional. All exercises can be done with the
   command line only.

Command line or extension?
--------------------------

.. list-table::
   :header-rows: 1
   :widths: 25 35 40

   * - Task
     - Command line (exercise pages)
     - MCUXpresso for VS Code

   * - Install tools
     - ``setup.sh`` / ``setup.ps1``, LinkServer installer
     - MCUXpresso Installer, see :doc:`installation`

   * - Open the workspace
     - ``cd zephyr-workdir`` and activate the virtual environment
     - Import ``zephyr-workdir`` once, see :doc:`import_workspace`

   * - Build
     - ``west build -p -b frdm_mcxa156/mcxa156 <app>``
     - **Build** button of the project in the **Projects** view

   * - Flash
     - ``west flash``
     - **Debug** button (it flashes too)

   * - Serial console
     - minicom / PuTTY
     - **Serial Monitor** view

   * - Debug
     - not covered by the workshop
     - **Debug** button: breakpoints, variables, threads, peripherals

   * - Inspect Devicetree
     - open ``build/zephyr/zephyr.dts``
     - **Device Tree** view

Pages in this section
---------------------

Follow them in order:

1. :doc:`installation`: install VS Code, the extension and its dependencies.
2. :doc:`import_workspace`: make the extension see your ``zephyr-workdir``.
3. :doc:`build_flash_debug`: build, flash and debug ``hello_world``.
4. :doc:`exercise_companion`: tips for Exercise 4 when you use the
   extension.
5. :doc:`exercise_04_threads`: step-by-step walkthrough of Exercise 4, with
   the Serial Monitor and RTOS-aware debugging.
6. :doc:`troubleshooting`: if something does not work.

Official documentation
----------------------

The pages in this section only cover what the workshop needs. For everything
else, see the official documentation of the extension:

- :mcux:`MCUXpresso for VS Code documentation <index>`
- :mcux:`Explore the extension <Explore-Extension>`
- :mcux:`Working with Zephyr <Working-with-Zephyr>`

.. toctree::
   :hidden:

   installation
   import_workspace
   build_flash_debug
   exercise_companion
   exercise_04_threads
   troubleshooting
