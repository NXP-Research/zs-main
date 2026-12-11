Exercise 4 (Threads) with MCUXpresso for VS Code
================================================

This page walks you through :doc:`Exercise 4: Threads <../exercises/04_threads>`
with the MCUXpresso for VS Code extension. You import the application, set the
board, build it, watch the serial console and then **see the threads live**
in the debugger with RTOS awareness.

The exercise page explains the code. This page only explains the tools. Write
the code (steps 1 to 5 of the exercise) first, or use the ``solution`` folder.

.. contents:: On this page
   :local:
   :depth: 1

Prerequisites
-------------

- :doc:`installation` and :doc:`import_workspace` are done.
- You did :doc:`build_flash_debug` once with ``hello_world``.
- The FRDM-MCXA156 is connected with a USB-C cable to the **MCU-Link** port.

Step 1: Import the project
--------------------------

The workshop samples are not board example templates, so you import the
application **folder**.

1. In the **Projects** view, click **Import Project** in the toolbar.

   .. image:: ../_static/images/mcux/nxp-import-project.png
      :align: center
      :alt: Import Project button in the Projects view toolbar.

2. In the wizard, choose **Folder**.

   .. image:: ../_static/images/mcux/nxp-import-project-wizard.png
      :align: center
      :alt: Import Project wizard with the Folder, Archive and Executable options.

3. Select the application folder:

   .. list-table::
      :widths: 35 65

      * - Your work
        - ``zs-zephyr/samples/workshop/threads``
      * - Solution
        - ``zs-zephyr/samples/workshop/threads/solution``


The project appears in the **Projects** view.

Step 2: Enable RTOS awareness in prj.conf
-----------------------------------------

The debugger reads the thread list from the kernel memory. Zephyr only keeps
the information it needs when you enable it. Open ``prj.conf`` of the project
and add these lines below ``CONFIG_GPIO=y``:

.. code-block:: none

   # RTOS awareness for the debugger
   CONFIG_THREAD_MONITOR=y
   CONFIG_THREAD_NAME=y
   CONFIG_THREAD_STACK_INFO=y
   CONFIG_DEBUG_THREAD_INFO=y

   # Optional: fills stacks with a known pattern to measure usage
   CONFIG_INIT_STACKS=y

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Option
     - Why
   * - ``CONFIG_THREAD_MONITOR``
     - Keeps a list of all threads. Without it, the view finds no threads.
   * - ``CONFIG_THREAD_NAME``
     - Fills the **Name** column (``worker_tid``, ``heartbeat_tid``, ...).
   * - ``CONFIG_THREAD_STACK_INFO``
     - Fills the **Stack Usage** column.
   * - ``CONFIG_DEBUG_THREAD_INFO``
     - Exports kernel offsets for the debugger (thread-aware call stack).

Save with **Ctrl+S**.

Step 3: Pristine build
----------------------

After a change in ``prj.conf``, always do a **pristine** build. It deletes the
build folder and reconfigures the project, so the new Kconfig options are
picked up. It is the same as ``west build -p``.

Right-click the project in the **Projects** view and choose **Pristine Build**.

.. image:: ../_static/images/mcux/training-zephyr-4-4-31.png
   :align: center
   :alt: Pristine Build entry in the context menu of a project.

Check the result: open ``build/zephyr/.config`` in the project folder and
search for ``CONFIG_THREAD_MONITOR=y``.

Step 4: Open the Serial Monitor
-------------------------------

The board prints on the MCU-Link virtual COM port. The extension installs the
**Serial Monitor** from Microsoft, so you do not need PuTTY or minicom.

1. In the bottom panel, click the **Serial Monitor** tab. If you do not see
   it, right-click the panel tab bar and enable **Serial Monitor**.
2. Select the port **MCU-Link VCom Port (COMx)**. The number depends on your
   PC.
3. Set the baud rate to **115200**, keep the other defaults.
4. Click **Start Monitoring**.

.. image:: ../_static/images/mcux/Training-zephyr-mcxn947-start-serial-monitor.png
   :align: center
   :alt: Serial Monitor with the port, baud rate and Start Monitoring button.

Keep it open during the whole debug session. Start it **before** you start
debugging to see the boot banner.

.. admonition:: MCUXpresso for VS Code reference
   :class: seealso

   - :mcux:`Serial Monitor <Debug-Common-Operations>`

Step 5: Debug and set breakpoints
---------------------------------

1. In the **Projects** view, click the **Debug** button of the project. The
   first time, choose the **MCU-Link** probe.

2. The extension flashes the application and stops at ``main()``. At this
   point only ``main`` is running: ``worker`` and ``heartbeat`` are ready, but
   ``main`` has the higher priority (0).
3. Open ``src/main.c`` and click left of the line number to set two
   breakpoints:

   - in ``worker_thread()``, on ``press_count++;``. This line runs only for
     real, debounced presses, not for releases or bounces.
   - in ``heartbeat_thread()``, on ``gpio_pin_toggle_dt(&heartbeat_led);``

   .. image:: ../_static/images/mcux/nxp-setting-breakpoint.png
      :align: center
      :alt: Setting a breakpoint by clicking left of a line number.

4. Press **F5** (Continue). The debugger stops in ``heartbeat`` first.
5. Press **F5** again, then press **SW2** on the board. The debugger stops in
   ``worker``. Look at ``evt`` in the **Variables** view: the timestamp and
   ``pressed`` came from the ISR through the message queue.

.. image:: ../_static/images/mcux/training-zephyr-continue-debugger.png
   :align: center
   :alt: Debug toolbar with the Continue button.

.. admonition:: MCUXpresso for VS Code reference
   :class: seealso

   - :mcux:`Debug <Debug>`
   - :mcux:`Debug views <Debug-Views>`

Step 6: Check the threads with RTOS awareness
---------------------------------------------

RTOS Details view
~~~~~~~~~~~~~~~~~

The **RTOS Details** tab appears in the bottom panel while a debug session is
running. It refreshes every time the target stops.

1. Remove or disable the breakpoints, press **F5**, wait a few seconds and
   press **F6** (Pause).
2. Open the **RTOS Details** tab.

.. image:: ../_static/images/mcux/nxp-rtos-details-zephyr.png
   :align: center
   :alt: RTOS Details view listing Zephyr threads with name, handle, priority, state and stack usage.

You should see:

.. list-table::
   :header-rows: 1
   :widths: 20 12 20 48

   * - Name
     - Priority
     - State
     - Why
   * - ``worker_tid``
     - 5
     - Pending
     - Blocked in ``k_msgq_get()``, waiting for an event from the ISR.
   * - ``heartbeat_tid``
     - 7
     - Sleeping
     - In ``k_msleep(1000)``, waiting for time to pass.
   * - ``idle``
     - 15
     - Running
     - No other thread is ready.

If a column shows a warning icon, hover over it: it names the Kconfig option
that is missing. Add it to ``prj.conf`` (step 2) and do a pristine build
(step 3).

Thread-aware Call Stack
~~~~~~~~~~~~~~~~~~~~~~~

The **Call Stack** view in **Run and Debug** shows one entry per thread.
Click a thread to see where it is waiting:

- ``worker``: ``k_msgq_get()`` -> ``z_pend_curr()`` -> ...
- ``heartbeat``: ``k_msleep()`` -> ``z_tick_sleep()`` -> ...
- ``idle``: ``arch_cpu_idle()`` in ``cpu_idle.c`` (``WFI``, the CPU sleeps).

.. image:: ../_static/images/mcux/nxp-rtos-thread-awareness.png
   :align: center
   :alt: Call Stack view with one entry per RTOS thread.

Watch a thread change state
~~~~~~~~~~~~~~~~~~~~~~~~~~~

The goal: see ``worker`` go from Pending to Running when the ISR sends an
event, and back to Pending when it has handled it.

1. Remove or disable all breakpoints, press **F5**, then **F6** (Pause).
   In the **RTOS Details** view, ``worker_tid`` is **Pending**: it is blocked
   in ``k_msgq_get()`` and uses no CPU time.
2. Set a breakpoint on ``press_count++;`` in ``worker_thread()``. Press
   **F5**, then press **SW2**. The debugger stops there: ``worker_tid`` is
   **Running**, and ``evt.pressed`` is ``true`` in the **Variables** view.
   The ISR put the event in the queue, and the scheduler made ``worker``
   ready and ran it.
3. Disable the breakpoint, press **F5**, wait a second, then press **F6**.
   ``worker_tid`` is **Pending** again, and ``idle`` is **Running**.
4. Optional: add ``press_count`` to the **Watch** view. It goes up by one
   for each press.

.. admonition:: MCUXpresso for VS Code reference
   :class: seealso

   - :mcux:`RTOS Details <RTOS-Details>`
   - :mcux:`Debug views <Debug-Views>`

What you learn from the RTOS Details view
-----------------------------------------

#. **main is not in the list.** ``main()`` is just a thread with priority 0.
   It configured the hardware and returned, so its thread ended.
#. **The highest-priority ready thread runs.** ``worker`` (5) and
   ``heartbeat`` (7) have a higher priority than ``idle`` (15), but they are
   not ready. So ``idle`` runs.
#. **Waiting costs no CPU time.** *Pending* waits for an event (the message
   queue), *Sleeping* waits for time. A busy loop would show *Running* all
   the time.
#. **idle means the CPU sleeps.** The idle thread executes ``WFI`` and wakes
   up on the next interrupt (SysTick or the button). A good RTOS design keeps
   ``idle`` running most of the time: this is the base of low power.
#. **Each thread has its own stack.** Compare the used bytes with the 1 KB of
   ``STACK_SIZE``. Too big wastes RAM, too small crashes. Try a smaller
   ``STACK_SIZE`` and check the view again.
#. **Threads are static objects.** The handles are RAM addresses of
   ``struct k_thread`` objects created at build time by
   ``K_THREAD_DEFINE``. No ``malloc``, no runtime failure.
#. **The ISR is not a thread.** ``button_pressed()`` never appears in the
   list. It cannot block, so it uses ``K_NO_WAIT`` and only hands the event
   to ``worker``.

Troubleshooting
---------------

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Problem
     - Solution
   * - RTOS Details is empty or shows one thread
     - ``CONFIG_THREAD_MONITOR`` is missing, or you did not do a pristine
       build. You may also be stopped at ``main()`` before the threads ran:
       press **F5**, then **F6**.
   * - Columns show a warning icon
     - Hover over the icon, add the named option to ``prj.conf``, pristine
       build.
   * - No COM port in the Serial Monitor
     - Check the cable is on the MCU-Link port. Install LinkServer (it
       contains the VCOM driver).
   * - Port busy
     - Close other terminals (PuTTY, minicom) that use the port.
   * - Garbage characters
     - Set the baud rate to 115200.
   * - Nothing prints while debugging
     - The CPU is halted at a breakpoint. Press **F5**.

See also :doc:`troubleshooting`.
