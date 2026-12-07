# Wemos D1 mini — ESP8266

**Коротко:** `vuesp.wemos-d1-mini` — прошивка Vuesp для ESP8266 (ESP-12E / Wemos D1 mini). Два входа, один выход, два PWM и ADC.

## Версии

| Компонент | Версия |
| --- | --- |
| Прошивка | `6.8.1` |
| Web | `6.8.2` |
| `vuesp-components` | `6.4.2` |
| PlatformIO env | `esp8266` |

## Возможности

- локальный web UI без облака;
- Wi-Fi AP+STA и скан сетей;
- dashboard с портами;
- настройка GPIO, безопасности и файловой системы;
- скрипты на bytecode (Script Studio);
- OTA и LittleFS.

## Порты

| GPIO | Пин ESP12E | Режим | Назначение |
| --- | --- | --- | --- |
| 4 | D2 | вход с подтяжкой | кнопка, датчик |
| 5 | D1 | вход с подтяжкой | кнопка, датчик |
| 12 | D6 | выход | реле, светодиод |
| 13 | D7 | PWM | диммер, вентилятор |
| 14 | D5 | PWM | диммер, вентилятор |
| 17 | A0 | ADC | аналоговый датчик |

GPIO 0, 1, 2, 3, 15 и 16 не используются: загрузка, UART и flash.

## Скрипты

```js
// Реле на GPIO12.
$p12 = 1;

// Кнопка на GPIO4.
on('btn_c', (gpio) => {
  if (gpio == 4) $p12 = $p12 ? 0 : 1;
});

// PWM на GPIO13.
$p13 = 128;
```

## Сборка

```bash
cd vue
npm ci
npm run build

cd ..
~/.platformio/penv/bin/pio run -e esp8266
~/.platformio/penv/bin/pio run -e esp8266 -t upload
~/.platformio/penv/bin/pio run -e esp8266 -t uploadfs
```

- прошивка: `build/esp8266/firmware.bin`;
- файловая система: `build/esp8266/littlefs.bin`.

## Ограничения

- ESP8266: один ADC (A0), без DAC.
- Питание и логика 3.3 В.
- На голом ESP-12E A0 рассчитан на 0…1 В; на платах с делителем — 0…3.3 В.
- GPIO15 при старте должен быть в низком уровне, GPIO0/2/15 влияют на загрузку.
