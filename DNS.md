There are 4 DNS servers involved in loading a webpage:

- DNS recursor (recursive resolver)
- Root nameserver
- TLD nameserver (top level domain)
- Authoritative nameserver

При вводе адреса в адресную строку сначала проверяется кэш браузера или ОС. Если ресурс недавно посещался, то запись останется локально в кэше.
Следующий шаг - DNS resolver, распознающему DNS серверу. Обычно этот сервер находится у нашего провайдера (ISP - internet server provider). Но мы можем его поменять (на 8.8.8.8 или на 1.1.1.1). DNS resolver также ищет в своем кэше имя домена. Если находит - отвечает нам (IP-адресом искомого сайта). Если не находит - шлет запрос к корневому Root nameserver.

Root nameserver - сервер на верху DNS-иерархии. Root - не один, их множество. Root nameserver ответа не выдаст, но скажет куда обращаться за ответом. Направляет на TLD.

TLD - Top Level Domain. Домены верхнего уровня - .com, .ru, .net и т.д.
Два вида TLD:

- gTLD (generic TLD) - не привзанные к странам (.ai, .edu, .com)
- ccTDL (country code TLD) - .ru, .us, .uk
Далее сервер TLD отправляет резолвер к серверу авторитативных имен (Authoritative nameserver)
Authoritative nameserver сообщит резолверу IP искомого домена. Резолвер запишет себе в кэш IP и домен для будущих обращений

**DNS query**
Три типа запросов:

- recursive
- iterative
- inverse
**Recursive** - пришли мне IP сайта example.com
**Iterative** - пришли мне IP сайта example.com или авторитативный DNS-сервер
**Inverse** - какое доменное имя у адреса 84.252.160.0

DNS Resuorce Record, RR:
**тип записи** - для чего предназначена запись
**класс записи** - в каких сетях используется(IN - Интернет)

Типы записей для IP-адресов
A - IPv4
AAAA - IPv6

`$ nslookup -type=A www.ya.ru`
TODO: Linux CLI tools for DNS

DNS records are instructions that are created in authoritative DNS server of name servers and provide information about a domain such as what IP address it is mapping to and where the emailds for the domain name should go.

All the DNS records constitute the domain's DNS zone which is stored in a text file called a zone file on the authoritative DNS servers.

[Настроить локальный DNS](https://itgap.ru/post/lokalnyj-dns-server-na-linux):

`$ systemd-resolve --status`
Если вышла ошибка:
Failed to get global data: Unit dbus-org.freedesktop.resolve1.service not found
значит systemd-resolved не испльзуется.

Включение и настройка systemd-resolved
Запуск systemd-resolved:
`$ sudo systemctl start systemd-resolved.service`

Настроить автозапуск при загрузке:
`$ sudo systemctl enable systemd-resolved.service`

Файл конфигурации:
`$ cat /etc/systemd/resolved.conf`

Изменить строку, начинающуюся на ' #DNS= ' на следующую:
DNS=1.1.1.1 1.0.0.1
DNS=77.88.8.8 77.88.8.1
(Cloudflare Public DNS)
(Yandex DNS)

Остальные настройки на сайте

Проблемы с dig:
`$ dig ya.ru`
; <<>> DiG 9.16.37-Debian <<>> ya.ru
;; global options: +cmd
;; connection timed out; no servers could be reached

Нашел на [форуме](https://www.linux.org.ru/forum/admin/10172055) предположение, что ISP может блокировать DNS-запросы

`$ dig @208.67.222.222 -p 5353 ya.ru`
`$ dig @208.67.222.222 -p 5353 rafmio.ru`
Работает