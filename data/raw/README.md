# Данные о бронировании двух отелей

Учебная выгрузка содержит 119 430 строк и 32 столбца. Одна строка соответствует одной брони. Данные охватывают заезды с июля 2015 по август 2017 года в городской и курортный отели в Португалии.

Файл `hotel_bookings.csv` находится в [архиве курса](https://drive.google.com/file/d/1HqfwaXU6B2qaGS_5NSQMQzyBtapOmcA8/view). Путь от корня проекта после распаковки — `data/raw/hotel_bookings.csv`.

## Основные поля

| Колонка | Что означает |
|---|---|
| `hotel` | отель: Resort Hotel или City Hotel |
| `is_canceled` | бронь отменена (1) или нет (0) |
| `lead_time` | сколько дней прошло от бронирования до даты заезда |
| `arrival_date_year`, `arrival_date_month`, `arrival_date_day_of_month` | дата заезда |
| `stays_in_weekend_nights`, `stays_in_week_nights` | число ночей в выходные и будни |
| `adults`, `children`, `babies` | состав гостей |
| `country` | страна гостя (код ISO) |
| `market_segment`, `distribution_channel` | сегмент рынка и канал продаж (TA - турагент, TO - туроператор) |
| `is_repeated_guest`, `previous_cancellations` | повторный гость, число его прошлых отмен |
| `deposit_type` | предоплата: No Deposit, Non Refund (невозвратная), Refundable (возвратная) |
| `agent`, `company` | id турагента и компании, оформивших бронь |
| `customer_type` | тип клиента: Transient, Contract, Group, Transient-Party |
| `adr` | средняя цена номера за ночь (average daily rate) |
| `reservation_status`, `reservation_status_date` | статус брони и дата его последнего изменения |

## Источник

Учебная версия основана на данных N. Antonio, A. de Almeida и L. Nunes. Для курса исходные данные дополнили и изменили. Описание исходных полей приведено в статье [Hotel booking demand datasets](https://doi.org/10.1016/j.dib.2018.11.126), *Data in Brief*, 22 (2019), с. 41–49.

В материалах курса для исходных данных указана лицензия CC BY 4.0. [Страница датасета на Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
