# API Overview

## 1. Призначення

API-контракт OrderFlow зберігається у файлі [`openapi.yaml`](openapi.yaml). Саме цей файл є **Single Source of Truth** для REST API системи.

## 2. Основні ендпоінти

| Метод | Ендпоінт | Призначення |
|---|---|---|
| `POST` | `/api/v1/auth/login` | автентифікація користувача |
| `GET` | `/api/v1/orders` | список замовлень із фільтрацією |
| `POST` | `/api/v1/orders` | створення нового замовлення |
| `GET` | `/api/v1/orders/{orderId}` | отримання детальної картки |
| `PATCH` | `/api/v1/orders/{orderId}` | редагування замовлення |
| `POST` | `/api/v1/orders/{orderId}/status` | зміна статусу |
| `POST` | `/api/v1/orders/{orderId}/payments` | реєстрація оплати |
| `POST` | `/api/v1/orders/{orderId}/cancel` | скасування замовлення |
| `GET` | `/api/v1/dashboard/summary` | агрегати dashboard |

## 3. Правило актуалізації

Якщо змінюється структура запиту, відповіді, DTO або перелік ендпоінтів, у першу чергу оновлюється `openapi.yaml`, а потім — похідні текстові документи та тести.
