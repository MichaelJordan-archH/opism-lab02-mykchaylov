# Лабораторна робота 2. TLS та сертифікати

| Поле | Значення |
|---|---|
| ПІБ | Михайлов Кирилл |
| Група | ІПЗ 2.01 |
| Ідентифікатор | `se-201-20` |
| Дата виконання | 20.12.2026 |
| Середовище | GitHub Codespaces, Docker (Ubuntu 24.04) |
| Версія OpenSSL | OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024) |

## Параметри варіанта

| Параметр | Значення |
|---|---|
| Віддалений сервер | `edge.se-201-20.lab` |
| Імена для сертифіката | `www.se-201-20.lab`, `blog.se-201-20.lab` |
| Ваш сервер (IP) | `10.53.1.1` |

Стенд запущено з ідентифікатором `se-201-20` та salt `opism-2026`. Перевірка запуску:

```text
OK   ACME server https://ca.lab:14000/dir
OK   se-201-20  dns=yes remote=yes nginx=yes netem=yes
```

## Завдання 1. HTTP і HTTPS у дампі трафіку

Вивід кроку 1.1:

```text
[1] 42
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
server: web
Host: edge.se-201-20.lab
SNI:
protocol: HTTP/1.1
client: 10.53.1.1
10 packets captured
10 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 80' > t1-http.txt
15:40:44.379899 IP 10.53.1.1.53598 > 10.53.0.80.80: Flags [P.], seq 1:82, ack 1, win 502, options [nop,nop,TS val 3966250389 ecr 1073529724], length 81: HTTP: GET / HTTP/1.1
.h-.?..|GET / HTTP/1.1
Host: edge.se-201-20.lab
server: web
Host: edge.se-201-20.lab
2
```

Останнє число отримано додатковою командою `grep -a -o 'edge.se-201-20.lab' t1-http.txt | wc -l`.

Вивід кроку 1.2:

```text
[1] 50
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
server: web
Host: edge.se-201-20.lab
SNI: edge.se-201-20.lab
protocol: HTTP/2.0 TLSv1.3
client: 10.53.1.1
22 packets captured
22 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t1-https.txt
0
1
```

| Що шукали в дампі | HTTP | HTTPS |
|---|---|---|
| рядок запиту `GET /` | Видно | Не видно |
| заголовок `Host` | Видно | Не видно |
| тіло відповіді (`server: web`) | Видно | Не видно |
| ім'я віддаленого сервера (кількість входжень) | 2 | 1 |

1. Ім'я сервера передається в повідомленні ClientHello, у розширенні server_name (SNI). На цьому етапі воно ще не зашифроване.
2. При HTTP рукостискання TLS відсутнє, тому поле SNI порожнє. При HTTPS сервер отримує ім'я з ClientHello. Заголовок Host є частиною HTTP, а не TLS.
3. Протокол узгоджено через ALPN під час рукостискання TLS. Сервер і клієнт обрали h2, тому в тілі відповіді видно HTTP/2.0.

## Завдання 2. Рукостискання по записах

Вивід кроку 2.1 (TLS 1.3):

```text
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=329
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=118
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    EncryptedExtensions, Length=15
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Certificate, Length=984
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    CertificateVerify, Length=75
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Alert (21)
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
ALPN protocol: h2
Verify return code: 0 (ok)
```

Вивід кроку 2.2 (TLS 1.2):

```text
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=224
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=74
Received Record
  Content Type = Handshake (22)
    Certificate, Length=979
Received Record
  Content Type = Handshake (22)
    ServerKeyExchange, Length=111
Received Record
  Content Type = Handshake (22)
    ServerHelloDone, Length=0
Sent Record
  Content Type = Handshake (22)
    ClientKeyExchange, Length=33
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = Handshake (22)
    Finished, Length=12
Received Record
  Content Type = Handshake (22)
    NewSessionTicket, Length=214
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = Handshake (22)
    Finished, Length=12
Received Record
  Content Type = ApplicationData (23)
Sent Record
  Content Type = Alert (21)
New, TLSv1.2, Cipher is ECDHE-ECDSA-AES256-GCM-SHA384
ALPN protocol: h2
Verify return code: 0 (ok)
```

| № | Напрям | `Content Type` | `Inner Content Type` | Повідомлення | `Length` |
|---|---|---|---|---|---|
| 1 | К→С | Handshake (22) | — | ClientHello | 329 |
| 2 | С→К | Handshake (22) | — | ServerHello | 118 |
| 3 | С→К | ChangeCipherSpec (20) | — | ChangeCipherSpec | — |
| 4 | С→К | ApplicationData (23) | Handshake (22) | EncryptedExtensions | 15 |
| 5 | С→К | ApplicationData (23) | Handshake (22) | Certificate | 984 |
| 6 | С→К | ApplicationData (23) | Handshake (22) | CertificateVerify | 75 |
| 7 | С→К | ApplicationData (23) | Handshake (22) | Finished | 48 |
| 8 | К→С | ChangeCipherSpec (20) | — | ChangeCipherSpec | — |
| 9 | К→С | ApplicationData (23) | Handshake (22) | Finished | 48 |
| 10 | К→С | ApplicationData (23) | Alert (21) | Alert | — |

Довжини в таблиці наведено за полем Length повідомлень у відфільтрованому виводі; для записів без цього поля стоїть тире.

Вивід кроків 2.3 і 2.4:

```text
      extension_type=server_name(0), length=23
        0000 - 00 15 00 00 12 65 64 67-65 2e 73 65 2d 32 30   .....edge.se-20
        000f - 31 2d 32 30 2e 6c 61 62-                          1-20.lab
      extension_type=ec_point_formats(11), length=4
[1] 66
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
22 packets captured
22 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt
TLS 1.3: 0
[1] 72
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
21 packets captured
21 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt
TLS 1.2: 2
```

| Показник | TLS 1.3 | TLS 1.2 |
|---|---|---|
| Довжина ClientHello, байт | 329 | 224 |
| Номер першого запису, тип якого спостерігач не бачить | 4 | Не приховується (зовнішній Content Type відкритий) |
| Кількість RTT від ClientHello до першого HTTP-запиту | 1 | 2 |
| Чи видно сертифікат у дампі (результат 2.4) | Ні (0) | Так (2) |
| Обраний протокол ALPN | h2 | h2 |

1. Початок шифрування видно з четвертого запису: `Content Type = ApplicationData (23)`, а OpenSSL показує внутрішній тип Handshake. Зовнішній спостерігач бачить ApplicationData, але не внутрішній тип повідомлення.
2. У TLS 1.3 клієнт одразу надсилає додаткові розширення, зокрема key_share (частка ключа для обміну). Це дозволяє узгодити ключі без додаткового RTT, який потрібен у TLS 1.2.
3. Поле складається з 2 байтів довжини списку імен, 1 байта типу імені, 2 байтів довжини імені і самих символів. Для edge.se-201-20.lab (18 символів) отримуємо 2 + 1 + 2 + 18 = 23 байти.
4. ChangeCipherSpec у TLS 1.3 використовується для сумісності зі старим мережевим обладнанням; він не перемикає ключі шифрування.

## Завдання 3. Сертифікат для власного сервера

Вивід кроків 3.1 і 3.2:

```text
Збережено /lab/tls/acme-root.crt
subject=CN = Pebble Root CA 2a9e5a
notBefore=Dec 20 15:25:42 2026 GMT
notAfter=Dec 20 15:25:42 2056 GMT
curl: (60) SSL certificate problem: self-signed certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the webpage mentioned above.
```

Вивід кроку 3.3 (останні рядки lego і рядки журналу nginx):

```text
2026/12/20 15:47:57 [INFO] [www.se-201-20.lab] acme: Trying to solve HTTP-01
2026/12/20 15:48:04 [INFO] [www.se-201-20.lab] The server validated our request
2026/12/20 15:48:04 [INFO] [blog.se-201-20.lab] acme: Trying to solve HTTP-01
2026/12/20 15:48:08 [INFO] [blog.se-201-20.lab] The server validated our request
2026/12/20 15:48:08 [INFO] [www.se-201-20.lab, blog.se-201-20.lab] acme: Validations succeeded; requesting certificates
2026/12/20 15:48:08 [INFO] Wait for certificate [timeout: 30s, interval: 500ms]
2026/12/20 15:48:08 [INFO] [www.se-201-20.lab] Server responded with a certificate.
10.53.0.10 - - [20/Dec/2026:15:47:57 +0000] "GET /.well-known/acme-challenge/N9-ik6pJiiW34XgviU0_EvVDxyRURJzETVr6h3-3Ih8 HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [20/Dec/2026:15:47:57 +0000] "GET /.well-known/acme-challenge/N9-ik6pJiiW34XgviU0_EvVDxyRURJzETVr6h3-3Ih8 HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [20/Dec/2026:15:47:57 +0000] "GET /.well-known/acme-challenge/N9-ik6pJiiW34XgviU0_EvVDxyRURJzETVr6h3-3Ih8 HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [20/Dec/2026:15:48:04 +0000] "GET /.well-known/acme-challenge/VdfHNsfvCqmof17VpAb65Q9Ez2hdry1zonFppvNI5tc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [20/Dec/2026:15:48:04 +0000] "GET /.well-known/acme-challenge/VdfHNsfvCqmof17VpAb65Q9Ez2hdry1zonFppvNI5tc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [20/Dec/2026:15:48:04 +0000] "GET /.well-known/acme-challenge/VdfHNsfvCqmof17VpAb65Q9Ez2hdry1zonFppvNI5tc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
```

Вивід кроку 3.4:

```text
subject=CN = www.se-201-20.lab
issuer=CN = Pebble Intermediate CA 7579b1
notBefore=Dec 20 15:48:08 2026 GMT
notAfter=Dec 20 15:48:07 2031 GMT
serial=1EE797AB851F88FE
X509v3 Subject Alternative Name:
    DNS:www.se-201-20.lab, DNS:blog.se-201-20.lab
subject=CN = Pebble Intermediate CA 7579b1
issuer=CN = Pebble Root CA 2a9e5a
```

Вивід кроку 3.5:

```text
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/20 15:50:06 [notice] 96#96: signal process started
curl: (60) SSL certificate problem: self-signed certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the webpage mentioned above.
Certificate chain
 0 s:CN = www.se-201-20.lab
   i:CN = Pebble Intermediate CA 7579b1
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 20 15:48:08 2026 GMT; NotAfter: Dec 20 15:48:07 2031 GMT
---
Verify return code: 21 (unable to verify the first certificate)
```

Вивід кроку 3.6:

```text
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/20 15:50:24 [notice] 104#104: signal process started
server: se-201-20 (https)
Host: www.se-201-20.lab
SNI: www.se-201-20.lab
protocol: TLSv1.3
Certificate chain
 0 s:CN = www.se-201-20.lab
   i:CN = Pebble Intermediate CA 7579b1
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 20 15:48:08 2026 GMT; NotAfter: Dec 20 15:48:07 2031 GMT
 1 s:CN = Pebble Intermediate CA 7579b1
   i:CN = Pebble Root CA 2a9e5a
   a:PKEY: rsaEncryption, 2048 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 20 15:25:42 2026 GMT; NotAfter: Dec 20 15:25:42 2056 GMT
---
Verify return code: 0 (ok)
server: se-201-20 (https)
Host: blog.se-201-20.lab
SNI: blog.se-201-20.lab
protocol: TLSv1.3
```

| Параметр | Значення |
|---|---|
| Видавець сертифіката сервера | Pebble Intermediate CA 7579b1 |
| Видавець сертифіката видавця | Pebble Root CA 2a9e5a |
| Імена в SAN | www.se-201-20.lab, blog.se-201-20.lab |
| Строк дії (від – до) | 20.12.2026 15:48:08 – 20.12.2031 15:48:07 GMT |
| Тип ключа сервера і алгоритм підпису | EC, 256 біт; RSA-SHA256 |
| Кількість сертифікатів, які надсилає сервер, у кроці 3.5 і в кроці 3.6 | 1 → 2 |

1. Центр ACME (Pebble) перевірив контроль над іменами за допомогою HTTP-01. У журналі nginx видно GET до /.well-known/acme-challenge/ з IP 10.53.0.10 і кодом 200 для обох перевірок. Рядки The server validated our request та Validations succeeded підтверджують успіх.
2. Самого кореневого сертифіката недостатньо: клієнт не отримав проміжний сертифікат, потрібний для побудови ланцюжка. OpenSSL повернув код 21. Curl одразу після перезавантаження nginx показав self-signed certificate; імовірно, запит потрапив на старий процес, але це не перевірено.
3. id-ecPublicKey означає тип відкритого ключа самого сервера (еліптичні криві), RSA-SHA256 — алгоритм, яким центр сертифікації підписав сертифікат. Це різні ключі й різні операції.
4. Після перезапуску Pebble створить новий корінь, якому старий сертифікат не відповідає. Треба знову отримати корінь, перевидати сертифікат і встановити повний ланцюжок. У реальній мережі аналогічна ситуація можлива при зміні центру сертифікації або кореня довіри.

## Завдання 4. Діагностика несправностей

Вивід кроку 4.1:

```text
=== f1.se-201-20.lab
curl: (60) SSL: no alternative certificate subject name matches target host name 'f1.se-201-20.lab'
Certificate chain
 0 s:CN = intra.se-201-20.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 20 15:25:41 2026 GMT; NotAfter: Mar 20 15:25:41 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec 20 15:25:40 2026 GMT; NotAfter: Dec 19 15:25:40 2031 GMT
---
Verify return code: 0 (ok)
=== f2.se-201-20.lab
curl: (60) SSL certificate problem: unable to get local issuer certificate
Certificate chain
 0 s:CN = f2.se-201-20.lab
   i:O = Foreign Org, CN = Foreign Intermediate CA
   v:NotBefore: Dec 20 15:25:41 2026 GMT; NotAfter: Mar 20 15:25:41 2027 GMT
 1 s:O = Foreign Org, CN = Foreign Intermediate CA
   i:O = Foreign Org, CN = Foreign Root CA
   v:NotBefore: Dec 20 15:25:40 2026 GMT; NotAfter: Dec 19 15:25:40 2031 GMT
---
Verify return code: 20 (unable to get local issuer certificate)
=== f3.se-201-20.lab
curl: (60) SSL certificate problem: certificate has expired
Certificate chain
 0 s:CN = f3.se-201-20.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Jun  3 15:25:41 2026 GMT; NotAfter: Nov 30 15:25:41 2026 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec 20 15:25:40 2026 GMT; NotAfter: Dec 19 15:25:40 2031 GMT
---
Verify return code: 10 (certificate has expired)
=== f4.se-201-20.lab
curl: (60) SSL certificate problem: self-signed certificate
Certificate chain
 0 s:CN = f4.se-201-20.lab
   i:CN = f4.se-201-20.lab
   v:NotBefore: Dec 20 15:25:41 2026 GMT; NotAfter: Mar 20 15:25:41 2027 GMT
---
Verify return code: 18 (self-signed certificate)
=== f5.se-201-20.lab
server: web, f5
Certificate chain
 0 s:CN = f5.se-201-20.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 20 15:25:41 2026 GMT; NotAfter: Mar 20 15:25:41 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec 20 15:25:40 2026 GMT; NotAfter: Dec 19 15:25:40 2031 GMT
---
Verify return code: 0 (ok)
```

| Сервер | Помилка `curl` | `Verify return code` | Яка перевірка не пройшла | Рядок виводу, що це доводить | Що має змінити власник сервера |
|---|---|---|---|---|---|
| f1 | (60) no alternative certificate subject name matches target host name | 0 | Відповідність імені | no alternative certificate subject name matches target host name 'f1.se-201-20.lab' | Отримати сертифікат із f1.se-201-20.lab у SAN |
| f2 | (60) unable to get local issuer certificate | 20 | Довіра до CA | i:O = Foreign Org, CN = Foreign Root CA | Встановити сертифікат від довіреного CA з повним ланцюжком |
| f3 | (60) certificate has expired | 10 | Строк дії | NotAfter: Nov 30 15:25:41 2026 GMT | Оновити сертифікат |
| f4 | (60) self-signed certificate | 18 | Довіра до самопідписаного сертифіката | Verify return code: 18 (self-signed certificate) | Отримати сертифікат від довіреного CA |
| f5 | Немає | 0 | Усі перевірки пройдено | server: web, f5; Verify return code: 0 (ok) | Нічого |

1. У f2 наявні два сертифікати в ланцюжку. Проміжний CA виданий Foreign Root CA, якому клієнт не довіряє. При відсутньому проміжному сертифікаті сервер надіслав би лише кінцевий сертифікат (як у 3.5).
2. На f1 OpenSSL перевіряє ланцюжок, але в наведеній команді не перевіряє ім'я хоста. Параметр -servername задає SNI, а не перевірку імені. Для такої перевірки потрібен -verify_hostname. Curl виконує обидві перевірки, тому повідомляє про невідповідність імені.
3. За умови доступності серверів усі п'ять відповіли б на curl -k. Це не вимикає шифрування, але вимикає перевірку сертифіката й імені сервера, тобто клієнт втрачає підтвердження, що з'єднується саме з потрібним сервером.

## Завдання 5. Ціна нового з'єднання

**Прогноз** до вимірювання (без урахування DNS). Скільки RTT мине до завершення кожного етапу:

| Етап | TLS 1.3, нове з'єднання | TLS 1.2, нове з'єднання | Повторне використання з'єднання |
|---|---|---|---|
| `time_connect` | 1 | 1 | 0 |
| `time_appconnect` | 2 | 3 | 0 |
| `time_starttransfer` | 3 | 4 | 1 |

Вивід кроків 5.2 і 5.3:

```text
0.061372 0.091526 0.125413 0.155802 0.155873 2 1
0.030530 0.060656 0.094475 0.124820 0.124891 2 1
0.030458 0.060646 0.094771 0.125144 0.125209 2 1
0.030465 0.060582 0.124587 0.154937 0.155003 2 1
0.030480 0.060589 0.125844 0.156235 0.156300 2 1
0.030671 0.060856 0.124932 0.155493 0.155597 2 1
0.030561 0.060737 0.094562 0.125002 0.125053 2 1
0.000014 0.000000 0.000000 0.030228 0.030303 2 0
0.000015 0.000000 0.000000 0.030526 0.030615 2 0
```

Значення часу в мілісекундах; для нових з'єднань використано медіану трьох вимірювань окремо для кожного показника.

| Запит | `namelookup` | `connect` | `appconnect` | `starttransfer` | `total` | `num_connects` |
|---|---:|---:|---:|---:|---:|---:|
| TLS 1.3, нове | 30.530 | 60.656 | 94.771 | 125.144 | 125.209 | 1 |
| TLS 1.2, нове | 30.480 | 60.589 | 124.932 | 155.493 | 155.597 | 1 |
| 5.3, перший запит | 30.561 | 60.737 | 94.562 | 125.002 | 125.053 | 1 |
| 5.3, другий запит | 0.014 | 0 | 0 | 30.228 | 30.303 | 0 |
| 5.3, третій запит | 0.015 | 0 | 0 | 30.526 | 30.615 | 0 |

RTT визначено за різницею time_connect та time_namelookup у першому запиті 5.3: 60.737 − 30.561 = 30.176 мс, тобто приблизно 30 мс. Це узгоджується з повторним запитом, час до першого байта якого становить 30.228 мс.

1. Нормування часу на RTT ≈ 30 мс (значення накопичувальні, разом із DNS):

| Запит | namelookup/RTT | connect/RTT | appconnect/RTT | starttransfer/RTT | total/RTT |
|---|---:|---:|---:|---:|---:|
| TLS 1.3, нове | 1.02 | 2.02 | 3.16 | 4.17 | 4.17 |
| TLS 1.2, нове | 1.02 | 2.02 | 4.16 | 5.18 | 5.19 |
| 5.3, перший | 1.02 | 2.02 | 3.15 | 4.17 | 4.17 |
| 5.3, другий | ≈0 | 0 | 0 | 1.01 | 1.01 |
| 5.3, третій | ≈0 | 0 | 0 | 1.02 | 1.02 |

Після віднімання DNS прогноз загалом підтверджується: TCP потребує близько одного RTT, TLS 1.3 — ще одного, TLS 1.2 — ще двох. Додаткові кілька мілісекунд можуть бути витрачені на криптографічні операції, обробку запиту й планування процесів. Для повторних запитів num_connects=0, тобто використовувалося попереднє з'єднання.

2. Навіть при кешованому записі резолвер розташований на окремому вузлі: потрібен запит і відповідь, тому витрачається близько одного RTT. Час міг би бути близько двох RTT, наприклад, при двох послідовних DNS-обмінах замість одного або повторному запиті. У першому вимірі TLS 1.3 пошук імені тривав 61.372 мс; точну причину без окремого DNS-дампу не встановлено.
3. Для оцінки лише мережевого очікування приймаємо RTT = 0.030 с та один DNS-обмін на кожне нове з'єднання:

| Варіант | Розрахунок | Час |
|---|---|---:|
| 200 нових TLS 1.3 | 200 × 4 × 0.030 | 24 с |
| 200 нових TLS 1.2 | 200 × 5 × 0.030 | 30 с |
| 200 через одне з'єднання TLS 1.3 | (4 + 199 × 1) × 0.030 | 6.09 с |

Перший запит у спільному з'єднанні включає DNS, TCP, TLS та HTTP, а інші 199 — лише HTTP. Якщо DNS уже локально кешований, без мережевого пошуку, час був би приблизно 18 с, 24 с і 6.06 с відповідно.

## Висновки

**Що виявилося несподіваним.** На кроці 3.5 curl відразу після web-reload повідомив self-signed certificate, а наступний OpenSSL уже показав новий сертифікат із видавцем Pebble Intermediate CA та кодом 21. Після встановлення проміжного сертифіката перевірка пройшла (код 0). Можлива причина різниці між двома першими перевірками — асинхронне перезавантаження nginx.

**Яке питання залишилося без відповіді.** Чому в першому вимірі TLS 1.3 time_namelookup дорівнював 0.061372, а в двох наступних — близько 0.030 с? Порівняння показало різницю приблизно в один RTT. Для встановлення конкретної причини треба проаналізувати окремий дамп DNS. Такий дамп не знімався.

## Декларація використання ШІ

Використовувалися інструменти ШІ: так.

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 | ChatGPT | Методичні матеріали та знімки екрана з виводом команд. Супровідне листування не наведено. | Допомога з адаптацією команд до варіанта, перенесенням виводу, поясненням результатів, розрахунками та оформленням звіту. Запуск команд і вимірювання виконано студентом у власному середовищі GitHub Codespaces. |
