|<p>![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 011](https://user-images.githubusercontent.com/105766933/169787022-760b5827-4ae5-4355-bbf3-669ba10ae156.png)</p>|
| :- |
|<p>**HeadStack VoIP Distro Technical Doc**</p>|
|<p>tel: +79856635077</p><p>
email: team@headstack.ru</p><p>
web: https://headstack.ru</p><p>![](Aspose.Words.e06f720e-1f38-44a6-a39e-7ec536252767.006.png)![](Aspose.Words.e06f720e-1f38-44a6-a39e-7ec536252767.007.png)</p>|

## **Содержание**

[Содержание	2](#_Toc41904651)

[Интродукция	3](#_Toc41904652)

[Требования к техническим условиям размещения VoIP платформы	4](#_Toc41904653)

[Техническое описание дистрибутива	6](#_Toc41904654)

[Минимальные системные требования	9](#_Toc41904655)

[Описание процесса установки	10](#_Toc41904656)

[Настройка системы после инсталляции	15](#_Toc41904657)

[Настройка переадресации	27](#_Toc41904658)

[Создание очереди звонков для оператора	36](#_Toc41904659)

[Описание системы удаления старых записей разговоров	40](#_Toc41904660)

[Контакты для связи и техническая поддержка	43](#_Toc41904661)

[Перечень использованных в Дистрибутиве объектов интеллектуальной собственности	44](#_Toc41904662)

[Перечень использованного в Дистрибутиве ПО, распространяемого по лицензии GNU GPL	46](#_Toc41904663)




## **Интродукция**

Данный документ описывает процесс установки дистрибутива, техническое описание решения.

Операционная система, на которой базируется дистрибутив – это CentOS 7.8, в качестве VoIP сервера использован Asterisk 16.9.0, а для максимальной простоты администрирования используется FreePBX 15.

Дистрибутив разработан с целью автоматизации развёртки VoIP платформы без участия администратора и готов к работе “из коробки”. Всё, что остаётся сделать после развёртки – это добавить абонентов, назначить им учётные данные и зарегистрировать SIP-учётные записи на SIP-терминалах.


## **Требования к техническим условиям размещения VoIP платформы**

<details>
  <summary><i>Технические условия</i></summary>

1. В случае, если телефонные линии Заказчика подключаются от внешнего оператора телефонной связи по каналам Интернет или любой удаленной системы IP-телефонии, необходимо обеспечить характеристики канала доступа в Интернет: не менее 100 кБит/с симметричного канала для каждого телефонного разговора, процент потери пакетов - не более 0,5%, сетевая флуктация (джиттер) - не более 50 мс, задержка передачи данных между IP-АТС Заказчика и оператора - не более 200 мс.
1. Подключение сетевого и серверного оборудования, задействованного для IP-телефонии через Источники Бесперебойного Питания: сервер IP-АТС, коммутатор, IP-телефоны, голосовые шлюзы.
1. Необходимо ограничить физический доступ к сетевому и серверному оборудованию системы IP-телефонии и связанными с нею компонентами третьим лицам и неквалифицированным сотрудникам.
1. Необходимо обеспечить удаленный доступ специалистам HeadStack по сети Интернет, обеспечив прохождение сетевого трафика во входящем и исходящем направлении по следующим портам: TCP:22, TCP:80, TCP:443, UDP:1194, UDP:5060 UDP:4569.
1. Для любого устройства, передающего или получающего SIP-трафик от сервера Asterisk, должен быть открыт доступ к серверу Asterisk по портам, указанным специалистом HeadStack. Список стандартных портов, используемых для SIP и RTP в дистрибутиве HeadStack - UDP:5060 5160, TCP:5060-5061 5160-5161, UDP:36600-39999, вместо перечисленных портов может понадобиться использовать любые другие порты из-за особенностей работы сетевого оборудования или VoIP-оборудования.
1. Если сервер Asterisk находится за NAT, любые порты должны быть проброшены на сервер Asterisk по просьбе специалиста HeadStack.
1. Возможность управления, в том числе, отключение механизма SIP ALG на любых маршрутизаторах, через которые проходит SIP-трафик.

</details>

## **Техническое описание дистрибутива**

<details>
  <summary><i>Техническое описание</i></summary>

1. **Сторона операционной системы:**

    **- Операционная система:** CentOS Linux release 7.8.2003

    **- Ядро операционной системы:** Linux 3.10.0-1127.el7.x86\_64

    **- Очистка жёсткого диска:** полная перед установкой с созданием дисковой метки по умолчанию, все некорректные таблицы разбиения будут стёрты

    **- Разбиение разделов жёсткого диска:** автоматическое, без LVM

    **- Поддержка систем EFI:** есть

    **- Тип файловой системы:** ext4

    **- Firewalld:** отключён по умолчанию

    **- SElinux:** отключён по умолчанию

    **- Тип инсталляции:** текстовый режим, без участия администратора

    **- Автоматическое извлечение iso после инсталляции:** применено

    **- Параметры временной зоны:** UTC+3 (Europe, Moscow)

    **- Отключена поддержка протокола IPv6** на уровне ядра для удовлетворения политики безопасности

    **- Всего rpm пакетов установлено в системе:** 904

    **- Доступные репозитории после инсталляции:** base, extras, updates

    **- Время развёртки дистрибутива:** 30-60 минут\* **в зависимости от физ. хар-к. сервера.**

    **- Образ системы:** .iso, преимущественно для виртуализации

    **- Локализация системы:** en\_US

    **- Доступные раскладки клавиатуры:** ru\_RU, en\_US, переключение alt+shift

    **- Точный объём образа в кб:** 1 675 986 КБ

1. **Параметры сети:**

    **- Сетевой интерфейс:** enp0s3

    **- Протокол запуска:** DHCP

    **- Поддержка IPv6:** отключена

    **- Статус интерфейса:** активен, доступен во время инсталляции, автозагрузка после инсталляции

    **- Имя хоста:** headstack

1. **Сторона приложений:**

    **- VoIP сервер**: Asterisk 16.9.0

    **- Поддерживаемые протоколы:*** SIP, PJSIP, IAX2

    **- Сигналинговые порты:** 5060 SIP UDP, 5060 SIP TCP, 5160 PJSIP UDP, 5160 SIP TCP, 4569 IAX2 UDP

    **- Медиа порты:** 36600:39999 RTP UDP

    **- Поддерживаемые медиатипы:** аудио, видео

    **- Поддерживаемые аудиокодеки:** g711a, g711u, g722, g729, gsm, g726

    **- Поддерживаемые видеокодеки:** h264, mpeg4, vp8, h263p, h263, h261

    **- Библиотека для обработки ISDN:** Libpri 1.6.0

    **- Драйвер для аналоговых и цифровых карт потоков:** Dahdi 2.10.0

    **- Веб-оболочка для администрирования VoIP-сервера:** FreePBX 15.0

    **- Веб-сервер:** Apache 2.4.6-93 (HTTPD)

    **- PHP:** 5.6 версии w

    **- Почтовый сервер:** Postfix 2.10.1-9

    **- База данных:** MariaDB 5.5.65

    **- Firewall Stack:** IPtables, Fail2Ban, IPset (по умолчанию без правил и вне автозапуска)

    **- Бэкап VoIP платформы:** полный на локальное хранилище (путь: /var/spool/asterisk/backups/), каждое воскресенье в 04:00, автоматическое удаление бэкапов старше 60 дней.

</details>

> **( ! )** Все пакеты, включённые в дистрибутив, являются стабильными версиями себя и доставлены исключительно из официальных репозиториев Centos 7, RHEL EPEL 7. Без использования Third-Party и прочих репозиториев.

> **( ! )** Остаток поддержки сообществом дистрибутива CentOS 7 на момент написания документации (30.05.2020) – 4 года.


## **Минимальные системные требования**

<details>
  <summary><i>Минимальные требования </i></summary>

**Разрядность:** x64 (64-bit)

**ЦП [CPU]:** Intel или AMD

**Видеоадаптер [GPU]:** интегрированный

**Винчестер [HDD/SSD/SAS]:** 20 Gb

**Оперативная память [RAM]:** 1 Gb

**Аудиокарта [AUDIO]:** любая

**Контроллер:** клавиатура, мышь

**Интернет:** широкополосный доступ не менее 1 Мбит/с

**Разрешение экрана:** 800x600

</details>













> **( ! )** Особые рекомендации: на каждое ядро процессора необходимо иметь **не менее** 1 Gb RAM.

> **( ! )** Для минимальной конфигурации без записей разговоров достаточно 20 Gb. С учётом записи рекомендуется не менее 25 Gb.
## **Описание процесса установки**

<details>
  <summary><i>Установка дистрибутива</i></summary>
Для установки дистрибутива необходимо инициализировать новую виртуальную машину в соответствии с минимальными системными требованиями, загрузить установочный образ, успешный результат отображён на **скриншоте 1**:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 012](https://user-images.githubusercontent.com/105766933/169783004-92f30609-2b8f-4d27-a2d0-fc7f4ced3afa.png)

Затем необходимо выбрать пункт **“Install HeadStack Distro with asterisk 16.9.0 & FreePBX 15”** – **скриншот 2**:


> **( ! )** Для навигации в режиме текстового терминала используются клавиши: **←** (Left arrow) **↑** (Up arrow) **→** (Right arrow) **↓** (Down arrow)

> **( ! )** Для выбора нужного пункта меню необходимо нажать клавишу “ENTER”

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 013](https://user-images.githubusercontent.com/105766933/169783257-4e21025b-bac0-46c7-8cc6-b672c690e616.png)

Далее произойдёт считывание настроек из файлов установщика, подготовка и запуск среды установки.

> **( ! )** После нажатия вышеуказанного пункта не потребуется никаких действий до завершения установки.

Процесс инициализации установщика отображён на скриншоте 3:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 014](https://user-images.githubusercontent.com/105766933/169783429-896a5c73-1701-439a-b052-6016b13b8476.png)

Процесс считывания файлов установщика на скриншоте 4:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 015](https://user-images.githubusercontent.com/105766933/169783488-4cef0e1f-6271-42d4-a3b2-162ca71dbfaf.png)

Процесс разметки дисков на скриншоте 5:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 016](https://user-images.githubusercontent.com/105766933/169783546-34361a7f-8f53-4d98-a4d0-4f477672f02d.png)

Окончание разметки диска и начало установки пакетов на скриншоте 6:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 017](https://user-images.githubusercontent.com/105766933/169783587-657ed0c0-353a-4ddc-8d9c-cebf1442b57b.png)

Подготовка скриптов постинсталляции на скриншоте 7:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 018](https://user-images.githubusercontent.com/105766933/169783636-dc68bb6d-4065-46b8-8cfc-833b9b35e50a.png)

После завершения инсталляции, система объявит приглашение входа как на скриншоте 8:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 019](https://user-images.githubusercontent.com/105766933/169783684-6093dcff-395f-4bf7-81ea-ff1c5992f1d2.png)

Произведите аутентификацию через консольный интерфейс на сервере введя логин и пароль, либо же воспользуйтесь терминальным клиентом для входа по протоколу SSH, например, Putty.

На скриншоте 9 отображена успешная аутентификация через консольный интерфейс:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 020](https://user-images.githubusercontent.com/105766933/169783816-f201e7ff-bae3-4eee-9dde-633fca610d88.png)

> **( ! )** Вводимый вами пароль, никак не отображается в поле Password. Имейте это в виду!

На этом установка дистрибутива завершена успешно.

</details>

## **Настройка системы после инсталляции**

<details>
  <summary><i>Первичная настройка</i></summary>

**Первым шагом** необходимо узнать IP адрес сервера. Это можно сделать несколькими способами: просканировать сеть сканером, либо войти на сервер через терминальный интерфейс как указано на скриншоте 10. После входа Вы увидите health баннер, на котором можно найти IP адрес сервера.

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 021](https://user-images.githubusercontent.com/105766933/169783859-aeed7c1f-ed95-4bf9-917a-06d6a6ec279b.png)

Следующий способ – воспользоваться командой ifconfig как на скриншоте 11:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 022](https://user-images.githubusercontent.com/105766933/169783930-02569606-79fa-412d-8867-728081bee6ca.png)

Либо же использовать команду ip addr show как на скриншоте 12:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 023](https://user-images.githubusercontent.com/105766933/169784053-0f3813d6-2388-4b66-ace1-50a17ee8ec72.png)

**Вторым шагом** необходимо подключиться к веб-интерфейсу FreePBX. Для этого необходимо ввести полученный из предыдущего шага IP адрес в адресную строку браузера в как на скриншоте 13 и нажать “ENTER”:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 024](https://user-images.githubusercontent.com/105766933/169784091-bf5e633f-a7d9-4b58-8e62-f8f1f701829a.png)

Если всё было сделано правильно, Вас встретит веб-интерфейс FreePBX 15 как на скриншоте 14:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 025](https://user-images.githubusercontent.com/105766933/169784144-06f22948-5e89-4a74-a40a-14157a241b7c.png)

Далее необходимо пройти аутентификацию на интерфейсе управления нажав на кнопку FreePBX Administration как на скриншоте 15:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 026](https://user-images.githubusercontent.com/105766933/169784212-e9a58a94-d2ec-4a34-a55e-beaa128dd1a9.png)

Вам откроется диалоговое окно аутентификации. Произведите вход как на скриншоте 16:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 027](https://user-images.githubusercontent.com/105766933/169784269-c70e3c62-4c82-4706-b1d1-18e04d573ffb.png)

После входа, Вам откроется интерфейс управления FreePBX 15 как на скриншоте 17:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 028](https://user-images.githubusercontent.com/105766933/169784304-11874864-896e-400b-af84-9bb022da0b98.png)

**Третьим шагом** необходимо перейти во вкладку “**Settings -> Asterisk SIP Settings”** как на скриншоте 18:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 029](https://user-images.githubusercontent.com/105766933/169784351-2b7f155c-6c22-450c-b0e5-9a5c064138e3.png)

После перехода Вы увидите следующее меню конфигурации как на скриншоте 19:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 030](https://user-images.githubusercontent.com/105766933/169784383-8c9b76c0-b7ed-4320-b842-a447361c6196.png)

Необходимо произвести настройку маршрутизируемого в интернете адреса при помощи нажатия на кнопку “**Detect Network Settings”** как на скриншоте 20, чтобы Asterisk корректно работал за NAT:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 031](https://user-images.githubusercontent.com/105766933/169784412-e9417a1e-b13e-4965-816e-a7f8079a84af.png)

После нажатия на кнопку “**Detect Network Settings”** в поле “**External Address”** должен подставиться Ваш маршрутизируемый в интернете (“белый”) IP-адрес как на скриншоте 21:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 032](https://user-images.githubusercontent.com/105766933/169784443-ac80ee88-e730-486a-a24e-e68322788c9a.png)

Для сохранения настроек, нажмите кнопку “**Submit”** как на скриншоте 22:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 033](https://user-images.githubusercontent.com/105766933/169784476-7cf2b3a7-b89e-4ffd-9981-b52c3585b586.png)

После данного действия, в правом верхнем углу экрана появится красная кнопка **“Apply Config”** как на скриншоте 23:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 034](https://user-images.githubusercontent.com/105766933/169784539-083cb5b2-7d7a-4a43-9672-976fdd7f870f.png)

Нажмите на неё, чтобы применить изменения конфигурации. В противном случае они не вступят в силу. Процесс применения конфигурации отображён на скриншоте 24:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 035](https://user-images.githubusercontent.com/105766933/169784586-7ff700fe-84f8-4f1e-9cc2-424a528908ec.png)

> **( ! )** Манипуляции с сохранением настроек путём нажатия кнопок **“Submit”** и **“Apply Config”** – обязательные мероприятия каждый раз при изменении конфигурации.

**Четвёртым шагом** необходимо перейти во вкладку **“Applications -> Extensions”** как на скриншоте 25:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 036](https://user-images.githubusercontent.com/105766933/169784625-8149780e-0750-4ede-8dd2-417ed44c6d8b.png)

После перехода Вас встретит модуль **“Extensions”** как на скриншоте 26:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 037](https://user-images.githubusercontent.com/105766933/169784661-5cd6e15c-fa07-4b90-9011-0a6b883d5b54.png)

Необходимо создать пользователей для совершения вызовов. Следуйте нижеизложенному примеру для создания пользователя с поддержкой видеосвязи.

Нажмите на кнопку **“+ Add Extension”**, затем выберите пункт **“+ Add New SIP (Legacy) [chan\_sip] Extension”** как на скриншоте 27:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 038](https://user-images.githubusercontent.com/105766933/169784698-d407d1ba-281d-49ca-88e8-de3ff37ba54a.png)

Вам откроется окно создания абонента как на скриншоте 28:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 039](https://user-images.githubusercontent.com/105766933/169784732-153b8854-907f-41c2-97aa-c2e3a1459045.png)

Во вкладке **“General”** нас интересуют параметры: **“User Extension”**, **“Display Name”**, **“Secret”**, **“Language Code”.** Остановимся на них подробнее.

**“User Extension”** – добавочный/короткий номер абонента (обязательное поле). Значение данного поля потребуется для регистрации абонента на сервере Asterisk.

**“Display Name”** – имя, которое будет отображаться на телефонном аппарате (не обязательно к заполнению).

**“Secret”** – пароль, который автоматически генерируется FreePBX’ом при создании нового абонента. Можно ввести свой пароль. Значение данного поля потребуется для регистрации абонента на сервере Asterisk.

**“Language Code”** – значение данного поля сообщает серверу: на каком языке проигрывать сообщения и аудиофайлы для этого абонента.

Заполните вышеуказанные поля, после чего переходите во вкладку Advanced как на скриншоте 29:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 040](https://user-images.githubusercontent.com/105766933/169784775-01fa598e-def3-4625-b86e-82bbc4e53c09.png)

На этой вкладке нас будут интересовать следующие поля: **“Custom Context”**, **“NAT Mode”**, **“Video Support”**, **“Deny”**, **“Permit”** и весь пункт **“Recording Options”**.

Пойдём по пунктам:

**“Custom Context” –** диалплан, разрешённый конкретному абоненту. Иными словами, это ограничение абонента в возможных направлениях вызова. В данном случае, значение должно быть **“Local”**, т.к. абоненты будут звонить только в рамках АТС.

**“NAT Mode” –** сообщаем Asterisk’у за NAT’ом абонент или нет. Если абонент в одной сети с IP-АТС, то значение должно быть **“no”**.

**“Video Support” –** поддержка видео. Значение должно быть установлено в положение **“уes”**.

**“Deny” –** запретить абоненту подключаться из следующих сетей. По умолчанию настроено 0.0.0.0/0.0.0.0, т.е. из всех сетей. В данной директиве ничего менять не нужно.

**“Permit” –** разрешить абоненту подключаться из следующих сетей. По умолчанию настроено 0.0.0.0/0.0.0.0. Настройте данное поле в соответствии с настройками Вашей сети. Это функция безопасности, упустив которую, Вы непременно пострадаете.

**“Recording Options” –** опции записи разговоров. Установите значение **“Force”** для директив **“Inbound External Calls”**, **“Outbound External Calls”**, **“Inbound Internal Calls”**, **“Outbound Internal Calls”**, если хотите, чтобы велась запись разговоров. Если нет, оставьте настройки по умолчанию.

После конфигурирования абонента во вкладке **“Advanced”** нажмите **“Submit”** и **“Apply Config”**, чтобы сохранить изменения и применить конфигурацию. Затем введите значения полей: **“User Extension”**, **“Secret”** в SIP устройство (IP-телефон, IP-домофон, софтфон) и введите адрес сервера Asterisk. После регистрации SIP-ТА, Вы можете пользоваться услугами IP-АТС.

</details>

## **Настройка переадресации**

<details>
  <summary><i>How to</i></summary>

Переадресации бывают двух видов:

1. Переадресации на внешние линии
1. Переадресации локальные

Для того, чтобы настроить переадресацию на внешние линии необходимо создать транк. Рассмотрим создание SIP-транка для подключения к внешней сети SIP-провайдера.

Переходим во вкладку Connectivity – Trunks как на скриншоте 30:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 041](https://user-images.githubusercontent.com/105766933/169784860-683efcec-5162-4040-9b9d-adf4a3eead60.png)

Далее нажимаем + Add Trunk - + Add SIP (chan\_sip) Trunk как на скриншоте 31:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 042](https://user-images.githubusercontent.com/105766933/169784906-4442cabf-87d8-4a91-bf47-66f5e15fcb47.png)

Далее прописываем имя транку для отображения во FreePBX как на скриншоте 32:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 043](https://user-images.githubusercontent.com/105766933/169784949-c1f697f7-3d8b-4dff-abae-02c1fa0a9223.png)

Следующим шагом переходим во вкладку sip-Settings – Outgoing как на скриншоте 33:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 044](https://user-images.githubusercontent.com/105766933/169784975-414e2452-df72-4f79-bb88-4988dea9d071.png)

Далее вносим данные по инструкции от Оператора связи, который будет предоставлять Вам услуги связи.

Подобного рода настройки заранее унифицировать невозможно, но более или менее универсальную схему представить можно так, как на скриншоте 34:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 045](https://user-images.githubusercontent.com/105766933/169785031-fe8d3cc7-cbb8-4a46-98d7-4a0a592b01b7.png)

В поле Trunk name вводится имя транка для самого Asterisk. Указанное имя будет отображаться в консоли Asterisk, когда Вы будете проверять статус регистрации и состояния транка.

Параметры в PEER Details регламентируют настройки транка в сторону оператора связи. Для удобства добавлю их ниже:

```
host=ip_providera
username=auth_name
secret=password
type=peer
disallow=all
allow=alaw,ulaw,g729
context=from-trunk
directmedia=no
canreinvite=no
qualify=yes
insecure=invite,port
fromuser=uri-user
fromdomain=uri-host
dtmfmode=rfc2833
```

Если транк без регистрации, то после внесения настроек во вкладке Outgoing нажимаем Submit – Apply Config.

Если транк с регистрацией, то во вкладке Incoming нужно добавить значение в поле Register String, т.е. строка регистрации.

Унифицированная схема для большинства операторов такая:

```
user:secret@host/DID
```

Вместо этих значений необходимо подставить те, что выдал провайдер, далее нажать Submit – Apply Config. В остальном, необходимо читать инструкции для каждого из операторов связи в отдельности.

После регистрации транка необходимо добавить этот транк в исходящий маршрут, т.е. в Outbound Routes. Перейдём в соответствующий модуль на FreePBX как на скриншоте 35:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 046](https://user-images.githubusercontent.com/105766933/169785110-9ae0eab1-9239-4173-aa48-823584bc0783.png)

Нас будут интересовать маршруты: Emergency, City, Mobile как на скриншоте 36:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 047](https://user-images.githubusercontent.com/105766933/169785149-4beb4766-df96-4c6c-a431-f78501dd738d.png)

Для примера разберём добавление транка в исходящий маршрут для Emergency. Нажимаем кнопку редактирования как на скриншоте 37:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 048](https://user-images.githubusercontent.com/105766933/169785196-e53ebdc7-2497-49d4-b901-a5c8de319532.png)

Далее, всё, что необходимо сделать – это в поле Trunk Sequence for Matched Routes добавить наш свежесозданный транк как на скриншотах 38, 39 и сохранить изменения:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 049](https://user-images.githubusercontent.com/105766933/169785237-3604b849-1b66-418a-b328-8f434aa1785e.png)

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 050](https://user-images.githubusercontent.com/105766933/169785274-38e8c06d-9735-463e-87db-e961ecd95b27.png)

После этого необходимо создать Custom Extension, у которого будет свой внутренний номер и строчка вызова. Перейдём в Aplications -> Extensions, после чего нажмём + Add Extension - + Add New Custom Extension как на скриншоте 40:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 051](https://user-images.githubusercontent.com/105766933/169785304-5d20ad04-d3cd-4c1d-a511-87304101f9cd.png)

Далее необходимо назначить ему внутренний номер, который не должен пересекаться с другими на АТС, например, если абонент на SIP-устройстве, для которого мы создаём переадресацию на мобильный, имеет внутренний номер 100, то для переадресуемого ext можно создать номер 0100 как на скриншоте 41:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 052](https://user-images.githubusercontent.com/105766933/169785344-99423583-06c8-4329-8f3c-0c637fac2b71.png)

После этого введите значение Display Name и перейдите во вкладку Advanced, затем в строке Dial укажите следующий параметр как на скриншоте 41:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 053](https://user-images.githubusercontent.com/105766933/169785373-7fce1eae-b4f6-4dfd-8d69-f29feeabb20a.png)

Для удобства добавлю строку здесь, затем разберём её детальнее:

```
Local/89102387778@outbound-allroutes/n

outbound-allroutes - вызов через любой маршрут, где совпадёт паттерн. Если нужно указать конкретный номер исходящего маршрута, то перейдите в Outbound Routes, выберите нужный маршрут, например, Mobile, откройте его для редактирования, затем в строке браузера посмотрите идентификационный номер маршрута как на скриншоте 42:
```

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 054](https://user-images.githubusercontent.com/105766933/169785416-02d75ac1-1914-490f-830e-b90ae8e91189.png)

После подставьте это значение вместо n. На этом с созданием переадресуемого custom ext мы закончили. Последний шаг – указать этот custom ext на нужной учётке для установки переадресации.

Для этого переходим в нужный нам ext, например, 100 и в самом конце вкладки Advanced устанавливаем параметры переадресации как на скриншоте 43:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 055](https://user-images.githubusercontent.com/105766933/169785469-e041b0a3-4af8-4266-a517-38d8972cd7ce.png)

Таким образом, No answer – действия по неответу, Busy – действия, если пользователь занят, Not Reachable – действия, если пользователь недоступен вовсе, т.е. его нет в сети, либо включена функция DND.

Для того, чтобы отрегулировать время звонка на ext 100, найдите параметр Ring Time как на скриншоте 44 и установите его в желаемое положение:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 056](https://user-images.githubusercontent.com/105766933/169785521-769a910d-f975-4078-9f9a-e457701759ab.png)

Значение Default равняется ~30 секундам.

Если необходимо создать переадресацию на локальный ext, то выберите его в выпадающем списке нужного Вам условия, т.е. для него нет необходимости в действиях выше.

</details>

## **Создание очереди звонков для оператора**
Очередь звонков может потребоваться в ситуации, когда один или несколько операторов должны будут обслуживать превосходящее число клиентов, звонки которых нельзя терять.

<details>
  <summary><i>How to</i></summary>

Для создания очереди необходимо перейти во вкладку Applications – Queues как на скриншоте 44:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 057](https://user-images.githubusercontent.com/105766933/169785583-4cbf1f8e-3e0e-4dc2-9936-e3e5e7c70890.png)

После перехода необходимо создать очередь звонков, нажав кнопку + Add Queue как на скриншоте 45:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 058](https://user-images.githubusercontent.com/105766933/169785614-12d63f87-6857-4994-9c4a-250caeadd21a.png)

Начнём с вкладки General, настройте выделенные параметры в соответствии с тем, как на скриншотах 46, 47, 48 переопределив у себя номер очереди и её имя:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 059](https://user-images.githubusercontent.com/105766933/169785660-235e24b9-2985-4a99-9e2e-ba4c02b0231f.png)

Стоит отметить, что Ring Strategy вы должны так же выбрать в зависимости от собственных потребностей. В данном примере установлено Ring All, т.е. звонить всем агентам очереди.

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 060](https://user-images.githubusercontent.com/105766933/169785694-f5688da0-dcc8-43ff-8044-1e4935437ea0.png)

Call Recording рекомендуется включить как на скриншоте, тогда в CDR будет отображаться данный звонок с прикреплённой записью разговоров.

Fail Over Destination является обязательным параметром. В данном поле можно указать, куда направить звонок, если он не был отвечен в очереди. Чтобы не указывать переадресацию на мобильный на самом ext 100, можно указать её здесь. Если здесь ничего не нужно делать, можно выставить переадресацию на голосовую почту.

Соответственно, чтобы вызов из очереди ушёл по неответу на мобильный оператора, необходимо настроить таймеры в очереди и на самом ext.

Чтобы назначить очереди агентов, которые будут заниматься обработкой звонков, необходимо перейти во вкладку Queue Agents, после чего в поле Static Agents назначить статических агентов очереди как на скриншоте 47:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 061](https://user-images.githubusercontent.com/105766933/169785719-bce07edd-4c6a-436f-8f11-7d3236f7c300.png)

100,0 – означает вызывать агента с номером 100 с нулевым приоритетом. Приоритеты полезно настраивать при выборе соответствующих стратегий обзвона очереди во вкладке General. Чтобы назначить очереди более одного агента, перейдите на новую строку и впишите туда номер следующего агента.

Для настройки таймингов очереди, перейдите во вкладку Timing & Agent Options как на скриншоте 48:

![Aspose Words d6589046-a23d-497f-bc1f-009803706cc9 062](https://user-images.githubusercontent.com/105766933/169785747-5715f522-8ee2-4f53-bf83-11269d634e2e.png)

Далее настройте тайминги в соответствии с Вашими требованиями и сохраните настройки. На этом настройка очередей завершена.

Если Вы хотите узнать больше информации по настройкам FreePBX, рекомендую обращаться к документации проекта FreePBX и их Wiki.

</details>

## **Описание системы удаления старых записей разговоров**
За удаление старых записей разговоров отвечает скрипт, расположенный по адресу /etc/cron.weekly/delete\_old\_rec.sh. Для автоматического запуска скрипта используется cron – планировщик задач в Linux. В данном случае, скрипт лежит в папке cron.weekly, что говорит о том, что все задачи, находящиеся в этой папке, будут исполняться раз в неделю.

<details>
  <summary><i>Описание работы скрипта</i></summary>

 1. Для начала работы необходимо в самом файле скрипта определить переменную **$NDATE**, которая хранит в себе значение необходимого возраста файлов под удаление. Акцентирую Ваше внимание на том, что данное число рассматривается со знаком **строго больше**. Скрипт будет искать файлы, возраст которых будет **строго больше** значения, указанном в переменной **$NDATE**. По умолчанию значение в переменной равняется 40 дням.
 1. Дополнительно в файле скрипта следует определить переменную **$MAILTO**, которая хранит в себе адрес e-mail, на который скрипт будет высылать cleanup alert с информацией об удалении. Переменную необходимо раскомментировать, т.е. удалить символ #, стоящий перед ней, после чего вместо mail@example.com вписать необходимый адрес электронной почты.
 1. Скрипт проверяет наличие директории /var/spool/asterisk/monitor/. Если таковая отсутствует, выполнение прерывается с кодом 1. Если присутствует, то выполнение продолжается.
 1. Следующим шагом скрипт проверяет наличие старых файлов. Если файлы найдены, то они удаляются, если нет, выполнение прерывается с кодом 1.
 1. После чего скрипт производит поиск пустых директорий. Если таковые найдены, он их удалит, если нет, выполнение продолжается.
 1. Скрипт проверяет статус почтового сервера Postfix. Если Postfix не активен, он активирует его и добавляет в автозагрузку, затем проверяет ещё раз, если по каким-то причинам поднять сервис не удалось, он выведет ошибку, но продолжит исполнение, если удалось, продолжит исполнение.
 1. На заключительном этапе работы скрипт проверяет статус удаления старых файлов и пустых директорий. Если количество файлов и директорий после удаления равно 0, то скрипт обновит права на доступ к директории для пользователя asterisk и направит сформированную информацию на почту со статусом “**all old conversation records and empty directories have been deleted and we already have new conversations**”. Если количество файлов равно нулю, а количество директорий больше, либо равно одному, то скрипт зачистит оставшиеся директории, выполнит проверку, после чего, если останутся пустые директории, то он направит следующее сообщение: “**WARNING!!! all old conversation records were deleted, but an error occurred while deleting empty directories. Check the script settings and directory: /var/spool/asterisk/monitor/**”, если нет, то направит сообщение на электронную почту с сообщением “**all old conversation records and empty directories have been deleted and while no new conversation records have been found**”. В противном случае он пришлёт следующее сообщение: “**all old conversation records were deleted, but an error occurred while deleting empty directories. Check the script settings and directory: /var/spool/asterisk/monitor/**”. В случае, если скрипт по каким-то причинам не сможет корректно выполниться, то он пришлёт на почту письмо “**ALARM!!! We have a problem! Old conversation records and empty directories have not been deleted! Сheck script settings and directory immediately: /var/spool/asterisk/monitor/**”

</details>

```
# Редактирование скрипта:
# Для того, чтобы отредактировать скрипт, воспользуйтесь любым редактором, доступным на сервере: vi, vim, nano или mc, и укажите путь к файлу скрипта “/etc/cron.weekly/delete_old_rec.sh”. Для примера, полная команда выглядит так (я использую только vi):
# Переопределите нужным образом переменные $NDATE и $MAILTO, в соответствии с описанием в документации.

vi /etc/cron.weekly/delete_old_rec.sh.
```

## **Контакты для связи и техническая поддержка**
```
тел.: +79856635077

эл. почта: team@headstack.ru

сайт: https://headstack.ru

What’s App: +79856635077

Telegram: @headstack
```

## **Перечень использованных в Дистрибутиве объектов интеллектуальной собственности**

<details>
  <summary><i>Содержание образа .iso по пути /dev/cdrom/</i></summary>

 1. Файл ks.cfg
 1. Файл ks-efi.cfg

</details>

<details>
  <summary><i>Содержание образа .iso по пути /dev/cdrom/init\_scripts/:</i></summary>

 1. Файл 0\_move\_src.sh

</details>

<details>
  <summary><i>Содержание образа .iso по пути /dev/cdrom/init\_scripts/configs/</i></summary>

 1. Файл .bashrc
 1. Файл issue.net

</details>

<details>
  <summary><i>Содержание образа .iso по пути /dev/cdrom/init\_scripts/configs/fail2ban\_extras/</i></summary>

 1. Файл asterisk.conf
 1. Файл freepbx-auth.conf
 1. Файл jail.local
 1. Файл openvpn.conf

</details>

<details>
  <summary><i>Содержание образа .iso по пути /dev/cdrom/init\_scripts/services/</i></summary>

 1. Файл 0\_preparing\_sys.sh
 1. Файл 1\_install\_postfix.sh
 1. Файл 2\_start\_mariadb.sh
 1. Файл 3\_install\_sipsak.sh
 1. Файл 4\_install\_libedit.sh
 1. Файл 5\_install\_dahdi.sh
 1. Файл 6\_install\_libpri.sh
 1. Файл 7\_install\_asterisk.sh
 1. Файл 8\_install\_httpd.sh
 1. Файл 9\_install\_freepbx.sh
 1. Файл 10\_edit\_voip\_config.sh
 1. Файл 11\_install\_mariadb.sh
 1. Файл 12\_db\_fpbx\_config.sh
 1. Файл 13\_system\_cleaner.sh

</details>

<details>
  <summary><i>Содержание образа .iso по пути /dev/cdrom/syscripts/</i></summary>

 1. Файл dynmotd.sh
 1. Файл fw\_iptables.sh
 1. Файл delete\_old\_rec.sh
 1. Файл mdb

</details>


## **Перечень использованного в Дистрибутиве ПО, распространяемого по лицензии GNU GPL**

<details>
  <summary>Перечень свободно распространяемого ПО</summary>

 > - abrt
 > - abrt-addon-ccpp
 > - abrt-addon-kerneloops
 > - abrt-addon-pstoreoops
 > - abrt-addon-python
 > - abrt-addon-vmcore
 > - abrt-addon-xorg
 > - abrt-cli
 > - abrt-console-notification
 > - abrt-dbus
 > - abrt-libs
 > - abrt-python
 > - abrt-retrace-client
 > - abrt-tui
 > - acl
 > - adobe-mappings-cmap
 > - adobe-mappings-cmap-deprecated
 > - adobe-mappings-pdf
 > - aic94xx-firmware
 > - aide
 > - alsa-firmware
 > - alsa-lib
 > - alsa-lib-devel
 > - alsa-tools-firmware
 > - apr
 > - apr-util
 > - arp-scan
 > - at
 > - atk
 > - atk-devel
 > - atop
 > - attr
 > - audiofile
 > - audiofile-devel
 > - audit
 > - audit-libs
 > - augeas-libs
 > - authconfig
 > - autoconf
 > - automake
 > - avahi
 > - avahi-autoipd
 > - avahi-libs
 > - basesystem
 > - bash
 > - bash-completion
 > - bc
 > - bind-export-libs
 > - bind-libs
 > - bind-libs-lite
 > - bind-license
 > - bind-utils
 > - binutils
 > - binutils-devel
 > - biosdevname
 > - bison
 > - blktrace
 > - bluez-libs
 > - bluez-libs-devel
 > - boost-date-time
 > - boost-iostreams
 > - boost-random
 > - boost-system
 > - boost-thread
 > - bpftool
 > - bridge-utils
 > - btrfs-progs
 > - byacc
 > - bzip2
 > - bzip2-libs
 > - ca-certificates
 > - cairo
 > - cairo-devel
 > - c-ares
 > - centos-indexhtml
 > - centos-logos
 > - centos-release
 > - chkconfig
 > - chrony
 > - codec2
 > - codec2-devel
 > - coolkey
 > - coreutils
 > - corosync
 > - corosynclib
 > - corosynclib-devel
 > - cpio
 > - cpp
 > - cpptest
 > - cracklib
 > - cracklib-dicts
 > - crda
 > - createrepo
 > - cronie
 > - cronie-anacron
 > - crontabs
 > - cryptsetup
 > - cryptsetup-libs
 > - cscope
 > - ctags
 > - cups-libs
 > - curl
 > - cyrus-sasl
 > - cyrus-sasl-devel
 > - cyrus-sasl-lib
 > - cyrus-sasl-plain
 > - dbus
 > - dbus-glib
 > - dbus-libs
 > - dbus-python
 > - dejavu-fonts-common
 > - dejavu-sans-fonts
 > - deltarpm
 > - desktop-file-utils
 > - device-mapper
 > - device-mapper-event
 > - device-mapper-event-libs
 > - device-mapper-libs
 > - device-mapper-multipath
 > - device-mapper-multipath-libs
 > - device-mapper-persistent-data
 > - dhclient
 > - dhcp-common
 > - dhcp-libs
 > - diffstat
 > - diffutils
 > - dmidecode
 > - dmraid
 > - dmraid-events
 > - dnsmasq
 > - dosfstools
 > - doxygen
 > - dracut
 > - dracut-config-rescue
 > - dracut-fips
 > - dracut-network
 > - dwz
 > - dyninst
 > - e2fsprogs
 > - e2fsprogs-libs
 > - ebtables
 > - ed
 > - efibootmgr
 > - efivar-libs
 > - elfutils
 > - elfutils-default-yama-scope
 > - elfutils-devel
 > - elfutils-libelf
 > - elfutils-libelf-devel
 > - elfutils-libs
 > - emacs-filesystem
 > - esc
 > - ethtool
 > - expat
 > - expat-devel
 > - expect
 > - fail2ban
 > - fail2ban-firewalld
 > - fail2ban-sendmail
 > - fail2ban-server
 > - fcoe-utils
 > - fftw
 > - fftw-devel
 > - fftw-libs
 > - fftw-libs-double
 > - fftw-libs-long
 > - fftw-libs-single
 > - file
 > - file-libs
 > - filesystem
 > - findutils
 > - fipscheck
 > - fipscheck-lib
 > - firewalld
 > - firewalld-filesystem
 > - flac-libs
 > - flex
 > - fontconfig
 > - fontconfig-devel
 > - fontpackages-filesystem
 > - fprintd
 > - fprintd-pam
 > - freetds
 > - freetds-devel
 > - freetds-libs
 > - freetype
 > - freetype-devel
 > - fribidi
 > - fribidi-devel
 > - fxload
 > - gawk
 > - gcc
 > - gcc-c++
 > - gcc-gfortran
 > - gd
 > - gdb
 > - gdbm
 > - gdbm-devel
 > - gdisk
 > - gdk-pixbuf2
 > - gdk-pixbuf2-devel
 > - genisoimage
 > - GeoIP
 > - geoipupdate
 > - gettext
 > - gettext-common-devel
 > - gettext-devel
 > - gettext-libs
 > - git
 > - glib2
 > - glib2-devel
 > - glibc
 > - glibc-common
 > - glibc-devel
 > - glibc-headers
 > - glibmm24
 > - glib-networking
 > - gl-manpages
 > - gmime
 > - gmime-devel
 > - gmp
 > - gmp-devel
 > - gnupg2
 > - gnutls
 > - gnutls-c++
 > - gnutls-dane
 > - gnutls-devel
 > - gobject-introspection
 > - gpgme
 > - gpm-libs
 > - graphite2
 > - graphite2-devel
 > - graphviz
 > - grep
 > - groff-base
 > - grub2
 > - grub2-common
 > - grub2-efi-ia32
 > - grub2-efi-x64
 > - grub2-pc
 > - grub2-pc-modules
 > - grub2-tools
 > - grub2-tools-extra
 > - grub2-tools-minimal
 > - grubby
 > - gsettings-desktop-schemas
 > - gsm
 > - gsm-devel
 > - gtk2
 > - gtk2-devel
 > - gtk-update-icon-cache
 > - gzip
 > - hardlink
 > - harfbuzz
 > - harfbuzz-devel
 > - harfbuzz-icu
 > - hesiod
 > - hicolor-icon-theme
 > - hmaccalc
 > - hostname
 > - htop
 > - httpd
 > - httpd-tools
 > - hunspell
 > - hunspell-en
 > - hunspell-en-GB
 > - hunspell-en-US
 > - hwdata
 > - iftop
 > - indent
 > - info
 > - initscripts
 > - intltool
 > - iotop
 > - iproute
 > - iprutils
 > - ipset
 > - ipset-devel
 > - ipset-libs
 > - iptables
 > - iptables-services
 > - iputils
 > - irqbalance
 > - iscsi-initiator-utils
 > - iscsi-initiator-utils-iscsiuio
 > - ivtv-firmware
 > - iw
 > - iwl1000-firmware
 > - iwl100-firmware
 > - iwl105-firmware
 > - iwl135-firmware
 > - iwl2000-firmware
 > - iwl2030-firmware
 > - iwl3160-firmware
 > - iwl3945-firmware
 > - iwl4965-firmware
 > - iwl5000-firmware
 > - iwl5150-firmware
 > - iwl6000-firmware
 > - iwl6000g2a-firmware
 > - iwl6000g2b-firmware
 > - iwl6050-firmware
 > - iwl7260-firmware
 > - iwl7265-firmware
 > - jack-audio-connection-kit
 > - jack-audio-connection-kit-devel
 > - jansson
 > - jansson-devel
 > - jasper-libs
 > - jbigkit-libs
 > - json-c
 > - kbd
 > - kbd-legacy
 > - kbd-misc
 > - kernel
 > - kernel-debug-devel
 > - kernel-devel
 > - kernel-headers
 > - kernel-tools
 > - kernel-tools-libs
 > - kexec-tools
 > - keyutils-libs
 > - keyutils-libs-devel
 > - kmod
 > - kmod-kvdo
 > - kmod-libs
 > - kpartx
 > - kpatch
 > - krb5-devel
 > - krb5-libs
 > - langtable
 > - langtable-data
 > - langtable-python
 > - lcms2
 > - ldns
 > - ledmon
 > - less
 > - libacl
 > - libaio
 > - libao
 > - libassuan
 > - libasyncns
 > - libattr
 > - libblkid
 > - libcap
 > - libcap-ng
 > - libc-client
 > - libcgroup
 > - libcom\_err
 > - libcom\_err-devel
 > - libconfig
 > - libcroco
 > - libcurl
 > - libcurl-devel
 > - libdaemon
 > - libdb
 > - libdb-devel
 > - libdb-utils
 > - libdrm
 > - libdrm-devel
 > - libdwarf
 > - libedit
 > - libedit-devel
 > - liberation-fonts-common
 > - liberation-sans-fonts
 > - libestr
 > - libevent
 > - libevent-devel
 > - libfastjson
 > - libffado
 > - libffi
 > - libfontenc
 > - libfprint
 > - libgcc
 > - libgcrypt
 > - libgcrypt-devel
 > - libgfortran
 > - libglvnd
 > - libglvnd-core-devel
 > - libglvnd-devel
 > - libglvnd-egl
 > - libglvnd-gles
 > - libglvnd-glx
 > - libglvnd-opengl
 > - libgomp
 > - libgpg-error
 > - libgpg-error-devel
 > - libgs
 > - libgudev1
 > - libhbaapi
 > - libhbalinux
 > - libical
 > - libical-devel
 > - libICE
 > - libicu
 > - libicu-devel
 > - libidn
 > - libiec61883
 > - libjpeg-turbo
 > - libkadm5
 > - libmnl
 > - libmnl-devel
 > - libmodman
 > - libmount
 > - libmpc
 > - libndp
 > - libnetfilter\_conntrack
 > - libnfnetlink
 > - libnl
 > - libnl3
 > - libnl3-cli
 > - libnotify
 > - libogg
 > - libogg-devel
 > - libpaper
 > - libpcap
 > - libpciaccess
 > - libpipeline
 > - libpng
 > - libpng-devel
 > - libproxy
 > - libpwquality
 > - libqb
 > - libqb-devel
 > - libquadmath
 > - libquadmath-devel
 > - librados2
 > - libraw1394
 > - libreport
 > - libreport-centos
 > - libreport-cli
 > - libreport-filesystem
 > - libreport-plugin-mailx
 > - libreport-plugin-mantisbt
 > - libreport-plugin-rhtsupport
 > - libreport-plugin-ureport
 > - libreport-python
 > - libreport-web
 > - libreswan
 > - librsvg2
 > - libsamplerate
 > - libseccomp
 > - libselinux
 > - libselinux-devel
 > - libselinux-python
 > - libselinux-utils
 > - libsemanage
 > - libsepol
 > - libsepol-devel
 > - libsigc++20
 > - libSM
 > - libsmartcols
 > - libsmi
 > - libsndfile
 > - libsndfile-devel
 > - libsoup
 > - libsrtp
 > - libsrtp-devel
 > - libss
 > - libssh2
 > - libsss\_idmap
 > - libsss\_nss\_idmap
 > - libstdc++
 > - libstdc++-devel
 > - libstoragemgmt
 > - libstoragemgmt-python
 > - libstoragemgmt-python-clibs
 > - libsysfs
 > - libtar
 > - libtasn1
 > - libtasn1-devel
 > - libteam
 > - libthai
 > - libtiff
 > - libtiff-devel
 > - libtirpc
 > - libtool
 > - libtool-ltdl
 > - libunistring
 > - libusal
 > - libusbx
 > - libuser
 > - libutempter
 > - libuuid
 > - libuuid-devel
 > - libverto
 > - libverto-devel
 > - libvorbis
 > - libvorbis-devel
 > - libvpx
 > - libwayland-client
 > - libwayland-server
 > - libX11
 > - libX11-common
 > - libX11-devel
 > - libXau
 > - libXau-devel
 > - libXaw
 > - libxcb
 > - libxcb-devel
 > - libXcomposite
 > - libXcomposite-devel
 > - libXcursor
 > - libXcursor-devel
 > - libXdamage
 > - libXdamage-devel
 > - libXext
 > - libXext-devel
 > - libXfixes
 > - libXfixes-devel
 > - libXft
 > - libXft-devel
 > - libXi
 > - libXi-devel
 > - libXinerama
 > - libXinerama-devel
 > - libxml2
 > - libxml++
 > - libxml2-devel
 > - libxml2-python
 > - libXmu
 > - libXpm
 > - libXrandr
 > - libXrandr-devel
 > - libXrender
 > - libXrender-devel
 > - libxshmfence
 > - libxslt
 > - libxslt-devel
 > - libXt
 > - libXtst
 > - libXxf86misc
 > - libXxf86vm
 > - libXxf86vm-devel
 > - libyaml
 > - linux-firmware
 > - lldpad
 > - lm\_sensors-devel
 > - lm\_sensors-libs
 > - logrotate
 > - lshw-B.02.18
 > - lsof
 > - lsscsi
 > - lua
 > - lua-devel
 > - lvm2
 > - lvm2-libs
 > - lynx
 > - lz4
 > - lzo
 > - m4
 > - mailcap
 > - mailx
 > - make
 > - man-db
 > - man-pages
 > - man-pages-overrides
 > - mariadb
 > - mariadb-devel
 > - mariadb-libs
 > - mariadb-server
 > - mc
 > - mdadm
 > - mesa-khr-devel
 > - mesa-libEGL
 > - mesa-libEGL-devel
 > - mesa-libgbm
 > - mesa-libGL
 > - mesa-libglapi
 > - mesa-libGL-devel
 > - microcode\_ctl
 > - mlocate
 > - ModemManager-glib
 > - mokutil
 > - mozilla-filesystem
 > - mozjs17
 > - mpfr
 > - mtr
 > - mysql-connector-odbc
 > - nano
 > - ncdu
 > - ncurses
 > - ncurses-base
 > - ncurses-devel
 > - ncurses-libs
 > - neon
 > - neon-devel
 > - net-snmp
 > - net-snmp-agent-libs
 > - net-snmp-devel
 > - net-snmp-libs
 > - nettle
 > - nettle-devel
 > - net-tools
 > - NetworkManager
 > - NetworkManager-adsl
 > - NetworkManager-bluetooth
 > - NetworkManager-glib
 > - NetworkManager-libnm
 > - NetworkManager-team
 > - NetworkManager-tui
 > - NetworkManager-wifi
 > - NetworkManager-wwan
 > - newt
 > - newt-devel
 > - newt-python
 > - nmap
 > - nmap-ncat
 > - nodejs
 > - nspr
 > - nss
 > - nss-pem
 > - nss-softokn
 > - nss-softokn-freebl
 > - nss-sysinit
 > - nss-tools
 > - nss-util
 > - ntpdate
 > - ntsysv
 > - numactl-libs
 > - openjpeg2
 > - openldap
 > - openldap-devel
 > - openscap
 > - openscap-scanner
 > - openssh
 > - openssh-clients
 > - openssh-server
 > - openssl
 > - openssl-devel
 > - openssl-libs
 > - openvpn
 > - opus
 > - os-prober
 > - p11-kit
 > - p11-kit-devel
 > - p11-kit-trust
 > - pakchois
 > - pam
 > - pam\_pkcs11
 > - pango
 > - pango-devel
 > - parted
 > - passwd
 > - patch
 > - patchutils
 > - pciutils
 > - pciutils-libs
 > - pcre
 > - pcre-devel
 > - pcsc-lite
 > - pcsc-lite-ccid
 > - pcsc-lite-libs
 > - perl
 > - perl-Business-ISBN
 > - perl-Business-ISBN-Data
 > - perl-Carp
 > - perl-Compress-Raw-Bzip2
 > - perl-Compress-Raw-Zlib
 > - perl-constant
 > - perl-Data-Dumper
 > - perl-DBD-MySQL
 > - perl-DBI
 > - perl-devel
 > - perl-Digest
 > - perl-Digest-MD5
 > - perl-Encode
 > - perl-Encode-Locale
 > - perl-Error
 > - perl-Exporter
 > - perl-ExtUtils-Install
 > - perl-ExtUtils-MakeMaker
 > - perl-ExtUtils-Manifest
 > - perl-ExtUtils-ParseXS
 > - perl-File-Listing
 > - perl-File-Path
 > - perl-File-Temp
 > - perl-Filter
 > - perl-Getopt-Long
 > - perl-Git
 > - perl-HTML-Parser
 > - perl-HTML-Tagset
 > - perl-HTTP-Cookies
 > - perl-HTTP-Daemon
 > - perl-HTTP-Date
 > - perl-HTTP-Message
 > - perl-HTTP-Negotiate
 > - perl-HTTP-Tiny
 > - perl-IO-Compress
 > - perl-IO-HTML
 > - perl-IO-Socket-IP
 > - perl-IO-Socket-SSL
 > - perl-libintl
 > - perl-libs
 > - perl-libwww-perl
 > - perl-LWP-MediaTypes
 > - perl-macros
 > - perl-Mozilla-CA
 > - perl-Net-Daemon
 > - perl-Net-HTTP
 > - perl-Net-LibIDN
 > - perl-Net-SSLeay
 > - perl-parent
 > - perl-PathTools
 > - perl-PlRPC
 > - perl-Pod-Escapes
 > - perl-podlators
 > - perl-Pod-Perldoc
 > - perl-Pod-Simple
 > - perl-Pod-Usage
 > - perl-Scalar-List-Utils
 > - perl-Socket
 > - perl-srpm-macros
 > - perl-Storable
 > - perl-TermReadKey
 > - perl-Test-Harness
 > - perl-Text-ParseWords
 > - perl-Text-Unidecode
 > - perl-Thread-Queue
 > - perl-threads
 > - perl-threads-shared
 > - perl-TimeDate
 > - perl-Time-HiRes
 > - perl-Time-Local
 > - perl-URI
 > - perl-WWW-RobotRules
 > - perl-XML-Parser
 > - php56w
 > - php56w-bcmath
 > - php56w-cli
 > - php56w-common
 > - php56w-gd
 > - php56w-intl
 > - php56w-ldap
 > - php56w-mbstring
 > - php56w-mysql
 > - php56w-odbc
 > - php56w-opcache
 > - php56w-pdo
 > - php56w-pear
 > - php56w-pecl-igbinary
 > - php56w-pecl-redis
 > - php56w-process
 > - php56w-soap
 > - php56w-xml
 > - pinentry
 > - pinfo
 > - pixman
 > - pixman-devel
 > - pkcs11-helper
 > - pkgconfig
 > - plymouth
 > - plymouth-core-libs
 > - plymouth-scripts
 > - pm-utils
 > - policycoreutils
 > - polkit
 > - polkit-pkla-compat
 > - popt
 > - popt-devel
 > - portaudio
 > - portaudio-devel
 > - postfix
 > - postgresql
 > - postgresql-devel
 > - postgresql-libs
 > - ppp
 > - procmail
 > - procps-ng
 > - psacct
 > - pth
 > - pulseaudio-libs
 > - pygobject2
 > - pygpgme
 > - pyliblzma
 > - pyparsing
 > - python
 > - python2-futures
 > - python2-rpm-macros
 > - python-augeas
 > - python-backports
 > - python-backports-ssl\_match\_hostname
 > - python-chardet
 > - python-configobj
 > - python-decorator
 > - python-deltarpm
 > - python-devel
 > - python-firewall
 > - python-gobject-base
 > - python-iniparse
 > - python-ipaddress
 > - python-kitchen
 > - python-libs
 > - python-linux-procfs
 > - python-perf
 > - python-pycurl
 > - python-pyudev
 > - python-rpm-macros
 > - python-schedutils
 > - python-setuptools
 > - python-six
 > - python-slip
 > - python-slip-dbus
 > - python-srpm-macros
 > - python-urlgrabber
 > - pyxattr
 > - PyYAML
 > - qemu-guest-agent
 > - qrencode-libs
 > - quota
 > - quota-nls
 > - radcli
 > - radcli-devel
 > - rcs
 > - rdate
 > - readline
 > - redhat-rpm-config
 > - rfkill
 > - rng-tools
 > - rootfiles
 > - rpcbind
 > - rpm
 > - rpm-build
 > - rpm-build-libs
 > - rpm-devel
 > - rpm-libs
 > - rpm-python
 > - rpm-sign
 > - rsync
 > - rsyslog
 > - satyr
 > - scap-security-guide
 > - scl-utils
 > - screen
 > - sed
 > - selinux-policy
 > - selinux-policy-targeted
 > - sendmail
 > - sendmail-cf
 > - setserial
 > - setup
 > - setuptool
 > - sg3\_utils
 > - sg3\_utils-libs
 > - sgpio
 > - shadow-utils
 > - shared-mime-info
 > - shim-x64
 > - slang
 > - slang-devel
 > - smartmontools
 > - snappy
 > - sngrep
 > - sos
 > - sox
 > - spandsp
 > - spandsp-devel
 > - speex
 > - speex-devel
 > - sqlite
 > - sqlite-devel
 > - sssd-client
 > - startup-notification
 > - strace
 > - subversion
 > - subversion-libs
 > - sudo
 > - swig
 > - sysstat
 > - systemd
 > - systemd-libs
 > - systemd-python
 > - systemd-sysv
 > - systemtap
 > - systemtap-client
 > - systemtap-devel
 > - systemtap-runtime
 > - systemtap-sdt-devel
 > - sysvinit-tools
 > - t1lib
 > - tar
 > - tcl
 > - tcpdump
 > - tcp\_wrappers
 > - tcp\_wrappers-devel
 > - tcp\_wrappers-libs
 > - tcsh
 > - teamd
 > - telnet
 > - texinfo
 > - tftp-server
 > - time
 > - tmux
 > - traceroute
 > - TRANS.TBL
 > - trousers
 > - tuned
 > - tzdata
 > - unbound-devel
 > - unbound-libs
 > - unixODBC
 > - unixODBC-devel
 > - unzip
 > - uriparser
 > - uriparser-devel
 > - urw-base35-bookman-fonts
 > - urw-base35-c059-fonts
 > - urw-base35-d050000l-fonts
 > - urw-base35-fonts
 > - urw-base35-fonts-common
 > - urw-base35-gothic-fonts
 > - urw-base35-nimbus-mono-ps-fonts
 > - urw-base35-nimbus-roman-fonts
 > - urw-base35-nimbus-sans-fonts
 > - urw-base35-p052-fonts
 > - urw-base35-standard-symbols-ps-fonts
 > - urw-base35-z003-fonts
 > - usb\_modeswitch
 > - usb\_modeswitch-data
 > - usbutils
 > - usermode
 > - ustr
 > - util-linux
 > - uuid
 > - uuid-devel
 > - uw-imap-devel
 > - vdo
 > - vim-common
 > - vim-enhanced
 > - vim-filesystem
 > - vim-minimal
 > - virt-what
 > - wavpack
 > - wget
 > - which
 > - wireshark
 > - words
 > - wpa\_supplicant
 > - xcb-util
 > - xdg-utils
 > - xfsdump
 > - xfsprogs
 > - xml-common
 > - xmlrpc-c
 > - xmlrpc-c-client
 > - xmlstarlet
 > - xorg-x11-font-utils
 > - xorg-x11-proto-devel
 > - xorg-x11-server-utils
 > - xulrunner
 > - xz
 > - xz-devel
 > - xz-libs
 > - yajl
 > - yum
 > - yum-langpacks
 > - yum-metadata-parser
 > - yum-plugin-fastestmirror
 > - yum-utils
 > - zip
 > - zlib
 > - zlib-devel
 > - libedit
 > - libpri
 > - pjproject
 > - sipsak
 > - jansson
 > - dahdi-linux-complete
 > - asterisk
 > - freepbx

</details>
