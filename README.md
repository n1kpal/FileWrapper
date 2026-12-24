# FileWrapper

Лёгкая RAII-обёртка над файловыми дескрипторами WinAPI (`HANDLE`) на современном **C++23** для Windows.

## Основные возможности

* **Автоматическое управление ресурсами (RAII):** дескриптор гарантированно закрывается при выходе объекта из области видимости, исключая утечки `HANDLE`.
* **Гибкая обработка ошибок:**
  * `File::open(...)` — выбрасывает `std::system_error` с кодом ошибки Windows при сбое;
  * `File::try_open(...)` — возвращает `std::expected<File, std::error_code>` без исключений (`noexcept`).
* **Поддержка Unicode:** работа с путями `std::filesystem::path` через `CreateFileW`.
* **Безопасные операции чтения и записи:**
  * `read(std::span<std::byte>)` и `write_all(std::span<const std::byte>)` с поддержкой буферов любого размера;
  * `read_all()` — чтение всего файла целиком с сохранением и восстановлением текущей позиции указателя в файле;
  * `reopen(...)` — безопасное переоткрытие файла с новыми флагами доступа.
* **Перемещающая семантика:** поддержка `std::move` и `swap` без копирования дескрипторов.

## Структура проекта

```text
FileWrapper/
├── include/
│   └── File.hpp                # Заголовочный файл класса File
├── src/
│   └── File.cpp                # Реализация методов обёртки над WinAPI
├── tests/
│   └── file_test_windows.cpp   # Модульные тесты (GoogleTest)
├── CMakeLists.txt              # Конфигурация сборки CMake
└── .gitignore
```

## Сборка и запуск тестов

### Требования
* **ОС:** Windows
* **Компилятор:** с поддержкой **C++23** (MSVC или MSYS2 / MinGW GCC)
* **CMake:** версия **3.24** или выше
* Доступ в интернет при первой сборке (для автоматической загрузки `GoogleTest`)

### Сборка через CMake

Выполните команды из корневой папки проекта:

```bash
# 1. Генерация файлов сборки
cmake -S . -B build

# 2. Компиляция библиотеки и тестов
cmake --build build
```

### Запуск тестов

```bash
./bin/file_tests.exe
```

Запуск не проходит несколько тестов но не из-за того что в реализации ошибка, а из-за некоректности тестов.

## Пример использования

```cpp
#include "File.hpp"
#include <iostream>
#include <span>
#include <string>

int main() {
    try {
        // Открытие (или создание) файла с выбросом исключения при ошибке
        File file = File::open("example.txt", GENERIC_READ | GENERIC_WRITE, CREATE_ALWAYS);

        std::string text = "Привет, WinAPI!";
        file.write_all(std::as_bytes(std::span(text)));

        // Чтение всего содержимого файла
        std::string content = file.read_all();
        std::cout << content << '\n';

        file.close();
    } catch (const std::system_error& e) {
        std::cerr << "Ошибка WinAPI (" << e.code() << "): " << e.what() << '\n';
    }

    // Открытие без исключений через std::expected
    if (auto res = File::try_open("missing.txt", GENERIC_READ, OPEN_EXISTING)) {
        std::cout << res->read_all() << '\n';
    } else {
        std::cerr << "Не удалось открыть файл: " << res.error().message() << '\n';
    }

    return 0;
}
```
