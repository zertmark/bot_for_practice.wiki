**Структура проекта**
```
├── FinanceBot.py          # Главный скрипт бота
├── databases/
│   ├── finance.db        # Финансовые записи
│   └── stack.db          # Данные склада
├── src/
│   ├── Database.py       # Базовый класс DB
│   ├── Stack.py          # Логика склада
│   ├── Finance.py        # Финансовые операции
│   ├── ExcelWriter.py    # Генерация Excel-отчетов
│   └── commands.py       # Обработчики команд
```