# Нереляционная модель данных
## Графическое представление
![](https://sun9-75.userapi.com/impg/WKhtZtAY4Q6sBgp3dN95UbOqkIynBFW9Fm6inA/8RUBWsYpd6o.jpg?size=1006x576&quality=96&proxy=1&sign=16e95984685eb25fd9d3e3bc1bbb14dc)

## Коллекции 
### user
Характеризует пользователя сервиса.

Свойства:
* _id - id пользователя
* email - электронная почта пользователя
* password - пароль логина
* phone_num - номер телефона
* fio - ФИО пользователя
* passport - серия и номер паспорта
* tickets - массив купленных пользователем билетов

### trip
Характеризует поездку

Свойства:
* _id - id поездки
* from - место вылета
* to - место прилета
* depar_date - дата и время вылета (отъезда)
* arrival_date - дата и время прилета (приезда)
* transport_id - id транспорта
* ticket_id - id билета
* distance - расстояние 
* price - цена за билет

### transport
Характеризует транспорт

Свойства:
* _id - id транспорта
* name - название транспорта
* kind_of_transport - вид транспорта
* number_of_seats - количество оставшихся мест	

### ticket
Характеризует билет

Свойства:
* _id - id билета
* name - название билета

## Вычисление примерного объема данных.
### user
* _id: ObjectId 12b
* email: String  20b
* password: String 20b
* phone_num: String 10b
* fio: String 30b 
* passport: String 10b
* trips: Array[ObjectId] 12b*N, где N = 2 - среднее количество билетов

Sum = 126B

### trip
* _id: ObjectId 12b
* from: String 20b
* to: String 20b
* depar_date: ISODate 8b 
* arival_date: ISODate 8b
* transport_id: ObjectId 12b
* ticket_id: ObjectId 12b
* distance: 32-bit integer 4b
* price: 32-bit integer 4b

Sum = 100b

### transport
* _id: ObjectId 12b
* name: String 20b
* kind_of_transport: 32-bit integer 4b
* number_of_seats: 32-bit integer 4b

Sum = 40b

### ticket
* _id: ObjectId 12b
* name: String 20b

Sum = 32b

Total sum: 298B

Пусть каждый пользователь покупает в среднем 2 билета. В среднем в каждом транспорте по 150 мест и 3 типа билетов.

Пусть A - количество пользователей, B - количество поездок пользователей, С - количество транспорта, D - кол-во типов билетов

C = 150⋅B, B = 2⋅A, 

D = 6, по 3 для самолета и поезда

A⋅126b + B⋅100b + C⋅38b + D⋅32b = A⋅126b + 2⋅A⋅92b + 150⋅2*A⋅40b + 6⋅32b = A⋅11710b + 192b

**Чистые данные**

 A⋅90b + B⋅64b + C⋅28b + D⋅20b = A⋅90b + 2⋅A⋅64b + 150⋅2*A⋅28b + 6⋅20b = A⋅8618b + 120b

## Избыточность модели
(A⋅11710 + 192b) / (A⋅8618 + 120b) ≈ A⋅11710 / A⋅8618 =1.36

## Запросы

_Запрос на добавление пользователя_

db.user.insert_one([{"email": email, "password":password, ‘"phone_num": phone_num,"fio": FIO, "passport":passport, "tickets": []}])

_Поиск поездок по дате отбытия, месту прибытия и отбытия_

db.trip.find({ "depar_date": { "$gte": _date},"from": _from, "to": _to})

_Поиск поездки по id_

db.trip.find({"_id": id})

_Подсчет общего числа пользователей_

db.user.count()

_Добавление билета пользователю_

db.user.update_one({ '_id':id_user } , { "$push": { "tickets":id_ticket } })

# Аналогичная реляционная модель
## Графическое представление
![](https://sun9-66.userapi.com/impg/hRr5hwXzj0Fuv9L457oZl2qb7ljz8v8SmQ1j5A/Oh5XCwngAE8.jpg?size=1180x589&quality=96&proxy=1&sign=e4ddce1940eaade2487b9d3caf3a4a14)
## Коллекции 
### user
Характеризует пользователя сервиса.

Свойства:
* user_id - id пользователя
* email - электронная почта пользователя
* password - пароль логина
* phone_num - номер телефона
* fio - ФИО пользователя
* passport - серия и номер паспорта

### user_tickets
Связывает пользователя и купленный билет.

Свойства:
* user_id - id пользователя
* trip_id - id поездки

### trip
Характеризует поездку

Свойства:
* trip_id - id поездки
* from - место вылета
* to - место прилета
* depar_date - дата и время вылета (отъезда)
* arrival_date - дата и время прилета (приезда)
* ticket_id - id билета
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

### ticket
Характеризует билет

Свойства:
* _id - id билета
* name - название билета

## Вычисление примерного объема данных.
## user
* user_id: int 4b
* email: String  20b
* password: String 20b
* phone_num: String 10b
* fio: String 30b
* passport: String 10b

Sum = 94B

### user_tickets
* user_id: 32-bit integer 4b
* trip_id: - 32-bit integer 4b

Sum = 8b

### trip
* trip_id: 32-bit integer 4b
* from: String 20b
* to: String 20b
* depar_date: ISODate 8b 
* arival_date: ISODate 8b
* ticket_id: 32-bit integer 4b
* transport_id: 32-bit integer 4b
* distance: 32-bit integer 4b
* price: 32-bit integer 4b

Sum = 76b

### transport
* transport_id: 32-bit integer 4b
* name: String 20b
* kind_of_transport: 32-bit integer 4b
* number_of_seats: 32-bit integer 4b

Sum = 32b

### ticket
* ticket_id: 32-bit integer 4b
* name: String 20b

Sum = 24b

Total sum: 244B

Пусть каждый пользователь покупает в среднем 2 билета. В среднем в каждом поезде по 150 мест и 3 типа билетов.

Пусть A - количество пользователей, B - количество поездок пользователей, С - количество транспорта, D - кол-во типов билетов

C = 150⋅B, B = 2⋅A

D = 6, по 3 для самолета и поезда

A⋅94b + 2⋅8b + B⋅76b + C⋅32b + D⋅24b= A⋅94b + 16b + 2⋅A⋅76b + 150⋅2⋅A⋅32b + 6⋅24b = A⋅9846b + 160b

**Чистые данные**

A⋅90b + B⋅64b + C⋅28b + D⋅20b= A⋅90b + 2⋅A⋅64b + 150⋅2⋅A⋅28b  + 6⋅24b= A⋅8618b + 144b

## Избыточность модели
(A⋅9846 + 160) / (A⋅8618 + 144b) ≈ A⋅9846 / A⋅8618 = 1,14

## Запросы 

_Запрос на добавление пользователя_

INSERT INTO users

VALUES (email, password, phone_num, fio, passport);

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

VALUES (user_id, trip_id)

# Сравнение MongoDB и SQL модели данных

* Модель SQL вышла менее избыточной (1.14 против 1.36) а также менее объемной ( A⋅11710b + 192b против A⋅9856 + 160)
* В SQL модели пришлось создавать дополнительные таблицы для связей, что увеличивает суммарное количество таблиц.
* Запросы на MongoDB получились более простые. Также время доступа к данным в MongoDB более высокое.