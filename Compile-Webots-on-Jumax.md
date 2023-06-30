1. On the remote computer, load the _GCC_, _libGLU_ and _libjpeg-turbo_ modules:
`module load GCC libGLU libjpeg-turbo`

2. Clone the webots repository:
    ``` bash
    git clone --recurse-submodules https://github.com/cyberbotics/webots.git
    cd webots
    export WEBOTS_HOME=$(pwd) 
    ```
3. To only compile Webots without the sample projects, open the _Makefile_ and comment the lines executing the compilation of `resources` and `projects` folders.
    <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/makefile_comments.png" alt="Commented-lines" width="600"/>

4. **ONLY FOR WEBOTS R2022b AND ABOVE**: 

    4.1. Replace the Qt installation script at `scripts/install/qt_linux_installer.sh` by a custom one for Jumax located [in this repository](/cyberbotics/optima/blob/main/scripts/qt_linux_installer.sh).

    4.2. Replace the Linux Makefile at `dependencies/Makefile.linux` by the one [in this repository](/cyberbotics/optima/blob/main/scripts/Makefile.linux) to automatically install the correct version of Qt6 when compiling Webots. This custom Makefile also installs the version 5.0.1 of Assimp to work on Jumax.

5. Compile Webots using : `make release -j30`. Do not compile in debug mode to avoid any performance issue.

6. **ONLY FOR WEBOTS R2022b AND ABOVE**: 

    Compile generic resources:     
    ```bash
    cd resources/projects
    make release -j30
    cd $WEBOTS_HOME

    cd projects/default/libraries/vehicle
    make release -j30
    cd $WEBOTS_HOME
    ```

7. Add the 2 following lines to your `~/.bash_profile` file so you don’t have to load the modules each
time you connect to Jumax:
    ``` bash
    export WEBOTS_HOME=path/to/cloned/webots/folder
    module load GCC libGLU libjpeg-turbo
    ```
8. To launch Webots, head to the following page: [How to Start Webots](https://github.com/cyberbotics/optima/wiki/Start-Webots)

