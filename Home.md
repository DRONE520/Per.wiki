Репозиторий, занимающийся переферией.

Акустические сенсоры дрону нужны для более точного определения расстояния до цели, чтобы ошибка не превышала 2-3 см.
Используется акустический сенсор MaxBotix MB1202-000 со следующим подключением к Pixhawk 4 в разъем, поддерживайщий I2C:
![](https://ardupilot.org/copter/_images/RangeFinder_MaxBotixI2C_Pixhawk.jpg)

Сервопривод у нас Micro Servo 9g SG90 с технические характеристиками:

Рабочее напряжение: от 3V до 7.2V (Вольт)
Размеры устройства: 22mm x 11.5mm x 22.5mm
Вес: 9 грамм
Температура использования: от -30 до +60 градусов по Цельсию

![](http://robotday.ru/wp-content/uploads/2015/04/DSC_8012.jpg)

Схема подключения сервопривода:

Коричневый провод – Земля ( Ground, подключается к пину GND)
Красный провод – Питание +5 V ( подключается к пину 5V)
Желтый провод – Сигнал управления ( подключается к цифровому пину)
![](https://docs.px4.io/master/assets/img/pixhawk4_power_management_board.c1d457c8.png)
Схема подключения сервопривода.
Для управления питанием нам нужно реле как например вот тут:  
https://mcustore.ru/store/ispolnitelnye-moduli/relejnyj-modul-2-kanala-5v/?gclid=EAIaIQobChMIrJC7nPbT8wIVjxh7Ch36qA0ZEAQYASABEgKzcvD_BwE 
![](file:///home/pixhawk/%D0%98%D0%B7%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F/%D0%BA%D1%80%D0%B0%D1%81%D0%BE%D1%82%D0%B0.png)
