|<p>![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 011](https://user-images.githubusercontent.com/105766933/169787022-760b5827-4ae5-4355-bbf3-669ba10ae156.png)</p>|
| :- |
|<p>**HeadStack VoIP Distro High Availability Reference Guide**</p>|
|<p>tel: +79856635077</p><p>
email: team@headstack.ru</p><p>
web: https://headstack.ru</p>|

**Содержание**

[Содержание	2](#_Toc59806353 "#_Toc59806353")

[Интродукция	4](#_Toc59806354 "#_Toc59806354")

[Описание решения	5](#_Toc59806355 "#_Toc59806355")

[Схема решения	5](#_Toc59806356 "#_Toc59806356")

[Состав и описание ресурсов кластера. Механика взаимодействия и переключения	6](#_Toc59806357 "#_Toc59806357")

[MariaDB (Master/Slave | Ungroup)	6](#_Toc59806358 "#_Toc59806358")

[Rsync (Clone | Ungroup)	7](#_Toc59806359 "#_Toc59806359")

[Группа ресурсов voipplatform	7](#_Toc59806360 "#_Toc59806360")

[Path othmowatch.path & Service othmowatch.service (Regular | voipplatform)	8](#_Toc59806361 "#_Toc59806361")

[Path fwmowatch.path & Service fwmowatch.service** (Regular | voipplatform)	9](#_Toc59806362 "#_Toc59806362")

[Path httpdmowatch.path & Service httpdmowatch.service (Regular | voipplatform)	9](#_Toc59806363 "#_Toc59806363")

[Path dahdimowatch.path & Service dahdimowatch.service (Regular | voipplatform)	9](#_Toc59806364 "#_Toc59806364")

[Path astmemowatch.path & Service astmemowatch.service (Regular | voipplatform)	10](#_Toc59806365 "#_Toc59806365")

[Path astmowatch.path & Service astmowatch.service (Regular | voipplatform)	10](#_Toc59806366 "#_Toc59806366")

[HTTPD (Apache) (Regular | voipplatform)	10](#_Toc59806367 "#_Toc59806367")

[DAHDI (Regular | voipplatform)	10](#_Toc59806368 "#_Toc59806368")

[ASTERISK (Regular | voipplatform)	11](#_Toc59806369 "#_Toc59806369")

[VIP (Regular | voipplatform)	11](#_Toc59806370 "#_Toc59806370")

[FREEPBX (Regular | voipplatform)	11](#_Toc59806371 "#_Toc59806371")

[Масштабирование кластера	12](#_Toc59806372 "#_Toc59806372")

[Создание кластера высокой доступности и отказоустойчивости	13](#_Toc59806373 "#_Toc59806373")

[Подготовка системы	13](#_Toc59806374 "#_Toc59806374")

[Настройка HTTPD (Apache)	18](#_Toc59806375 "#_Toc59806375")

[Настройка репликации MariaDB	20](#_Toc59806376 "#_Toc59806376")

[Настройка Master основной ноды кластера	20](#_Toc59806377 "#_Toc59806377")

[Настройка Master резервной ноды кластера	23](#_Toc59806378 "#_Toc59806378")

[Настройка Slave резервной ноды кластера	23](#_Toc59806379 "#_Toc59806379")

[Настройка Slave основной ноды кластера	24](#_Toc59806380 "#_Toc59806380")

[Траблшутинг репликации MariaDB	24](#_Toc59806381 "#_Toc59806381")

[Настройка Rsync. Синхронизация конфигурации, сервисных и медиа данных	26](#_Toc59806382 "#_Toc59806382")

[Настройка сервера Rsync и демона синхронизации Rsyncd на основной ноде	26](#_Toc59806383 "#_Toc59806383")

[Настройка сервера Rsync и демона синхронизации Rsyncd на резервной ноде	31](#_Toc59806384 "#_Toc59806384")

[Тестирование конфигурации Rsync сервера и демона	31](#_Toc59806385 "#_Toc59806385")

[Установка скриптов синхронизации	32](#_Toc59806386 "#_Toc59806386")

[Установка и настройка systemd.path для регистрации событий изменения путей	34](#_Toc59806387 "#_Toc59806387")

[Синхронизация конфигурации на резервную ноду	39](#_Toc59806388 "#_Toc59806388")

[Создание и настройка кластера высокой доступности	41](#_Toc59806389 "#_Toc59806389")

[Инициализация кластера	41](#_Toc59806390 "#_Toc59806390")

[Траблшутинг инициализации кластера	44](#_Toc59806391 "#_Toc59806391")

[Пример конфигурации устройств ограждения	44](#_Toc59806392 "#_Toc59806392")

[Создание ресурсов кластера	46](#_Toc59806393 "#_Toc59806393")

[Настройка политик ограничения	52](#_Toc59806394 "#_Toc59806394")

[Методика тестирования HA решения	53](#_Toc59806395 "#_Toc59806395")





**Интродукция**

Данный документ описывает процесс развёртки кластера высокой доступности на базе решения Red Hat Enterprise Linux - Pacemaker, Corosync. В понимание термина “высокая доступность” вкладывается отсутствие общих ресурсов у кластера и полная автономность каждой ноды в отдельности.

Операционная система, на которой базируется решение – это CentOS 7.8, в качестве VoIP сервера использован Asterisk 16.9.0, а для максимальной простоты администрирования используется FreePBX 15.



**Описание решения**

<details>
  <summary><i>Info</i></summary>

![Aspose Words 84ba88bf-28a8-4d1c-afb5-7941df7db83c 012](https://user-images.githubusercontent.com/105766933/169789026-debce365-47c7-40a0-8fbe-a491ba5f196f.png)

1. Клиенты кластера подключаются через public internet к VIP (Virtual IP) маршрутизаторов.



> **( ! )** *В данной документации не рассматривается принципиальная схема кластеризации маршрутизаторов, потому некоторые элементы схемы были намеренно опущены.*



1. После получения того или иного запроса, маршрутизаторы пересылают их на VIP кластера, который является “серым” адресом. В данной реализации VIP адресом владеет только Master нода. Т.к. Master является владельцем VIP, он принимает и обрабатывает все поступающие запросы. Slave нода реплицирует базу данных, а Master нода синхронизирует конфигурацию и медиа на Slave ноду.

Состав и описание ресурсов кластера. Механика взаимодействия и переключения

Ресурсы в кластере запускаются в соответствии с конфигурацией по умолчанию, т.е. снизу-вверх, останавливаются сверху-вниз, если не задано иное поведение. Иное поведение запуска ресурсов не используется, политики ограничения запуска не используются. Каждый ресурс в одинаковой степени предпочитает запуск на любом узле кластера.

Ресурсы, обслуживаемые Pacemaker, конфигурируются последовательно в том порядке, как это описано в разделах ниже. В том же порядке происходит запуск, в обратном - остановка.

MariaDB (Master/Slave | Ungroup)

Использует агент ресурсов ```ocf:heartbeat:mariadb```. Запускается вне окружения systemd. Использует механизм проверки доступности базы при помощи тестового пользователя, который выполняет запрос SELECT в таблице mysql.users. Использует пользователя репликации для управления репликацией, в том числе переключение между Master/Slave.

От состояния Master/Slave данного ресурса зависит группа ресурсов “voipplatform” В данной конфигурации Master может быть только 1, ограничений на Slave нет.

Если Master MariaDB терпит крах приложения 3 раза или вовсе не может запуститься, ресурс меняет своё местоположение на другую ноду, а бывшая активная нода становится Slave. В таком случае группа ресурсов “voipplatform” перемещается вслед за Master ресурсом MariaDB на активную ноду.

Rsync (Clone | Ungroup)

Использует агент ресурсов ```ocf:heartbeat:rsyncd```. Запускается вне окружения systemd в качестве клонированного ресурса. Клонированный ресурс имеет возможность запускаться в 1 или более копий на 1 или более нод кластера одновременно. В данной конфигурации активных копий ресурса на каждой ноде кластера может быть только по 1, а ограничений на запуск клонов при добавлении новых нод кластера не имеется. Такой подход обусловлен снижением времени, необходимого для sw-over активной ноды.

Данный ресурс не зависит ни от одного состояния любых ресурсов кластера и не имеет каких-либо ограничений, так же, ни один из ресурсов кластера не зависит от состояния, местоположения данного ресурса. Таким образом, rsync сервер активен одновременно на каждой ноде кластера и выполняет одни и те же функции.

Группа ресурсов voipplatform

Группа ресурсов кластера voip\_cluster. Объединяет в себе все нижеописанные ресурсы без определённых состояний, т.е. регулярные, т.о. могут быть запущены единовременно только на одной ноде и не могут иметь состояние клона или мультисостояние типа Master/Slave.

Группа удобна, когда необходимо управлять несколькими ресурсами, как одним, при этом, каждый ресурс в группе можно обслуживать отдельно, назначать собственные ограничения и так далее. Некоторые ресурсы в группе настроены таким образом, что в случае падения одного из них 2 раза, происходит sw-over на другую ноду. Если sw-over состоялся, то вместе с ресурсами данной группы Master ресурс MariaDB так же меняет активную ноду.

Стоит отметить, что ресурсы в группе запускаются снизу-вверх, а останавливаются сверху-вниз.

Path othmowatch.path & Service othmowatch.service (Regular | voipplatform)

Путь systemd, который регистрирует события изменений в директориях **/etc/logrotate.d**, **/etc/ssh**, **/etc/postfix**, а так же регистрирует события изменения файлов в указанных директориях.

Ввиду того, что systemd.path не поддерживает рекурсию, то необходимо указывать список всех вложенных директорий. Важно отметить, что, если путь неактивен, то триггер для сервиса создан не будет даже, если произойдёт изменение в директории. Поэтому необходимо, чтобы путь и сервис были в активном состоянии. Благодаря тому, что путь управляется Pacemaker как ресурс кластера, он должен быть неактивен перед созданием ресурса кластера и исключён из автозагрузки.

Одноимённый сервис же должен управляться systemd без участия Pacemaker, т.к. сервис выполняет скрипт, а не программу и по окончании выполнения становится неактивным в systemd. Это создаёт препятствие для управления им как ресурсом кластера, т.к. pacemaker проверяет состояние сервиса в systemd и пытается многократно его перезапустить, после чего прекращает попытки и запрещает ресурсу запускаться. Поэтому сервис необходимо включать в автозагрузку при запуске системы и запускать при создании кластера

Синхронизация же работает следующим образом: если событие изменения произошло в любой из указанных директорий, путь регистрирует это, создавая триггер, который передаётся одноимённому сервису и заставляет его выполнить указанные в нём диррективы. В данном случае, сервис содержит путь к скрипту, который содержит команды, необходимые для выполнения синхронизации rsync.

Т.к. systemd.path является регулярным ресурсом, т.е. не является клоном и не является ресурсом мультисостояний (Master/Slave), в данной конфигурации он может единовременно быть запущен только на одной ноде кластера. Это позволяет контролировать синхронизацию за счёт того, что, в случае полного отказа важного регулярного ресурса, например, Asterisk, ресурс будет перемещён вместе со всеми ресурсами группы “voipplatform” на новый Master. Запущенные сервисы на ноде, которая стала Slave не будут работать, потому что путь активен уже на Master ноде. Падение ресурса не приводит к sw-over.

Описание для нижеописанных путей синхронизации аналогично. Всё, что будет описано – это пути, которые проверяются systemd.path.

Path fwmowatch.path & Service fwmowatch.service (Regular | voipplatform)

Путь systemd, который регистрирует события изменений в директориях **/etc/fail2ban**, **/etc/fail2ban/action.d**, **/etc/fail2ban/fail2ban.d**, **/etc/fail2ban/filter.d**, **/etc/fail2ban/jail.d**, **/root/fw, /etc/ipset**, а так же регистрирует события изменения файлов в указанных директориях. Синхронизирует директории Firewall Stack. Падение данного ресурса не приводит к sw-over.

Path httpdmowatch.path & Service httpdmowatch.service (Regular | voipplatform)

Путь systemd, который регистрирует события изменений в директориях **/etc/httpd/conf**, **/etc/httpd/conf.d**, а так же регистрирует события изменения файлов в указанных директориях. Синхронизирует директории Apache. Падение данного ресурса не приводит к sw-over.

Path dahdimowatch.path & Service dahdimowatch.service (Regular | voipplatform)

Путь systemd, который регистрирует события изменений в директории **/etc/dahdi**, а также регистрирует события изменения файлов в указанной директории. Падение данного ресурса не приводит к sw-over.

Path astmemowatch.path & Service astmemowatch.service (Regular | voipplatform)

Путь systemd, который регистрирует события изменений в директориях **/var/spool/asterisk**, включая некоторые вложенные директории (полный список можно увидеть в главе **“Создание скриптов синхронизации”**), а также регистрирует события изменения файлов в указанных директориях. Синхронизирует записи разговоров и прочие сервисные конфигурации. **Падение данного ресурса приводит к sw-over.**

Path astmowatch.path & Service astmowatch.service (Regular | voipplatform)

Путь systemd, который регистрирует события изменений в директориях **/etc/asterisk**, **/var/lib/asterisk**, **/var/spool/mqueue**, включая некоторые вложенные директории (полный список можно увидеть в главе **“Создание скриптов синхронизации”**), а также регистрирует события изменения файлов в указанных директориях. Синхронизирует основную конфигурацию помимо того, что реплицируется в базе данных, например, кастомные конфигурационные файлы. **Падение данного ресурса приводит к sw-over.**

HTTPD (Apache) (Regular | voipplatform)

Использует агент ресурсов ```ocf:heartbeat:apache```. Запускается вне окружения systemd. Использует механизм проверки доступности сервера по http, стандартный порт 80. Не является клоном, активен только на одной ноде единовременно. **В случае отказа останавливается агентом ресурсов и переводится на новую активную ноду, вместе со всеми остальными ресурсами, т.е. происходит sw-over.**

DAHDI (Regular | voipplatform)

Использует агент ресурсов lsb:dahdi. Т.к., по сути своей DAHDI является драйвером, необходимым для плат Е1, FXS, FXO и некоторых функций, поставляемых модулями FreePBX и Asterisk, целесообразно использовать lsb для управления приложением через Pacemaker. Поддерживает минимальные операции типа: мониторинг, старт, стоп, рестарт, автозапуск. Падение ресурса не приводит к sw-over.

ASTERISK (Regular | voipplatform)

Использует агент ресурсов ```ocf:heartbeat:asterisk```. Управляется вне systemd под пользователем asterisk с группой asterisk. Используется мониторинг софтсвича методом SIP OPTIONS через приложение sipsak (sipsak должен быть предустановлен заранее), которое выражено в настройках агента ресурса в виде параметра, для которого задаётся значение sip-uri, которое будет использовано для отправки OPTIONS на VIP адрес для проверки доступности сервера. Действенным ответом считается 200ОК. **Падение данного ресурса приводит к sw-over.**

VIP (Regular | voipplatform)

VIP (Virtual IP), как понятно из названия является плавающим виртуальным IP, который размещается в главной группе ресурсов на Master ноде кластера агентом ресурсов ```ocf:heartbeat:IPaddr2```. Являет собой secondary адрес, который присваивается network-interface, по умолчанию первый сетевой интерфейс, в случае недоступности первого сетевого интерфейса, при наличии второго, ресурс будет помещён на второй, если второго нет, **произойдёт sw-over.**

FREEPBX (Regular | voipplatform)

Веб-интерфейс управления Asterisk управляется через агент ресурсов systemd:freepbx. Большего, чем запуска, рестарта и мониторинга статуса приложения, от данного ресурса не требуется, кроме как, чтобы он был просто запущен, все остальные функции он выполняет самостоятельно, включая жизненный цикл Asterisk. **Падение данного ресурса приведёт к sw-over.**






> **( ! )** *Данная схема реализована с использованием двух кластерных нод. Во избежание **split brain** рекомендуется строить систему не менее, чем из 3х, также с использованием политики кворума и настройкой устройств ограничения.*



Масштабирование кластера

Масштабирование происходит путём полной подготовки новой ноды кластера и её приложений к кластеризации, развернуть бэкап базы данных с активной в настоящий момент ноды, активировать репликацию MariaDB и протестировать её работу, синхронизировать всю необходимую конфигурацию через Rsync, затем необходимо активировать политику кворума и сконфигурировать устройства STONITH (устройства ограничения ноды Shoot Other Node In The Head) во избежание split brain, добавить новую ноду в кластер. На данный момент эта документация не описывает процесс создания кластера более чем из двух нод.

</details>

**Создание кластера высокой доступности и отказоустойчивости**

<details>
  <summary><i>Info</i></summary>
  
Подготовка системы

1. Разверните бэкап Master VoIP сервера на Slave ноде через FreePBX.

1. После развёртки бэкапа на Slave ноде, fwconsole потеряет связь с MariaDB. Это происходит потому, что при развёртке нового сервера, FreePBX создаёт учётную запись на сервере MariaDB с рандомным паролем. Этот пароль записывается в конфигурационные файлы, а после развёртки backup с другого сервера, мы получим вышеописанную в п.2 ситуацию. Чтобы это исправить, необходимо изменить пароль пользователя freepbxuser в БД. Чтобы узнать действующий пароль, необходимо открыть действующие файлы. Нижеприведённая команда открывает содержимое файла для просмотра его содержимого в терминале:

cat /etc/asterisk/res\_odbc\_additional.conf

1. После получения пароля, необходимо зайти в базу данных и выполнить команду для изменения действующего пароля пользователя freepbxuser:

SET PASSWORD FOR 'freepbxuser'@'localhost' = PASSWORD('newpasswordhere');

Значение поля (‘newpasswordhere’) необходимо заменить на действующий пароль, полученный ранее.

1. Остановите FreePBX

scsp freepbx

1. Перезагрузите БД

scre mariadb

1. Попытайтесь присоединиться к БД с новыми учётными данными

mysql -u freepbxuser -p

1. Запустите FreePBX

scst freepbx

1. После успешного запуска, попробуйте обновить владельцев директорий и перезапустить сервис, используя сервисные скрипты fwconsole. Если всё успешно, приступайте к следующему пункту. Если нет, проверьте правильность исполнения предыдущих шагов.

fwconsole chown && fwconsole reload

1. Чтобы дополнительно удостовериться в корректности произведённых действий, попробуйте присоединиться к веб-интерфейсу FreePBX.

1. Заранее произведите настройку bindaddress в модуле SIP Settings в вебинтерфейсе FreePBX для модуля chan\_sip / chan\_pjsip.



> **( ! )** *Данную настройку **необходимо** выполнять на обеих нодах кластера. В поле **bindaddress** необходимо указывать будущий **VIP** (Virtual IP) адрес, в противном случае, Asterisk будет слушать запрос на VIP, а отвечать с первого доступного сетевого интерфейса сервера.*



1. Остановите сервис FreePBX и удалите его из автозагрузки. Позднее, в главе “Настройка Pacemaker” будет описан процесс настройки и запуска сервиса путём кластерных утилит.

scsp freepbx && scdi freepbx



> **( ! )** *Шаги, приведённые ниже, необходимо выполнять на обеих нодах кластера.*



1. Разрешите порты в скрипте конфигурации фаерволла. Для этого необходимо раскомментировать в скрипте строки, представленные ниже:

#High Availabillity Services

#$IPTABLES -A INPUT -p tcp --dport 2224 -j HIGHAVAIL                    # раскомментировать для pcsd

#$IPTABLES -A INPUT -p tcp --dport 3121 -j HIGHAVAIL                    # раскомментировать для crmd

#$IPTABLES -A INPUT -p tcp --dport 5403 -j HIGHAVAIL                    # раскомментировать для corosync-qnetd (quorum)

#$IPTABLES -A INPUT -p udp --dport 5404 -j HIGHAVAIL                    # раскомментировать для corosync multicast udp

#$IPTABLES -A INPUT -p udp --dport 5405 -j HIGHAVAIL                    # раскомментировать для corosync service

#$IPTABLES -A INPUT -p tcp --dport 873 -j HIGHAVAIL                     # раскомментировать для rsync синхронизации

#$IPTABLES -A INPUT -p tcp --dport 3306 -j HIGHAVAIL                    # раскомментировать для mariadb синхронизации

#$IPTABLES -A INPUT -p udp --dport 5060 -j HIGHAVAIL                    # раскомментировать для пинга asterisk

#$IPTABLES -A INPUT -p tcp --dport 21064 -j HIGHAVAIL                   # раскомментировать, если в кластере исп. ресурсы требующие DLM (clvm или GFS2)

#$IPTABLES -A INPUT -p udp --dport 9929 -j HIGHAVAIL                    # раскомментировать для многосайтового кластера

#$IPTABLES -A INPUT -p tcp --dport 9929 -j HIGHAVAIL                    # раскомментировать для многосайтового кластера

#$IPTABLES -A INPUT -p tcp --dport 7410 -j HIGHAVAIL                    # раскомментировать, если используется fence\_kdump

#$IPTABLES -A INPUT -p udp --dport 7410 -j HIGHAVAIL                    # раскомментировать, если используется fence\_kdump

1. Предоставьте привилегии запуска скачанным скриптам

chmod +x /usr/lib/ocf/resource.d/heartbeat/asterisk && chmod +x /usr/lib/ocf/resource.d/heartbeat/mariadb

1. Установите имя хоста. Нода 1 – ha1.example.com, нода 2 – ha2.example.com соответственно.

hostnamectl set-hostname ha1.example.com && hostname ha1.example.com

1. Настройте статические параметры сети для сетевых интерфейсов на серверах. Нода 1 для интерфейса enp0s3 владеет адресом 192.168.88.234, нода 2 для того же интерфейса владеет адресом 192.168.88.236. При наличии, настройте аналогичным образом интерфейсы на **обеих** нодах.

vi /etc/sysconfig/network-scripts/ifcfg-enp0s3

DEVICE="enp0s3"

UUID="389d17c8-1dd2-4139-86e8-13f5fb763797"

ONBOOT="yes"

IPV6INIT="no"

TYPE="Ethernet"

BOOTPROTO="none"

DNS1="192.168.88.1"

DNS2="8.8.8.8"

IPADDR="192.168.88.234"

NETMASK="255.255.255.0"

GATEWAY="192.168.88.1"

DEFROUTE="yes"



> **( ! )** *Директива **“DEVICE”** являет имя сетевого интерфейса, в рамках Вашей инсталляции, значение для этого поля может быть или должно быть другим.*

> *Директива **“UUID”** является уникальным идентификатором сетевого интерфейса в системе. У Вас оно, однозначно, будет другим. Если этого нет, рекомендуется сгенерировать данное значение.*



1. Сконфигурируйте локальный DNS резолвер через файл конфигурации hosts. Это нужно для того, чтобы обращаться к нодам по условным локальным доменным именам.

vi /etc/hosts

127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4

::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

192.168.88.222	vip

192.168.88.234	ha1.example.com

192.168.88.235	ha1.res.example.com

192.168.88.236	ha2.example.com

192.168.88.237	ha2.res.example.com

1. Создайте директорию для скрипта фаервола и переместите скрипт в эту директорию. Это необходимо для удобства настройки репликации конфигурационных файлов в будущем.

mkdir ~/fw && mv fw\_iptables.sh ~/fw

1. Отредактируйте конфигурационный файл загрузчика, выделив ему резерв памяти для создания дампа краха ядра.

vi /etc/default/grub

GRUB\_CMDLINE\_LINUX="ipv6.disable=1 crashkernel=128M rhgb quiet"

1. Перекомпилируйте ядро.

grub2-mkconfig -o /boot/efi/EFI/centos/grub.cfg






> **( ! )** *Команда перекомпиляции ядра в примере действительна **только** для **EFI** систем.*



1. Сгенерируйте ssh ключи для аутентификации без пароля.

ssh-keygen

1. Скопируйте ключ на вторую ноду

ssh-copy-id root@ha2.example.com

1. Попробуйте подключиться к второй ноде аутентифицируясь ранее созданным ключом.

ssh root@ha2.example.com



> **( ! )** *Повторите шаги 19, 20, 21 на ha2.example.com*



Настройка HTTPD (Apache)

В данной главе будет описан процесс подготовки httpd сервера к последующей кластеризации. В данном примере будет настроена status-page для проверки доступности сервера агентом ресурсов heartbeat, а так же, настройка ротации логов, т.к. провайдер heartbeat не использует systemd, следовательно, структура логирования несколько меняется. Шаги ниже должны быть выполнены на обеих нодах кластера.

1. Замените параметр хоста в файле конфигурации httpd на localhost.

sed -i 's/\(ServerName \).\*/\1localhost:80/' /etc/httpd/conf/httpd.conf

1. Создайте Handler для status-page

cat << 'EOF' >> /etc/httpd/conf/httpd.conf

<Location /server-status>

`    `SetHandler server-status

`    `Require local

</Location>

EOF

1. Создайте новую директорию в корневой директории веб-сервера с именем **“test”** и поместите туда тестовую страничку.

mkdir -p /var/www/html/test

cat <<-END >/var/www/html/test/index.html

<html>

<body>Hello</body>

</html>

END

1. Внесите изменения в logrotated для httpd, чтобы поправить логирование. Вносить изменения в файл нужно в секцию между postrotate и endscript, удалив оригинальное содержимое.

vi /etc/logrotate.d/httpd

`    `postrotate

/usr/bin/test -f /var/run/httpd.pid >/dev/null 2>/dev/null &&

/usr/bin/ps -q `/usr/bin/cat /var/run/httpd.pid` >/dev/null 2>/dev/null &&

/usr/sbin/httpd -f /etc/httpd/conf/httpd.conf -c "PidFile /var/run/httpd.pid" -k graceful > /dev/null 2>/dev/null || true

`    `endscript



Настройка репликации MariaDB

Репликация базы MariaDB до кластеризации ресурса должна быть предварительно преднастроена и оттестирована. Данная глава описывает процесс настройки репликации на обеих нодах.

Настройка Master основной ноды кластера

1. Настало время настроить репликацию базы данных. Для отредактируйте файл конфигурации сервера MariaDB в секции [mariadb] следующим образом

vi /etc/my.cnf.d/server.cnf

[mariadb]

#Unique server ID

server\_id=1

#Error log path

log\_error

#Bin log path for Master

log\_bin=mariadb-bin

#Relay log path

relay\_log=relay-bin

#Databases ignored replication process

#replicate\_do\_db=testdb

#replicate\_ignore\_db=information\_schema

#replicate\_ignore\_db=mysql

#replicate\_ignore\_db=performance\_schema

#Databases ignored replication process in binlog

#binlog\_ignore\_db=information\_schema

#binlog\_ignore\_db=mysql

#binlog\_ignore\_db=performance\_schema

#To avoid autoincrement conflicts, we tell the server,

#so that id are generated starting from the 1st, adding 2 each,

#for example 1, 3, 5, 7...

auto\_increment\_increment=2

auto\_increment\_offset=1

#Store bin-log from Master for replication in Slave bin-log

log\_slave\_updates=1

#The parameter tells the slave thread to continue replicating if

#the request returns the error specified in the list.

slave\_skip\_errors=1062

#How many days bin-log store in the server

expire\_logs\_days=14

#Max bin-log size

max\_binlog\_size=512M

\# Bind address for listen new connections

bind\_address=0.0.0.0

#Timeout for slave connection

slave\_net\_timeout=360

1. Сохраните изменения и перезагрузите сервер MariaDB

scre mariadb && scss mariadb

1. Войдите на сервер базы данных MariaDB

mdb

1. Создайте пользователя для репликации и назначьте ему пароль

CREATE USER 'replicagent'@'%' IDENTIFIED BY 'alpha1one';



> **( ! )** *В данном примере создаётся пользователь базы без привязки к конкретному IP-адресу, т.е. в host части используется **‘%’,** что разрешает подключаться к БД с любого адреса источника. Если Вы хотите повысить уровень безопасности, создайте пользователя для **localhost** и для адресов сетевых интерфейсов противоположных нод кластера. Адресную часть можно записать следующим образом: **‘192.168.88.%’.** **Изменяйте параметры исходя из собственных соображений только в том случае, если Вы точно знаете, что делаете.***



1. Назначьте привилегии пользователю репликации

GRANT ALL PRIVILEGES ON \*.\* TO 'replicagent'@'%' IDENTIFIED BY 'alpha1one';



> **( ! )** *В данном примере пользователю назначаются все привилегии. Это нужно для того, чтобы данный пользователь мог корректно использоваться агентом ресурсов mariadb. Вы можете самостоятельно настроить необходимые привилегии пользователя, чтобы повысить уровень безопасности. **Рекомендуется только для опытных технических специалистов.***



1. Проверьте мастер статус сервера

SHOW MASTER STATUS\G


1. Удостоверьтесь, что для бинарного лога назначается глобальный идентификатор транзакции

binlog\_gtid\_pos('mariadb-bin.000001', 123);



__( ! ) *“mariadb-bin.000001”*__ *– это имя файла, который содержит бинарный лог. __“123”__ – позиция бинарного лога. Оба значения Вы можете получить, введя команду __“SHOW MASTER STATUS\G”__*



1. Выйдите из CLI MariaDB сервера и выполните команду, которая создаст дамп базы данных “asterisk”. Иные базы данных трогать нет необходимости.

mysqldump -v -u root -p asterisk > /root/asterisk.sql

1. Переместите созданный дамп на резервную ноду при помощи scp

scp /root/asterisk.sql root@192.168.88.236:/root/

1. На резервной ноде выполните команду, которая восстановит указанную базу данных из целевого файла дампа

mysql -v -u root -p asterisk < /root/asterisk.sql



> **( ! )** *Шаги по дальнейшей настройке репликации на основной ноде необходимо продолжать только после полной настройки и запуска репликации на резервной ноде для сохранения консистентности данных. Шаг по завершению настройки основной ноды приведены в разделе **“Настройка Slave основной ноды кластера”.***





Настройка Master резервной ноды кластера

1. Повторите шаги 1-7 включительно для начальной настройки Master на резервной ноде. Для шага 1 необходимо изменить в конфигурационном файле сервера MariaDB диррективы server\_id установив другой порядковый номер и auto\_increment\_offset=2

1. Войдите в CLI MariaDB

mdb

1. Сбросьте значения всех глобальных переменных для Master режима

RESET MASTER;


Настройка Slave резервной ноды кластера

1. Укажите параметры удалённого Master сервера MariaDB, который станет источником синхронизации.

CHANGE MASTER TO master\_host='192.168.88.234', master\_port=3306, master\_user='replicagent', master\_password='alpha1one', master\_use\_gtid=current\_pos;



> **( ! )** *Выбираем **“master\_host”**, в данном случае – это основная нода, **“master\_port”**, на котором слушает основная нода, **“master\_user”** & **“master\_password”** для аутентификации на основной ноде, **“master\_use\_gtid=current\_pos”** – выбираем действующую позицию глобального идентификатора исходя из значения переменной **“current\_pos”** на Master ноде.*




1. Установите глобальные значения для переменных, отвечающих за надёжность синхронизации

SET GLOBAL rpl\_semi\_sync\_master\_enabled='ON', rpl\_semi\_sync\_slave\_enabled='ON';

1. Запустите синхронизацию на резервной ноде

START SLAVE;

1. Проверьте статус синхронизации

SHOW SLAVE STATUS\G

1. Остановите синхронизацию

STOP SLAVE;

1. Удостоверьтесь в том, что репликация останавливается корректно останавливается и успешно восстанавливается после остановки. Для этого повторите шаги 3-5, описанные в данном параграфе несколько раз. По окончании тестирования остановите репликацию.


Настройка Slave основной ноды кластера

1. Повторите шаги 1-6 из параграфа **“Настройка Slave резервной ноды кластера”**. По окончании тестирования активируйте репликацию на резервной ноде, остановив её на основной.


Траблшутинг репликации MariaDB

1. Если репликация не начинается по причине того, что Slave нода не может присоединиться к Master ноде, попробуйте подключиться к Master ноде удалённо (с резервной ноды).

mysql -P 3306 -h ha1.example.com -u replicagent –p

1. Если подключение завершено ошибкой, необходимо проверить: сетевую связность между нодами кластера, настройки firewall, директиву bind\_address в конфигурации сервера MariaDB (желательно указывать 0.0.0.0).

1. Если Вы самостоятельно назначали привилегии пользователю, проверьте их командой

SHOW GRANTS FOR 'replicagent'@'%';

1. Если Вы заметили ошибку, рекомендуется пересоздать пользователя, указав корректные параметры. Для этого необходимо лишить пользователя всех привилегий, после чего произвести его удаление, создание и назначение новых прав.



REVOKE ALL PRIVILEGES, GRANT OPTION FROM 'replicagent'@'%';

DROP USER 'replicagent'@'%';

CREATE USER 'replicagent'@'%' IDENTIFIED BY 'alpha1one';

GRANT ALL PRIVILEGES ON \*.\* TO 'replicagent'@'%' IDENTIFIED BY 'alpha1one';

5. **  Если при просмотре статуса репликации, Вы получаете ошибку 1236:

Last\_IO\_Errno: 1236

Last\_IO\_Error: Got fatal error 1236 from master when reading data from binary log: 'Error: connecting slave requested to start from GTID 0-2-355, which is not in the master's binlog'

Попробуйте выполнить следующие шаги:

STOP SLAVE;

RESET MASTER;

RESET SLAVE;

set global gtid\_slave\_pos='';

change master to master\_host='192.168.88.234', master\_port=3306, master\_user='replicagent', master\_password='alpha1one', master\_use\_gtid=current\_pos;

SET GLOBAL rpl\_semi\_sync\_master\_enabled='ON', rpl\_semi\_sync\_slave\_enabled='ON';

START SLAVE;



Настройка Rsync. Синхронизация конфигурации, сервисных и медиа данных

Настройка сихнронизации данных между двумя нодами – один из основополагающих принципов отказоустойчивости и высокой доступности. Использование массивов типа drbd создаёт единую точку отказа и полный выход продуктовых нод из обслуживания.

Одним из хороших и правильных решений данной задачи являются демон и сервер сихронизации Rsync. В данной главе описана полная настройка сервиса с подготовкой к созданию кластерных ресурсов.

Настройка сервера Rsync и демона синхронизации Rsyncd на основной ноде


1. Переместите скрипт конфигурации iptables в новую директории в домашней директории пользователя root. В дальнейшем это понадобится для скрипта **“fwmowatch.sh”**, который занимается репликацией стека фаерволла (ipset, iptables, fail2ban).

mkdir /root/fw && mv fw\_iptables.sh /root/fw

1. Пакет Rsync уже включен в базовую поставку дистрибутива HeadStack, поэтому, необходимо сразу перейти к его настройке. Отредактируйте конфигурационных файл **rsyncd.conf** по примеру приведённой ниже конфигурации, заменив при необходимости параметры **“hosts allow”** / **“host deny”**, а так же другие параметры, если требуется.

vi /etc/rsyncd.conf

Для автоматического заполнения конфигурационного файла можно воспользоваться нижеприведённой командой cat:

cat << 'EOF' > /etc/rsyncd.conf

\# /etc/rsyncd: configuration file for rsync daemon mode

\# See rsyncd.conf man page for more options.

#Main configuration for rsyncd

use chroot = yes

max connections = 10

pid file = /var/run/rsyncd.pid

lock file = /var/run/rsync.lock

log file = /var/log/rsync.log

exclude = lost+found/

timeout = 300

ignore nonreadable = yes

dont compress   = \*.gz \*.tgz \*.zip \*.z \*.Z \*.rpm \*.deb \*.bz2

#Asterisk resource configuration for rsyncd

#[webdir]

\#    path = /var/www/html

\#    read only = false

\#    uid = root

\#    gid = root

\#    comment = WEB ROOT FOLDERS

\#    auth users = nobody

\#    secrets file = /etc/rsyncd.scrt

\#    hosts allow = localhost 192.168.88.234 192.168.88.236

\#    hosts deny = \*

[dahdidir]

`    `path = /etc/dahdi

`    `read only = false

`    `uid = root

`    `gid = root

`    `comment = DAHDI FOLDERS

`    `auth users = nobody

`    `secrets file = /etc/rsyncd.scrt

`    `hosts allow = localhost 192.168.88.234 192.168.88.236

`    `hosts deny = \*

[astetcdir]

`    `path = /etc/asterisk

`    `read only = false

`    `uid = root

`    `gid = root

`    `comment = ASTERISK ETC FOLDERS

`    `auth users = nobody

`    `secrets file = /etc/rsyncd.scrt

`    `hosts allow = localhost 192.168.88.234 192.168.88.236

`    `hosts deny = \*

[astspooldir]

`    `path = /var/spool/asterisk

`    `read only = false

`    `uid = root

`    `gid = root

`    `comment = ASTERISK SPOOL FOLDERS

`    `auth users = nobody

`    `secrets file = /etc/rsyncd.scrt

`    `hosts allow = localhost 192.168.88.234 192.168.88.236

`    `hosts deny = \*

[astlibdir]

`    `path = /var/lib/asterisk

`    `read only = false

`    `uid = root

`    `gid = root

`    `comment = ASTERISK LIB FOLDERS

`    `auth users = nobody

`    `secrets file = /etc/rsyncd.scrt

`    `hosts allow = localhost 192.168.88.234 192.168.88.236

`    `hosts deny = \*

#[astmoddir]

\#    path = /usr/lib64/asterisk

\#    read only = false

\#    uid = root

\#    gid = root

\#    comment = ASTERISK MODULES FOLDERS

\#    auth users = nobody

\#    secrets file = /etc/rsyncd.scrt

\#    hosts allow = localhost 192.168.88.234 192.168.88.236

\#    hosts deny = \*

[astmqueuedir]

`    `path = /var/spool/mqueue

`    `read only = false

`    `uid = root

`    `gid = root

`    `comment = ASTERISK MQUEUE FOLDERS

`    `auth users = nobody

`    `secrets file = /etc/rsyncd.scrt

`    `hosts allow = localhost 192.168.88.234 192.168.88.236

`    `hosts deny = \*

#Server's configuration for rsyncd

[httpdconf]

`    `path = /etc/httpd/conf

`    `read only = false

`    `uid = root

`    `gid = root

`    `comment = HTTPD CONF FOLDER

`    `auth users = nobody

`    `secrets file = /etc/rsyncd.scrt

`    `hosts allow = localhost 192.168.88.234 192.168.88.236

`    `hosts deny = \*

[httpdconfd]

`    `path = /etc/httpd/conf.d

`    `read only = false

`    `uid = root

`    `gid = root

`    `comment = HTTPD CONF.D FOLDER

`    `auth users = nobody

`    `secrets file = /etc/rsyncd.scrt

`    `hosts allow = localhost 192.168.88.234 192.168.88.236

`    `hosts deny = \*

[ipsetconf]

`    `path = /etc/ipset

`    `read only = false

`    `uid = root

`    `gid = root

`    `comment = IPSET LIST FOLDER

`    `auth users = nobody

`    `secrets file = /etc/rsyncd.scrt

`    `hosts allow = localhost 192.168.88.234 192.168.88.236

`    `hosts deny = \*

[fail2banconf]

`    `path = /etc/fail2ban

`    `read only = false

`    `uid = root

`    `gid = root

`    `comment = FAIL2BAN CONFIG FOLDERS

`    `auth users = nobody

`    `secrets file = /etc/rsyncd.scrt

`    `hosts allow = localhost 192.168.88.234 192.168.88.236

`    `hosts deny = \*

[postfixconf]

`    `path = /etc/postfix

`    `read only = false

`    `uid = root

`    `gid = root

`    `comment = POSTFIX CONFIG FOLDER

`    `auth users = nobody

`    `secrets file = /etc/rsyncd.scrt

`    `hosts allow = localhost 192.168.88.234 192.168.88.236

`    `hosts deny = \*

[logrotatedconf]

`    `path = /etc/logrotate.d

`    `read only = false

`    `uid = root

`    `gid = root

`    `comment = LOGROTATE.D CONFIG FOLDER

`    `auth users = nobody

`    `secrets file = /etc/rsyncd.scrt

`    `hosts allow = localhost 192.168.88.234 192.168.88.236

`    `hosts deny = \*

[firewallconf]

`    `path = /root/fw

`    `read only = false

`    `uid = root

`    `gid = root

`    `comment = FIREWALL SCRIPT CONFIGURATION

`    `auth users = nobody

`    `secrets file = /etc/rsyncd.scrt

`    `hosts allow = localhost 192.168.88.234 192.168.88.236

`    `hosts deny = \*

[sshd]

`    `path = /etc/ssh

`    `read only = false

`    `uid = root

`    `gid = root

`    `comment = SSHD CONFIG FOLDER

`    `auth users = nobody

`    `secrets file = /etc/rsyncd.scrt

`    `hosts allow = localhost 192.168.88.234 192.168.88.236

`    `hosts deny = \*

EOF



1. Создайте файл с данными для аутентификации на текущем сервере. Иными словами, данный файл содержит данные (user:pass), которые позволяют удалённому агенту синхронизации rsyncd устанавливать соединение с машиной, на которой запущен rsync сервер, а самому серверу проверять валидность подключающегося пользователя.

touch /etc/rsyncd.scrt

1. Занесите в файл данные учётной записи для аутентификации. Рекомендуется усложнить пароль в целях безопасности.

cat << 'EOF' > /etc/rsyncd.scrt

nobody:terr170ABC

EOF

1. Создайте пользователя с паролем. Данный пользователь будет использоваться демоном rsyncd для синхронизации на удалённом сервере.

echo 'terr170ABC' | passwd --stdin nobody

1. Далее необходимо установить права на доступ к файлу с учётными данными.

chmod 600 /etc/rsyncd.scrt



> **( ! )** *Если не назначить права доступа к файлу, то **rsync сервер не запустится!** Это обязательное требование.*



1. Следующим шагом необходимо создать файл с паролем для пользователя nobody, который находится на удалённой стороне. Это нужно для того, чтобы при выполнении скрипта синхронизации, не держать пароль в скрипте в открытом виде, а использовать файл с правами доступа.

touch /etc/rsync\_cli\_p.scrt

1. Заполните содержимое файла паролем

cat << 'EOF' > /etc/rsync\_cli\_p.scrt

terr170ABC

EOF

1. Обязательно установите права доступа

chmod 600 /etc/rsync\_cli\_p.scrt

1. На этом настройка завершена, можно запустить сервер и проверить статус

scst rsyncd && scss rsyncd


Настройка сервера Rsync и демона синхронизации Rsyncd на резервной ноде

1. Повторите все шаги предыдущего параграфа на резервной ноде.

Тестирование конфигурации Rsync сервера и демона

1. Находясь на основной ноде кластера, попробуйте присоединиться к настроенному и активному серверу на резервной ноде. Успешный вывод должен вернуть список сконфигурированных устройств (путей). Повторите шаг находясь на резервной ноде, не забыв изменить IP-адрес в нижеприведённой команде.

rsync rsync://192.168.88.236

1. Используя ранее созданный файл с паролем для подключения к удалённой ноде, установите соединение с устройством **“astetcdir”** на сервере rsync резервной ноды кластера. Успешный вывод должен вернуть список директорий и файлов. Повторите данный шаг находясь на резервной ноде, не забыв сменить IP-адрес в нижеприведённой команде.

rsync --password-file=/etc/rsync\_cli\_p.scrt rsync://nobody@192.168.88.236/astetcdir



> **( ! )** *При возникновении проблем или при необходимости удостовериться, что соединение, действительно, было установлено, воспользуйтесь командой*  tailf /var/log/rsync.log *для просмотра файла лога на обеих машинах* *в реальном времени* *в момент подключения через демон синхронизации rsyncd с другой ноды.*

> **( ! )** *Для новичков rsync предусмотрена опция **“—dry-run”**, которая выполняет команду в тестовом режиме, таким образом, отобразив результат выполнения, но, фактически, не совершив указанного действия.*



1. Для более детальной проверки синхронизации файлов с устройства удалённого сервера на локальный, создайте файл в директории /root/fw/ затем используйте нижеприведённую команду и проверьте результат на **основной** ноде. Данную процедуру следует повторить, находясь на **резервной** ноде заменив в команде IP-адрес. После этого можно приступать к внедрению **systemd.path** и скриптов синхронизации.

rsync -avh --exclude=\*swp --password-file=/etc/rsync\_cli\_p.scrt --progress rsync://nobody@192.168.88.236/firewallconf /root/fw

Установка скриптов синхронизации

Скрипты синхронизации являют собой .sh файлы с bash синтаксисом. Для удобства размещения, было принято решение использовать директорию **“system”**, где хранятся systemd сервисные файлы. Каждый скрипт выполняет одну и ту же роль, но только для выделенных устройств. Это позволяет синхронизировать только ту конфигурацию, которая, действительно, была отредактирована. Такой подход так же позволяет снизить нагрузку на сервер от передачи данных. Всего используется 6 скриптов со своими устройствами синхронизации. **Скрипты необходимо устанавливать на обеих нодах!**

1. Установите скрипт синхронизации **конфигурационных файлов** **Asterisk**, используя нижеприведённые команды.

mkdir -p /etc/systemd/system/watchers && touch /etc/systemd/system/watchers/astmowatch.sh && chmod +x /etc/systemd/system/watchers/astmowatch.sh

cat << 'EOF' > /etc/systemd/system/watchers/astmowatch.sh

#!/bin/bash

rsync -avh --exclude=\*swp --password-file=/etc/rsync\_cli\_p.scrt --progress /etc/asterisk/ rsync://nobody@192.168.88.236/astetcdir

rsync -avh --exclude=\*swp --password-file=/etc/rsync\_cli\_p.scrt --progress /var/lib/asterisk/ rsync://nobody@192.168.88.236/astlibdir

rsync -avh --exclude=\*swp --password-file=/etc/rsync\_cli\_p.scrt --progress /var/spool/mqueue/ rsync://nobody@192.168.88.236/astmqueuedir

EOF

1. Установите скрипт **синхронизации медиа** (записи разговоров и прочее) для **Asterisk**, используя нижеприведённые команды

mkdir -p /etc/systemd/system/watchers && touch /etc/systemd/system/watchers/astmemowatch.sh && chmod +x /etc/systemd/system/watchers/astmemowatch.sh

cat << 'EOF' > /etc/systemd/system/watchers/astmemowatch.sh

#!/bin/bash

rsync -avh --exclude=\*swp --exclude=backup --password-file=/etc/rsync\_cli\_p.scrt --progress /var/spool/asterisk/ rsync://nobody@192.168.88.236/astspooldir

EOF

1. Установите скрипт синхронизации **конфигурационных файлов** **DAHDI**, используя нижеприведённые команды.

mkdir -p /etc/systemd/system/watchers && touch /etc/systemd/system/watchers/dahdimowatch.sh && chmod +x /etc/systemd/system/watchers/dahdimowatch.sh

cat << 'EOF' > /etc/systemd/system/watchers/dahdimowatch.sh

#!/bin/bash

rsync -avh --exclude=\*swp --password-file=/etc/rsync\_cli\_p.scrt --progress /etc/dahdi/ rsync://nobody@192.168.88.236/dahdidir

EOF

1. Установите скрипт синхронизации **конфигурационных файлов** **httpd (apache)**, используя нижеприведённые команды.

mkdir -p /etc/systemd/system/watchers && touch /etc/systemd/system/watchers/httpdmowatch.sh && chmod +x /etc/systemd/system/watchers/httpdmowatch.sh

cat << 'EOF' > /etc/systemd/system/watchers/httpdmowatch.sh

#!/bin/bash

rsync -avh --exclude=\*swp --password-file=/etc/rsync\_cli\_p.scrt --progress /etc/httpd/conf/ rsync://nobody@192.168.88.236/httpdconf

rsync -avh --exclude=\*swp --password-file=/etc/rsync\_cli\_p.scrt --progress /etc/httpd/conf.d/ rsync://nobody@192.168.88.236/httpdconfd

EOF

1. Установите скрипт синхронизации **конфигурационного скрипта iptables, конфигурационных файлов** **fail2ban, ipset**, используя нижеприведённые команды.

mkdir -p /etc/systemd/system/watchers && touch /etc/systemd/system/watchers/fwmowatch.sh && chmod +x /etc/systemd/system/watchers/fwmowatch.sh

cat << 'EOF' > /etc/systemd/system/watchers/fwmowatch.sh

#!/bin/bash

rsync -avh --exclude=\*swp --password-file=/etc/rsync\_cli\_p.scrt --progress /root/fw/ rsync://nobody@192.168.88.236/firewallconf

rsync -avh --exclude=\*swp --include=jail\.conf --include=jail\.local --include=filter\.d --include=jail\.d --include=action\.d --password-file=/etc/rsync\_cli\_p.scrt --progress /etc/fail2ban/ rsync://nobody@192.168.88.236/fail2banconf

rsync -avh --exclude=\*swp --password-file=/etc/rsync\_cli\_p.scrt --progress /etc/ipset/ rsync://nobody@192.168.88.236/ipsetconf

EOF

1. Установите скрипт синхронизации **конфигурационных файлов** **прочих ресурсов (postfix, sshd, logrotated)**, используя нижеприведённые команды.

mkdir -p /etc/systemd/system/watchers && touch /etc/systemd/system/watchers/othmowatch.sh && chmod +x /etc/systemd/system/watchers/othmowatch.sh

cat << 'EOF' > /etc/systemd/system/watchers/othmowatch.sh

#!/bin/bash

rsync -avh --exclude=\*swp --password-file=/etc/rsync\_cli\_p.scrt --progress /etc/postfix/ rsync://nobody@192.168.88.236/postfixconf

rsync -avh --exclude=\*swp --password-file=/etc/rsync\_cli\_p.scrt --progress /etc/logrotate.d/ rsync://nobody@192.168.88.236/logrotatedconf

rsync -avh --exclude=\*swp --exclude=ssh\_host\* --exclude=mod\* --password-file=/etc/rsync\_cli\_p.scrt --progress /etc/ssh/ rsync://nobody@192.168.88.236/sshd

EOF

1. На резервной ноде необходимо изменить IP-адреса в скриптах. Для этого можно воспользоваться командой ниже, которая заменяет IP-адрес .236 на .234 во всех скриптах. Измените при необходимости.

sed -i 's/\(192\.168\.88\.236\)/192\.168\.88\.234/' /etc/systemd/system/watchers/\*.sh

Установка и настройка systemd.path для регистрации событий изменения путей


Пути systemd используются для регистрации событий об изменении в указанных в systemd.path путях до целевых директорий. Когда происходит событие, systemd.path сообщает об этом целевому systemd.service, который содержит в себе путь к скрипту, который выполняет необходимое действие. **Установку путей и сервисов необходимо выполнять на обеих нодах!**



__( ! ) *systemd.path*__ *не поддерживает квантификаторы, потому каждый путь, который необходимо регистрировать, нужно явно указывать как в примерах ниже. Если Вам необходимо расширить существующую конфигурацию, просто добавьте новые пути и отредактируйте скрипты синхронизации. Также стоит упомянуть, что зависимость сервиса от пути устанавливается путём назначения одинакового имени с той разницей, что условное расширение у пути – __“.path”__, а у сервиса – __“.service”__. Таким образом, для установления зависимости необходимо создать, например, путь __“mytest.path”__ и сервис __“mytest.service”__.*




1. Создайте сервис сихронизации **конфигурационных файлов Asterisk**.

cat << 'EOF' > /etc/systemd/system/astmowatch.service

[Unit]

Description= Configuration Synchronization Script for ASTERISK CONFIG

[Service]

Type=oneshot

ExecStart=/etc/systemd/system/watchers/astmowatch.sh

[Install]

WantedBy=multi-user.target

EOF

1. Создайте путь регистрации изменений в целевых директориях **конфигурации Asterisk**

cat << 'EOF' > /etc/systemd/system/astmowatch.path

[Unit]

Description= Tracking ASTERISK CONFIG Configuration Changes

[Path]

#ASTERISK ETC

PathModified=/etc/asterisk

PathModified=/etc/asterisk/conf\_samples

PathModified=/etc/asterisk/backup

PathModified=/etc/asterisk/keys

#ASTERISK LIB

PathModified=/var/lib/asterisk

PathModified=/var/lib/asterisk/agi-bin

PathModified=/var/lib/asterisk/bin

PathModified=/var/lib/asterisk/firmware

PathModified=/var/lib/asterisk/firmware/iax

PathModified=/var/lib/asterisk/keys

PathModified=/var/lib/asterisk/moh

PathModified=/var/lib/asterisk/default

PathModified=/var/lib/asterisk/extended

PathModified=/var/lib/asterisk/playback

PathModified=/var/lib/asterisk/rest-api

PathModified=/var/lib/asterisk/scripts

PathModified=/var/lib/asterisk/sounds

PathModified=/var/lib/asterisk/static-http

PathModified=/var/lib/asterisk/third-party

PathModified=/var/lib/asterisk/sounds/ru

PathModified=/var/lib/asterisk/sounds/en

PathModified=/var/lib/asterisk/sounds/tmp

PathModified=/var/lib/asterisk/phoneprov

#ASTERISK MQUEUE

PathModified=/var/spool/mqueue

[Install]

WantedBy=multi-user.target

EOF

1. Создайте сервис сихронизации **медиа файлов Asterisk**.

cat << 'EOF' > /etc/systemd/system/astmemowatch.service

[Unit]

Description= Synchronization Script for ASTERISK MEDIA

[Service]

Type=oneshot

ExecStart=/etc/systemd/system/watchers/astmemowatch.sh

[Install]

WantedBy=multi-user.target

EOF

1. Создайте путь регистрации изменений в целевых директориях **медиа Asterisk**

cat << 'EOF' > /etc/systemd/system/astmemowatch.path

[Unit]

Description= Tracking ASTERISK MEDIA Files Changes

[Path]

PathModified=/var/spool/asterisk

PathModified=/var/spool/asterisk/backup

PathModified=/var/spool/asterisk/backup/Full-local

PathModified=/var/spool/asterisk/backups

PathModified=/var/spool/asterisk/cache

PathModified=/var/spool/asterisk/cache/c9

PathModified=/var/spool/asterisk/cache/e2

PathModified=/var/spool/asterisk/dictate

PathModified=/var/spool/asterisk/fax

PathModified=/var/spool/asterisk/meetme

PathModified=/var/spool/asterisk/monitor

PathModified=/var/spool/asterisk/monitor/2020

PathModified=/var/spool/asterisk/outgoing

PathModified=/var/spool/asterisk/recording

PathModified=/var/spool/asterisk/system

PathModified=/var/spool/asterisk/tmp

PathModified=/var/spool/asterisk/voicemail

PathModified=/var/spool/asterisk/voicemail/default

PathModified=/var/spool/asterisk/voicemail/device

[Install]

WantedBy=multi-user.target

EOF


1. Создайте сервис сихронизации **конфигурации DAHDI**.

cat << 'EOF' > /etc/systemd/system/dahdimowatch.service

[Unit]

Description= Configuration Synchronization Script for DAHDI

[Service]

Type=oneshot

ExecStart=/etc/systemd/system/watchers/dahdimowatch.sh

[Install]

WantedBy=multi-user.target

EOF

1. Создайте путь регистрации изменений в целевых директориях **конфигурации DAHDI**

cat << 'EOF' > /etc/systemd/system/dahdimowatch.path

[Unit]

Description= Tracking DAHDI Configuration Changes

[Path]

PathModified=/etc/dahdi

[Install]

WantedBy=multi-user.target

EOF

1. Создайте сервис сихронизации **конфигурации httpd (apache)**.

cat << 'EOF' > /etc/systemd/system/httpdmowatch.service

[Unit]

Description= Configuration Synchronization Script for HTTPD

[Service]

Type=oneshot

ExecStart=/etc/systemd/system/watchers/httpdmowatch.sh

[Install]

WantedBy=multi-user.target

EOF

1. Создайте путь регистрации изменений в целевых директориях **конфигурации httpd (apache)**

cat << 'EOF' > /etc/systemd/system/httpdmowatch.path

[Unit]

Description= Tracking HTTPD Configuration Changes

[Path]

PathModified=/etc/httpd/conf

PathModified=/etc/httpd/conf.d

[Install]

WantedBy=multi-user.target

EOF

1. Создайте сервис сихронизации **конфигурации firewall stack**.

cat << 'EOF' > /etc/systemd/system/fwmowatch.service

[Unit]

Description= Configuration Synchronization Script for FIREWALL STACK

[Service]

Type=oneshot

ExecStart=/etc/systemd/system/watchers/fwmowatch.sh

[Install]

WantedBy=multi-user.target

EOF

1. Создайте путь регистрации изменений в целевых директориях **конфигурации firewall stack**

cat << 'EOF' > /etc/systemd/system/fwmowatch.path

[Unit]

Description= Tracking FIREWALL STACK Configuration Changes

[Path]

PathModified=/etc/fail2ban

PathModified=/etc/fail2ban/action.d

PathModified=/etc/fail2ban/fail2ban.d

PathModified=/etc/fail2ban/filter.d

PathModified=/etc/fail2ban/jail.d

PathModified=/root/fw

PathModified=/etc/ipset

[Install]

WantedBy=multi-user.target

EOF

1. Создайте сервис сихронизации **конфигурации прочих сервисов**.

cat << 'EOF' > /etc/systemd/system/othmowatch.service

[Unit]

Description= Configuration Synchronization Script for OTHER SERVERS

[Service]

Type=oneshot

ExecStart=/etc/systemd/system/watchers/othmowatch.sh

[Install]

WantedBy=multi-user.target

EOF

1. Создайте путь регистрации изменений в целевых директориях **конфигурации прочих сервисов**

cat << 'EOF' > /etc/systemd/system/othmowatch.path

[Unit]

Description= Tracking OTHER SERVERS Configuration Changes

[Path]

PathModified=/etc/logrotate.d

PathModified=/etc/ssh

PathModified=/etc/postfix

[Install]

WantedBy=multi-user.target

EOF


1. Перезагрузите демон system для того, чтобы перечитать конфигурацию сервисов и путей

sc daemon-reload

Синхронизация конфигурации на резервную ноду



1. Пришло время синхронизировать конфигурацию с основной ноды на резервную, но не полностью. Для первоначальной настройки требуется синхронизировать лишь конфигурационные файлы для Asterisk и FreePBX.

rsync -avh --exclude=\*swp --password-file=/etc/rsync\_cli\_p.scrt --progress /etc/asterisk/ rsync://nobody@192.168.88.236/astetcdir

rsync -avh --exclude=\*swp --password-file=/etc/rsync\_cli\_p.scrt --progress /var/lib/asterisk/ rsync://nobody@192.168.88.236/astlibdir

rsync -avh --exclude=\*swp --password-file=/etc/rsync\_cli\_p.scrt --progress /var/spool/mqueue/ rsync://nobody@192.168.88.236/astmqueuedir

rsync -avh --exclude=\*swp --exclude=backup --password-file=/etc/rsync\_cli\_p.scrt --progress /var/spool/asterisk/ rsync://nobody@192.168.88.236/astspooldir



> **( ! )** *Не забудьте, что для синхронизации с использованием вышепредставленных команд, необходимо, чтобы на резервной ноде был активен **rsync** сервер!*



1. После выполнения синхронизации запустите FreePBX, но не добавляйте его в автозагрузку.

scst freepbx

1. Репликация и работа сервиса считается успешной, когда синхронизированные изменения применяются и работаю на обеих нодах кластера. Это необходимо проверить. В шаге 2 Вы запустили сервис FreePBX, далее необходимо использовать команды интерфейса управления fwconsole, которые наглядно продемонстрируют работу сервиса. Выполните fwconsole chown

fwconsole chown

1. Если при выполнении вышеприведённой команды не возникло ошибок, выполните fwconsole reload

fwconsole reload

Если результатом выполнения вышеприведённой команды стала закрывающая фраза **“Reload Complete”**, переходите к следующему шагу.

1. Войдите в веб-интерфейс FreePBX на основной ноде и проверьте, что Dashboard не отдаёт критических ошибок. Повторите действие на резервной ноде. Если критических ошибок нет, значит, синхронизация прошла успешно.

1. После проверки синхронизации, необходимо остановить все рабочие сервисы, которые будут подвергаться кластеризации. Для этого приведены команды ниже. После успешной остановки и деактивации всех сервисов, можно приступать к настройке Pacemaker.

systemctl stop freepbx && systemctl disable freepbx && systemctl stop asterisk && systemctl disable asterisk && systemctl stop dahdi && systemctl disable dahdi && systemctl stop httpd && systemctl disable httpd && systemctl stop mariadb && systemctl disable mariadb && systemctl stop rsyncd && systemctl disable rsyncd



Создание и настройка кластера высокой доступности


В данной главе описана настройка Pacemaker. Pacemaker – это менеджер ресурсов кластера. С его помощью можно создавать кластер, ресурсы кластера, настраивать ограждающие устройства, политики кворума, создавать ресурсы, удалять ресурсы и так далее. Иными словами, Pacemaker является связующим звеном между всеми теми компонентами, что были подготовлены ранее. В данной главе описаны все действия по созданию кластера с нуля.

Инициализация кластера



> **( ! )** *Шаги с 1 по 3 необходимо выполнять на **обеих** нодах кластера.*



1. Запустите демон pcsd и добавьте его в автозагрузку на обеих нодах кластера.

systemctl start pcsd && systemctl enable pcsd

1. Установите пароль для пользователя hacluster.

echo 'terr170R14+' | passwd --stdin hacluster



> **( ! )** *Данный пользователь создаётся по умолчанию при установке пакета pcs от пользователя root, но без пароля. Он необходим для того, чтобы pcsd мог управлять нодами кластера.*




1. Далее необходимо аутентифицироваться данным пользователем на обеих нодах кластера для того, чтобы можно было начать процесс создания кластера.

pcs cluster auth ha1.example.com ha2.example.com -u hacluster -p terr170R14+








> **( ! )** *Аутентификацию рекомендуется производить по доменным именам, которые в самом начале были указаны в файле **“/etc/hosts”** в главе **“Подготовка системы”**. Пароль можно указать в явном виде, можно стереть его и тогда система запросит у Вас ручной ввод.*





> **( ! )** *Шаги, приведённые ниже, необходимо выполнять только на одной из нод кластера. Обычно, выполняются на основной ноде.*




1. Создайте кластер с помощью нижеприведённой команды

pcs cluster setup --name voip\_ha\_cluster --start --enable ha1.example.com ha2.example.com



> **( ! )** *Команда из шага 4 используется для создания, запуска и автозагрузке кластера при запуске системы. В данном примере используются 2 ноды – ha1.example.com & ha2.example.com. RRP не используется. RRP (Redundant Ring Protocol) используется в том случае, когда машина имеет 2 сетевых интерфейса, обычно, с разными подсетями, но не обязательно, между которыми необходимо создать кольцо. Таким образом, в случае отказа основного сетевого интерфейса второй войдёт в состояние обслуживания.*




**Если Вам необходимо использование RRP, создать такую конфигурацию можно при помощи команды ниже:**

pcs cluster setup --name voip\_ha\_cluster --start --enable ha1.example.com,ha1.res.example.com ha2.example.com,ha2.res.example.com --rrpmode passive






> **( ! )** *В случае кластера RRP синтаксис следующий:* ha1.example.com,ha1.res.example.com *– первый адрес – адрес основного интерфейса, а через запятую адрес резервного интерфейса первой ноды. Для второй ноды адреса указываются аналогично, за исключением того, что между адресами первой и второй нод должен быть пробел, как указано в команде.*

*В самом конце обозначается директива --rrpmode, указывающая, в каком режиме будет работать RRP. Доступные варианты: **none** (не используется), **active** (оба сетевых интерфейса активны в единый момент времени и используются), **passive** (интерфейсы работают в режиме active/standby, первый указанный адрес до запятой будет являться активным и слушать все соединения, а в случае отказа, переключится в пассивный режим).*

*Red Hat рекомендует использовать режим **passive**, т.к. в случае с **active** кластер может вести себя непредсказуемо и, в этом случае, Red Hat не предоставляет никаких гарантий и поддержки.*




1. Отключите свойство использования устройств ограничения. Это рекомендуется делать только в случае с кластерами из 2х нод

pcs property set stonith-enabled=false



> **( ! )** *Фактически, отключая данное свойство кластер эмулирует процесс ограничения ноды, которая пытается получить конкурентный доступ к ресурсам. Данная опция полезна для избегания **split brain** ситуации, т.к, фактически, в данном случае считается, что кластер развалился и обе или более нод считают, что они активные по тем или иным причинам, например, потеряна сетевая связность, и они не видят соседей. Важно отметить, что в данном случае Red Hat так же не предоставляет никаких гарантий и, соответственно, поддержки. В рамках создания кластера из двух нод на базе гипервизора нецелесообразно активировать данную опцию, потому что устройств ограничения для гипервизоров определённых вендоров не так много, для некоторых их вовсе нет, а некоторые механизмы, например, fence\_kdump, как говорит сама Red Hat, не является устройством ограничения, а лишь помогает определить, что вторая нода вышла из кластера по причине краха ядра.*




1. Т.к. кластер в данном руководстве собирается из двух нод, необходимо отключить политику кворума, ибо она необходима только в случае, если в кластере не менее 3х нод. Фактически, кворум будет работать, о чём можно увидеть записи в логах, но будет игнорироваться.

pcs property set no-quorum-policy=ignore

1. Для проверки всех состояний кластера, ресурсов кластера, устройств и сервисов, воспользуйтесь нижеприведённой командой

pcs status



> **( ! )** *Если обе ноды в состоянии Online, так же сервисы pacemaker и corosync в активном состоянии, можно приступать к параграфу **“Пример конфигурации устройств ограждения”**, либо приступать сразу к параграфу, где описан процесс создания ресурсов кластера.*




Траблшутинг инициализации кластера


1. Если команда pcs status вернула, что какая-либо нода кластера пребывает в статусе **“Unclear”**, Вам необходимо запустить команду аутентификации с параметром --debug, он в явном виде укажет, в чём проблема.

pcs cluster auth ha1.example.com ha2.example.com -u hacluster -p terr170R14+ --debug


Пример конфигурации устройств ограждения

Как уже говорилось в параграфе **“Инициализация кластера”**, устройства ограждения доступны не для всех гипервизоров, потому остаётся немного вариантов, касаемо средств ограничения ноды, которая пытается конкурировать за владение ресурсами кластера.

В качестве действенного примера конфигурации устройства ограждения, было выбрано использование fence\_kdump. Дальнейшие шаги по настройке описывают создание устройства ограничения.



1. Создайте устройство ограничения fence\_kdump при помощи следующей команды

pcs stonith create KDUMP\_WATCHDOG fence\_kdump pcmk\_host\_map="ha1.example.com:1 ha2.example.com:2" pcmk\_host\_check=static-list pcmk\_host\_list="ha1.example.com ha2.example.com" pcmk\_monitor\_action=metadata pcmk\_status\_action=metadata pcmk\_reboot\_action=off pcmk\_off\_action=off



> **( ! )** *В данном примере создаётся устройство ограждения fence\_kdump с именем KDUMP\_WATCHDOG. Параметр pcmk\_host\_map содержит адреса нод в соответствии портам или, условно, последовательности. Параметр pcmk\_host\_check регламентирует в каком порядке проверять ноды. Принимает 2 значения static-list и dynamic, подробнее описано в документации Red Hat. Параметр pcmk\_host\_list указывает список хостов для проверки. Остальные параметры так же описаны наиболее подробно в документации Red Hat.*

*Механизм работает следующим образом: если нода вошла в состояние паники ядра, она будет ограничена менеджером кластера и не будет иметь доступ к ресурсам до того момента, пока администратор не предпримет какие-либо действия.*




1. Активируйте свойство ограничения

pcs property set stonith-enabled=true

1. Нижеприведённая команда позволит отобразить все сконфигурированные устройства ограничения

pcs stonith show

1. Для отображения расширенной информации о сконфигурированном устройстве ограничения, введите

pcs stonith show KDUMP\_WATCHDOG

1. Добавьте уровни ограничений для каждой ноды

pcs stonith level add 1 ha1.example.com KDUMP\_WATCHDOG

pcs stonith level add 1 ha2.example.com KDUMP\_WATCHDOG


Создание ресурсов кластера


Настройка ресурсов кластера является одной из самых сложных и интересных задач. Немного терминологии. Ресурсом с точки зрения Pacemaker является приложение, скрипт, systemd.path, IP-адрес. Менеджер кластера Pacemaker предоставляет различное множество возможных вариантов провайдеров ресурсов, начиная от systemd, lsb, заканчивая heartbeat. Все провайдеры предоставляют функции мониторинга приложений, имеют возможность управлять ими и настраивать таймеры операций и проверок. Имеется возможность создавать клоны ресурсов для создания высокопроизводительного кластера с балансировкой нагрузки, есть клоны ресурсов типа Master/Slave, повышением или понижением которых можно управлять. Так же, что немаловажно, Pacemaker поставляет функционал политики ограничений ресурсов, благодаря которым можно, например, запретить запускать ресурс на определённой ноде даже, если все ноды недоступны. Так же, что немаловажно, ресурсы можно объединять в группы и управлять целыми группами, а не отдельными ресурсами, использовать групповые ограничения. Более подробно можно ознакомиться с документацией на сайте Red Hat.

Произведя настройку Ваших ресурсов по рекомендациям данного параграфа предоставят Вам практически полное понимание того, для чего необходима столь объёмная конфигурация.


1. Создайте ресурс клон типа Master/Slave для MariaDB сервера.

pcs resource create mariadb ```ocf:heartbeat:mariadb``` replication\_user="replicagent" replication\_passwd="alpha1one" node\_list="ha1.example.com ha2.example.com" test\_user="replicagent" test\_passwd="alpha1one" \

op start timeout=120s OCF\_CHECK\_LEVEL=5 stop timeout=120s OCF\_CHECK\_LEVEL=5 promote timeout=120s OCF\_CHECK\_LEVEL=5 demote timeout=120s OCF\_CHECK\_LEVEL=5 \

monitor role=Master timeout=30s interval=10 OCF\_CHECK\_LEVEL=5 monitor role=Slave timeout=30s interval=15s OCF\_CHECK\_LEVEL=5 notify timeout=30s OCF\_CHECK\_LEVEL=5 \

master target-role=Master master-max=1 master-node-max=1 notify=true interleave=true






> **( ! )** *Разберём корневые опции. Первое, что стоит отметить, так это тип провайдера. Это heartbeat. Как видно далее, используются опции, поставляемые агентом ресурса mariadb, например, replication\_user, replication\_password. Это учётные данные пользователя репликации. Благодаря этим данным, агент ресурса может самостоятельно управлять репликацией в случае сбоя, а благодаря test\_user и test\_passwd производить мониторинг состояния базы. Так же, он включает в себя операции promote и demote, что, по сути, является одними из самых главных компонентов, так же стоит отметить опцию OCF\_CHECK\_LEVEL. Данная опция позволяет производить дополнительный мониторинг операций, помимо основной проверки. Принимает значения в секундах. Опция master в конце позволяет создать этот ресурс как мастер ресурс. После опции master идёт список мета параметров для ресурса. После применения, будет создан Master/Slave клон ресурса с именем mariadb-master, который основан на ресурсе mariadb. Таким образом, мастер ресурс будет являться источником синхронизации, а активный подчинённый клон будет синхронизировать изменения от мастер ноды в режиме read-only сервера.*




1. Сконфигурируйте ресурс rsync сервера в качестве клона.

pcs resource create rsyncd ```ocf:heartbeat:rsyncd``` binpath="/usr/bin/rsync" conffile="/etc/rsyncd.conf" op monitor interval=10s OCF\_CHECK\_LEVEL=5 start timeout=20s OCF\_CHECK\_LEVEL=10 stop timeout=20s OCF\_CHECK\_LEVEL=10 \

clone target-role=Started clone-node-max=1 notify=true interleave=true



> **( ! )** *Суть клона в том, чтобы быть активным на нескольких узлах одновременно и работать в равноправном режиме. Это поведение можно изменить. Данный ресурс клонирован с той целью, чтобы сократить время, необходимое кластеру для совершения sw-over.*





> **( ! )** *В последующих 5 шагах будет показан пример создания ресурсов типа systemd.path в рамках группы ресурсов “**voipplatform”.** Группа ресурсов, к слову необходима в данной конфигурации. Все ресурсы в группе по умолчанию запускаются сверху-вниз, а останавливаются снизу-вверх. Это поведение можно изменить путём настройки ограничений порядка запуска ресурсов.*




1. Создайте ресурс systemd.path, отвечающего за мониторинг директорий прочих сервисов.

pcs resource create oth\_repl systemd:othmowatch.path op monitor interval=30s OCF\_CHECK\_LEVEL=10 start timeout=20s OCF\_CHECK\_LEVEL=10 stop timeout=20s OCF\_CHECK\_LEVEL=10 \

meta is-managed=true migration-threshold=2 failure-timeout=240 --group voipplatform



> **( ! )** *В данном примере используется провайдер systemd. Это удобно, ведь, это ещё один способ создавать индивидуальные ресурсы для кластера, которые должны выполнять свою работу. Как, например, в данном примере. Все описанные ранее systemd.path являются ресурсами кластера, благодаря которым происходит управление синхронизацией конфигурации.*




1. Создайте ресурс пути мониторинга директорий firewall stack

pcs resource create fw\_repl systemd:fwmowatch.path op monitor interval=30s OCF\_CHECK\_LEVEL=10 start timeout=20s OCF\_CHECK\_LEVEL=10 stop timeout=20s OCF\_CHECK\_LEVEL=10 \

meta is-managed=true migration-threshold=2 failure-timeout=240 --group voipplatform

1. Создайте ресурс пути мониторинга директорий httpd (apache)

pcs resource create httpd\_repl systemd:httpdmowatch.path op monitor interval=30s OCF\_CHECK\_LEVEL=10 start timeout=20s OCF\_CHECK\_LEVEL=10 stop timeout=20s OCF\_CHECK\_LEVEL=10 \

meta is-managed=true migration-threshold=2 failure-timeout=240 --group voipplatform

1. Создайте ресурс пути мониторинга директорий DAHDI

pcs resource create dahdi\_repl systemd:dahdimowatch.path op monitor interval=30s OCF\_CHECK\_LEVEL=10 start timeout=20s OCF\_CHECK\_LEVEL=10 stop timeout=20s OCF\_CHECK\_LEVEL=10 \

meta is-managed=true migration-threshold=2 failure-timeout=240 --group voipplatform

1. Создайте ресурс пути мониторинга директорий медиа Asterisk

pcs resource create astmedia\_repl systemd:astmemowatch.path op monitor interval=30s OCF\_CHECK\_LEVEL=10 start timeout=20s OCF\_CHECK\_LEVEL=10 stop timeout=20s OCF\_CHECK\_LEVEL=10 \

meta is-managed=true migration-threshold=2 failure-timeout=240 --group voipplatform

1. Создайте ресурс пути мониторинга директорий конфигурации Asterisk

pcs resource create astconf\_repl systemd:astmowatch.path op monitor interval=30s OCF\_CHECK\_LEVEL=10 start timeout=20s OCF\_CHECK\_LEVEL=10 stop timeout=20s OCF\_CHECK\_LEVEL=10 \

meta is-managed=true migration-threshold=2 failure-timeout=240 --group voipplatform

1. Активируйте сервисы синхронизации конфигурации на активной ноде. Это те одноимённые путям синхронизации сервисы, которые создавались ранее.

scen httpdmowatch && scst httpdmowatch && scen othmowatch && scst othmowatch && scen fwmowatch && scst fwmowatch && scen dahdimowatch && scst dahdimowatch && scen astmemowatch && scst astmemowatch && scen astmowatch && scst astmowatch



> **( ! )** *Т.к. путями синхронизации управляет pcs, сервисы необходимо активировать и запускать вне менеджера ресурсов, ибо у них нет постоянного состояния, т.к. сервисы выполняют скрипты, которые активны лишь в момент возникновения события. Это так же реализует механизм управления синхронизацией. Пока путь неактивен, сервис не сможет выполнять операции, т.к. ничто не приводит к возникновению триггера. Таким образом, сервисы должны обслуживаться через systemd, быть активными, в том числе запускаться при старте системы автоматически. Как только происходит sw-over, пути меняют местоположение, и выполняются сервисы синхронизации с активной ноды на пассивную.*




1. Создайте ресурс httpd (apache) сервера.

pcs resource create httpd ```ocf:heartbeat:apache``` port="80" configfile="/etc/httpd/conf/httpd.conf" statusurl="http://127.0.0.1/test/index.html" op monitor interval=10s timeout=20s OCF\_CHECK\_LEVEL=5 \

meta is-managed=true migration-threshold=2 failure-timeout=240 --group voipplatform



> **( ! )** *Как описывалось ранее в главе **“Настройка HTTPD (Apache)”**, сервер преднастроен для ведения логирования вне systemd, так же создана тестовая страница для проверки статуса сервера агентом ресурсов **```ocf:heartbeat:apache```**. Порт мониторинга – 80. Проверка доступности сервера осуществляется через адрес localhost. Данный ресурс так же находится в группе **“voipplatform”.***




1. Создайте ресурс DAHDI.

pcs resource create dahdi lsb:dahdi op force-reload timeout=30s OCF\_CHECK\_LEVEL=10 monitor interval=12s timeout=21s OCF\_CHECK\_LEVEL=10 restart timeout=21s OCF\_CHECK\_LEVEL=10 start timeout=21s OCF\_CHECK\_LEVEL=10 stop timeout=21s OCF\_CHECK\_LEVEL=10 \

meta is-managed=true migration-threshold=2 failure-timeout=60 --group voipplatform





> **( ! )** *В рамках pcs для DAHDI использован провайдер lsb, т.к. DAHDI, фактически, это драйвер-приложение, и это наиболее верный путь для того, чтобы им управлять в рамках кластера.*



1. Создайте ресурс VIP (Virtual IP), который будет использоваться для обработки трафика.

pcs resource create vip ```ocf:heartbeat:IPaddr2``` ip=192.168.88.222 cidr\_netmask=24 op monitor interval=6s timeout=20s OCF\_CHECK\_LEVEL=3 \

meta is-managed=true migration-threshold=2 failure-timeout=240 --group voipplatform



> **( ! )** *Для агента VIP не рекомендуется явно указывать network-interface. Это необходимо, если у Вас несколько интерфейсов и адрес, в случае, отказа сетевого интерфейса, перемещался на другой доступный интерфейс. Это требуется не всегда, потому используйте подходящий Вам вариант только, если знаете, что делаете. VIP назначается в качестве secondary ip на активный сетевой интерфейс активной ноды.*




1. Создайте агент ресурса asterisk с провайдером heartbeat.

pcs resource create asterisk ```ocf:heartbeat:asterisk``` user="asterisk" group="asterisk" monitor\_sipuri="sip:ha.ping@192.168.88.222:5060" op monitor interval=10s timeout=15s OCF\_CHECK\_LEVEL=5 start timeout=60s OCF\_CHECK\_LEVEL=10 stop timeout=60s OCF\_CHECK\_LEVEL=10 \

meta is-managed=true migration-threshold=2 failure-timeout=130 --group voipplatform



> **( ! )** *Агент **```ocf:heartbeat:asterisk```** использует **sip-uri** схему для мониторинга доступности сервера, помимо проверки статуса приложения в системе. Для проверки по sip-uri используется приложение sipsak, которое заранее должно быть установлено в системе. Для тестирования Asterisk по SIP OPTIONS можно заранее выполнить команду* sipsak –s sip:ha.ping@192.168.88.222:5060*, которая, фактически, выполняется агентом **```ocf:heartbeat:asterisk```**. Т.к. в главе “Подготовка системы” опция сервера bindaddress была изменена на значение VIP адреса, проверку по OPTIONS следует осуществлять именно через VIP адрес. В противном случае мониторинг sip-uri не сработает.*




1. Создайте ресурс FreePBX с провайдером systemd

pcs resource create freepbx systemd:freepbx op monitor interval=70s timeout=140s OCF\_CHECK\_LEVEL=10 start timeout=140s OCF\_CHECK\_LEVEL=10 stop timeout=140s OCF\_CHECK\_LEVEL=10 \

meta is-managed=true migration-threshold=2 failure-timeout=240 --group voipplatform



> **( ! )** *Т.к. FreePBX являет собой веб-интерфейс управления Asterisk, нам не требуется от него ничего сверх, кроме как проверки того, что он вообще запущен и работает, т.к. он должен делать записи в базу данных и выполнять различную административную работу.*




1. Проверьте все сконфигурированные ресурсы.

pcs resource show

1. Посмотрите полную конфигурацию кластера.

pcs config


Настройка политик ограничения

1. Сконфигурируйте правило ограничения размещения мастер ресурса mariadb-master, которое гласит, что данный ресурс будет предпочитать обе ноды с одинаковым кол-вом очков. Таким образом, ресурс не будет перемещаться между нодами просто так. При загрузке он будет перемещён на ту ноду, которая быстрее загрузится.

pcs constraint location mariadb-master prefers ha1.example.com=100 ha2.example.com=100

1. Создайте аналогичное правило для клона ресурса rsync сервера.

pcs constraint location rsyncd-clone prefers ha1.example.com=100 ha2.example.com=100

1. Повторите правило для группы ресурсов voipplatform

pcs constraint location voipplatform prefers ha1.example.com=100 ha2.example.com=100

1. Сконфигурируйте правило ограничения совместного размещения ресурсов. Правило ниже гласит, что ресурс voipplatform должен размещаться на одной ноде с ресурсом mariadb-master в состоянии master.

pcs constraint colocation add voipplatform with master mariadb-master score=INFINITY

1. Для того, чтобы важные кластеризованные регулярные ресурсы могли вызывать sw-over, необходимо настроить дополнительные правила совместного размещения ресурсов. Пример одного из таких правил звучит так: Master ресурс mariadb-master должен размещаться вместе с asterisk в активном состоянии.

pcs constraint colocation add master mariadb-master with astmedia\_repl

pcs constraint colocation add master mariadb-master with astconf\_repl

pcs constraint colocation add master mariadb-master with httpd

pcs constraint colocation add master mariadb-master with asterisk

pcs constraint colocation add master mariadb-master with freepbx

На этом настройка кластера высокой доступности и отказоустойчивости завершена. Чтобы не дублировать документацию Red Hat, рекомендуем ознакомиться с главой по управлению и администрированием кластера.

</details>

**Методика тестирования HA решения**

<details>
  <summary><i>Info</i></summary>
  
После настройки всех компонентов необходимо проверить корректность параметров конфигурации и произвести тестирование. Для этого используется моделирование возможных точек и ситуаций отказа. Ниже предложена методика тестирования.

1. Базовое перемещение ресурсов на новую активную ноду. Команда ниже перемещает ресурсы кластера на новый активный мастер.

pcs resource move voipplatform ha2.example.com


1. Выключение/перезагрузка активной ноды в момент владения ресурсами.

shutdown –h now

reboot

1. Дважды убить любой процесс кластеризованного компонента, например, Asterisk, найдя его PID и выполнив kill -9 $PID, подождать, пока ресурсы кластера будут восстановлены, затем повторить нижеприведённую операцию. После этого произойдёт автоматический sw-over. Данную операцию можно повторить с другими важными ресурсами, в том числе 3 раза убить Master процесс базы MariaDB.

ps aux | grep asterisk

kill -9 $PID

1. Отключить первый активный сетевой интерфейс сервера, удостовериться, что VIP назначен на второй сетевой интерфейс, затем отключить второй сетевой интерфейс, убедившись, что владельцем ресурсов стала другая нода.

Ifdown enp0s3

ip a

Ifdown enp0s8

1. Вызвать ситуацию kernel panic на активной или пассивной ноде.

echo 1 > /proc/sys/kernel/sysrq && echo c > /proc/sysrq-trigger

</details>
