\# WebGoat: Hijack a Session

\## Мета: Знайомство з Broken Access Control

Середовище : Kali Linux, Docker engine, OWASP Webgoat container.

\## Хід роботи

1. Запустила Kali Linux та Webgoat через Docker.
2. Відкрила завдання Hijack a Session у Webgoat.
3. За допомогою Burp Suite переглянула HTTP запити та hijack\_cookie.

&#x20;!\[Screenshot](screenshots/VirtualBox\_kali-linux-2026.3-virtualbox-amd64\_21\_12\_2026\_13\_33\_20.png%201.png)

1. Повторила запити декілька ращів і записала отримані значення cookie в mousepad.
2. !\[Screenshot](screenshots/VirtualBox\_kali-linux-2026.3-virtualbox-amd64\_21\_12\_2026\_13\_37\_41.png%202.png)
3. Порівняла значення та проаналізувала, як змінюється hijack\_cookie.Перейшла до Burp Suite intruder налаштувала тестування значень ідентифікатора сесії.
4. !\[Screenshot](screenshots/VirtualBox\_kali-linux-2026.3-virtualbox-amd64\_21\_12\_2026\_13\_44\_18.png%203.png)
5. Використовуючи Burp Suite Intruder, я провела симуляцію атаки у результаті успішно завершила завдання.
6. !\[Screenshot](screenshots/VirtualBox\_kali-linux-2026.3-virtualbox-amd64\_21\_12\_2026\_13\_48\_39.png%205.png)
7. !\[Screenshot](screenshots/sVirtualBox\_kali-linux-2926.3-virtualbox-amd64\_21\_12\_2026\_13\_51\_49.png%207.png)



