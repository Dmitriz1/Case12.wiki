# Руководство по тестированию

В этом документе описаны методы тестирования проекта Expense Tracker, использование pytest и настройка необходимых инструментов.

---

## 1. Введение в тестирование

Тестирование позволяет проверить, что код работает корректно, и предотвращает ошибки при внесении новых изменений. В проекте используются:

- **Юнит-тесты (Unit Tests):** Проверяют работу отдельных функций и методов.
- **Интеграционные тесты (Integration Tests):** Проверяют взаимодействие нескольких компонентов.
- **Функциональные тесты (Functional Tests):** Проверяют систему на соответствие требованиям.

---

## 2. Установка зависимостей для тестирования

Перед запуском тестов убедитесь, что установлены все необходимые зависимости:

```bash
pip install -r requirements.txt
```

Если pytest не указан в `requirements.txt`, установите его вручную:

```bash
pip install pytest
```

---

## 3. Запуск тестов

### 3.1. Запуск всех тестов
Выполните команду:
```bash
pytest
```
Это запустит все тесты, найденные в папке `tests/`.

### 3.2. Запуск тестов из конкретного файла
```bash
pytest tests/test_file.py
```

### 3.3. Запуск конкретного теста
```bash
pytest tests/test_file.py::test_function_name
```

### 3.4. Запуск с выводом подробной информации
```bash
pytest -v
```
Флаг `-v` (verbose) делает вывод более детализированным.

---

## 4. Организация тестов

Структура тестов:
```
tests/
├── __init__.py
├── test_dal.py             # Тесты для DAL (работа с БД)
├── test_server.py          # Тесты для API и серверной части
├── test_services.py        # Тесты бизнес-логики
└── conftest.py             # Фикстуры для pytest
```

- **Все тестовые файлы начинаются с `test_`** (например, `test_services.py`).
- **В каждом файле тестовые функции начинаются с `test_`** (например, `def test_create_expense():`).

---

## 5. Использование фикстур (fixtures)

Фикстуры позволяют подготовить тестовые данные и окружение перед выполнением тестов.

### Пример фикстуры в `conftest.py`:
```python
import pytest

@pytest.fixture
def sample_data():
    return {"name": "Молоко", "category": "Еда", "amount": 100, "date": "15.03"}
```

Использование фикстуры в тестах:
```python
def test_expense_creation(sample_data):
    assert sample_data["amount"] == 100
```

---

## 6. Покрытие тестами (Coverage)

Чтобы проверить покрытие кода тестами, установите `pytest-cov`:
```bash
pip install pytest-cov
```

Запустите тесты с покрытием:
```bash
pytest --cov=app
```
Где `app` – название модуля, который тестируется.

---

## 7. Интеграция с GitHub Actions

Для автоматического тестирования при каждом коммите добавьте GitHub Actions workflow:

Файл `.github/workflows/tests.yml`:
```yaml
name: Run Tests

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v3
        with:
          python-version: "3.12"
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run tests
        run: pytest --cov=app
```

---

## 8. Лучшие практики

- **Пишите тесты для новых функций** – это предотвращает баги.
- **Запускайте тесты перед каждым коммитом** – можно использовать pre-commit hooks.
- **Используйте фикстуры** – они помогают уменьшить дублирование кода.
- **Проверяйте покрытие кода тестами** – старайтесь, чтобы оно было выше 80%.

---

Эти инструкции помогут вам эффективно тестировать проект Expense Tracker. Если возникнут вопросы, загляните в [FAQ](./FAQ.md) или создайте issue в репозитории.
