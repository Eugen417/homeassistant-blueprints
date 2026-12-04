[![Проверка Blueprints](https://img.shields.io/github/actions/workflow/status/Eugen417/homeassistant-blueprints/ha-validate.yml?style=for-the-badge&label=Проверка%20Blueprints&logo=github)](https://github.com/Eugen417/homeassistant-blueprints/actions/workflows/ha-validate.yml)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-compatible-blue.svg?style=for-the-badge&logo=home-assistant)](https://www.home-assistant.io/)
[![Blueprint](https://img.shields.io/badge/Type-Blueprint-15A9CE.svg?style=for-the-badge)](https://www.home-assistant.io/docs/automation/using_blueprints/)
[![GitHub Stars](https://img.shields.io/github/stars/Eugen417/homeassistant-blueprints.svg?style=for-the-badge&logo=github)](https://github.com/Eugen417/homeassistant-blueprints/stargazers)
[![License](https://img.shields.io/github/license/Eugen417/homeassistant-blueprints.svg?style=for-the-badge)](https://github.com/Eugen417/homeassistant-blueprints/blob/main/LICENSE)

# 🏠 Home Assistant Blueprints by Eugen417

Коллекция чертежей (blueprints) и скриптов для Home Assistant.  
Collection of blueprints and scripts for Home Assistant.

---

## ⚡ Energy & Utility / Энергетика и ЖКУ

| File | Description | Install |
| :--- | :--- | :---: |
| [**tariff_switcher.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/energy/tariff_switcher.yaml) | **[RU]** Автоматический переключатель тарифов (2 и 3 зоны) для счетчиков коммунальных услуг (**Utility Meter**). Автоопределение названий тарифов, сверка при запуске HA и защита от случайного ручного переключения. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fenergy%2Ftariff_switcher.yaml) |
| [**kommunalnye_schetchiki_google_sheets.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/data/kommunalnye_schetchiki_google_sheets.yaml) | **[RU]** Отправка показаний счетчиков (ЖКУ) в Google Таблицы. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fdata%2Fkommunalnye_schetchiki_google_sheets.yaml) |

## 🔋 Battery & Devices / Питание и Устройства

| File | Description | Install |
| :--- | :--- | :---: |
| [**Battery_Report_V3.4_EN.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/devices/Battery_Report_V3.4_EN.yaml) | **[EN]** Detailed battery report using **Battery Notes**. Categorizes devices by level/type. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fdevices%2FBattery_Report_V3.4_EN.yaml) |
| [**Battery_Report_V3.4_RU.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/devices/Battery_Report_V3.4_RU.yaml) | **[RU]** Подробный отчет по батарейкам (**Battery Notes**). Группировка по уровню и типу. PUSH, Telegram, [VK Notify](https://github.com/Eugen417/ha_vk_notify_plus) и MAX. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fdevices%2FBattery_Report_V3.4_RU.yaml) |
| [**script_battery_plus_tg_push_report.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/script/script_battery_plus_tg_push_report.yaml) | **[RU]** Скрипт отчета в Telegram (Battery+). Разделяет на «Замена» и «Зарядка». PUSH, Telegram, [VK Notify](https://github.com/Eugen417/ha_vk_notify_plus) и MAX. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fscript%2Fscript_battery_plus_tg_push_report.yaml) |
| [**z2m_offline_detection.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/devices/z2m_offline_detection.yaml) | **[RU]** Мониторинг отвала устройств Zigbee2MQTT (Offline detection). | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fdevices%2Fz2m_offline_detection.yaml) |
| [**restart_integration_if_device_state_unknown.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/system/restart_integration_if_device_state_unknown.yaml) | **[RU]** Перезагрузка интеграции, если устройство перешло в статус `unknown` или `unavailable`. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fsystem%2Frestart_integration_if_device_state_unknown.yaml) |
| [**battery_notes_battery_replaced_ru.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/devices/battery_notes_battery_replaced_ru.yaml) | **[RU]** Блюпринт для интеграции **HA-Battery-Notes**. Автоматически обновляет дату замены, когда фиксируется увеличение уровня заряда батареи (после установки новой батарейки или зарядки аккумулятора). | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fdevices%2Fbattery_notes_battery_replaced_ru.yaml) |

## ⛅ Weather / Погода

| File | Description | Install |
| :--- | :--- | :---: |
| [**weather_smart_telegram.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/weather/weather_smart_telegram.yaml) | **[RU]** Умный отчет о погоде в Telegram, VK и MAX (базовая версия). | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fweather%2Fweather_smart_telegram.yaml) |
| [**weather_smart_3hr_meteoosadki_telegram-report.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/weather/weather_smart_3hr_meteoosadki_telegram-report.yaml) | **[RU]** Краткий погодный отчет в Telegram, [VK Notify](https://github.com/Eugen417/ha_vk_notify_plus) и MAX (прогноз каждые 3 часа + осадки). | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fweather%2Fweather_smart_3hr_meteoosadki_telegram-report.yaml) |
| [**weather_smart_3hr_meteoosadki_vk-report.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/weather/weather_smart_3hr_meteoosadki_vk-report.yaml) | **[RU]** Объединяет в себе два предыдущих, отправляет отчёт в VK мессенджер. Работает только с [VK Notify](https://github.com/Eugen417/ha_vk_notify_plus). | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fweather%2Fweather_smart_3hr_meteoosadki_vk-report.yaml) |

## 📊 Notifications & Data / Уведомления и Данные

| File | Description | Install |
| :--- | :--- | :---: |
| [**ya_st_alice_simple.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/script/ya_st_alice_simple.yaml) | **[RU]** Визуальный интерфейс настройки уведомлений и команд для интеграции Яндекс.Станция: Мульти-выбор колонок, умная громкость, база звуков. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fscript%2Fya_st_alice_simple.yaml) |
| [**blood_pressure_to_google.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/data/blood_pressure_to_google.yaml) | **[RU]** Логирование давления и пульса в Google Таблицы. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fdata%2Fblood_pressure_to_google.yaml) |
| [**video_push_notifi_ru.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/camera/video_push_notifi_ru.yaml) | **[RU]** Отправка уведомления с видео/кадром с камеры наблюдения. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fcamera%2Fvideo_push_notifi_ru.yaml) |
| [**new_waterleackdeteckt_tts_push_notifi.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/security/new_waterleackdeteckt_tts_push_notifi.yaml) | **[RU]** Уведомление о протечке воды (TTS на колонки + Push на телефон), Telegram, [VK Notify](https://github.com/Eugen417/ha_vk_notify_plus) и MAX. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fsecurity%2Fnew_waterleackdeteckt_tts_push_notifi.yaml) |
| [**sensor_state_notify.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/notify/sensor_state_notify.yaml) | **[RU]** Универсальное уведомление при изменении состояния выбранного сенсора в Telegram + MAX + [VK Notify](https://github.com/Eugen417/ha_vk_notify_plus). | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fnotify%2Fsensor_state_notify.yaml) |

## 💡 Lighting & Climate / Свет и Климат

| File | Description | Install |
| :--- | :--- | :---: |
| [**gtc_co2_fan_speed_on-off.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/climate/gtc_co2_fan_speed_on-off.yaml) | **[RU]** Управление скоростью вентиляции в зависимости от уровня CO2. Разработано для интеграции [GTC Ventmachine](https://github.com/Eugen417/GTC_VENTMACHINE_HA) | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fclimate%2Fgtc_co2_fan_speed_on-off.yaml) |
| [**complex_light_control_ru.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/lighting/complex_light_control_ru.yaml) | **[RU]** Комплексное управление освещением (сценарии, условия). | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Flighting%2Fcomplex_light_control_ru.yaml) |
| [**swet_1.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/lighting/swet_1.yaml) | **[RU]** Автоматизация освещения (Вариант 1 - базовый). | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Flighting%2Fswet_1.yaml) |
| [**swet_2.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/lighting/swet_2.yaml) | **[RU]** Автоматизация освещения (Вариант 2 - расширенный). | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Flighting%2Fswet_2.yaml) |
| [**yandex_double_gang_wireless_switch.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/lighting/yandex_double_gang_wireless_switch.yaml) | **[RU]** Блюпринт для двухклавишного беспроводного выключателя Яндекс. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Flighting%2Fyandex_double_gang_wireless_switch.yaml) |

## 🛡️ Security & Other / Безопасность и Прочее

| File | Description | Install |
| :--- | :--- | :---: |
| [**person_tracker_RU.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/presence/person_tracker_RU.yaml) | **[RU]** Трекер персон. Отслеживание входа/выхода из зон и по запросу актуальное местоположение. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fpresence%2Fperson_tracker_RU.yaml) |
| [**vk_person_tracker.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/presence/vk_person_tracker.yaml) | **[RU]** Трекер персон. Отслеживание входа/выхода из зон и по запросу актуальное местоположение. Работает только с [VK Notify](https://github.com/Eugen417/ha_vk_notify_plus). | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fpresence%2Fvk_person_tracker.yaml) |
| [**cover_collision_protect.yaml**](https://github.com/Eugen417/homeassistant-blueprints/blob/main/automation/cover/cover_collision_protect.yaml) | **[RU]** Защита вертикальных жалюзи от поломки, поворот/раздвижение. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FEugen417%2Fhomeassistant-blueprints%2Fmain%2Fautomation%2Fcover%2Fcover_collision_protect.yaml) |

---

## 🚀 How to use / Как установить

Click the **"Import Blueprint"** badge next to the file.  
Нажмите кнопку **"Import Blueprint"** напротив нужного файла.

---

## ⚠️ Important Note / Важно

> **[RU]** При редактировании описаний в YAML-файлах **не используйте двоеточия (:)** в тексте без кавычек, это вызывает ошибки синтаксиса.
>
> **[EN]** Avoid using colons (`:`) in YAML descriptions without quotes to prevent syntax errors.
