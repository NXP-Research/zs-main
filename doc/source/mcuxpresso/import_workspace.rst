Importing the workshop workspace
================================

The setup script created a west workspace in your work directory:

- Linux: ``~/zephyr-workdir``
- Windows: ``~\Desktop\zephyr-workdir``

It contains ``zs-main`` (this repository, with the ``west.yml`` manifest),
``zs-zephyr`` (Zephyr itself) and the modules it needs. On this page you tell
the extension about this workspace. You do this **once**.

.. warning::

   Do not import the workshop as a new **remote** repository. That would clone
   a second copy of Zephyr in another folder, and the paths on the exercise
   pages would no longer match. Always use the **local** import below.

Import the local repository
---------------------------

1. Open the MCUXpresso view (**Alt+X**).
2. In **Imported Repositories**, click the **+** button in the toolbar
   (*Import Local/Remote Repository*). Before the first import, a big blue
   **Import Repository** button is shown instead.
3. Select the **LOCAL** tab.
4. As location, select your work directory (``zephyr-workdir``), **not** the
   ``zs-main`` or ``zs-zephyr`` folder inside it.
5. Click **Import**.

.. TODO: add screenshot _static/images/mcux_import_local.webp
.. TODO: verify that the extension detects zephyr-workdir as a Zephyr west
   workspace when the folder is selected, and describe what it shows.

The workspace now appears under **Imported Repositories** as a Zephyr
repository.

.. admonition:: MCUXpresso for VS Code reference
   :class: seealso

   - :mcux:`Import Repository <Import-Repository>`
   - :mcux:`Working with Zephyr <Working-with-Zephyr>`

Choose the project type
-----------------------

When you import a sample as a project (next page), the extension asks for an
**application type**. For the workshop always choose **Repository
application**. It builds the sample directly in its folder, for example in
``zs-zephyr/samples/hello_world``, so the files you edit are the same files
the exercise pages talk about.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Application type
     - For the workshop?

   * - Repository application
     - **Yes.** Uses the sample in place. The paths on the exercise pages
       stay valid.

   * - Freestanding application
     - No. Copies the sample to another folder, so you would edit a copy.

   * - Workspace application
     - No. Copies the sample into the workspace folders.

.. admonition:: MCUXpresso for VS Code reference
   :class: seealso

   - :mcux:`Project Management <Project-Management>`

Next step
---------

Continue with :doc:`build_flash_debug`.
