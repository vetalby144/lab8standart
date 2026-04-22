# SDD - Software Design Document

## 1. Загальна архітектура

Для OrderFlow обрано стиль **модульного моноліту**:
- один backend-застосунок із чітко відокремленими модулями;
- окремий SPA frontend;
- окремі інфраструктурні сервіси для БД, кешу та фонових задач.

Такий підхід спрощує запуск і підтримку навчального проєкту, але водночас демонструє чітке відокремлення контекстів та можливість подальшого виділення сервісів.

![Architecture Overview](../assets/diagrams/architecture-overview.svg)

## 2. Основні компоненти

| Компонент | Відповідальність | Основні інтерфейси |
|---|---|---|
| Web UI (SPA) | Інтерфейс менеджера та оператора | HTTPS -> REST API |
| API Layer | Маршрутизація, валідація DTO, авторизація | `/api/v1/*` |
| Auth Module | Логін, JWT, ролі, перевірка доступів | `POST /auth/login`, middleware |
| Order Module | Створення, редагування, перегляд замовлень | `/orders`, `/orders/{id}` |
| Payment Module | Реєстрація оплати й фінансовий стан | `/orders/{id}/payments` |
| Dashboard Module | Агреговані показники для головної сторінки | `/dashboard/summary` |
| Notification Worker | Асинхронні сповіщення та аудит | внутрішня черга / job queue |
| PostgreSQL | Транзакційне зберігання даних | SQL |
| Redis | Кеш, rate limiting, короткі сесійні дані | TCP / Redis protocol |

## 3. Ключові архітектурні рішення

### 3.1 Layered architecture всередині backend

Кожен модуль має шари:
- controller / route;
- application service;
- domain rules;
- repository.

Це дозволяє ізолювати бізнес-логіку від деталей транспорту та БД.

### 3.2 JWT + RBAC

Після успішного логіну користувач отримує JWT, який містить роль (`sales_manager`, `warehouse_operator`, `admin`). Роль використовується для обмеження доступу до зміни статусів, перегляду dashboard та адміністративних операцій.

### 3.3 Керовані переходи статусів

Статуси замовлення зберігаються як окрема доменна модель. Допустимі переходи інкапсульовані в сервісі `OrderStatusPolicy`, тому UI не може обійти серверні правила.

## 4. Взаємодія компонентів

### Сценарій: створення замовлення
1. Web UI надсилає `POST /api/v1/orders`.
2. API Layer валідує тіло запиту й перевіряє JWT.
3. Order Module створює агрегат `Order`.
4. Repository записує замовлення в PostgreSQL.
5. Notification Worker отримує подію `OrderCreated`.
6. API повертає `201 Created`.

### Сценарій: реєстрація оплати
1. UI надсилає `POST /api/v1/orders/{id}/payments`.
2. Payment Module перевіряє статус замовлення та суму.
3. Платіж зберігається в PostgreSQL.
4. Order Module оновлює фінансовий стан.
5. Dashboard Module бачить зміну в агрегатах через запит до БД.

## 5. Короткий опис API / інтерфейсів

| Метод | Ендпоінт | Призначення |
|---|---|---|
| POST | `/api/v1/auth/login` | Отримання JWT токена |
| GET | `/api/v1/orders` | Список замовлень із фільтрами |
| POST | `/api/v1/orders` | Створення замовлення |
| GET | `/api/v1/orders/{orderId}` | Отримання картки замовлення |
| PATCH | `/api/v1/orders/{orderId}` | Редагування замовлення |
| POST | `/api/v1/orders/{orderId}/status` | Переведення в інший статус |
| POST | `/api/v1/orders/{orderId}/payments` | Реєстрація оплати |
| POST | `/api/v1/orders/{orderId}/cancel` | Скасування замовлення |
| GET | `/api/v1/dashboard/summary` | Dashboard-агрегати |

## 6. Модель даних верхнього рівня

| Сутність | Ключові поля |
|---|---|
| User | `id`, `email`, `fullName`, `role`, `isActive` |
| Order | `id`, `orderNumber`, `customerName`, `customerPhone`, `status`, `paymentStatus`, `totalAmount` |
| OrderItem | `sku`, `name`, `quantity`, `unitPrice`, `lineTotal` |
| Payment | `id`, `orderId`, `amount`, `method`, `reference`, `paidAt` |
| OrderStatusHistory | `orderId`, `fromStatus`, `toStatus`, `changedBy`, `changedAt` |

## 7. Компонентні залежності

![Component View](../assets/diagrams/component-view.svg)

## 8. Ризики та технічний борг

- при зростанні навантаження модуль dashboard може потребувати окремого read-model;
- notification worker може бути винесений в окремий сервіс;
- для зовнішніх інтеграцій доцільно додати webhook gateway;
- для складних бізнес-процесів переходів статусів можна використати state machine бібліотеку.
