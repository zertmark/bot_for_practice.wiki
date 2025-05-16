# Структура проекта
## 🌐 Архитектура приложения

```mermaid
graph TD
    A[Пользователь] <--> B[Telegram API]
    B <--> C[FinanceBot.py]
    C <--> D[MessageHandler]
    D <--> E[Stack Module]
    D <--> F[Finance Module]
    E <--> G[(Stack DB)]
    F <--> H[(Finance DB)]
    D <--> I[ExcelWriter]
```
## 🔧 Ключевые компоненты

1. **Core Bot (FinanceBot.py)**
   - Асинхронная обработка сообщений
   - Роутинг команд
   - Управление сессиями

2. **Database Layer**
   - SQLite-wrapper'ы
   - Транзакционное выполнение запросов
   - Кэширование частых операций

3. **Business Logic**
   - Автоматический расчет:
     - Прибыли/убытков
     - Рентабельности
     - Выполнения планов

4. **Reporting System**
   - Генерация XLSX-отчетов
   - Форматирование таблиц
   - Экспорт данных