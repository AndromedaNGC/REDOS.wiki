# 0. Общие сведения ReaR

ReaR (Relax-and-Recover) - утилита для резервного копирования(создание бэкапов) и аварийного восстановления Linux-систем на голое железо(bare metal). Утилита имеет множество различных конфигураций для дальнейшей архивации данных и восстановления системы, среди них создание полноценного образа ISO, создание загрузочного носителя, восстановление по PXE/iPXE, отправка архивов бэкапов системы на сетевые хранилища по следующим протоколам fish, ftp, ftps, hftp, http, https, nfs, sftp, rsync, smb(samba) и sshfs. ReaR содержит две основные части, это архив бэкапа или бэкапов системы и ISO образ для восстановления, который содержит информацию о ранее созданной конфигурации, указывающее местоположение архива бэкапа и иных параметров. 

Установите необходимые пакеты:

```
sudo dnf install rear grub2-efi-x64-modules grub2-tools-extra
```
## Конфигурации

Основной конфигурационый файл находится по пути `/etc/rear/local.conf`.
В качестве показательных примеров создания бэкапа системы и последующего восстановления, рассмотрим следующие конфигурации:

[1. Образ ISO](#1.-Образ-ISO)

[2. Загрузочный USB-носитель](#USB)

[3. Сетевые хранилища](#NET)

[4. PXE](#PXE)

[5. Расписание бэкапов по crontab](#CRON)

## Создание бэкапа и ISO образ

Для того, чтобы создать ISO образ с архивом бэкапа после настроек выбранной конфигурации, выполните:

```
sudo rear -vD mkbackup
```

Параметры `-vD` - включает подробный вывод совместно с режимом отладки.

Если необходим только ISO образ без архива бэкапа, используется команда:

```
sudo rear -vD mkrescue
```

Если необходим только бэкап без ISO образа, используется команда:

```
sudo rear -vD mkbackuponly
```

# 1. Образ ISO 
<span id="ISO"></span>
**Формат ISO 9660(level 1) имеет ограничение на файлы превышающие 2Гб в ISO, потому если архив бэкапа системы предварительно превышает указанный размер, то необходимо выносить бэкап `backup.tar.gz` за пределы ISO образа в любой локальный каталог. Если в процессе бэкапа файл `backup.tar.gz` превысил 2Гб, ReaR выдаст ошибку.**

1. Создание каталога для локального бэкапа системы:

```
sudo mkdir /iso-backup
```

ISO образ сохраняется по пути `/iso-backup/rear-$(hostname).iso`, где `$(hostname)` имя хоста с которого производится бэкап системы. 

2. Для создание образа ISO совместно с архивом бэкапа системы укажите следующие строки в файле `/etc/rear/local.conf`:

```
OUTPUT=ISO
ISO_DIR=/iso-backup
OUTPUT_URL=null
BACKUP=NETFS
BACKUP_URL=iso:///iso-backup
BACKUP_PROG_EXCLUDE=("${BACKUP_PROG_EXCLUDE[@]}" '/var/tmp' '/proc' '/mnt' '/media' '/dev')
```

Если необходимо сохранить ISO образ на съёмный накопитель, в том числе и на иные накопители информации, можно выполнить монтирование накопителя в созданный каталог ранее перед созданием бэкапа.

При разделении архива бэкапа и ISO образа для восстановления в параметре `BACKUP_URL` указывается соответствующий тип `BACKUP_URL=file:///iso-backup/`.

<span id="USB"></span> # 2. Загрузочный USB-накопитель

Данный вариант сразу создаёт готовый загрузочный USB-накопитель вместе с архивом бэкапа, достаточно будет в дальнейшем загрузится с USB-накопителя и восстановить систему. В случае если используются средства виртуализации, то необязательно использовать именно USB-накопитель, так как отдельно присоединённый виртуальный диск также может выступать в качестве загрузочного носителя и нижеописанные действия также применимы к виртуальным дискам.

## Подготовка

1. Отформатируйте USB-накопитель средствами ReaR:

```
# BIOS
sudo rear format /dev/sdX 

# UEFI
sudo rear format  -- --efi /dev/sdX
```
Форматирование потребует подтверждения, необходимо написать `Yes` и нажать `Enter`.

2. После форматирования, создаются разделы с нужной для конфигурации меткой `REAR-000`. Проверьте, что необходимая метка появилась с помощью команды `lsblk`:
```
lsblk -o NAME,FSTYPE,LABEL
```

Вывод должен быть примерно следующим:

```shell
NAME   FSTYPE LABEL    
sda
├─sda1 vfat            
├─sda2 ext4            
├─sda3 swap            
└─sda4 ext4            
sdb
├─sdb1 vfat   REAR-EFI
└─sdb2 ext3   REAR-000
sr0
zram0                  
```

## Конфигурация

Отредактируйте файл `/etc/rear/local.conf` и добавьте следующие строки:

```
OUTPUT=USB
BACKUP=NETFS
BACKUP_URL="usb:///dev/disk/by-label/REAR-000"
BACKUP_PROG_EXCLUDE=("${BACKUP_PROG_EXCLUDE[@]}" '/var/tmp' '/proc' '/mnt' '/media' '/dev')
```

По умолчанию ReaR создаёт бэкап всех дирректорий/файлов, потому чтобы в дальнейшем при восстановлении образа ReaR не сообщал, о том что накопитель(блочное устройство `/dev/sdb`), который присутствовал в момент создания бэкапа, отсутсвует при восстановлении, необходимо исключить накопитель, который будет использоваться для восстановления или исключать как на примере весь каталог `/dev`.

## Восстановление с USB-накопителя

Этап | BIOS(Legacy)
-- | --
№1. Выберите образ для восстановления | <img width="718" height="401" alt="image" src="https://github.com/user-attachments/assets/8fe57322-0651-4c8a-873a-481bd93e0c5a"/>
№2. Выберите необходимый бэкап для восстановления и метод, <br>в данном случае выбрано автоматическое восстановление. | <img width="708" height="393" alt="image" src="https://github.com/user-attachments/assets/1c4bdaa5-5145-4eaf-ba1b-890ec52f630c" />
№3. В данном пункте ReaR сообщает о том, что нашёл бэкап <br>`backup.tar.gz`и для дальнейшего восстановления необходимо<br> воссоздать структуру разделов на `/dev/sda`. Необходимо подтвердить операцию <br>написав `yes` и нажать `Enter`, либо через 30 секунд будет автоматически<br> подтверждено по умолчанию. | <img width="982" height="313" alt="image" src="https://github.com/user-attachments/assets/423b25ee-cdf4-45f5-9cb4-5f7c43f16ad1" />
№4. Если в системе использовался zram, то на данном шаге <br>достаточно подтвердить процесс для дальнейшего его восстановления. <br>После восстановления можно проверить zram командой zramctl. | <img width="819" height="168" alt="image" src="https://github.com/user-attachments/assets/4be237e5-3300-494f-9d6a-521196d9498a" />
№5. На данном этапе остаётся последнее подтверждение, что диск<br> `/dev/sda` будет полностью очищен и размечен заново скриптом<br> `diskrestore.sh`. | <img width="722" height="168" alt="image" src="https://github.com/user-attachments/assets/2906309d-f1ae-44a6-a50b-1c80cca020ba" />
№6. После того, как восстановление завершится, выберите <br>необходимый вам пункт, например в данном примере выбрана перезагрузка. | <img width="299" height="81" alt="image" src="https://github.com/user-attachments/assets/c52e3127-8bb6-40ab-ab70-eb039d226dc2" />
№7. После перезагрузки, будет выполнена автоматическая перемаркировка <br>контекстов безопасности SELinux. Важно дождаться перемаркировки и дальнейшей загрузки системы. | <img width="1024" height="211" alt="image" src="https://github.com/user-attachments/assets/067b58df-5654-44b6-aa93-5596a28d629a" />

Если диск для восстановления иного объёма и отличается от того, что был изначально, то после выбора бэкапа для автоматического восстановления на этапе №2, будет осуществлён возрат в ручной режим.


<span id="NET"></span> # 3. Сетевые хранилища

Ранее в общих сведениях ReaR было указано о возможности архива бэкапа на сетевые хранилища с поддержкой следующих протоколов: `fish`, `ftp`, `ftps`, `hftp`, `http`, `https`, `nfs`, `sftp`, `rsync`, `smb` и `sshfs`. В качестве примера рассмотрим два более популярных варианта, это `nfs` и `smb`.  

*Создание сетевых ресурсов не рассматриваем, по созданию/настройке NFS и SAMBA ресурсов вы можете ознакомится самостоятельно в базе знаний РЕД ОС или из иных источников*.

Вы можете отправлять готовый ISO образ также на сетевой ресурс или же сохранять локально в системе для локальной записи ISO на внешний USB-накопитель. В последующих показательных примерах отправка готового ISO образа осуществляется в тот же сетевой ресурс, что и архив бэкапа системы для NFS, а для SMB рассмотрим конфигурацию как с локальным сохранением ISO, так и отправкой удалённо убирая ограничения ReaR, но само ограничение убирать не рекомендуется. 

## NFS

Отредактируйте конфигурацию `/etc/rear/local.conf`:

```
OUTPUT=ISO
OUTPUT_URL="nfs://10.1.10.29/srv/nfs"
BACKUP=NETFS
BACKUP_URL="nfs://10.1.10.29/srv/nfs"
BACKUP_PROG_EXCLUDE=("${BACKUP_PROG_EXCLUDE[@]}" '/var/tmp' '/proc' '/mnt' '/media' '/dev')
```

В данном случае образ ISO и бэкап будут храниться на сетевом ресурсе NFS `/srv/nfs/rear`. 

## SAMBA

1. Создайте файл `/etc/rear/.cifs` и укажите учётные данные доменного пользователя с правами на каталог сетевого ресурса:
   
```
username=Администратор
password=Pa$$word
domain=DOMAIN.LAN
```

2. Создайте каталог сохранения готового ISO образа:
   
```
sudo mkdir /iso
```

3. Отредактируйте конфигурацию `/etc/rear/local.conf` для локального создания ISO:
   
```
OUTPUT=ISO
ISO_DIR=/iso
BACKUP=NETFS
BACKUP_URL="cifs://10.1.10.30/share"
BACKUP_OPTIONS="cred=/etc/rear/.cifs"
BACKUP_PROG_EXCLUDE=("${BACKUP_PROG_EXCLUDE[@]}" '/var/tmp' '/proc' '/mnt' '/media' '/dev')
```

В случае, если необоходимо отправлять ISO на сетевой ресурс, то по умолчанию ReaR для `OUTPUT_URL` с `cifs` применяет гостевое монтирование:

```
cifs -o rw,guest
```

Тем самым если задать в параметр `OUTPUT_OPTIONS=cred=/etc/rear/.cifs`, то данный файл будет проигнорирован и при создании ISO с последующей отправкой на сетевой ресурс завершится с ошибкой, однако использование данного файла для отправки бэкапа с параметром `BACKUP_OPTIONS=cred=/etc/rear/.cifs` будет успешным, но данное ограничение возможно обойти отредактировав файл `/usr/share/rear/lib/global-functions.sh`.

1. Отредактируйте файл `/usr/share/rear/lib/global-functions.sh` и найдите строку:

```
mount_cmd="mount $v -t cifs -o rw,guest //$(url_host "$url")$(url_path "$url") $mountpoint"
```

3. Измените `rw,guest` на `$options`, тогда строка станет следующей:

```
mount_cmd="mount $v -t cifs -o $options //$(url_host "$url")$(url_path "$url") $mountpoint"
```

4. Отредактируйте конфигурацию `/etc/rear/local.conf` и приведите параметры `OUTPUT_URL` и `OUTPUT_OPTIONS` к следующему виду:

```
OUTPUT=ISO
OUTPUT_URL="cifs://10.1.10.30/share"
OUTPUT_OPTIONS="cred=/etc/rear/.cifs"
BACKUP=NETFS
BACKUP_URL="cifs://10.1.10.30/share"
BACKUP_OPTIONS="cred=/etc/rear/.cifs"
BACKUP_PROG_EXCLUDE=("${BACKUP_PROG_EXCLUDE[@]}" '/var/tmp' '/proc' '/mnt' '/media' '/dev')
```

В конечном итоге на сетевом ресурсе будет создан каталог `rear`, внутри которого будет архив бэкапа и ISO образ, в случае если было убрано ограничение.

<span id="PXE"></span> # 4. PXE

В данном разделе будет рассмотрена как настройка конфигурации для отправки инкрементальных архивов бэкапа на NFS сервер, в том числе и файлы для сетевой загрузки посредством PXE/iPXE, так и настройка самого сервера, также можно разделить работу NFS и PXE по разным серверам. В качестве примера настройка будет производится на одном сервере.

Установите необходимые пакеты:

```
sudo dnf install dhcp-server tftp-server syslinux httpd dnf-plugins-core nfs-utils nfs4-acl-tools
```

### Настройка NFS

1. Создайте каталог для архива бэкапа:

```
sudo mkdir -p /srv/nfs/rear
```

2. Предоставьте следующие права:

```
sudo chmod -R 777 /srv/nfs/rear
```

3. Откройте файл `/etc/exports` для редактирования и добавьте строки:

```
/srv/nfs/rear      10.1.10.0/24(rw,sync,no_root_squash,no_subtree_check)
/var/lib/tftpboot  10.1.10.0/24(rw,sync,no_root_squash,no_subtree_check)
```

5. Примените настройки и запустите сервис `nfs-server`:

```
sudo exportfs -a
sudo systemctl enable --now nfs-server
```

### Настройка TFTP

1. Запустите сервис `tftp`:

```
sudo systemctl enable --now tftp.socket
```

2. Скопируйте файлы загрузчика из пакета syslinux в TFTP сервер:

BIOS(Legacy):
```
sudo mkdir /var/lib/tftpboot/pxelinux.cfg
sudo cp /usr/share/syslinux/{pxelinux.0,ldlinux.c32} /var/lib/tftpboot
```

UEFI:
```
sudo dnf download shim-x64 grub2-efi-x64 --downloaddir=/root/
sudo cd /root/
sudo rpm2cpio shim-x64-*.rpm | cpio -dimv
sudo rpm2cpio grub2-efi-x64-*.rpm | cpio -dimv
sudo mkdir /var/lib/tftpboot/uefi
sudo cp ./boot/efi/EFI/BOOT/BOOTX64.EFI /var/lib/tftpboot/uefi
sudo cp ./boot/efi/EFI/redos/grubx64.efi /var/lib/tftpboot/uefi
sudo chmod 777 /var/lib/tftpboot/uefi/*.
```

3. Отредактируйте конфигурацию `/etc/dhcp/dhcpd.conf`:

```
sudo nano /etc/dhcp/dhcpd.conf
```

4. Приведите конфигурацию к следующему виду:

```
   non-authoritative;
   allow bootp;
   option space pxelinux;
   option pxelinux.magic code 208 = string;
   option pxelinux.configfile code 209 = text;
   option pxelinux.pathprefix code 210 = text;
   option pxelinux.reboottime code 211 = unsigned integer 32;
   option architecture-type code 93 = unsigned integer 16;

   subnet 10.1.10.0 netmask 255.255.255.0 {
       range 10.1.10.50 10.1.10.100;               # диапазон IP-адресов для клиентов
       option routers 10.1.10.1;                   # IP-адрес шлюза

       class "pxecli" {
           match if substring (option vendor-class-identifier, 0, 9) = "PXEClient";
           next-server 10.1.10.200;                # IP-адрес PXE-сервера
           
	   # UEFI
           if option architecture-type = 00:07 {
		filename "uefi/grubx64.efi"
           }
           # BIOS(Legacy)
	   else {
		    filename "pxelinux.0";
	   }
       }
   }
```

*Замените подсеть `10.1.10.0`, диапазон IP-адресов `10.1.10.50 10.1.10.100`, а также шлюз `10.1.10.1` и IP-адрес PXE-сервера `10.1.10.200`.*

Запустите сервис `dhcpd`:

```
sudo systemctl enable --now dhcpd
```

### Настройка конфигурации PXE

Отредактируйте конфигурацию `/etc/rear/local.conf` и добавьте следующие строки:

```
OUTPUT=PXE
OUTPUT_URL=nfs://10.1.10.200/srv/nfs/rear
BACKUP=NETFS
BACKUP_URL=nfs://10.1.10.200/srv/nfs/rear

BACKUP_TYPE=incremental

# Для UEFI
# PXE_CONFIG_GRUB_SRYLE=y

PXE_TFTP_UPLOAD_URL=nfs://10.1.10.200/var/lib/tftpboot/
PXE_CONFIG_URL=nfs://10.1.10.200/var/lib/tftpboot/pxelinux.cfg
BACKUP_PROG_EXCLUDE=("${BACKUP_PROG_EXCLUDE[@]}" '/var/tmp' '/proc' '/mnt' '/media' '/dev')
```

`BACKUP_TYPE=incremental` - означает, что бэкап системы будет инкрементальным. При первом бэкапе будет создан архив `YYYY-MM-DD-HHMM-F.tar.gz`. В имени содержится дата и время, а также обозначение бэкапа, где `F` - полный бэкап и последующие бэкапы с буквой `I`, обозначающие инкрементальность бэкапа. 

## Восстановление через PXE 

В данном процессе восстановления создавался новый диск большего объёма для демонстрации поведения ReaR на изменение дискового пространства с учётом инкрементальных бэкапов.

Так как ReaR при создании образа для восстановления создаёт конфигурацию по MAC-адресу изначальной системы, то при попытке восстановления системы на другом сервере, PXE сможет найти файл `pxelinux.0` в случае использования BIOS(Legacy), но не сможет найти конфигурацию для восстановления, поэтому необходимо создать универсальную ссылку `default` для BIOS(Legacy) или `grub.cfg` для UEFI на PXE сервере:

BIOS(Legacy):
```
cd /var/lib/tftpboot/pxelinux.cfg 
sudo ln -s rear-CLI-KDE default
```

UEFI:
```
cd /var/lib/tftpboot/uefi
sudo ln -s rear-CLI-KDE grub.cfg
```

`rear-CLI-KDE` - образуется от имени хоста, который необходимо восстановить `rear-$(hostname)`, где `$(hostname)` и есть имя хоста.

Для примера на сервере NFS имеем следующие бэкапы:

```
ls -l /srv/nfs/rear/CLI-KDE/ 

итого 18273768 
-rw-r----. 1 root root 10989772721 мая 25 04:05 2026-05-25-0350-F.tar.gz 
-rw-r----. 1 root root 3833131472 мая 25 04:32 2026-05-25-0427-I.tar.gz 
-rw-r----. 1 root root 3839244958 мая 25 04:40 2026-05-25-0434-I.tar.gz 
-rw-r----. 1 root root 50171567 мая 25 04:40 backup.log 
-rw-r----. 1 root root 0 мая 25 04:40 selinux.autorelabel
```

ReaR автоматически накатывает поверх полного бэкапа по цепочке инкрементальных бэкапов и возвращает систему к самому последнему состоянию, поэтому чтобы откатиться на более ранний бэкап, необходимо удалить или переместить все более поздние инкременты из каталога бэкапа на NFS сервере.
Пример: 
`F` Полный бэкап - содержит на рабочем столе файл `test`.
`I` Инкрементальный бэкап - удалён файл `test`, создан файл `red`.
`I` Инкрементальный бэкап - удалён файл `red`, создан каталог `os`.

Итого при восстановлении будут на рабочем столе два файла `test` и `red`, а также каталог `os`.

<!-- obsidian -->
Этап | BIOS(Legacy)
-- | --
№1. После загрузки с PXE, в меню необходимо ввести `rear` и нажать <br>`Enter` для последующей загрузки восстановительного образа. | <img width="654" height="228" alt="image" src="https://github.com/user-attachments/assets/21fd659a-25d5-48f4-afdb-37a21e13b808" />
№2. Необходимо ввести root и нажать Enter. После чего ввести `rear recover`. | <img width="746" height="194" alt="image" src="https://github.com/user-attachments/assets/8486f657-8bc1-41c1-ac1c-7ccb2674cefd" />
№3. На данном этапе, ReaR сообщает о том, что изначально дисковое <br>пространство меньше текущего. Соглашаемся и нажатием `Enter`. | <img width="818" height="254" alt="image" src="https://github.com/user-attachments/assets/3ba9eae2-7939-4585-a91f-939b973226a4" />
№4. Дисковое пространство раздела `/dev/sda4` было увеличено. <br>Необходимо подтвердить новую схему разметки диска. <br>Соглашаемся и нажимаем `Enter`. | <img width="710" height="199" alt="image" src="https://github.com/user-attachments/assets/02aa07f8-610f-4c6d-b98f-84354d077dcf" />
№5. Если в системе использовался zram, то на данном шаге достаточно <br>подтвердить процесс для дальнейшего его восстановления. <br>Соглашаемся и нажимаем `Enter`. <br>После восстановления можно проверить zram командой zramctl. | <img width="816" height="167" alt="image" src="https://github.com/user-attachments/assets/9a058be6-a190-4434-8b6d-1d4770048a0f" />
№6. Сообщение о том, что был сгенерирован скрипт `diskrestore.sh`<br> для создания разделов и файловой системы. <br>Соглашаемся и нажимаем `Enter`. | <img width="573" height="139" alt="image" src="https://github.com/user-attachments/assets/36832028-d9f6-401f-a217-2270166e510c" />
№7. На данном этапе остаётся последнее подтверждение, что диск `/dev/sda` <br>будет полностью очищен и размечен заново скриптом `diskrestore.sh`. <br>Соглашаемся и нажимаем Enter. | <img width="719" height="166" alt="image" src="https://github.com/user-attachments/assets/cef88850-ba33-4ff8-a228-a0a12496e8ba" />
№8. Обзор структуры разделов и файловой системы, необходимо последнее подтверждение. <br>Соглашаемся и нажимаем `Enter`. | <img width="719" height="166" alt="image" src="https://github.com/user-attachments/assets/540eb238-d09e-487e-8903-564d1208fb4c" />
№9. После восстановления полного бэкапа и его последующих инкрементах, <br>остаётся подтвердить настройку конфигураций и подтвердить <br>файлы для сборки образа загрузки (`initrd`) <br>и переустановки загрузчика (`bootloader`). | <img width="737" height="117" alt="image" src="https://github.com/user-attachments/assets/d8f7242e-ab93-427a-b633-5f792bde6bef" />
№10. Загрузчик GRUB2 установлен и завершено восстановление системы. <br>Остаётся выполнить перезагрузку. | <img width="546" height="81" alt="image" src="https://github.com/user-attachments/assets/d0075092-0d90-4328-9651-7d2abb9a075a" />
№11. После перезагрузки, будет выполнена автоматическая перемаркировка <br>контекстов безопасности SELinux. Важно дождаться перемаркировки <br>и дальнейшей загрузки системы. | <img width="851" height="216" alt="image" src="https://github.com/user-attachments/assets/e53e3659-c7a1-43d1-bf1a-96ad091e2310" />

### Запуск восстановления через iPXE

1. Проинициализируйте необходимый вам интерфейс:

```
dhcp net0
```

2. В примере использовался `net0`. Далее выполните загрузку ядра:

```
kernel tftp://10.1.10.200/CLI-KDE.kernel
```

3. Передайте аргументы ядру:

```
imgargs CLI-KDE.kernel initrd=CLI-KDE.initrd.cgz root=/dev/ram0 vga=normal rw
```

Замените `CLI-KDE.kernel` и `CLI-KDE.initrd.cgz` на наименования своих файлов.

4. Подгрузите RAM-диск:

```
initrd tftp://10.1.10.200/CLI-KDE.initrd.cgz
```

5. Выполните загрузку:

```
boot
```

После загрузки образа, шаги по восстановлению предпринимайте по той же инструкции как и для восстановления через PXE.

<span id="CRON"></span> # 5. Расписание бэкапов по crontab

Откройте планировщик crontab:

```
crontab -e
```

Укажите по какому расписанию будет создаваться бэкап. Например каждую ночь в 02:00:

```
0 2 * * * /usr/sbin/rear mkbackuponly
```

Первый бэкап `rear mkbackup` желательно создавать без расписания, а `rear backuponly` использовать по расписанию.