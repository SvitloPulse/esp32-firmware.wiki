<p align="center">
<img width="300" alt="Плата ESP32-C3 Super Mini" src="https://github.com/user-attachments/assets/1cb3b06c-b1b7-41f5-ad9b-fbec6a77eded" /><br/>
<img width="500" src="https://github.com/user-attachments/assets/37c22f1b-8482-4fce-9f63-45fc56cb1739"/>
<br/>
<em>Фото плати з AliExpress</em>
</p>

> Під час купівлі **будьте уважні!** Є дуже схожа версія плати з чипом **без вбудованої flash пам'яті!**
>
> Така плата не буде прошиватися!
> Попросіть продавця сфотографувати плату, щоб було добре видно маркування на чипі.

<p align="center">
<img width="400" src="https://github.com/user-attachments/assets/9de6b63a-af82-4e78-924f-4ce4e1bd6907" alt="Варіанти чипів ESP32-C3"/>
<br/>
<em>На чипах з вбудованою флеш пам'яттю більше рядочків маркування, а також присутні надписи FN4 або FH4</em>
</p>

## Основні характеристики
* Процесор: ESP32-C3, 32-бітний RISC-V однопроцесорний чип з робочою частотою до 160 MHz.
* WiFi: Підтримка 802.11b/g/n (2.4GHz), режими Station, SoftAP і SoftAP+Station.
* Bluetooth: Версія 5.0.
* Енергоспоживання: Глибокий сон – близько 3.4μA.
* Пам'ять: 400KB SRAM, 384KB ROM, вбудована 4MB Flash пам'ять.
* Розміри: Компактні габарити (22.5мм x 18мм), підходять для носимих пристроїв і невеликих проєктів.
* Широкі можливості: Підтримка AES-128/256, RSA, HMAC, цифровий підпис і безпечний запуск.
* Інтерфейси: 1xI2C, 1xSPI, 2xUART, 11xGPIO (PWM), 4xADC.

Цікавим є те, що на платі мінімум компонентів, наприклад, відсутній чип USB-UART CH340. ESP32-C3 має вбудовану підтримку USB, а при підключенні плати до ПК з Windows 10 нема потреби встановлювати драйвери як для інших модулів.

<p align="center">
<img width="700" src="https://github.com/user-attachments/assets/28cac124-09d9-4295-87a7-7a6d82ec676b" />
</p>

## Збірка та прошивка у VSCode

### Підготовка

1. Встановіть середовище розробки [Visual Studio Code](https://code.visualstudio.com/download)
1. Встановіть розширення [PlatformIO для Visual Studio Code](https://platformio.org/platformio-ide)
   <br/><img width="500" src="https://github.com/user-attachments/assets/cdc6c1ec-5c09-4a09-aee5-a984f450dbb6" /><br/>
1. Завантажте [архів з кодом прошивки за посиланням](https://github.com/SvitloPulse/esp32-firmware/archive/refs/heads/master.zip) на свій ПК, та розпакуйте його в окрему директорію
   <br/><img width="500" src="https://github.com/user-attachments/assets/c1d6fb31-8431-4548-b718-b5a32084abd0"/>&nbsp;<img width="500" src="https://github.com/user-attachments/assets/5fea76f7-d55d-4324-b848-989dd90e7687" /><br/>
1. У папці з кодом клацніть правою кнопкою миші по вільному місцю, і в контекстному меню оберіть пункт "Open with Code"
   <br/><img width="610" alt="Open with Code" src="https://github.com/user-attachments/assets/b98c2573-7fc4-4d96-8099-db5812fb27ad"/><br/>
1. Після відкриття проекту PlatformIO автоматично сконфігурує проект, і далі можна вносити зміни в конфігурацію під себе.
1. Відкрийте файл ``src/defconfig.hpp`` та відредагуйте його, вказавши свій ключ для Світлобота та параметри підключення до WiFi. Див. приклад нижче.
        
        #pragma once
        #include "config.hpp"

        #ifndef SB_SVITLOBOT_API
            #define SB_SVITLOBOT_API "https://api.svitlobot.in.ua/channelPing?channel_key="
        #endif

        #if 1
            #define SB_SVITLOBOT_KEY "<ВАШ КЛЮЧ СВІТЛОБОТА>" 
        #endif

        // When WiFi credentials are hardcoded, the device will not enter SmartConfig mode
        #if 1
            #define SB_WIFI_SSID "<НАЗВА МЕРЕЖІ WiFi 2G>"    // put your ssid here
            #define SB_WIFI_PWD "<ПАРОЛЬ МЕРЕЖІ>"      // put your password here
        #endif

        #ifndef LED_PIN
            // Valid for ESP32-C3 Super Mini Board, adjust if needed
            #define LED_PIN GPIO_NUM_8
        #endif

### Прошивка

1. Натисніть кнопку BOOT на платі (вона знаходиться ліворуч, якщо розвернути плату як на зображенні), та, утримуючи її натиснутою, підключить USB Type-C кабель до плати і до ПК.
   > Одною з поширених проблем прошивки таких плат є неякісний кабель, який призначений тільки для зарядки. Переконайтеся, що ваш  кабель підходить для передачі даних: наприклад, спробуйте підключити Андроід смартфон до ПК, та передати файл з ПК на телефон.
1. Після підключення плати до ПК, у Windows стане доступним новий пристрій - COM порт, через який і буде відбуватися прошивка. Важливо запам'ятати номер COM порта, наприклад COM9. Це знадобиться далі у VSCode. Кнопку BOOT можна відпустити, тепер плата очікує прошивки.
   <img width="700" src="https://github.com/user-attachments/assets/28cac124-09d9-4295-87a7-7a6d82ec676b" />
1. Повертаємось у VSCode. У панелі знизу оберіть COM порт плати. Список доступник COM портів з'явиться вгорі вікна.
   <img width="761" alt="image" src="https://github.com/user-attachments/assets/336cb5bb-fae9-460b-97e0-52b9553b3d57">
   <img width="687" alt="image" src="https://github.com/user-attachments/assets/0c267b66-0fc2-4da3-b678-a42daa5e026b">
1. Далі, запускаємо збірку та прошивку одним з цих способів:
   <br /><img width="568" alt="image" src="https://github.com/user-attachments/assets/966ff4cb-5241-4ddf-8573-74734838b134">   
   <img width="559" alt="image" src="https://github.com/user-attachments/assets/2d58745e-b89e-4be5-8468-29a36cc40d8e">
1. Процес збірки та прошивки може зайняти деякий час. Після закінчення, термінал в VSCode повинен виглядати якось так:
   <img width="797" alt="image" src="https://github.com/user-attachments/assets/da832ac5-e906-4c81-95d6-a127a75a00e1">
1. Одразу по закінченню прошивки плата швидко блимне 5 разів синім світлодіодом. Після успішної відправки пінгу через 1 хвилину увімкнеться синій світлодіод.


## Прошивка через ESPHome Web

> Ця інструкція протестована на Windows 10 в браузері Chrome 128.0.6613.85

> Повинно працювати як на Mac OS, так і на Linux.


1. Натисніть кнопку BOOT на платі (вона знаходиться ліворуч, якщо розвернути плату як на зображенні), та, утримуючи її натиснутою, підключить USB Type-C кабель до плати і до ПК.
   > Одною з поширених проблем прошивки таких плат є неякісний кабель, який призначений тільки для зарядки. Переконайтеся, що ваш кабель підходить для передачі даних: наприклад, спробуйте підключити Андроід смартфон до ПК, та передати файл з ПК на телефон.
1. Після підключення плати до ПК, у Windows стане доступним новий пристрій - COM порт, через який і буде відбуватися прошивка. Важливо запам'ятати номер COM порта, наприклад COM9. Це знадобиться далі у ESPHome Web. Кнопку BOOT можна відпустити, тепер плата очікує прошивки.
   <img width="700" src="https://github.com/user-attachments/assets/28cac124-09d9-4295-87a7-7a6d82ec676b" />
1. Завантажте на ПК [останній реліз прошивки Svitlo Pulse](https://github.com/svitlopulse/esp32-firmware/releases/latest/download/esp32c3-firmware-merged.bin), або будь який інший [зі сторінки релізів](https://github.com/SvitloPulse/esp32-firmware/releases), треба буде скачати bin файл.
1. Відкрийте [ESPHome Web](https://web.esphome.io/) у браузері
1. Натисніть кнопку "Connect"
   <br><img width="739" alt="image" src="https://github.com/user-attachments/assets/0a6aad40-d392-4845-91fe-a6ba506aed0d">
1. У спливаючому вікні оберіть COM порт, який відповідає підключеному пристрою, та натисніть "Connect"
   <br/><img width="739" src="https://github.com/user-attachments/assets/a5a7dd34-879f-44d7-b0e9-76c4c9df8f31"/><br/>
1. Натисніть кнопку "Install"
   <br/><img width="446" alt="image" src="https://github.com/user-attachments/assets/0658e532-b248-4fa3-b493-cf91d327abed"><br/>
1. Сторінка запропонує вам обрати файл прошивки. Оберіть прошивку Svitlo Pulse, яку ви скачали раніше та натисніть "Install"
   <br/><img width="392" alt="image" src="https://github.com/user-attachments/assets/9aed9b7b-c47e-471a-ba96-03d9b491955a"><br/>
1. Після цього, сторінка очистить пам'ять чипу та завантажить туди прошивку. Це може зайняти деякий час.
1. Після завершення, відключіть пристрій від ПК, та підключіть до блоку живлення. Синій світлодіод почне блимати. Це означає, що прошивка завантажилася та очікує конфігурацію від Андроід застосунку (див. "Налаштування за допомогою застосунку SvitloPulse" нижче).

## Налаштування за допомогою застосунку SvitloPulse

> Перед виконнанням цих пунктів - створіть свого Світлобота: зареєструйте Телеграм канал та отримайте ключ Світлобота. Див. інструкції на сайті проекту - https://svitlobot.in.ua/ 

> Під час створення власного Світлобота оберіть варіант "Через старий смартфон"

<img width="250" src="https://github.com/user-attachments/assets/8d9f39c7-8771-4e4f-bdbe-6d19fad1175c" />

1. Завантажте [поточну версію](https://github.com/SvitloPulse/config-app/releases/latest/download/app-debug.apk) застосунку зі [сторінки релізів](https://github.com/SvitloPulse/config-app/releases) та встановіть його на Android смартфон.
1. Android смартфон повинен бути підключеним до WiFi мережі 2.5 ГГц. WiFi 5 ГГц не підтримується пристроями на базі ESP32-C3.
1. Підключіть пристрій до джерела живлення.
1. Зачекайте декілька секунд. Світлодіод на платі повинен почати постійно блимати, що означає очікування налаштування.
1. Відкрийте застосунок, заповніть пароль мережі та ключ Світлобота, натисніть "Налаштувати". Налаштування займає деякий час, але не більше хвилини.
1. По завершенню конфігурації застосунок покаже сповіщення "SvitloPulse налаштовано успішно!", а пристрій перезавантажиться, і почне функціонувати.
1. Якщо WiFi мережа та ключ Світлобота вказані вірно, то вже за хвилину пристрій відправить свій перший пінг на сервер Світлобота, а ви побачите сповіщення в Телеграм.


