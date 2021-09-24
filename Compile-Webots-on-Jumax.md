1. On the remote computer, load the _GCC_, _libGLU_ and _libjpeg-turbo_ modules:
`module load GCC libGLU libjpeg-turbo`

2. Clone the webots repository:
    ```
    git clone --recurse-submodules https://github.com/cyberbotics/webots.git
    cd webots
    ```
3. To only compile Webots without the demo projects, open the _Makefile_ and comment the lines 124
and 125:
    <img src="https://github.com/cyberbotics/optima/blob/main/images/wiki3.png" alt="Commented-lines" width="700"/>

4. Compile Webots using : `make -j10`

5. ​(IF COMPILATION **FAILS**: for older versions of Webots, the _libusb_ library is needed and missing on Jumax) On your local computer, open another terminal and execute the following at your `~/` directory:
    ```
    ​python3 -m pip install conan
    ​python3 -m conans.conan install libusb/1.0.24@ -g deploy -o 'libusb:shared=True'
    ```

    Once done, copy the downloaded folder to jumax using the following command in your local terminal:<br>
`scp -r ~/libusb/ user1@jumaxbuild1:/home/jusers/user1/jumax/webots`
Replace user1 by your username

    Back to your remote terminal, execute the 6 following commands:
    ```
    cp ${PWD}/libusb/lib/libusb-1.0.so.0.3.0 ${PWD}/libusb/lib/libusb.so
    export LIBRARY_PATH=$(realpath ${PWD}/libusb/lib):${LIBRARY_PATH}
    export LD_LIBRARY_PATH=$(realpath ${PWD}/libusb/lib):${LD_LIBRARY_PATH}
    git clone https://github.com/lukicdarkoo/webots-centos7-libs
    export CPLUS_INCLUDE_PATH=${HOME}/python-headers:${CPLUS_INCLUDE_PATH}
    export C_INCLUDE_PATH=${HOME}/python-headers:${C_INCLUDE_PATH}
    ```
6. Add the 2 following lines to your `~/.bash_profile` file so you don’t have to load the modules each
time you connect to jumax:

    export WEBOTS_HOME=$HOME/webots<br>
    module load GCC libGLU libjpeg-turbo
7. To launch Webots, head to the following page: [How to Start Webots](https://github.com/cyberbotics/optima/wiki/Start Webots)

