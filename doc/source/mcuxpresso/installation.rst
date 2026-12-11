Installing MCUXpresso for VS Code
=================================

This page describes how to install VS Code, the MCUXpresso for VS Code
extension and the tools it needs.

Prerequisites
-------------

Complete the workshop setup for your operating system **first**:

- :ref:`Linux setup guide <linux-setup>` or :ref:`Windows setup guide <windows-setup>`
- :doc:`Installing LinkServer <../infrastructure/installing_linkserver>`

Check that ``west build`` works for ``hello_world`` as described at the end of
the setup guide. The extension uses the same workspace, so it must build on
the command line before you continue.

Installing VS Code
------------------

.. tabs::

   .. group-tab:: Linux

      Install VS Code with snap:

      .. code-block:: bash

         sudo snap install code --classic

      Or download the ``.deb`` package from
      `code.visualstudio.com <https://code.visualstudio.com/download>`__ and
      install it with ``sudo apt install ./<file>.deb``.

   .. group-tab:: Windows

      Install VS Code with winget:

      .. code-block:: powershell

         winget install --id Microsoft.VisualStudioCode

      Close and open PowerShell again, so that the ``code`` command is found.

To check the installation, run:

.. code-block:: bash

   code --version

Installing the extension
------------------------

1. Open VS Code.
2. Open the **Extensions** view (**Ctrl+Shift+X**).
3. Search for **MCUXpresso for VS Code** (publisher: **NXP Semiconductors**)
   and click **Install**.

You can also install it from a terminal:

.. code-block:: bash

   code --install-extension NXPSemiconductors.mcuxpresso

After the installation, a new **MCUXpresso for VS Code** icon appears in the
activity bar on the left. Click it to open the extension. **Alt+X** brings you
back to this view from anywhere in VS Code.

.. TODO: add screenshot _static/images/mcux_activity_bar.webp

.. admonition:: MCUXpresso for VS Code reference
   :class: seealso

   - :mcux:`Explore the extension <Explore-Extension>`

Installing the dependencies with the MCUXpresso Installer
---------------------------------------------------------

The extension uses the **MCUXpresso Installer** to install and check its
dependencies.

1. In the MCUXpresso view, expand the **Quickstart Panel**.
2. Click **Open MCUXpresso Installer**. If the installer is not on your PC
   yet, the extension downloads and starts it.
3. Select the options for **Zephyr** development and for **LinkServer**,
   then click **Install**. The installer always adds the core tools that every
   workflow needs (CMake, Ninja and Git).

.. TODO: check the exact option names against the current installer and
   name them here.

.. TODO: add screenshot _static/images/mcux_installer.webp

.. note::

   The setup script already installed the Zephyr SDK and the Python
   packages in your ``zephyr-workdir``. The installer may install another
   copy for its own environment. That is fine: when you import the
   workspace (next page), you choose which Zephyr SDK the project uses.

.. tabs::

   .. group-tab:: Linux

      On Ubuntu the installer needs administrator rights to set up USB
      permissions for the debug probe. Enter your password when asked.

   .. group-tab:: Windows

      Enable **long path support** in Windows if the installer or a build
      reports a path that is too long. See
      :mcux:`Windows Long Path Support <Windows-Long-Path-Support>`.

To check that everything is installed, open the Command Palette
(**Ctrl+Shift+P**), type ``missing dependencies`` and run **Check for missing
dependencies**. The extension also checks this automatically once a week.

.. admonition:: MCUXpresso for VS Code reference
   :class: seealso

   - :mcux:`MCUXpresso Installer overview <MCUXpresso-Installer>`
   - :mcux:`Installer integration in VS Code <MCUXpresso-Installer-Integration>`
   - :mcux:`Installer troubleshooting <MCUXpresso-Installer-Troubleshooting>`

Next step
---------

Continue with :doc:`import_workspace`.
