Exercise companion for MCUXpresso for VS Code
=============================================

Keep this page open next to :doc:`Exercise 4 <../exercises/04_threads>`. The
exercise page describes the command-line way. This page tells you what to do
instead when you use the extension, and which extension features help with
the exercise.

.. contents:: On this page
   :local:
   :depth: 1

Before you start
----------------

This replaces steps 2, 3 and 4 of *Before you start* on the exercise page.
Step 1 (connect the board) stays the same. For the serial console, use the
**Serial Monitor** view as described in :doc:`build_flash_debug`.

1. Open your work directory in VS Code:

   .. tabs::

      .. group-tab:: Linux

         .. code-block:: bash

            code ~/zephyr-workdir

      .. group-tab:: Windows

         .. code-block:: powershell

            code ~\Desktop\zephyr-workdir

2. Import the application of the exercise as a project, as described in
   :doc:`build_flash_debug`. Use the **folder** from the table at the top of
   the exercise page and choose **Repository application**.
3. If you need a terminal (for example for ``git`` commands in *Start over*),
   open an **MCUXpresso Terminal**: **Terminal > New Terminal**, then choose
   the Zephyr repository. It activates the Python virtual environment and opens
   in the repository folder.

.. TODO: confirm how to import a sample folder that is not listed as a board
   example template (zs-zephyr/samples/workshop/*), for example with
   "Import Project" on the folder.

How the exercise commands map to the extension
----------------------------------------------

.. list-table::
   :header-rows: 1
   :widths: 45 55

   * - Exercise page says
     - With the extension

   * - ``west build -p -b frdm_mcxa156/mcxa156 <folder>``
     - Import ``<folder>`` as a project once, then **Build**. For a pristine
       build, use the **Pristine Build** / clean action of the project.

   * - ``west build``
     - **Build**

   * - ``west flash``
     - **Debug** (it flashes too)

   * - ``west build -t menuconfig``
     - Still use the MCUXpresso Terminal and the command.

   * - ``code build/zephyr/.config``
     - Open ``.config`` in the project build folder.

   * - Build the ``solution/``
     - Import the ``solution`` folder as a second project and build it.

.. TODO: verify the name of the pristine/clean build action.

Exercise 4: Threads
-------------------

:doc:`Exercise page <../exercises/04_threads>`

Step-by-step walkthrough: :doc:`exercise_04_threads`

- Start a debug session after *Step 5* and pause the program (**F6**). The
  **RTOS Details** view lists all Zephyr threads with their state, priority
  and stack usage. Compare the priorities with what you defined.
- If columns show a warning icon, hover over it: it names the Kconfig option
  that the view needs, for example thread names or stack information. Add it
  to ``prj.conf`` and rebuild.
- **Try it:** set a breakpoint in the worker thread after ``k_msgq_get()``.
  Press SW2 and look at the received message in the **Variables** view.

.. admonition:: MCUXpresso for VS Code reference
   :class: seealso

   - :mcux:`RTOS Details <RTOS-Details>`
   - :mcux:`Heap and Stack <Heap-and-Stack>`
