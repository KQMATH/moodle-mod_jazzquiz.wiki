# Installation instructions
## Moodle plugins directory
Click on **Install now** within the plugins directory, and then select your site from the list of "My sites"

## Manually
Unzip all the files into a temporary directory.
Rename the **moodle-mod_jazzquiz** folder to **jazzquiz**, and move it into **moodle/mod**.
The system administrator should then log in to moodle and click on the **Notifications** link in the Site administration
block.
### From git repo

Instead of downloading the zip file, you can clone the git repo.  Such a working copy of the repo is easier to upgrade than the zip file.  The directory must be renamed and moved as above, and the administrator must log into moodle and click **Notifications** to have moodle upgrade the database.

#### Branches

- develop
- master
- vX.X . Release branch.  These branches are only updated with bugfixes to produce minor revisions.

**TODO** Add comments.  Add release branches.

# Configuration
If you are using mathematics, make sure MathJax is enabled.
  * Site management → Filter → Manage filters → MathJax: Choose Contents and Headings in the drop down menu.

# Uninstalling
Delete the module from the **Activities** module list in the admin section.