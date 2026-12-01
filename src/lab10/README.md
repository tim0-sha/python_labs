# ЛР10 - Структуры данных: Stack, Queue, Linked List и бенчмарки

## Теория

**Стек** - структура, в которой элементы кладут и забирают только с одного конца. Работает по принципу LIFO: последним пришёл - первым вышел. Стек сделан на обычном `list`: вершина - это последний элемент, поэтому `append` и `pop` с конца работают быстро, за O(1).

**Очередь** - работает по принципу FIFO: первым пришёл - первым вышел. Элементы добавляются в конец, а берутся с начала. Очередь сделана на `collections.deque`: и добавить справа, и забрать слева можно за O(1). На обычном `list` забрать первый элемент (`pop(0)`) долго, за O(n), потому что все остальные элементы приходится сдвигать.

**Связный список** - цепочка узлов. В каждом узле лежит значение и ссылка на следующий узел, а у последнего узла ссылка равна `None`. Весь список задаётся ссылкой на первый узел (голову). Узлы лежат в памяти где угодно, поэтому добавить элемент в начало просто (O(1)), а добраться до элемента по номеру тяжело (O(n)): нужно идти от головы по ссылкам.

Сложность основных операций:

- стек на `list`: добавить, снять, посмотреть вершину - O(1)
- очередь на `deque`: добавить в конец, взять из начала - O(1)
- очередь на `list`: взять из начала через `pop(0)` - O(n)
- связный список: добавить в начало - O(1); добавить в конец, вставить по индексу, удалить, узнать длину, развернуть - O(n)
- обычный `list`: вставка в начало через `insert(0, x)` - O(n), доступ по индексу - O(1)

## Задание A - Стек и очередь (structures.py)

Стек - это функции над `list`: `stack_push` добавляет элемент на вершину, `stack_pop` снимает и возвращает верхний элемент (если стек пуст - `IndexError` с понятным сообщением), `stack_peek` показывает верхний элемент без удаления (если стек пуст - `None`), `stack_is_empty` проверяет, пуст ли стек.

Очередь - это функции над `deque`: `queue_enqueue` добавляет элемент в конец, `queue_dequeue` берёт элемент из начала (если очередь пуста - `IndexError`), `queue_peek` показывает первый элемент без удаления (если пуста - `None`), `queue_is_empty` проверяет, пуста ли очередь.

Функция `is_balanced(s)` проверяет скобки `()`, `[]`, `{}` за один проход со стеком: открывающую скобку кладём в стек, а когда встречаем закрывающую, снимаем верхнюю скобку из стека и смотрим, подходит ли она по паре. Если не подходит или стек уже пуст - последовательность неправильная. В конце стек должен быть пустым. Остальные символы игнорируются.


```python 
from collections import deque

def stack_push(st: list, item) -> None:
    """Добавляет элемент item на вершину стека."""
    st.append(item)

def stack_pop(st: list):
    """Снимает верхний элемент стека и возвращает его."""
    if not st:
        raise IndexError("Нельзя снять элемент: стек пуст")
    return st.pop()

def stack_peek(st: list):
    """
    Возвращает верхний элемент стека без удаления.
    Если стек пуст - возвращает None.
    """
    if not st:
        return None
    return st[-1]

def stack_is_empty(st: list) -> bool:
    """True, если стек пуст."""
    return len(st) == 0


def queue_enqueue(q: deque, item) -> None:
    """Добавляет элемент item в конец очереди."""
    q.append(item)

def queue_dequeue(q: deque):
    """Берёт элемент из начала очереди и возвращает его."""
    if not q:
        raise IndexError("Нельзя взять элемент: очередь пуста")
    return q.popleft()

def queue_peek(q: deque):
    """
    Возвращает первый элемент очереди без удаления.
    """
    if not q:
        return None
    return q[0]

def queue_is_empty(q: deque) -> bool:
    """True, если очередь пуста."""
    return len(q) == 0


def is_balanced(s: str) -> bool:
    """
    Проверяет скобочную последовательность для скобок (), [], {}.
    Все остальные символы игнорируются. Решение - один проход со стеком.

    is_balanced("([]{})") -> True
    is_balanced("([)]")   -> False
    is_balanced("((")     -> False
    is_balanced("")       -> True
    """
    pairs = {")": "(", "]": "[", "}": "{"}
    st = []

    for ch in s:
        if ch in "([{":
            stack_push(st, ch)
        elif ch in pairs:
            if stack_is_empty(st) or stack_pop(st) != pairs[ch]:
                return False

    return stack_is_empty(st)


if __name__ == "__main__":
    print("Стек")
    st = []
    stack_push(st, 1)
    stack_push(st, 2)
    stack_push(st, 3)
    print("после push 1, 2, 3:", st)
    print("peek:", stack_peek(st))
    print("pop:", stack_pop(st), "->", st)
    print("is_empty:", stack_is_empty(st))
    print("peek пустого стека:", stack_peek([]))
    try:
        stack_pop([])
    except IndexError as e:
        print("pop пустого стека -> IndexError:", e)

    print("Очередь")
    q = deque()
    queue_enqueue(q, "a")
    queue_enqueue(q, "b")
    queue_enqueue(q, "c")
    print("после enqueue a, b, c:", list(q))
    print("peek:", queue_peek(q))
    print("dequeue:", queue_dequeue(q), "->", list(q))
    print("is_empty:", queue_is_empty(q))
    try:
        queue_dequeue(deque())
    except IndexError as e:
        print("dequeue пустой очереди -> IndexError:", e)

    print("Скобочная последовательность")
    for text in ["([]{})", "([)]", "((", "", "a(b)c", ")("]:
        print(f"{text} -> {is_balanced(text)}")

```

Файл: `src/lab10/structures.py`. Запуск примеров: `python -m src.lab10.structures`.

![Задание A - стек, очередь и is_balanced](../../images/lab10/img_01.png)

## Задание B - Односвязный список (linked_list.py)

Единственный класс в работе - `Node`, у него два поля (`value` и `next`) и только конструктор. Всё остальное сделано функциями. Список задаётся ссылкой на голову: это либо `Node`, либо `None` (пустой список).

Важное правило: голова может измениться (например, при добавлении в начало), поэтому функции, которые могут её изменить, **возвращают новую голову**. Вызывать их нужно с присваиванием: `head = ll_prepend(head, x)`. Если не присвоить результат, `head` так и будет указывать на старую голову.

Функции:

- `ll_from_list(values)` - собирает связный список из обычного списка и возвращает голову; из пустого списка получается `None`
- `ll_to_list(head)` - превращает связный список обратно в обычный список
- `ll_length(head)` - считает узлы проходом от головы
- `ll_prepend(head, value)` - добавляет элемент в начало за O(1), возвращает новую голову
- `ll_append(head, value)` - добавляет элемент в конец (доходит до последнего узла), O(n)
- `ll_insert(head, idx, value)` - вставляет элемент на позицию `idx`; можно вставить в начало (`idx = 0`) и в конец (`idx` равен длине), при других индексах - `IndexError`
- `ll_remove(head, value)` - удаляет первое вхождение значения; если такого значения нет - `ValueError`
- `ll_reverse(head)` - разворачивает список на месте тремя ссылками `prev`, `cur`, `nxt`, без копирования значений
- `ll_repr(head)` - возвращает строку вида `[1] -> [2] -> [3] -> None`, для пустого списка - `None`

Список до и после `ll_reverse`:

```
до:    [0] -> [1] -> [2] -> [3] -> [4] -> None
после: [4] -> [3] -> [2] -> [1] -> [0] -> None
```

Как работает разворот: на каждом шаге запоминаем следующий узел (`nxt = cur.next`), потом разворачиваем ссылку назад (`cur.next = prev`) и сдвигаем `prev` и `cur` на шаг вперёд. Когда `cur` дошёл до `None`, в `prev` лежит бывший последний узел - он и становится новой головой. Запоминать `nxt` нужно, чтобы не потерять остаток списка после смены ссылки.

```python
class Node:
    """Узел односвязного списка: значение и ссылка на следующий узел (или None)."""

    def __init__(self, value, next=None):
        self.value = value
        self.next = next

def ll_from_list(values: list) -> Node | None:
    """
    Собирает связный список из обычного списка и возвращает его голову.

    ll_from_list([1, 2, 3]) -> [1] -> [2] -> [3] -> None
    ll_from_list([]) -> None
    """
    head = None
    for value in reversed(values):
        head = Node(value, head)
    return head


def ll_to_list(head: Node | None) -> list:
    """Возвращает значения узлов от головы к хвосту обычным списком."""
    result = []
    cur = head
    while cur is not None:
        result.append(cur.value)
        cur = cur.next
    return result


def ll_length(head: Node | None) -> int:
    """Количество узлов (проходом от головы, O(n))."""
    count = 0
    cur = head
    while cur is not None:
        count += 1
        cur = cur.next
    return count


def ll_prepend(head: Node | None, value) -> Node:
    """
    Добавляет элемент в начало за O(1) и возвращает новую голову.
    Ничего не сдвигается: новый узел просто указывает на старую голову.
    """
    return Node(value, head)


def ll_append(head: Node | None, value) -> Node:
    """
    Добавляет элемент в конец (проходом от головы, O(n)) и возвращает голову.
    Для пустого списка возвращается новый единственный узел.
    """
    new_node = Node(value)

    if head is None:
        return new_node

    cur = head
    while cur.next is not None:   # идём до последнего узла
        cur = cur.next
    cur.next = new_node

    return head


def ll_insert(head: Node | None, idx: int, value) -> Node:
    """
    Вставляет элемент так, чтобы он оказался на позиции idx, и возвращает голову.
    Допустимо 0 <= idx <= длина списка (idx == 0 - вставка в начало,
    idx == длине - вставка в конец). 
    """
    if idx < 0 or idx > ll_length(head):
        raise IndexError(f"Индекс {idx} вне диапазона для списка длины {ll_length(head)}")

    if idx == 0:
        return ll_prepend(head, value)

    prev = head
    for _ in range(idx - 1):
        prev = prev.next

    prev.next = Node(value, prev.next)
    return head


def ll_remove(head: Node | None, value) -> Node | None:
    """
    Удаляет первое вхождение value и возвращает голову (она может смениться,
    а у списка из одного элемента станет None).
    """
    if head is not None and head.value == value:
        return head.next

    prev = head
    while prev is not None and prev.next is not None:
        if prev.next.value == value:
            prev.next = prev.next.next
            return head
        prev = prev.next

    raise ValueError(f"Значения {value} нет в списке")


def ll_reverse(head: Node | None) -> Node | None: 
    """
    Разворачивает список на месте (без копирования значений), тремя ссылками
    prev / cur / nxt, и возвращает новую голову (бывший последний узел).
    Использовать надо так: head = ll_reverse(head)
    """
    prev = None
    cur = head

    while cur is not None:
        nxt = cur.next    # запоминаем следующий узел, пока не потеряли
        cur.next = prev   # разворачиваем ссылку назад
        prev = cur        # сдвигаем prev и cur на шаг вперёд
        cur = nxt

    return prev


def ll_repr(head: Node | None) -> str:
    """
    Строковое представление: "[1] -> [2] -> [3] -> None"; для пустого списка "None".
    """
    parts = []
    cur = head
    while cur is not None:
        parts.append(f"[{cur.value}]")
        cur = cur.next

    if not parts:
        return "None"
    return " -> ".join(parts) + " -> None"


if __name__ == "__main__":
    head = ll_from_list([1, 2, 3])
    print("from_list([1, 2, 3]):", ll_repr(head))
    print("to_list:", ll_to_list(head), "| length:", ll_length(head))

    head = ll_prepend(head, 0)
    print("prepend 0:", ll_repr(head))
    head = ll_append(head, 4)
    print("append 4:", ll_repr(head))
    head = ll_insert(head, 2, 99)
    print("insert(2, 99):", ll_repr(head))
    head = ll_remove(head, 99)
    print("remove 99:", ll_repr(head))

    print("ll_reverse")
    print("до:   ", ll_repr(head))
    head = ll_reverse(head)
    print("после:", ll_repr(head))

    print("Ошибки")
    try:
        ll_insert(head, 10, 5)
    except IndexError as e:
        print("insert вне диапазона -> IndexError:", e)
    try:
        ll_remove(head, 1000)
    except ValueError as e:
        print("remove отсутствующего -> ValueError:", e)
    print("пустой список:", ll_repr(None), "| from_list([]) is None:", ll_from_list([]) is None)
```

Файл: `src/lab10/linked_list.py`. Запуск примеров: `python -m src.lab10.linked_list`.

![Задание B - примеры функций ll_*](../../images/lab10/img_02.png)

## Задание C - Бенчмарки (bench.py)

Через `timeit` измеряется время всей серии из `n` операций, для `n = 10 000` и `n = 100 000`:

- очередь: `n` раз `list.pop(0)` против `n` раз `deque.popleft()`
- вставка в начало: `n` раз `list.insert(0, x)` против `n` раз `head = ll_prepend(head, x)`

Результат (`data/lab10/bench.csv`). В колонках `list` и `deque_ll` время в секундах на всю серию (у очереди `deque_ll` - это `deque`, у вставки - связный список), а `ratio` показывает, во сколько раз `list` медленнее:

```
operation,n,list,deque_ll,ratio
queue_pop_front,10000,0.004712,0.000201,23.4
insert_front,10000,0.009887,0.001173,8.4
queue_pop_front,100000,0.780933,0.002337,334.1
insert_front,100000,1.273345,0.017285,73.7
```

```python
import timeit
from collections import deque
from src.lab04.io_txt_csv import write_csv
from src.lab10.linked_list import ll_prepend


def pop_all_list(lst: list) -> None:
    """Снимает все элементы с начала обычного списка: n раз lst.pop(0)."""
    for _ in range(len(lst)):
        lst.pop(0)


def pop_all_deque(dq: deque) -> None:
    """Снимает все элементы с начала deque: n раз dq.popleft()."""
    for _ in range(len(dq)):
        dq.popleft()


def insert_front_list(n: int) -> None:
    """Вставляет n элементов в начало обычного списка: n раз lst.insert(0, x)."""
    lst = []
    for i in range(n):
        lst.insert(0, i)


def prepend_linked_list(n: int) -> None:
    """Вставляет n элементов в начало связного списка: n раз head = ll_prepend(head, x)."""
    head = None
    for i in range(n):
        head = ll_prepend(head, i)


def measure(prepare, run, repeats: int = 1) -> float:
    """Время run(data) в секундах."""
    best = None
    for _ in range(repeats):
        data = prepare()
        t = timeit.timeit(lambda: run(data), number=1)
        if best is None or t < best:
            best = t
    return best


def main() -> None:
    """Запускает бенчмарки, выводит таблицу в консоль и сохраняет её в CSV."""
    csv_rows: list[tuple[str, int, str, str, str]] = []

    for n in [10_000, 100_000]:
        # 1. Очередь: n раз list.pop(0) против n раз deque.popleft()
        t_list = measure(lambda: list(range(n)), pop_all_list)
        t_deque = measure(lambda: deque(range(n)), pop_all_deque, repeats=5)
        csv_rows.append(("queue_pop_front", n, f"{t_list:.6f}", f"{t_deque:.6f}", f"{t_list / t_deque:.1f}"))

        # 2. Вставка в начало: n раз list.insert(0, x) против n раз ll_prepend
        t_list = measure(lambda: n, insert_front_list)
        t_ll = measure(lambda: n, prepend_linked_list, repeats=5)
        csv_rows.append(("insert_front", n, f"{t_list:.6f}", f"{t_ll:.6f}", f"{t_list / t_ll:.1f}"))

    header = ("operation", "n", "list", "deque_ll", "ratio")
    write_csv(csv_rows, "data/lab10/bench.csv", header=header)

    print(f"{'Operation':<16} | {'N':<8} | {'List':<10} | {'Deque/LL':<10} | {'Ratio':<8}")
    print("-" * 64)
    for operation, n, t_list, t_other, ratio in csv_rows:
        print(f"{operation:<16} | {n:<8} | {t_list:<10} | {t_other:<10} | {ratio:<8}")


if __name__ == "__main__":
    main()
```

Файл: `src/lab10/bench.py`. Запуск: `python -m src.lab10.bench` (занимает несколько секунд).

![Задание C - таблица бенчмарка](../../images/lab10/img_03.png)

## Выводы по бенчмаркам

**Почему `pop(0)` медленный.** Обычный `list` хранит ссылки на элементы в одном непрерывном массиве. Когда убирают первый элемент, все остальные приходится сдвинуть на одно место влево. Поэтому одна операция занимает время, пропорциональное длине списка (O(n)).

**Почему `ll_prepend` не замедляется с ростом `n`.** Для добавления в начало не нужно трогать остальные узлы. Функция создаёт один новый узел, записывает в его `next` старую голову и возвращает этот узел как новую голову. Количество действий всегда одинаковое и не зависит от длины списка (O(1)).