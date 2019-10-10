The ZFS filesystem is available as either a FUSE module or a native kernel module. The kernel module is provided by default.
To install the user-level tools, simply install:

    # aptitude install zfsutils-linux

Для Debian необходимо подключить **contrib** репозитории. Пакет **zfs-dkms** (zfsutils-linux – виртуальный пакет). Для свежих версий также необходим репозиторий **backports**.

Модули «.ko» хранятся в каталоге /lib/modules/<версия ядра>/zfs.

Проверка загрузки модулей ядра:

    # lsmod | grep zfs

Получить информацию о модуле (например версию zfs, список параметров запуска):

    # modinfo zfs

Загрузить модуль:

    # modprobe zfs