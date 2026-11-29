# ЛР8 - Модель данных без классов: запись Student как словарь, валидация и сериализация

## Задание A - Модель данных и функции (`models.py`)

Модель **`Student`** описывает запись в виде словаря с фиксированным набором ключей, закреплённым в константе `STUDENT_FIELDS = ("fio", "birthdate", "group", "gpa")`. Расположен в `src/lab08/models.py`.

### Описание структуры записи и логики функций:
- **`make_student(fio, birthdate, group, gpa) -> dict`** — конструктор записи. Проверяет, что ФИО и группа являются непустыми строками (ФИО содержит как минимум фамилию и имя), дата рождения соответствует формату ISO 8601 (`YYYY-MM-DD`), реально существует (отсеиваются некорректные дни через `date.fromisoformat`) и не находится в будущем, а `gpa` является числом в диапазоне от `0.0` до `5.0` (целые числа приводятся к `float`). Возвращает готовый словарь.

```python
def make_student(fio: str, birthdate: str, group: str, gpa: float | int) -> dict:
    """Конструктор студента: проверяет входные данные и возвращает словарь-запись."""
    if not isinstance(fio, str) or not fio.strip():
        raise ValueError("ФИО должно быть непустой строкой.")
    
    if not isinstance(group, str) or not group.strip():
        raise ValueError("Группа должна быть непустой строкой.")

    fio_parts = fio.split()
    if len(fio_parts) < 2:
        raise ValueError("ФИО должно содержать как минимум фамилию и имя.")

    try:
        b_date = date.fromisoformat(birthdate)
    except ValueError:
        raise ValueError(f"Неверный формат или несуществующая дата рождения '{birthdate}'. Ожидается YYYY-MM-DD.")

    if b_date > date.today():
        raise ValueError("Дата рождения не может быть в будущем.")

    if isinstance(gpa, bool) or not isinstance(gpa, (int, float)):
        raise TypeError("GPA должен быть числом (float или int).")

    gpa_float = float(gpa)
    if not (0.0 <= gpa_float <= 5.0):
        raise ValueError("GPA должен принадлежать промежутку от 0.0 до 5.0")

    return {
        "fio": fio.strip(),
        "birthdate": birthdate.strip(),
        "group": group.strip(),
        "gpa": round(gpa_float, 2)
    }
```
- **`validate_student(rec: dict) -> None`** — проверяет готовый словарь-запись. Убеждается, что набор ключей в точности равен `STUDENT_FIELDS` (нет пропущенных или лишних полей), после чего повторно прогоняет значения через логику конструктора. При нарушении поднимает `ValueError`.
```python
def validate_student(rec: dict) -> None:
    """Проверяет готовый словарь-запись на соответствие структуре и правилам валидации."""
    if not isinstance(rec, dict):
        raise ValueError("Запись студента должна быть словарём.")

    expected = set(STUDENT_FIELDS)
    actual = set(rec.keys())

    if actual != expected:
        missing = expected - actual 
        extra = actual - expected
        
        details = []
        if missing:
            details.append(f"пропущены {missing}")
        if extra:
            details.append(f"лишние {extra}")
            
        raise ValueError(f"Неверный набор полей записи студента: {', '.join(details)}.")

    make_student(rec["fio"], rec["birthdate"], rec["group"], rec["gpa"])
```
- **`student_age(rec: dict, today=None) -> int`** — вычисляет полные годы студента на заданную дату `today` (по умолчанию `date.today()`), корректно учитывая, наступил ли уже день рождения в текущем году.
```python
def student_age(rec: dict, today: date | None = None) -> int:
    """Вычисляет полных лет студента на дату today (по умолчанию сегодня)."""
    validate_student(rec)
    b_date = date.fromisoformat(rec["birthdate"])
    ref_date = today or date.today()
    
    if b_date > ref_date:
        raise ValueError("Дата рождения позже целевой даты.")

    age = ref_date.year - b_date.year
    if (ref_date.month, ref_date.day) < (b_date.month, b_date.day):
        age -= 1
    return age
```
- **`format_student(rec: dict) -> str`** — преобразует запись в читаемый вид (например: `Иванов И.И. (БИВТ-26-6-1), 19 лет, GPA 4.30`).
```python
def format_student(rec: dict) -> str:
    """Форматирует запись студента в читаемую строку с инициалами и возрастом."""
    validate_student(rec)
    
    fio_parts = rec["fio"].split()
    surname = fio_parts[0].capitalize()
    initials = "".join(f"{part[0].upper()}." for part in fio_parts[1:])
    
    age = student_age(rec)

    return f"{surname} {initials} ({rec['group']}), {age} лет, GPA {rec['gpa']}"
```
- **`student_to_dict(rec: dict) -> dict`** — валидирует запись и возвращает её **независимую копию** (`dict(rec)`), предотвращая нежелательные мутации данных по ссылке при сериализации.
```python
def student_to_dict(rec: dict) -> dict:
    """Возвращает копию записи для сериализации."""
    validate_student(rec)
    return dict(rec)
```
- **`student_from_dict(d: dict) -> dict`** — осуществляет десериализацию входящего словаря, аккуратно приводит `gpa` к типу `float` (с обработкой возможных исключений) и проводит строгую валидацию.
```python
def student_from_dict(d: dict) -> dict:
    """Десериализует словарь, приводит типы и проверяет запись через валидацию."""
    if not isinstance(d, dict):
        raise ValueError("Ожидался словарь для десериализации студента.")
    
    fio = d.get("fio")
    birthdate = d.get("birthdate")
    group = d.get("group")
    gpa = d.get("gpa")

    if gpa is not None and not isinstance(gpa, bool):
        try:
            gpa = float(gpa)
        except (ValueError, TypeError):
            pass

    rec = {
        "fio": fio,
        "birthdate": birthdate,
        "group": group,
        "gpa": gpa
    }
    
    validate_student(rec)
    return rec
```
### Пример работы models.py:

![Пример работы models.py](images/lab08/img_01.png)

---

## Задание B - Сериализация и политика обработки ошибок (`serialize.py`)

Модуль отвечает за экспорт и импорт данных в формате JSON. Расположен в `src/lab08/serialize.py`.

- **`students_to_json(students, path)`** — выполняет сериализацию списка студентов в JSON-файл с предварительной валидацией каждого элемента. Параметры: `ensure_ascii=False`, `indent=2`.
```python
def students_to_json(students: list[dict], path: str | Path) -> None:
    """Сохраняет список записей студентов в JSON-файл с предварительной валидацией."""
    check_extension(str(path), ".json")
    
    output_path = Path(path)
    output_path.parent.mkdir(parents=True, exist_ok=True)
    
    validated_list = [student_to_dict(s) for s in students]
    
    with open(output_path, "w", encoding="utf-8") as f:
        json.dump(validated_list, f, ensure_ascii=False, indent=2)
```
- **`students_from_json(path) -> list[dict]`** — читает JSON-файл, преобразует его в список и десериализует каждую запись.
```python
def students_from_json(path: str | Path) -> list[dict]:
    """Загружает список студентов из JSON-файла со строгой валидацией каждой записи.

    Политика обработки битых записей:
    - Строгая (strict): первая же битая запись вызывает ValueError с указанием индекса и причины.
    """
    check_extension(str(path), ".json")
    
    text = read_text(path)

    if text.strip() == "":
        raise ValueError(f"Файл пуст: {path}")

    try:
        data = json.loads(text)
    except json.JSONDecodeError:
        raise ValueError(f"Некорректный формат JSON в файле {path}")

    if not isinstance(data, list):
        raise ValueError("Содержимое JSON-файла должно быть списком.")

    students = []

    for idx, item in enumerate(data):
        try:
            student = student_from_dict(item)
            students.append(student)
        except:
            raise ValueError(f"Ошибка в записи под индексом {idx}")

    return students
```

### Политика обработки битых записей (Strict Policy)
В реализации выбрана **строгая политика (`strict`)**: при обнаружении любой некорректной записи в файле (битая дата, недопустимый GPA, лишние ключи) процесс немедленно прерывается с выбросом исключения `ValueError`, содержащего индекс проблемной строки и причину ошибки. Это гарантирует, что в программу не попадут повреждённые или невалидные данные.

### Пример работы serialize.py:

![Пример работы serialize.py](images/lab08/img_02.png)

---
---


# ЛР9 - «База данных» на CSV: CRUD-функции над students.csv и CLI

## Задание A - Хранилище и CRUD (group.py)
Модуль работает с CSV-файлом как с простейшей базой данных студентов. 
- `ensure_storage(path)` создаёт файл с заголовком `fio,birthdate,group,gpa` (и недостающие папки), если его ещё нет
```python
def ensure_storage(path: str | Path) -> None:
    path = Path(path)

    if path.exists():
        return

    path.parent.mkdir(parents=True, exist_ok=True)
    save_students(path, [])
```
- `load_students(path)` читает файл через `csv.DictReader`, каждую строку пропускает через `student_from_dict` (там же `gpa` из строки становится `float`) и поднимает `ValueError` при неверном заголовке, лишних колонках или некорректной строке (в сообщении номер строки файла)
```python

def load_students(path: str | Path) -> list[dict]:
    ensure_storage(path)

    with open(path, encoding="utf-8", newline="") as f:
        reader = csv.DictReader(f)

        if reader.fieldnames is None:
            raise ValueError(f"В файле {path} нет строки-заголовка")

        if tuple(reader.fieldnames) != STUDENT_FIELDS:
            raise ValueError(f"Неверный заголовок в файле {path}")

        students = []
        for line_number, row in enumerate(reader, start=2):
            if None in row:
                raise ValueError(f"В строке {line_number} файла {path} больше значений, чем колонок")

            try:
                students.append(student_from_dict(row))
            except (ValueError, TypeError) as error:
                raise ValueError(f"Строка {line_number} файла {path}: {error}") from error

    return students
```
- `save_students(path, students)` сначала проверяет все записи и только потом перезаписывает файл через `csv.DictWriter` (так при ошибке данных старый файл не пропадает). 
```python
def save_students(path: str | Path, students: list[dict]) -> None:
    for student in students:
        validate_student(student)

    rows = [
        [student[field] for field in STUDENT_FIELDS]
        for student in students
    ]

    write_csv(rows, path, header=STUDENT_FIELDS)
```

### CRUD
`add_student` (валидирует запись и дописывает в конец),`list_students(path, sort_by=None)` (`sort_by` может быть `None`, `"fio"` или `"gpa"`, иначе `ValueError`), `find_students` (поиск подстроки в ФИО без учёта регистра), `remove_student` (удаляет **все** записи с таким ФИО, возвращает их количество), `update_student(path, fio, **fields)` (обновляет поля **первой** записи с таким ФИО, неизвестное поле - `KeyError`, результат валидируется, возвращает `True`/`False`). Расположен в `src/lab09/group.py`.

## Задание B - CLI (cli_students.py)
Консольная утилита на `argparse` с подкомандами `add`, `list`, `find`, `remove`, `update`. У каждой подкоманды есть общий параметр `--db` с путём к хранилищу (по умолчанию `data/lab09/students.csv`), он пишется **после** названия подкоманды. Список выводится по одной записи на строку через `format_student` из ЛР8. Ошибки валидации и повреждённый файл выводятся понятным текстом в `stderr` с кодом возврата `1`, ошибки аргументов (`--gpa abc`, неизвестная подкоманда) обрабатывает `argparse` (код `2`). Расположен в `src/lab09/cli_students.py`.

```python
import argparse
import sys
from src.lab08.models import make_student, format_student
from src.lab09.group import add_student, list_students, find_students, remove_student, update_student

DEFAULT_DB = "data/lab09/students.csv"

def add_db_argument(parser: argparse.ArgumentParser) -> None:
    """Добавляет подкоманде общий параметр --db (путь к CSV-хранилищу)."""
    parser.add_argument(
        "--db", default=DEFAULT_DB, help=f"путь к CSV-хранилищу (по умолчанию {DEFAULT_DB})"
    )

def build_parser() -> argparse.ArgumentParser:
    """
    Создаёт парсер с подкомандами add, list, find, remove, update.
    Параметр --db есть у каждой подкоманды и пишется после её названия.
    """
    parser = argparse.ArgumentParser(
        description="Учёт студентов в CSV-файле: добавление, список, поиск, удаление, обновление"
    )
    sub = parser.add_subparsers(dest="command", required=True)

    p_add = sub.add_parser("add", help="добавить студента", description="Добавляет студента в хранилище.")
    add_db_argument(p_add)
    p_add.add_argument("--fio", required=True, help="ФИО (минимум фамилия и имя)")
    p_add.add_argument("--birthdate", required=True, help="дата рождения в формате YYYY-MM-DD")
    p_add.add_argument("--group", required=True, help="группа, например БИВТ-26-6-5")
    p_add.add_argument("--gpa", type=float, required=True, help="средний балл от 0.0 до 5.0")

    p_list = sub.add_parser("list", help="показать всех студентов", description="Выводит студентов по одному на строку.")
    add_db_argument(p_list)
    p_list.add_argument("--sort", choices=["fio", "gpa"], help="сортировать по ФИО или по среднему баллу")

    p_find = sub.add_parser("find", help="найти студентов по части ФИО", description="Ищет подстроку в ФИО без учёта регистра.")
    add_db_argument(p_find)
    p_find.add_argument("--q", required=True, help="подстрока для поиска в ФИО")

    p_remove = sub.add_parser("remove", help="удалить студента по ФИО", description="Удаляет все записи с точно таким ФИО.")
    add_db_argument(p_remove)
    p_remove.add_argument("--fio", required=True, help="ФИО студента (точное совпадение)")

    p_update = sub.add_parser("update", help="обновить данные студента", description="Обновляет указанные поля первой записи с таким ФИО.")
    add_db_argument(p_update)
    p_update.add_argument("--fio", required=True, help="ФИО студента (точное совпадение)")
    p_update.add_argument("--birthdate", help="новая дата рождения YYYY-MM-DD")
    p_update.add_argument("--group", help="новая группа")
    p_update.add_argument("--gpa", type=float, help="новый средний балл")

    return parser

def run_command(parser: argparse.ArgumentParser, args: argparse.Namespace) -> None:
    """Выполняет подкоманду."""
    if args.command == "add":
        student = make_student(args.fio, args.birthdate, args.group, args.gpa)
        add_student(args.db, student)
        print(f"Добавлен: {format_student(student)}")

    elif args.command == "list":
        students = list_students(args.db, args.sort)
        if not students:
            print("Студентов нет.")
        for student in students:
            print(format_student(student))

    elif args.command == "find":
        students = find_students(args.db, args.q)
        if not students:
            print("Ничего не найдено.")
        for student in students:
            print(format_student(student))

    elif args.command == "remove":
        removed = remove_student(args.db, args.fio)
        print(f"Удалено записей: {removed}")

    elif args.command == "update":
        fields = {}
        if args.birthdate is not None:
            fields["birthdate"] = args.birthdate
        if args.group is not None:
            fields["group"] = args.group
        if args.gpa is not None:
            fields["gpa"] = args.gpa

        if not fields:
            parser.error("укажите хотя бы одно поле для обновления: --birthdate, --group или --gpa")

        if update_student(args.db, args.fio, **fields):
            print(f"Обновлено: {args.fio}")
        else:
            print(f"Ошибка: студент не найден: {args.fio}", file=sys.stderr)
            sys.exit(1)

def main() -> None:
    parser = build_parser()
    args = parser.parse_args()

    try:
        run_command(parser, args)
    except (ValueError, TypeError) as error:
        print(f"Ошибка: {error}", file=sys.stderr)
        sys.exit(1)

if __name__ == "__main__":
    main()
```

### Пример работы
![Задание](images/lab09/img_01.png)

---

## Формат хранилища

Файл `data/lab09/students.csv`, кодировка UTF-8, разделитель `,`, первая строка - заголовок:

```csv
fio,birthdate,group,gpa
Иванов Иван,2007-10-10,БИВТ-26-6-1,4.3
Сидорова Анна,2007-03-22,БИВТ-26-6-2,4.7
Кузнецов Дмитрий,2006-12-05,БИВТ-26-6-1,3.8
```

## Обработка ошибок 

Например, GPA, не принадлежащий промежутку от 0.0 до 5.0.

![обработка ошибок](images/lab09/img_02.png)
