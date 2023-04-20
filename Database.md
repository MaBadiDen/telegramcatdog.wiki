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
* `pet_type` - _Вид питомца из enum_ `PetType` **INT**
* `name` - _Название породы_ **VARCHAR**

***

### Таблица с информацией о документах для взятия животного `adoption_docs`
* `id` - _Серийный номер из enum_ `DocType` **INT PRIMARY KEY**
* `description` - _Полное описание_ **VARCHAR**

***

### Таблица с информацией о волонтёрах `volunteers`
* `id` - _Серийный номер_ **SERIAL PRIMARY KEY**
* `name` - _Имя волонтёра_ **VARCHAR**
* `chat_id` - _Chat_id волонтёра в телеграм_ **BIGINT**
* `username` - _username волонтёра в телеграм_ **VARCHAR**
* `picture` - _Фотография/аватарка волонтёра_ **BYTEA**

***

### Таблица для хранения отчётов о животных `adoption_reports`
* `id` - _Серийный номер_ **BIGSERIAL PRIMARY KEY**
* `adopter_id` - _Усыновитель питомца из таблицы_ `adopters` **BIGINT**
* `report_date` - _Дата отчёта_ **TIMESTAMP**
* `pet_id` - _Серийный номер животного_ **INT**
* `picture` - _Фотография животного_ **BYTEA**
* `diet` - _Питание животного_ **VARCHAR**
* `wellbeing` - _Состояние животного_ **VARCHAR**
* `behavior_change` - _Изменение рейтинга порядочности_ **VARCHAR**

***

### Таблица для хранение информации о потенциальных пользователях `guests`
* `id` - _Серийный номер_ **BIGSERIAL PRIMARY KEY**
* `chat_id` - _Chat_id гостя в телеграм_ **BIGINT**
* `username` - _username гостя в телеграм_ **VARCHAR**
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
* `chat_id` - _Chat_id усыновителя в телеграм_ **BIGINT**
* `username` - _username усыновителя в телеграм_ **VARCHAR**
* `volunteer_id` - _id ответственного волонтёра_ **INT**
* `status` - _Статус усыновителя из enum_ `AdopterStatus`_ **INT**
* `update_status` - _Статус при отсылке отчета из enum_ `UpdateStatus`_ **INT**
* `prob_extend` - _Испытательный срок в днях_ **INT**

# Схема БД

Ссылка на [схему БД](https://miro.com/app/board/uXjVPhZI4Bg=/?share_link_id=171528998285)