# Быстрый старт

## Шаг 1: Создание базы данных

1. Откройте SQL Server Management Studio (SSMS)
2. Подключитесь к серверу: `DESKTOP-HVF7HJ7\SQLEXPRESS01`
3. Откройте файл `Database/CreateDatabase.sql`
4. Выполните скрипт (F5)

Скрипт создаст:
- Базу данных `FurnitureDB`
- Все необходимые таблицы
- Заполнит таблицы импорта данными
- Создаст таблицы Products и Workshops

## Шаг 2: Настройка подключения

Файл `appsettings.json` уже настроен с правильной строкой подключения:
```
Server=DESKTOP-HVF7HJ7\SQLEXPRESS01;Database=FurnitureDB;...
```

Если вы использовали другое имя базы данных, измените его в `appsettings.json`.

## Шаг 3: Установка зависимостей

```bash
cd API
dotnet restore
```

## Шаг 4: Запуск приложения

```bash
dotnet run
```

API будет доступен по адресу:
- HTTPS: `https://localhost:5001`
- HTTP: `http://localhost:5000`
- Swagger UI: `https://localhost:5001/swagger`

## Шаг 5: Тестирование

### Пример 1: Получить список продукции
```
GET https://localhost:5001/api/Products
```

### Пример 2: Создать продукцию
```
POST https://localhost:5001/api/Products
Content-Type: application/json

{
  "article": "PROD-001",
  "productType": "Гостиные",
  "name": "Стенка для гостиной Вишня темная",
  "minPriceForPartner": 15000.50,
  "mainMaterial": "МДФ"
}
```

### Пример 3: Получить цеха для продукта
```
GET https://localhost:5001/api/Workshops/by-product/Стенка для гостиной Вишня темная
```

### Пример 4: Рассчитать сырье
```
POST https://localhost:5001/api/MaterialCalculation/calculate
Content-Type: application/json

{
  "productTypeId": 1,
  "materialTypeId": 4,
  "productQuantity": 10,
  "productParameter1": 2.5,
  "productParameter2": 1.8
}
```

## Примечания

- Все функции работают без изменения существующих таблиц импорта
- Время изготовления рассчитывается автоматически
- Валидация данных выполняется на уровне API
- Все ошибки возвращаются с информативными сообщениями

