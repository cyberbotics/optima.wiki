1. On the remote computer, load the _GCC_, _libGLU_ and _libjpeg-turbo_ modules:
`module load GCC libGLU libjpeg-turbo`

2. Clone the webots repository:
    ``` bash
    git clone --recurse-submodules https://github.com/cyberbotics/webots.git
    cd webots
    ```
3. To only compile Webots without the demo projects, open the _Makefile_ and comment the lines 124
and 125:
    <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/wiki3.png" alt="Commented-lines" width="700"/>

4. Compile Webots using : `make -j10`

5. Add the 2 following lines to your `~/.bash_profile` file so you don’t have to load the modules each
time you connect to Jumax:
    ``` bash
    export WEBOTS_HOME=$HOME/webots<br>
    module load GCC libGLU libjpeg-turbo
    ```
6. To launch Webots, head to the following page: [How to Start Webots](https://github.com/cyberbotics/optima/wiki/Start-Webots)

