## Таблица содержимого
1. [**Добро пожаловать**](https://github.com/zertmark/bot_for_practice/wiki/Home#добро-пожаловать-на-нашу-wiki-!)
1. [**Руководство**](https://github.com/zertmark/bot_for_practice/wiki/руководство#техническое-руководство )
1. [**Описание работы**](https://github.com/zertmark/bot_for_practice/wiki/описание_работы#Описание-работы)
1. [**Структура приложения**](https://github.com/zertmark/bot_for_practice/wiki/структура#структура-проекта)
1. [**Классы**](https://github.com/zertmark/bot_for_practice/wiki/классы#структура-классов)
1. [**Команды**](https://github.com/zertmark/bot_for_practice/wiki/команды#cписок-команд )


---

**Структура проекта**
```
├ FinanceBot.py      # Главный скрипт бота
├ databases/
│ ├── finance.db     # Финансовые записи
│ └── stack.db       # Данные склада
├ src/
│ ├── Database.py    # Базовый класс DB
│ ├── Stack.py       # Логика склада
│ ├── Finance.py     # Финансовые операции
│ ├── ExcelWriter.py # Генерация Excel
│ └── commands.py    # Обработчики команд
```