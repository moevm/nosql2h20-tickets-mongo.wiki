# Нереляционная модель данных
## Графическое представление
![](https://sun9-50.userapi.com/impg/m-ii01ORnSkjwiBggdVZFtbtAmfUWA81LjyrBA/2g2SuAabZUk.jpg?size=766x414&quality=96&proxy=1&sign=996ce0aadd105989c8b1cde3d0ee0d17)

## Коллекции 
### user
Характеризует пользователя сервиса.

Свойства:
* _id - id пользователя
* email - электронная почта пользователя
* password - пароль логина
* phone_num - номер телефона
* fio - ФИО пользователя
* tickets - массив купленных пользователем билетов

### trip
Описывает билет

Свойства:
* _id - id билета
* from - место вылета
* to - место прилета
* depar_date - дата и время вылета (отъезда)
* arrival_date - дата и время прилета (приезда)
* transport_id - id транспорта
* distance - расстояние 
* ticket_type - тип билета
* price - цена за билет

### transport
Характеризует транспорт

Свойства:
* _id - id транспорта
* name - название транспорта
* kind_of_transport - вид транспорта
* number_of_seats - количество оставшихся мест	

## Вычисление примерного объема данных.
### user
* _id: ObjectId 12b
* email: String  20b
* password: String 20b
* phone_num: String 10b
* fio: String 30b 
* tickets: Array[ObjectId] 12b*N, где N = 2 - среднее количество билетов

Sum = 116B

### trip
* _id: ObjectId 12b
* from: String 20b
* to: String 20b
* depar_date: ISODate 8b 
* arival_date: ISODate 8b
* transport_id: ObjectId 12b
* ticket_type: 32-bit integer 4b
* distance: 32-bit integer 4b
* price: 32-bit integer 4b

Sum = 92b

### transport
* _id: ObjectId 12b
* name: String 20b
* kind_of_transport: Boolean 2b
* number_of_seats: 32-bit integer 4b

Sum = 38b

Total sum: 246B

Пусть каждый пользователь покупает в среднем 2 билета. В среднем в каждом поезде по 150 мест.

Пусть A - количество пользователей, B - количество билетов, С - количество транспорта

C = 150⋅B, B = 2⋅A

A⋅116b + B⋅92b + C⋅38b = A⋅116b + 2⋅A⋅92b + 150⋅2*A⋅38b = A⋅11700b

**Чистые данные**

 A⋅88b + B⋅68b + C⋅26b = A⋅88b + 2⋅A⋅68b + 150⋅2*A⋅26b = A⋅8024b

## Избыточность модели
A⋅11700 / A⋅8024 =1.46

## Запросы

_Запрос на добавление пользователя_

db.user.insert_one([{"email": email, "password":password, ‘"phone_num": phone_num,"fio": FIO,"tickets": []}])

_Поиск билетов по дате отбытия, месту прибытия и отбытия_

db.trip.find({ "depar_date": { "$gte": _date},"from": _from, "to": _to})

_Поиск билета по id_

db.trip.find({"_id": id})

_Подсчет общего числа пользователей_

db.user.count()

_Добавление билета пользователю_

db.user.update_one({ '_id':id_user } , { "$push": { "tickets":id_ticket } })

# Аналогичная реляционная модель
## Графическое представление
![](https://sun9-39.userapi.com/impg/1yk7-6uEP528f1JJt_CANTDKoRj_u5cSiDHMnQ/nVsN9FBQkqI.jpg?size=735x348&quality=96&proxy=1&sign=623c8b5dfe8aadb79fdce9bd5e945b1c)
## Коллекции 
### user
Характеризует пользователя сервиса.

Свойства:
* user_id - id пользователя
* email - электронная почта пользователя
* password - пароль логина
* phone_num - номер телефона
* fio - ФИО пользователя
* tickets - массив купленных пользователем билетов

### ticket
Связывает пользователя и купленный билет.

Свойства:
* user_id - id пользователя
* trip_id - id билета
* ticket_type - тип билета

### trip
Характеризует билет

Свойства:
* trip_id - id билета
* from - место вылета
* to - место прилета
* depar_date - дата и время вылета (отъезда)
* arrival_date - дата и время прилета (приезда)
* transport_id - id транспорта
* distance - расстояние 
* price - цена за билет

### transport
Характеризует транспорт

Свойства:
* transport_id - id транспорта
* name - название транспорта
* kind_of_transport - вид транспорта
* number_of_seats - количество оставшихся мест	

## Вычисление примерного объема данных.
## user
* user_id: int 4b
* email: String  20b
* password: String 20b
* phone_num: String 10b
* fio: String 30b

Sum = 84B

### ticket
* user_id: 32-bit integer 4b
* trip_id: - 32-bit integer 4b
* ticket_type: 32-bit integer 4b

Sum = 12b

### trip
* trip_id: 32-bit integer 4b
* from: String 20b
* to: String 20b
* depar_date: ISODate 8b 
* arival_date: ISODate 8b
* transport_id: 32-bit integer 4b
* distance: 32-bit integer 4b
* price: 32-bit integer 4b

Sum = 72b

### transport
* transport_id: 32-bit integer 4b
* name: String 20b
* kind_of_transport: Boolean 1b
* number_of_seats: 32-bit integer 4b

Sum = 29b

Total sum: 222B

Пусть каждый пользователь покупает в среднем 2 билета. В среднем в каждом поезде по 150 мест.

A - количество пользователей, B - количество билетов, С - количество транспорта

C = 150⋅B, B = 2⋅A

A⋅84b + 2⋅12b + B⋅72b + C⋅29b = A⋅84b + 24b + 2⋅A⋅72b + 150⋅2⋅A⋅29b = A⋅8928b + 24b

**Чистые данные**

A⋅80b +2⋅4b + B⋅64b + C⋅25b = A⋅80b + 8b + 2⋅A⋅64b + 150⋅2⋅A⋅25b = A⋅7708b + 8b

## Избыточность модели
(A⋅8928 + 24) / (A⋅7708 + 8b) ≈ A⋅8928 / A⋅7708 = 1,16

## Запросы 

_Запрос на добавление пользователя_

INSERT INTO users

VALUES (email, password, phone_num, fio);

_Поиск билетов по дате отбытия, месту прибытия и отбытия_

SELECT trip.from, trip.to,  trip.depar_date,  trip.arrival_date, trip.price

FROM trip

WHERE trip.depar_date = today_date AND  trip.from = “MOSCOW” AND  trip.to = “ALMATY”

_Поиск билета по id_

SELECT trip.from, trip.to,  trip.depar_date,  trip.arrival_date, trip.price

FROM trip

WHERE trip.id = ticket_id

_Подсчет общего числа пользователей_

SELECT COUNT(*) FROM user

_Добавление билета пользователю_

INSERT INTO ticket

VALUES (user_id, trip_id,ticket_type)

# Сравнение MongoDB и SQL модели данных

* Модель SQL вышла менее избыточной (1.16 против 1.45) а также менее объемной ( A⋅11700b против A⋅8928b + 24b)
* В SQL модели пришлось создавать дополнительные таблицы для связей, что увеличивает суммарное количество таблиц.
* Запросы на MongoDB получились более простые. Также время доступа к данным в MongoDB более высокое.



