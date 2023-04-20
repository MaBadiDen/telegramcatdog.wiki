# Структурное устройство базы данных

### Информация о приюте `branch_params`
* `id` - _Серийный номер_ **INT PRIMARY KEY**
* `name` - _Название филиала_ **VARCHAR**
* `country` - _Страна_ **VARCHAR**
* `city` - _Город_ **VARCHAR**
* `zip` - _Индекс_ **VARCHAR**
* `address` - _Адрес_ **VARCHAR**
* `work_hours` - _Рабочие часы_ **VARCHAR**
* `map` - _Как добраться до приюта_ **BYTEA**
* `info` - _Остальная информация_ **TEXT**
* `security_info` - _Рекомендации о технике безопасности_ **TEXT**
* `security_contact` - _Контактные данные охраны_ **VARCHAR**
* `pet_type` - _Тип приюта_ **INT**
* `prob_period` - _Испытательный срок в днях_ **INT**

***

### Информация о животных `pets`
* `id` - _Серийный номер_ **BIGSERIAL PRIMARY KEY**
* `nick_name` - _Кличка_ **VARCHAR**
* `pet_type` - _Вид питомца из enum_ `PetType` **INT**
* `breed_id` - _Порода из таблицы_ `breeds` **INT**
* `color` - _Цвет из enum_ `Color` **INT**
* `sex` - _Пол из enum_ `Sex` **INT**
* `picture` - _Фотография животного_ **BYTEA**
* `adopter_id` - _Усыновитель питомца из таблицы_ `adopters` **BIGINT**

***

### Список пород животных `breeds`
* `id` - _Серийный номер_ **SERIAL PRIMARY KEY**
* `pet_type_id` - _Вид животного по таблице_ `pet_types` **INT**
* `name` - _Название породы_ **VARCHAR**

***

### Список возможных видов животных `pet_types`
* `id` - _Серийный номер_ **SERIAL PRIMARY KEY**
* `name` - _Название вида_ **VARCHAR**

***

### Список возможных цветов животных
* `id` - _Серийный номер_ **SERIAL PRIMARY KEY**
* `name` - _Название цвета_ **VARCHAR**

***

### Таблица с информацией о документах для взятия животного `adoption_docs`
* `id` - _Серийный номер_ **SERIAL PRIMARY KEY**
* `short_desc` - _Краткое описание_ **VARCHAR**
* `description` - _Полное описание_ **VARCHAR**

***

### Таблица с информацией о волонтёрах `volunteers`
* `id` - _Серийный номер_ **SERIAL PRIMARY KEY**
* `name` - _Имя волонтёра_ **VARCHAR**
* `telegram` - _Телеграм волонтёра(id)_ **VARCHAR**
* `picture` - _Фотография/аватарка волонтёра_ **BYTEA**

***

### Таблица для хранения отчётов о животных `adoption_reports`
* `adopter_id` - _Серийный номер_ **BIGSERIAL PRIMARY KEY**
* `report_date` - _Дата отчёта_ **TIMESTAMP**
* `pet_id` - _Серийный номер животного_ **INT**
* `picture` - _Фотография животного_ **BYTEA**
* `diet` - _Питание животного_ **VARCHAR**
* `wellbeing` - _Состояние животного_ **VARCHAR**
* `behavior_change` - _Изменение рейтинга порядочности_ **VARCHAR**

***

### Таблица для хранение информации о потенциальных пользователях `guests`
* `id` - _Серийный номер_ **BIGSERIAL PRIMARY KEY**
* `telegram_id` - _Телеграм_ **VARCHAR**
* `last_visit` - _Время последнего визита_ **TIMESTAMP**
* `last_menu` - _Последнее использованное меню_ **INT**

***

### Таблица для хранения информации о потенциальных хозяевах `adopters`
* `id` - _Серийный номер_ **BIGSERIAL PRIMARY KEY**
* `first_name` - _Имя_ **VARCHAR**
* `last_name` - _Фамилия_ **VARCHAR**
* `passport` - _Номер паспорта_ **VARCHAR**
* `age` - _Возраст_ **INT**
* `phone1` - _Основной номер телефона_ **VARCHAR**
* `phone2` - _Резервный номер телефона_ **VARCHAR**
* `email` - _Адрес почты_ **VARCHAR**
* `telegram` - _Телеграм_ **VARCHAR**
* `register_date` - _Дата регистрации_ **TIMESTAMP**
* `volunteer_id` - _id ответственного волонтёра_ **INT**
* `on_probation` - _Находится ли на испытательном сроке?_ **BOOL**
* `active` - _Информация об активности_ **BOOL**

# Схема БД

Ссылка на [схему БД](https://miro.com/app/board/uXjVPhZI4Bg=/?share_link_id=171528998285)