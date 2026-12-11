Troubleshooting MCUXpresso for VS Code
======================================

First check that the command line still works: build and flash ``hello_world``
as described in :doc:`../flashing_the_board`. If that fails too, the problem is
in the workshop setup, not in the extension. See the setup guide of your
operating system.

The extension reports missing dependencies
------------------------------------------

Run **Check for missing dependencies** from the Command Palette
(**Ctrl+Shift+P**) and install what it lists. If the installation fails, see
:mcux:`MCUXpresso Installer troubleshooting <MCUXpresso-Installer-Troubleshooting>`.
Behind a company proxy, also see
:mcux:`Network troubleshooting <Network-Troubleshooting>`.

The workspace is not shown as a Zephyr repository
-------------------------------------------------

Make sure you imported the **work directory** (``zephyr-workdir``) and not
``zs-main`` or ``zs-zephyr``. Remove the wrong entry from **Imported
Repositories** (this does not delete files) and import it again, see
:doc:`import_workspace`.

The board does not appear in the list of probes
-----------------------------------------------

- Check that the cable is in the **MCU-Link** port (J21).
- Check that LinkServer is installed: see
  :doc:`../infrastructure/installing_linkserver`, or install it with the
  MCUXpresso Installer.
- Close minicom or PuTTY only if the probe is still not found. Normally the
  serial console and the debugger work at the same time.
- Open the **Debug Probes** view and click refresh.

The build fails in the extension but works with west
----------------------------------------------------

Check which Zephyr SDK the project uses. Open the project settings in the
**Projects** view and select the Zephyr SDK installed by the setup script.

On Windows, a build error about a path that is too long can be fixed with
:mcux:`Windows Long Path Support <Windows-Long-Path-Support>`.

More help
---------

- :mcux:`General troubleshooting <General-Troubleshooting>`
- `MCUXpresso for VS Code community <https://community.nxp.com/t5/MCUXpresso-for-VSCode/bd-p/mcuxpresso-vscode>`__
- The troubleshooting section at the end of each exercise page.
