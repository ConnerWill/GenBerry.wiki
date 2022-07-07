## Fix your keyboard layout

To fix the keyboard layout on the built system, you have two possibilities:
1. Use the CLI option `-k` with the appropriate country code. Default is `fr`
2. Use the [config file](../blob/develop/Configs/GenBerry.cfg) and modify the `KEYMAPS` variable. With this way, you can reduce the length of the CLI ;)

## Fix your locale

The several values for the locale can be specified in the same [config file](../blob/develop/Configs/GenBerry.cfg) with the `LOCALES` variable.
Actually, the default value is:

```MakeFile
LOCALES=("en_US.UTF-8 UTF-8")

```


<sub>
SUB
</sub>
<sup>
SUP
</sup>


## Fix your timezone

Here again two possibilities:
1. You can fix it with the CLI option `-t` with a valid timezone. Default value: `America/Chicago`
2. You can fix it in the [config file](../blob/develop/Configs/GenBerry.cfg), using the `TZ` variable.

*Here are some other options you will want to change:*

```Make
# Path to sdcard/usb to install the image on (CONTENTS WILL BE ERASED!!)
CARD="/dev/sdb"

# The prefix of the image/tarball file name
FILE_PREFIX="GenBerry_"

# Filesystem options
FORMAT_ROOT_EXT4="mkfs.ext4 -F -i 8192"
FORMAT_ROOT_F2FS="mkfs.f2fs -f -O extra_attr,inode_checksum,sb_checksum"

# Default filesystem for the root
ROOT_FS="ext4"

# Model/Version of the RPi
RPI_VERSION="4"

# Architecture of RPi to build (64/32)
MODE=64

# Default Timezone
TZ="America/Chicago"

# Default LOCALES
LOCALES=("en_US.UTF-8 UTF-8")

# Default keymap
KEYMAPS="us"

```




