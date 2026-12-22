\# WebGoat: Hijack a Session

\## Мета: Знайомство з Broken Access Control

Середовище : Kali Linux, Docker engine, OWASP Webgoat container.

\## Хід роботи

1. Запустила Kali Linux та Webgoat через Docker.
2. Відкрила завдання Hijack a Session у Webgoat.
3. За допомогою Burp Suite переглянула HTTP запити та hijack\_cookie.
4. <img width="1920" height="891" alt="VirtualBox_kali-linux-2026 3-virtualbox-amd64_21_12_2026_13_33_20 png 1" src="https://github.com/user-attachments/assets/6c236db8-1034-413e-aa67-0f38b03ddb71" />

   

1. Повторила запити декілька ращів і записала отримані значення cookie в mousepad.
   
<img width="1920" height="891" alt="VirtualBox_kali-linux-2026 3-virtualbox-amd64_21_12_2026_13_37_41 png 2" src="https://github.com/user-attachments/assets/bdfc0a33-9d95-443f-8509-2e0a3d5c5fe7" />
3. Порівняла значення та проаналізувала, як змінюється hijack\_cookie.Перейшла до Burp Suite intruder налаштувала тестування значень ідентифікатора сесії.
<img width="1920" height="891" alt="VirtualBox_kali-linux-2026 3-virtualbox-amd64_21_12_2026_13_44_18 png 3" src="https://github.com/user-attachments/assets/51e56c54-7d06-4f57-9529-acd23d13a013" />
5. Використовуючи Burp Suite Intruder, я провела симуляцію атаки у результаті успішно завершила завдання.

<img width="1920" height="891" alt="VirtualBox_kali-linux-2026 3-virtualbox-amd64_21_12_2026_13_48_39 png 5" src="https://github.com/user-attachments/assets/824ab787-4476-454e-b29d-9a1c9ea01be2" />

<img width="1920" height="891" alt="VirtualBox_kali-linux-2026 3-virtualbox-amd64_21_12_2026_13_51_49 png 7" src="https://github.com/user-attachments/assets/0fa438ac-f05c-4f65-a8d7-4e6c132b9d76" />




