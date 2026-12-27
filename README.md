# Домашнее задание: Строим бонды и вланы (VLAN и Bonding/LACP)

## Цель работы
Научиться настраивать VLAN и LACP.

---

## Задание
1. В тестовой подсети `Office1` (internal-сеть `testLAN`) развернуть 4 сервера с дополнительными сетевыми интерфейсами и одинаковыми IP-адресами в пересекающихся подсетях:
   - `testClient1` — `10.10.10.254/24`
   - `testClient2` — `10.10.10.254/24`
   - `testServer1` — `10.10.10.1/24`
   - `testServer2` — `10.10.10.1/24`
2. Развести трафик между парами хостов с помощью **VLAN**:
   - **VLAN 1**: `testClient1` (`10.10.10.254`) <-> `testServer1` (`10.10.10.1`)
   - **VLAN 2**: `testClient2` (`10.10.10.254`) <-> `testServer2` (`10.10.10.1`)
3. Между `inetRouter` и `centralRouter` пробросить 2 линка (общая internal-сеть `router-net`), объединить их в интерфейс `bond0` и проверить отказоустойчивость при отключении одного из интерфейсов.
4. Оформить решение в виде кода (**Vagrant + Ansible**) и документации в репозитории GitHub.

---

## Схема сети

```text
+-------------------+                                    +-------------------+
|    inetRouter     |                                    |   centralRouter   |
|  192.168.56.10    |                                    |   192.168.56.11   |
|                   |         internal: router-net       |                   |
|   bondlink1 ------+====================================+------ bondlink1   |
|   bondlink2 ------+====================================+------ bondlink2   |
|  bond0:           |                                    |  bond0:           |
|  192.168.255.1/30 |                                    |  192.168.255.2/30 |
+-------------------+                                    +---------+---------+
                                                                   | 192.168.255.9/30
                                                                   | (office1-central)
                                                         +---------+---------+
                                                         |   office1Router   |
                                                         |  192.168.255.10   |
                                                         |   192.168.56.20   |
                                                         +-------------------+

                       internal network: testLAN (L2)
  ===========================================================================
         |                     |                     |                     |
    [vlan1: ID 1]         [vlan1: ID 1]         [vlan2: ID 2]         [vlan2: ID 2]
         |                     |                     |                     |
+--------+--------+   +--------+--------+   +--------+--------+   +--------+--------+
|   testClient1   |   |   testServer1   |   |   testClient2   |   |   testServer2   |
|  10.10.10.254   |   |   10.10.10.1    |   |  10.10.10.254   |   |   10.10.10.1    |
|  192.168.56.21  |   |  192.168.56.22  |   |  192.168.56.31  |   |  192.168.56.32  |
+-----------------+   +-----------------+   +-----------------+   +-----------------+




Описание команд и вывод проверки


1. Развёртывание и настройка стенда

bash
vagrant up
Используйте код с осторожностью.
(Для гибкого управления ресурсами хоста ВМ можно запускать поэтапно, а также задавать количество ядер через переменную окружения VM_CPUS: VM_CPUS=2 vagrant up centralRouter.)

2. Проверка изоляции VLAN в общей сети testLAN

bash
vagrant ssh testClient1 -c "ping -c 3 10.10.10.1 && ip neigh show dev vlan1"
vagrant ssh testClient2 -c "ping -c 3 10.10.10.1 && ip neigh show dev vlan2"
Используйте код с осторожностью.
Вывод проверки VLAN 1 (testClient1 -> testServer1) и VLAN 2 (testClient2 -> testServer2):
text
PING 10.10.10.1 (10.10.10.1) 56(84) bytes of data.
64 bytes from 10.10.10.1: icmp_seq=1 ttl=64 time=1.70 ms
64 bytes from 10.10.10.1: icmp_seq=2 ttl=64 time=0.884 ms
64 bytes from 10.10.10.1: icmp_seq=3 ttl=64 time=0.912 ms

--- 10.10.10.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2018ms
rtt min/avg/max/mdev = 0.884/1.165/1.699/0.377 ms
10.10.10.1 lladdr 08:00:27:22:01:02 REACHABLE

PING 10.10.10.1 (10.10.10.1) 56(84) bytes of data.
64 bytes from 10.10.10.1: icmp_seq=1 ttl=64 time=1.70 ms
64 bytes from 10.10.10.1: icmp_seq=2 ttl=64 time=0.921 ms
64 bytes from 10.10.10.1: icmp_seq=3 ttl=64 time=1.01 ms

--- 10.10.10.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2019ms
rtt min/avg/max/mdev = 0.921/1.210/1.701/0.348 ms
10.10.10.1 lladdr 08:00:27:22:02:02 REACHABLE
Используйте код с осторожностью.
(По разным MAC-адресам в таблице соседей видно, что testClient1 общается только с testServer1 (08:00:27:22:01:02, VID=1), а testClient2 — только с testServer2 (08:00:27:22:02:02, VID=2), несмотря на одинаковую IP-адресацию 10.10.10.0/24 в общей сети testLAN.)

3. Проверка отказоустойчивости bond0 при отключении одного из интерфейсов

Проверка состояния bond0 до отключения интерфейса, отключение bondlink1 во время пинга с inetRouter на centralRouter (192.168.255.2) и возврат интерфейса в работу:
bash
vagrant ssh centralRouter -c "cat /proc/net/bonding/bond0"
vagrant ssh -n inetRouter -c "ping -c 6 192.168.255.2" &
sleep 2
vagrant ssh centralRouter -c "sudo ip link set dev bondlink1 down && cat /proc/net/bonding/bond0"
wait
vagrant ssh centralRouter -c "sudo ip link set dev bondlink1 up"
Используйте код с осторожностью.
Вывод состояния bond0 до и после отключения bondlink1:
text
# Состояние до отключения (активен bondlink1):
Ethernet Channel Bonding Driver: v7.0.0-22-generic

Bonding Mode: fault-tolerance (active-backup) (fail_over_mac active)
Primary Slave: None
Currently Active Slave: bondlink1
MII Status: up
MII Polling Interval (ms): 100
Up Delay (ms): 0
Down Delay (ms): 0
Peer Notification Delay (ms): 0

Slave Interface: bondlink1
MII Status: up
Speed: 1000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: 08:00:27:11:02:01
Slave queue ID: 0

Slave Interface: bondlink2
MII Status: up
Speed: 1000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: 08:00:27:11:02:02
Slave queue ID: 0

# Состояние после отключения bondlink1 (трафик переключился на bondlink2):
Ethernet Channel Bonding Driver: v7.0.0-22-generic

Bonding Mode: fault-tolerance (active-backup) (fail_over_mac active)
Primary Slave: None
Currently Active Slave: bondlink2
MII Status: up
MII Polling Interval (ms): 100
Up Delay (ms): 0
Down Delay (ms): 0
Peer Notification Delay (ms): 0

Slave Interface: bondlink1
MII Status: down
Speed: 1000 Mbps
Duplex: full
Link Failure Count: 1
Permanent HW addr: 08:00:27:11:02:01
Slave queue ID: 0

Slave Interface: bondlink2
MII Status: up
Speed: 1000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: 08:00:27:11:02:02
Slave queue ID: 0
Используйте код с осторожностью.
(После отключения bondlink1 (MII Status: down, Link Failure Count: 1) активным слейвом автоматически стал bondlink2, а интерфейс bond0 сохранил состояние MII Status: up без разрыва связи между inetRouter и centralRouter.)

Особенности проектирования и реализации решения

• Единый стек на базе Ubuntu (ubuntu-26) и Netplan: Все 7 виртуальных машин развёрнуты из одного образа ubuntu-26, поэтому конфигурация и VLAN-подинтерфейсов, и bond0 унифицирована через декларативные YAML-шаблоны Netplan (/etc/netplan/60-vlan.yaml и /etc/netplan/60-bond0.yaml).
• Детерминированная привязка интерфейсов по MAC-адресу: В Vagrantfile каждому виртуальному адаптеру назначен фиксированный MAC-адрес, а в шаблонах Netplan используется секция match.macaddress и set-name (testlan0, bondlink1, bondlink2). Имена ключей в секции ethernets совпадают с именами в link / interfaces, что исключает ошибки валидации Netplan и зависимость от порядка именования интерфейсов ядром.
• Режим active-backup с fail-over-mac-policy: active: Виртуальные коммутаторы VirtualBox (internal network) не поддерживают протокол LACP (802.3ad) со стороны свитча и не пропускают кадры с дублирующимися MAC-адресами на нескольких портах. Использование active-backup с политикой смены MAC при переключении обеспечивает мгновенное резервирование линков в среде VirtualBox.

Заметки

• В Vagrantfile используется распаковка параметров сети **ipconf для совместимости с Vagrant 2.4.x / Ruby 3+, установлен config.vm.boot_timeout = 600 и выделено по 750 МБ ОЗУ на каждую ВМ.
• Перед отправкой в Git в .gitignore добавлена директория .vagrant/, чтобы не публиковать приватные SSH-ключи и локальное состояние виртуальных машин.

