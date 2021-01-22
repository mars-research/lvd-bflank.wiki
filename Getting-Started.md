### Prerequisites
Below are the prerequisites for both lvd-bflank and lvd-linux
```
sudo apt install build-essential nasm clang cmake libelf-dev ncurses-dev docbook-utils gawk linux-headers-$(uname -r)
```

#### Clone LVDs kernel
```
git clone --depth 200 --recursive git@github.com:mars-research/lvd-linux.git
```
#### Configure the kernel
- cd back into lvd-linux
- call `make menuconfig`
- Turn the following on:
    - private data pools (Processor type and features-->Private data pool to use with LCDs)
- Make sure you turn the following things off:
    - Stack Protectors (menu-->General Setup-->Stack Protector buffer overflow detection (set to "none"))
    - Tracers (main menu-->Kernel Hacking-->Tracers)
    - (not sure if these need to be turned off, but I did cuz the instructions did)
    - If you want to be clear on versions, go to menu-->General Setup-->local versions and give your kernel a name like "lvd" or something. That will suffix it onto your build files
- Make sure that NR_CPUS is set to some smaller value (LVD boot pages contain per-cpu data, and are limited in size)
    - [see here](https://stackoverflow.com/a/54300337/9856668)
    
3. Build and install the kernel
    - It should be as simple as `make && make modules-install && make install`
        - you should probably use "make -j#" instead, where # is the # of threads your machines has
            - you can do this trivially by calling `alias make='make -j16'` from bash
    - change the default boot option in grub
        - Use vim to look at /boot/grub/grub.cfg . Find the submenu with something like "Advanced options for Ubuntu", and find the menuentry under it that matches with your kernel build
        - Use (sudo) vim to go to /etc/default/grub and change `GRUB_DEFAULT` to "menu>submenu". It should look something like "Advanced options for Ubuntu>Ubuntu, with Linux 4.8.4".
    - reboot
4. Build the LCDs
    - cd back into where you installed the kernel
    - do: 
        ```
        cd lcd-domains/modules_init_tools
        aclocal -I m4 && automake --add-missing --copy && autoconf
        ./configure --prefix=/ --program-prefix=lcd-
        make
        (sudo) make install
        ```
    - If it complains about md5 or man 5/8 or something, go into lcd-domains/modules_init_tools/build/Makefile and 
    comment out the lines about Man5 and 8 (should be around line 420)
    - cd back into the LCD folder and just call `(sudo) make`
5. Build bareflank
    - Create a directory for building Bareflank (I'll call it dir, it doesn't have to be related to the lcd folder)
    - cd into dir
    - Make 2 directories, build and cache
    - clone Bareflank from https://github.com/mars-research/bflank into a directory (I'll call it bflank)
    - move the config.cmake file from the repo to dir
    - cd into build
    - call "cmake ../bflank"
        - This should pull dependencies into dir/cache and put build files into dir/build
    - Call make
    - Call make driver_quick
    - Call make quick
6. Run the lcd code
    - Run `./scripts/mk` to reload the microkernel module
    - Run `./scripts/loadex <module-name>` to load the desired module
    