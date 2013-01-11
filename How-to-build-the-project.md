## Checking out the source code
    $ git clone https://github.com/raphaelm/opacclient.git opacclient
    $ cd opacclient/
    $ git checkout v2 # as long as this branch is present
    $ git submodule update --init --recursive

Make sure you check out the branch you want to work on _before_ you initialize the submodules, there are currently some incompatibilities between the `master` and the `v2` branch.

## Import project in Eclipse
We assume you have an Eclipse installation ready for use with Android projects (SDK, ADT, ... set up properly).

1. Import the project `3dparty/HoloEverywhere/contrib/ActionBarSherlock/library` into Eclipse using `File → New → Project → Android Project from Existing Code`
2. Rename the project to `ABS_opacclient` (right click → `Refactor` → `Rename`) if Eclipse names it just `library` (because in every workspace there can be only one project of the same name and the next we are going to import is called `library` by default, too).
3. Do the same with `3dparty/HoloEverywhere/library` (rename it to `HoloEverywhere_opacclient` if there are collisions with other project names in your workspace).
4. Import the opacclient project the same way
5. Make sure in the opacclient project the path to the HoloEverywhere project is set properly (right click → `Properties` → `Android` and look under _Libraries_)

Should work. If not, play around or email me. Happy hacking!