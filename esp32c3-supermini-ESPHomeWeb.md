## Прошивка через ESPHome Web

> Ця інструкція протестована на Windows 10 в браузері Chrome 128.0.6613.85

> Повинно працювати як на Mac OS, так і на Linux.


1. Натисніть кнопку BOOT на платі (вона знаходиться ліворуч, якщо розвернути плату як на [зображенні](https://github.com/SvitloPulse/esp32-firmware/wiki/esp32c3-supermini-Board)), та, утримуючи її натиснутою, підключить USB Type-C кабель до плати і до ПК.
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
1. Після завершення, відключіть пристрій від ПК, та підключіть до блоку живлення. Синій світлодіод почне блимати. Це означає, що прошивка завантажилася та очікує конфігурацію від Андроід застосунку (див. ["Налаштування за допомогою застосунку SvitloPulse"](./esp32c3-supermini-SvitloPulseConfigApp)).