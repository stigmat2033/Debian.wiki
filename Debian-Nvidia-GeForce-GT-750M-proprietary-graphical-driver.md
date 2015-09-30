Добавить ветки contrib и non-free в sources.list
>deb http://http.debian.net/debian/ jessie main contrib non-free

Обновить списки доступных пакетов
>aptitude update

Установить linux headers и kernel modules пакеты
>aptitude -r install linux-headers-$(uname -r|sed 's,[^-]*-[^-]*-,,') nvidia-kernel-dkms

Никаких дополнительных конфигураций выполнять не требуется т.к. на Nvidia Optimus главный X дисплей управляется с Intel GPU, который настроен "по умолчанию" в X.

Установка bumblebee и primus (Необходимо для Nvidia Optimus систем)
>apt-get install bumblebee-nvidia primus

Ссылки:
https://wiki.debian.org/NvidiaGraphicsDrivers