# **Описание работы**
### **Основные возможности:**
#### Анализ динамики продаж 
#### 📦 **Управление складом:**

Добавление/редактирование товаров  
Отслеживание остатков в реальном времени  
Автоматический расчет:
- Себестоимости единицы товара
- Прибыли в рублях и процентах
- Рентабельности позиций

#### 💰 Финансовый учет:  
- Установка плановых показателей:
    - По месяцам
    - По кварталам
    - По годам  
- Сравнение плана и факта

### Описание работы приложения:
#### Диаграмма работы:
```mermaid 
sequenceDiagram
    participant User
    participant Bot
    participant DB
    participant Excel
    
    User->>Bot: /продал 42 5
    Bot->>DB: SELECT remaining, cost_1 FROM stack WHERE id=42
    DB-->>Bot: 10, 500
    Bot->>DB: UPDATE stack SET remaining=5
    Bot->>DB: UPDATE finance SET profit=profit+2500
    Bot->>Excel: Генерация отчета
    Excel-->>Bot: report.xlsx
    Bot-->>User: "Продано 5 ед. Остаток: 5"
    Bot-->>User: Отправка файла
```