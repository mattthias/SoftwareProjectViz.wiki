One easy way to use the Software Project Visualization is to install it
directly into your Eclipse from the last released P2 Update Site. You can find
them linked in the
[Releases](https://github.com/kieler/SoftwareProjectViz/releases)

If you need the most recent development that is not yet released, the current
build for the main branch is hosted on a nightly basis on [this
website](https://rtsys.informatik.uni-kiel.de/~kieler/updatesite/nightly/softwareprojectviz/).
You can use the updatesite directly as a source to install the Plugin into your
Eclipse.

For the non-Java people:

- Download the Eclipse installer from
  [eclipse.org](https://www.eclipse.org/downloads/)
- Extract the archive and run the ./eclipse-inst 
- Find the menu and switch to "Advanced Mode.."
- Choose and install the "Eclipse Platform 2022-09"

When the installation is done, start Eclipse and add the "P2 Update Site":

- Click "Help > Install New Software.."
- Copy the P2 Update site url into the "Work with:" drop down field. You find
  the P2 site in the
 [Releases](https://github.com/kieler/SoftwareProjectViz/releases) or use (as of
  21.06.2023) "https://rtsys.informatik.uni-kiel.de/~kieler/updatesite/softwareprojectviz/0.2.0.v20220822/"
  and hit return.
- Select both plugins "SPViz" and "SPViz UI" and start the installation with
  "Next".
- During installation of the plugins a lot of unsigned dependencies must be
  approved "as trusted".

