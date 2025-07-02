# 📌 Распиновка платы ESP32_E400M33S_BOARD

Плата ESP32_E400M33S поддерживает установку радиомодулей Ebyte **E32-400M33S** и **E22-400M33S**, а также управляемый вентилятор, светодиод и кнопки.

---

## 🖼️ Общий вид с подписями

<img src="https://raw.githubusercontent.com/Ale-maker325/ESP32_E400M33S_BOARD/main/image/Screenshot_3.jpg" width="700"/>
<img src="https://raw.githubusercontent.com/Ale-maker325/ESP32_E400M33S_BOARD/image/Screenshot_3.jpg" width="700"/>
<img src="https://raw.githubusercontent.com/Ale-maker325/ESP32_E400M33S_BOARD/main/image/Screenshot_3.jpg" width="700"/>
[[https://github.com/Ale-maker325/ESP32_E400M33S_BOARD/blob/main/image/Screenshot_3.jpg]]
[[https://github.com/Ale-maker325/ESP32_E400M33S_BOARD/main/image/Screenshot_3.jpg]]

---

## 🧩 Назначение выводов ESP32 (разъёмы платы)

| Обозначение | Назначение              |
|-------------|--------------------------|
| GP 0–5      | Кнопки, GPIO, SPI        |
| GP 12–19    | LoRa управление + SPI    |
| GP 27       | Светодиод                |
| GP 16       | Управление вентилятором  |
| GP 33–35    | Доп. GPIO                |

---

## 📡 LoRa модуль (E32/E22)

| Название | GPIO ESP32 |
|----------|------------|
| MISO     | 19         |
| MOSI     | 23         |
| SCK      | 18         |
| NSS      | 17         |
| NRST     | 14         |
| TXEN     | 12         |
| RXEN     | 13         |
| BUSY     | 26         |
| DIO1     | 25         |

> ✅ Модули E32 и E22 совместимы по распиновке и могут использоваться взаимозаменяемо.

---

## ⚡ Питание и периферия

- **Питание от USB:** 5В напрямую
- **Питание от внешнего источника:** 9–12 В → понижение до 5.2 В (TP54232)
- **Питание ESP32:** 3.3 В через стабилизатор XC6220B331MR-G
- **Вентилятор 5В:** управление через GPIO16 (MOSFET AO3414 + диод 1N4148WL)
- **Светодиод:** GPIO27
- **Кнопка RESET:** подключена к EN

---

## 📝 Примечания

- Выводы GP можно использовать для других целей при необходимости, но при этом нужно изменить прошивку.
- При длительной передаче рекомендуется активировать вентилятор охлаждения.
- Подробная информация — см. [основную страницу репозитория](https://github.com/Ale-maker325/ESP32_E400M33S_BOARD)

---

🔙 [Вернуться на главную Wiki](https://github.com/Ale-maker325/ESP32_E400M33S_BOARD/wiki)