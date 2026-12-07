# vuesp.wemos-d1-mini

Прошивка Vuesp для **ESP8266 (ESP-12E / Wemos D1 mini)**: локальный web UI, Wi-Fi, GPIO, PWM, ADC и скрипты.

- Прошивка: `6.8.1`
- Web: `6.8.2`
- PlatformIO env: `esp8266`
- `vuesp-components@6.4.2`

## Порты

| GPIO | Пин | Режим |
| --- | --- | --- |
| 4 | D2 | вход с подтяжкой |
| 5 | D1 | вход с подтяжкой |
| 12 | D6 | выход |
| 13 | D7 | PWM |
| 14 | D5 | PWM |
| 17 | A0 | ADC |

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

Подробнее: [DOCS.md](./DOCS.md).
