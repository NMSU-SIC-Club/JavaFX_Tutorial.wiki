# Using the Project With Eclipse
## Installing Eclipse

### Windows
Using Chocolately, you can install eclipse using the following command in an admin shell:

```
choco install eclipse
```

## Importing
To use the project in eclipse, we recommend one of the two options:
1. Import the code from git directly into Eclipse using the **Import** Tools
2. Import the code using git  manually into the Eclipse workspace

In either case, you will still need to import the Gradle project

### Importing the Git Repo via Eclipse

<img src="images/import_menu.png" width="400pt" />

Using the Eclipse Import tool, you can import the code directly from git.  Once the tool window is open, set the filter to "git" and select **Projects from Git** and click **Next**.  In the next window, select **Clone URI** and click **Next**

<img src="images/import_tool.png" width="400pt" />
<img src="images/import_tool_select_git_source.png" width="400pt" />

Next, you'll need the clone url for the project (https://github.com/NMSU-SIC-Club/JavaFX_Tutorial.git).  You'll enter this into the form provided, after which most of the other fields will auto-populate.  You'll also need to provide your GitHub username and password.  Afterwards, you'll just hit **Next** a few times until you are prompted for a wizard to import the project.  From here, select **Import using the New Project wizard**.  You'll then move on to importing the Gradle project.

<img src="images/import_tool_set_uri.png" width="400pt" />
<img src="images/import_tool_project_import_method.png" width="400pt" />

With the new import selection open, filter with "gradle" and you should see the option "Existing Gradle Project".  Selecting that will open the final tool.  Here, simply name the project ("JavaFX_Tutorial" is recommended) and click **Finish**

<img src="images/gradle_import.png" width="400pt" />

### Importing the Git Repo manually

To import the git repo manually, you simply need to clone the repo in the git workspace:

```
cd ~/eclipse-workspace
git clone https://github.com/NMSU-SIC-Club/JavaFX_Tutorial.git
```

**NOTE**: the exact name of your workspace directory may vary

Next, we need to import the Gradle project in Eclipse.  To do this, open eclipse and open the import tool.  Search for gradle, select "Existing Gradle Project" and click **Next**.  From here, simply select the root directory of the project and click **Finish**

<img src="images/gradle_import_manual.png" width="400pt" />

## Configuring Eclipse for JavaFX
With the base project, you may find difficulty editing the project in Eclipse.  This is likely because eclipse doesn't support JavaFX projects right out of the box.  In the next window, you will need to select the source of repo. 

<img src="images/eclipse_no_efxclipse.png" width="800pt" />

### Installing the E(fx)clipse Plugin
<img src="images/eclipse_install_new_software.png" width="600pt" /><br>

Eclipse Plugins are installed via Install Dialog.  This can be access via **Help** -> **Install New Software...**.  This will open a window where you can search for new plugins to install.  

From there, you can search the **e(fx)clipse** plugin.  Then, click on the **Work with** dropdown and select one of the major sites available (or all available sites).  The exact site that will work will depend on your eclipse version.  Here, we have an Oxygen release of Eclipse EE (available on Chocolatey)

**NOTE**: You should add search term first to save time, as the search updates with changes when a site is chosen.  This is especially helpful if you happen to search all available sites.

<img src="images/install_efxclipse_plugin_no_query.png" width="400pt" />

<img src="images/install_efxclipse_plugin.png" width="400pt" />

After downloading, you'll need to restart eclipse, after which all project errors should resolve.

<img src="images/restart_eclipse.png" height="120pt" /><br>
<img src="images/eclipse_with_efxclipse.png" width="800pt" />