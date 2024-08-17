<p align="center">
<img width="300" alt="Плата ESP32-C3 Super Mini" src="https://github.com/user-attachments/assets/1cb3b06c-b1b7-41f5-ad9b-fbec6a77eded" />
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

## Збірка ПЗ та прошивка ESP32-C3 Super Mini у VSCode на Windows 10

### Підготовка

1. Встановіть середовище розробки [Visual Studio Code](https://code.visualstudio.com/download)
1. Встановіть розширення [PlatformIO для Visual Studio Code](https://platformio.org/platformio-ide)
   <br/><img width="500" src="https://github.com/user-attachments/assets/cdc6c1ec-5c09-4a09-aee5-a984f450dbb6" /><br/>
1. Завантажте [архів з кодом прошивки за посиланням](https://github.com/SvitloPulse/esp32-firmware/archive/refs/heads/master.zip) на свій ПК, та розпакуйте його в окрему директорію
   <br/><img width="500" src="https://github.com/user-attachments/assets/c1d6fb31-8431-4548-b718-b5a32084abd0"/>&nbsp;<img width="500" src="https://github.com/user-attachments/assets/5fea76f7-d55d-4324-b848-989dd90e7687" /><br/>
1. У папці з кодом клацніть правою кнопкою миші по вільному місцю, і в контекстному меню оберіть пункт "Open with Code"
   <br/><img width="610" alt="Open with Code" src="https://github.com/user-attachments/assets/b98c2573-7fc4-4d96-8099-db5812fb27ad"/><br/>




