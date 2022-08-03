# Boot process
* **Pre-boot:** Firmware and [hardware]() will be loaded.
* Everything gets configured
* Firmware will check if everything is okay.
* Boot files will be load and computer will boot [operating system]() or a [bootloader]() from them.

# Boot files
Boot files are being stored in `/boot/` directory of a bootable [filesystem device](). 

# .BIF files
All the boot information files have `.BIF` file extension and they provide boot information to [firmware]() (information such as list of boot files, memory information, etc.).

## .BIF file contents
```
myOs/kernel.ino
"My operating system"
0
memry 8
quiet 0
display 1
```

* The first line is a filename of an .INO file to boot.
* The second line is how boot option is listed in [boot menus]().
* Number on third line is a default index of the entry in the menu. It may be overridden depending on configuration.
* Number after `memry` is size of memory to be able to be used by [OS]().
* Number after `quiet` is a [binary boolean](). It tells firmware that messages displayed while boot process (except fatal failures) will not show. Instead of them, [OEM Logo] will be shown.
* Number after `display` is a [binary boolean() telling firmware that, if OS supports [display output]() so display output will be excepted or it will be not.