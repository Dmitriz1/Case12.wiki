# Руководство по установке и запуску проекта Expense Tracker

В этом руководстве приведены пошаговые инструкции по установке и запуску проекта Expense Tracker для операционных систем Windows и UNIX (Linux/MacOS).

---

## 1. Клонирование репозитория

### С использованием Git
Откройте терминал (на Windows можно использовать Git Bash или CMD, на UNIX – Terminal) и выполните команду:
```bash
    git clone https://github.com/Dmitriz1/Case12.git
    cd Case12
```

---

## 2. Установка Python

Убедитесь, что у вас установлен Python версии **3.12.6** или выше.

### 2.1. Windows
- Скачайте установщик с [официального сайта Python](https://www.python.org/downloads/windows/).
- Запустите установщик и обязательно поставьте галочку **"Add Python to PATH"**.

### 2.2. UNIX (Linux/MacOS)
Проверьте, установлен ли Python:
```bash
    python3 --version
```
Если Python не установлен, используйте менеджер пакетов. Например, для Ubuntu:
```bash
    sudo apt update
    sudo apt install python3 python3-venv python3-pip
```

---

## 3. Создание и активация виртуального окружения

### 3.1. Windows
Откройте CMD или PowerShell и выполните:
```bash
    python -m venv venv
    .\venv\Scripts\activate
```

### 3.2. UNIX (Linux/MacOS)
В терминале выполните:
```bash
    python3 -m venv venv
    source venv/bin/activate
```

---

## 4. Установка зависимостей

После активации виртуального окружения установите все зависимости из файла `requirements.txt`:
```bash
    pip install -r requirements.txt
```

---

## 5. Запуск проекта

### 5.1. Запуск сервера
Запустите проект командой:
```bash
    python app/main.py
```

```bash
    python main.py
```
Проверьте актуальный путь согласно структуре проекта.

### 5.2. Проверка работы сервера
Откройте браузер и перейдите по адресу:
```
http://localhost:8000
```
(Порт может отличаться в зависимости от конфигурации проекта.)

---

## 6. Дополнительные команды (Makefile)

Добавлен Makefile для упрощения работы. Например:
```bash
    make run
```
В Makefile могут быть определены задачи для тестирования, форматирования кода и т.д.

---

## 7. Завершение работы

Чтобы выйти из виртуального окружения, выполните:
```bash
    deactivate
```

---

Эти инструкции помогут вам установить и запустить проект Expense Tracker на системах Windows и UNIX. Если возникнут вопросы, ознакомьтесь с разделом [FAQ](https://github.com/Dmitriz1/Case12/wiki) в Wiki или создайте issue в репозитории.

---
