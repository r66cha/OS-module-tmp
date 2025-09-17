# Python OS Module - Шаблон основных методов

## Импорт модуля

```py
import os
import os.path
from pathlib import Path  # современная альтернатива
```

## Работа с путями

Базовые операции с путями

```py

# Текущая рабочая директория
current_dir = os.getcwd()
print(f"Текущая директория: {current_dir}")

# Изменение рабочей директории
os.chdir("/path/to/directory")

# Абсолютный путь
abs_path = os.path.abspath("relative/path")

# Соединение путей (кроссплатформенно)
full_path = os.path.join('folder', 'subfolder', 'file.txt')

# Разделение пути на директорию и имя файла
directory, filename = os.path.split('/path/to/file.txt')

# Разделение имени файла и расширения
name, ext = os.path.splitext('file.txt')

# Получение директории файла
dirname = os.path.dirname('/path/to/file.txt')

# Получение имени файла из пути
basename = os.path.basename('/path/to/file.txt')
```

Проверка существования

```py
# Проверка существования пути
if os.path.exists('path/to/check'):
    print("Путь существует")

# Проверка, что это файл
if os.path.isfile('file.txt'):
    print("Это файл")

# Проверка, что это директория
if os.path.isdir('directory'):
    print("Это директория")

# Проверка, что это символическая ссылка
if os.path.islink('symlink'):
    print("Это символическая ссылка")
```

## Работа с директориями

Создание и удаление директорий

```py
# Создание одной директории
os.mkdir('new_directory')

# Создание вложенных директорий
os.makedirs('parent/child/grandchild', exist_ok=True)

# Удаление пустой директории
os.rmdir('empty_directory')

# Удаление директории с содержимым
import shutil
shutil.rmtree('directory_with_files')
```

Листинг содержимого

```py
# Список файлов и папок в директории
files = os.listdir('.')
print("Содержимое директории:", files)
```

## Работа с файлами

Базовые операции с файлами

```py
# Создание пустого файла
with open('new_file.txt', 'w') as f:
    pass

# Переименование/перемещение файла
os.rename('old_name.txt', 'new_name.txt')

# Копирование файла
import shutil
shutil.copy2('source.txt', 'destination.txt')

# Удаление файла
os.remove('file_to_delete.txt')
# или более безопасно:
if os.path.exists('file_to_delete.txt'):
    os.remove('file_to_delete.txt')
```

Информация о файлах

```py
# Получение информации о файле
file_stats = os.stat('file.txt')
print(f"Размер: {file_stats.st_size} байт")
print(f"Время создания: {file_stats.st_ctime}")
print(f"Время изменения: {file_stats.st_mtime}")

# Размер файла
file_size = os.path.getsize('file.txt')
```

## Переменные окружения

Работа с environment variables

```py
# Получение переменной окружения
home_dir = os.environ.get('HOME')  # Unix/Linux

# Получение с значением по умолчанию
python_path = os.environ.get('PYTHONPATH', '/usr/bin/python')

# Установка переменной окружения
os.environ['MY_VARIABLE'] = 'my_value'

# Все переменные окружения
all_vars = dict(os.environ)

# Проверка существования переменной
if 'PATH' in os.environ:
    print(f"PATH: {os.environ['PATH']}")
```

## Выполнение системных команд

Запуск внешних программ

```py
# Простой запуск команды (небезопасно для пользовательского ввода)
os.system('ls -la')  # Unix/Linux

# Более безопасный способ
import subprocess

# Запуск с получением результата
result = subprocess.run(['ls', '-la'], capture_output=True, text=True)
print("Вывод:", result.stdout)
print("Ошибки:", result.stderr)
print("Код возврата:", result.returncode)

# Запуск в фоне
process = subprocess.Popen(['python', 'script.py'])
```

## Полезные функции-обертки

Шаблоны часто используемых операций

```py

def ensure_dir(directory):
    """Создает директорию, если она не существует"""
    if not os.path.exists(directory):
        os.makedirs(directory)


def safe_remove(filepath):
    """Безопасное удаление файла"""
    try:
        os.remove(filepath)
        return True
    except OSError:
        return False

def get_file_size_mb(filepath):
    """Получение размера файла в мегабайтах"""
    size_bytes = os.path.getsize(filepath)
    return size_bytes / (1024 * 1024)


def find_files_by_extension(directory, extension):
    """Поиск файлов с определенным расширением"""
    files = []
    for root, dirs, filenames in os.walk(directory):
        for filename in filenames:
            if filename.endswith(extension):
                files.append(os.path.join(root, filename))
    return files
```

## Современные альтернативы (pathlib)

Использование pathlib для более читаемого кода

```py
from pathlib import Path

# Создание объекта Path
p = Path('folder/subfolder/file.txt')

 Основные операции
print(p.exists())          # Существует ли путь
print(p.is_file())         # Это файл?
print(p.is_dir())          # Это директория?
print(p.parent)            # Родительская директория
print(p.name)              # Имя файла
print(p.suffix)            # Расширение
print(p.stem)              # Имя без расширения

# Создание директорий
p.parent.mkdir(parents=True, exist_ok=True)

# Чтение/запись файла
p.write_text("Содержимое файла")
content = p.read_text()
```
