@startuml
title Получение заказа и передача на кухню
autonumber

actor "Посетитель" as Client
participant "Terminal / Web / Mobile" as Front
participant "API Gateway" as GW
participant "Orders Service" as Orders
participant "Payment Service" as Payment
participant "Платёжный сервис\n(внешняя система)" as PSP
queue "Message Broker\n(Kafka)" as Kafka
participant "Robots Service" as Robots
participant "Роботы\n(внешняя система)" as Kitchen
participant "Notification Service" as Notify

Client -> Front : Подтверждает заказ
Front -> GW : Confirm Order [HTTPS/JSON]
GW -> Orders :  Confirm Order [REST]
Orders -> Payment : Get Payment Methods [REST]
Payment --> Orders : 200 OK (доступные способы оплаты)
Orders --> GW : 200 OK (заказ подтверждён, способы оплаты)
GW --> Front : 200 OK (заказ подтверждён, способы оплаты)
Front --> Client : Показывает способы оплаты

Client -> Front : Выбирает способ оплаты и оплачивает
Front -> GW : Pay Order (способ оплаты) [HTTPS/JSON]
GW -> Orders : Pay Order (способ оплаты) [REST]
Orders -> Payment : Pay Order (способ оплаты) [REST]
Payment -> PSP : Create Payment [HTTPS/JSON]
PSP --> Payment : Результат оплаты

alt Оплата прошла
  Payment --> Orders : 200 OK (оплачено)
  Orders -> Orders : Генерирует номер заказа, статус "оплачен"
  Orders --> GW : 200 OK (номер заказа)
  GW --> Front : 200 OK (номер заказа)
  Front --> Client : Заказ оплачен, ваш номер заказа

  Payment ->> Kafka : OrderPaid
  Kafka ->> Robots : OrderPaid
  Robots -> Orders : GET Order [REST]
  Orders --> Robots : 200 OK (состав заказа)

  loop пока роботы не ответили, максимум 3 попытки
    Robots -> Kitchen : Cook Order [HTTPS/JSON]
    alt роботы ответили
      Kitchen --> Robots : 202 Accepted
    else нет ответа (таймаут, 503 Service Unavailable, 504 Gateway Timeout)
      Robots -> Robots : Пауза перед повтором
    end
  end

  alt заказ принят роботами
    Robots -> Robots : Заказ принят роботами
  else все 3 попытки неудачны
    Robots ->> Kafka : RobotFailed
    Kafka ->> Notify : RobotFailed
    Notify -> Notify : Push/SMS персоналу
  end

else Оплата отклонена
  Payment --> Orders : 402 Payment Required (отказ в оплате)
  Orders ->> Kafka : OrderCancelled
  Orders --> GW : 402 Payment Required (ошибка оплаты)
  GW --> Front : 402 Payment Required (ошибка оплаты)
  Front --> Client : Оплата не прошла, попробуйте снова
end
@enduml