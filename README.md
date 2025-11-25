# API для работы с базой данных мебельного производства

## Описание

RESTful API для управления продукцией мебельной компании "Комфорт". Система обеспечивает работу с продукцией, цехами производства, расчет времени изготовления и расчет количества сырья для производства.

## Настройка подключения к базе данных

Перед запуском приложения необходимо обновить строку подключения в файле `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=DESKTOP-HVF7HJ7\\SQLEXPRESS01;Database=YourDatabaseName;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

**Важно:** 
1. Замените `YourDatabaseName` на имя вашей базы данных (например, `FurnitureDB`)
2. Перед первым запуском выполните SQL скрипт `Database/CreateDatabase.sql` для создания структуры БД

## Установка зависимостей

```bash
dotnet restore
```

## Запуск приложения

```bash
dotnet run
```

API будет доступен по адресу: `https://localhost:5001` или `http://localhost:5000`

Swagger UI доступен по адресу: `https://localhost:5001/swagger`

## API Endpoints

### Products (Продукция) - Основной функционал

- **GET** `/api/Products` - Получить список всей продукции с расчетным временем изготовления
- **GET** `/api/Products/{article}` - Получить продукцию по артикулу
- **POST** `/api/Products` - Создать новую продукцию
- **PUT** `/api/Products/{article}` - Обновить информацию о продукции
- **DELETE** `/api/Products/{article}` - Удалить продукцию

**Пример запроса POST:**
```json
{
  "article": "PROD-001",
  "productType": "Гостиные",
  "name": "Стенка для гостиной Вишня темная",
  "minPriceForPartner": 15000.50,
  "mainMaterial": "МДФ"
}
```

**Ответ GET (с расчетным временем изготовления):**
```json
{
  "article": "PROD-001",
  "productType": "Гостиные",
  "name": "Стенка для гостиной Вишня темная",
  "minPriceForPartner": 15000.50,
  "mainMaterial": "МДФ",
  "manufacturingTime": 5
}
```

### Workshops (Цеха производства)

- **GET** `/api/Workshops` - Получить список всех цехов
- **GET** `/api/Workshops/{workshopName}` - Получить информацию о цехе
- **GET** `/api/Workshops/by-product/{productName}` - Получить список цехов для производства конкретного продукта
- **POST** `/api/Workshops` - Создать новый цех
- **PUT** `/api/Workshops/{workshopName}` - Обновить информацию о цехе
- **DELETE** `/api/Workshops/{workshopName}` - Удалить цех

**Пример ответа GET /api/Workshops/by-product/{productName}:**
```json
[
  {
    "workshopName": "Раскроя",
    "employeeCount": 18,
    "productionTime": 1.0
  },
  {
    "workshopName": "Обработки",
    "employeeCount": 12,
    "productionTime": 0.3
  }
]
```

### MaterialCalculation (Расчет сырья)

- **POST** `/api/MaterialCalculation/calculate` - Рассчитать количество сырья для производства

**Пример запроса:**
```json
{
  "productTypeId": 1,
  "materialTypeId": 4,
  "productQuantity": 10,
  "productParameter1": 2.5,
  "productParameter2": 1.8
}
```

**Пример ответа:**
```json
{
  "materialQuantity": 157
}
```

**Примечание:** Метод возвращает -1 в случае ошибки (несуществующие типы, некорректные параметры).

### MaterialTypeImport (Типы материалов - импорт)

- **GET** `/api/MaterialTypeImport` - Получить все типы материалов
- **GET** `/api/MaterialTypeImport/{materialType}` - Получить тип материала по названию
- **POST** `/api/MaterialTypeImport` - Создать новый тип материала
- **PUT** `/api/MaterialTypeImport/{materialType}` - Обновить тип материала
- **DELETE** `/api/MaterialTypeImport/{materialType}` - Удалить тип материала

**Пример запроса POST:**
```json
{
  "materialType": "МДФ",
  "lossPercent": 0.30
}
```

### ProductTypeImport (Типы продуктов)

- **GET** `/api/ProductTypeImport` - Получить все типы продуктов
- **GET** `/api/ProductTypeImport/{productType}` - Получить тип продукта по названию
- **POST** `/api/ProductTypeImport` - Создать новый тип продукта
- **PUT** `/api/ProductTypeImport/{productType}` - Обновить тип продукта
- **DELETE** `/api/ProductTypeImport/{productType}` - Удалить тип продукта

**Пример запроса POST:**
```json
{
  "productType": "Гостиные",
  "productCoefficient": 3.5
}
```

### ProductWorkshopsImport (Продукты и цеха)

- **GET** `/api/ProductWorkshopsImport` - Получить все записи
- **GET** `/api/ProductWorkshopsImport/{productName}/{workshopName}` - Получить конкретную запись
- **GET** `/api/ProductWorkshopsImport/by-product/{productName}` - Получить все цеха для продукта
- **GET** `/api/ProductWorkshopsImport/by-workshop/{workshopName}` - Получить все продукты для цеха
- **POST** `/api/ProductWorkshopsImport` - Создать новую запись
- **PUT** `/api/ProductWorkshopsImport/{productName}/{workshopName}` - Обновить запись
- **DELETE** `/api/ProductWorkshopsImport/{productName}/{workshopName}` - Удалить запись

**Пример запроса POST:**
```json
{
  "productName": "Кровать с подъемным механизмом с матрасом 1600х2000 Венге",
  "workshopName": "Изготовления изделий из искусственного камня и композитных материалов",
  "productionTime": 2.0
}
```

## Основные функции системы

### Расчет времени изготовления продукции

Время изготовления рассчитывается автоматически как сумма времени нахождения продукции во всех цехах. Значение возвращается как целое неотрицательное число (округление до ближайшего целого).

### Расчет количества сырья

Метод расчета сырья реализует следующую логику:
1. Количество сырья на единицу = параметр1 × параметр2 × коэффициент типа продукции
2. Учет потерь: необходимое_количество = базовое_количество / (1 - процент_потерь / 100)
3. Для всего количества: общее_количество = количество_на_единицу × количество_продукции
4. Результат округляется до целого числа в большую сторону

## Структура проекта

```
API/
├── Controllers/              # API контроллеры
│   ├── ProductsController.cs
│   ├── WorkshopsController.cs
│   ├── MaterialCalculationController.cs
│   ├── MaterialTypeImportController.cs
│   ├── ProductTypeImportController.cs
│   └── ProductWorkshopsImportController.cs
├── Data/                     # Контекст базы данных
│   └── ApplicationDbContext.cs
├── Models/                   # Модели данных
│   ├── Product.cs
│   ├── Workshop.cs
│   ├── MaterialTypeImport.cs
│   ├── ProductTypeImport.cs
│   ├── ProductWorkshopsImport.cs
│   └── DTOs/                 # DTO модели
│       ├── ProductDto.cs
│       ├── ProductWorkshopInfo.cs
│       └── MaterialCalculationRequest.cs
├── Services/                 # Бизнес-логика
│   └── MaterialCalculationService.cs
├── Database/                 # SQL скрипты
│   └── CreateDatabase.sql
├── Program.cs                # Точка входа приложения
└── appsettings.json          # Конфигурация
```

## Технологии

- .NET 8.0
- Entity Framework Core 8.0
- SQL Server
- ASP.NET Core Web API
- Swagger/OpenAPI

