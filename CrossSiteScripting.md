# WebGoat: DOM-Based XSS (Injection)

## Мета роботи

Знайомство з Cross-Site Scripting (XSS)
та, як через URL можна впливати на виконання JavaScript
у браузері.

## Використані інструменти

- Kali Linux (VirtualBox)
- OWASP WebGoat
- Firefox Developer Tools
- Docker

## Хід роботи

Запустила Kali Linux та WebGoat через Docker.
Відкрила WebGoat у Firefox та перейшла до розділу
Cross-Site Scripting (XSS).

### Крок 2. Перевірка XSS за допомогою alert()

Для початку перевірила виконання JavaScript-коду
за допомогою функції `alert()`.

У результаті в браузері з'явилося спливаюче вікно
з повідомленням "XSS Test".
<img width="1920" height="891" alt="VirtualBox_kali-linux-2026 3-virtualbox-amd64_21_12_2026_20_20_46 png 1_2" src="https://github.com/user-attachments/assets/9f926af9-75aa-4f96-b817-bf80c45c0f95" />

<img width="1920" height="891" alt="VirtualBox_kali-linux-2026 3-virtualbox-amd64_21_12_2026_20_24_25 png 2_2" src="https://github.com/user-attachments/assets/c7308319-9f10-4e80-8f4e-044f175b8fb1" />

<img width="1920" height="891" alt="VirtualBox_kali-linux-2026 3-virtualbox-amd64_21_12_2026_20_29_15 png 3_2" src="https://github.com/user-attachments/assets/05c8787a-95e4-4710-9b63-84d6e1ef5a22" />

Це показало, що JavaScript-код виконався у браузері.
### Крок 3. Перевірка Reflected XSS

Далі перейшла до завдання Reflected XSS у WebGoat.

У цьому завданні перевіряла, як вебзастосунок
обробляє введені користувачем дані.

Суть Reflected XSS полягає в тому, що введений
JavaScript-код повертається у відповіді сервера
та може виконатися у браузері.

 <img width="1920" height="891" alt="VirtualBox_kali-linux-2026 3-virtualbox-amd64_21_12_2026_20_51_09 png 4_2" src="https://github.com/user-attachments/assets/060a891f-e8f1-4a2e-b387-d02fd6ea19ee" />
<img width="1920" height="891" alt="VirtualBox_kali-linux-2026 3-virtualbox-amd64_21_12_2026_20_51_46 png 5_2" src="https://github.com/user-attachments/assets/f38bf541-e440-47d8-997a-1ee65af038a3" />


### Крок 4. Identify Potential for DOM-Based XSS

У цьому завданні потрібно було знайти тестовий маршрут у JavaScript-коді WebGoat, який потенційно може бути вразливим до DOM-Based XSS.

Я відкрила Firefox Developer Tools, перейшла до вкладки Debugger і за допомогою пошуку знайшла у JavaScript-коді:

'test/:param': 'testRoute'
<img width="1920" height="891" alt="VirtualBox_kali-linux-2026 3-virtualbox-amd64_22_12_2026_07_20_04 png 7_2" src="https://github.com/user-attachments/assets/0bba7eb8-06bf-4dc2-9a91-9440cf3832c2" />

Також знайшла функцію testRoute, яка передає параметр до testHandler.

На основі цього визначила базовий маршрут:

start.mvc#test/

Ввела його у WebGoat та отримала повідомлення Correct!, що підтвердило успішне виконання завдання.

<img width="1920" height="891" alt="VirtualBox_kali-linux-2026 3-virtualbox-amd64_22_12_2026_07_19_13 png 6_2" src="https://github.com/user-attachments/assets/d64d62af-4ff9-4b42-a43f-2f09023c8a2b" />

Крок 5. Try It! DOM-Based XSS (завдання 11)

У цьому завданні потрібно було використати знайдений раніше маршрут start.mvc#test/ для перевірки вразливості DOM-Based XSS.

Я відкрила нову вкладку Firefox і через URL запустила JavaScript-функцію webgoat.customjs.phoneHome().

Після цього відкрила Console у Firefox Developer Tools, де отримала повідомлення:

Congratulations. You have successfully completed the assignment.

Також у відповіді з’явився код -839521948, який я використала для підтвердження виконання завдання у WebGoat.
<img width="1920" height="891" alt="VirtualBox_kali-linux-2026 3-virtualbox-amd64_22_12_2026_07_38_51 png 8_2" src="https://github.com/user-attachments/assets/d18fa5da-97a0-4b29-9e8c-7b5d8cd0bb24" />

Крок 6. XSS Quiz

На завершення я пройшла тест із п’яти запитань на тему Cross-Site Scripting (XSS).

Питання стосувалися основних типів XSS, зокрема Reflected XSS та Stored XSS, а також принципів виконання шкідливого коду в браузері.

Я правильно відповіла на всі запитання та успішно завершила тест.
<img width="1920" height="891" alt="VirtualBox_kali-linux-2026 3-virtualbox-amd64_22_12_2026_07_50_22 png 9_2" src="https://github.com/user-attachments/assets/e2abad09-fb23-4697-9dfe-7a97a63534ba" />

