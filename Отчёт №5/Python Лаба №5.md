**Министерство образования и науки Российской Федерации**

**Федеральное государственное автономное образовательное учреждение высшего образования «Омский государственный технический университет»**

**Кафедра «Автоматизация и робототехника»**

**Отчёт к лабораторной работе №5**

**По дисциплине «Программирование Python»**

Выполнил:

Студент ОмГТУ

группы УТС-251т

Калиниченко Е. В.

Проверил:

Доцент, кандидат наук

Ситников Дмитрий Владимирович

Омск 2026 г.

**Цель работы**

Изучить основы объектно-ориентированного программирования в Python (классы, инкапсуляция, наследование, полиморфизм) и получить практические навыки разработки настольного приложения с графическим интерфейсом на библиотеке Tkinter для моделирования и контроля мехатронного объекта.

**Задание**

Парк роботов. Разработать приложение для учёта и контроля парка роботов.

Требуемый минимальный состав классов:

*   Robot — идентификатор, имя, заряд, статус;
*   Fleet — коллекция роботов, поиск, статистика;
*   InspectionRobot — потомок Robot с дополнительным полем.

Требования к окну:

*   выбор робота (Combobox);
*   добавление нового робота через Entry с проверкой ввода;
*   таблица статусов (Treeview);
*   вывод среднего заряда парка.

Общие требования:

1.  Python 3 + Tkinter/ttk.
2.  Не менее трёх классов: два класса модели, связанных наследованием, и класс окна приложения (наследник tk.Tk).
3.  Инкапсуляция (минимум одно свойство с проверкой), наследование с вызовом super(), полиморфизм (переопределённый метод).
4.  Метод \_\_str\_\_ хотя бы в одном классе модели.
5.  Отделение логики модели от интерфейса (классы модели не импортируют tkinter).
6.  Не менее четырёх разных типов виджетов, в том числе Canvas или Progressbar.
7.  Обработка некорректного ввода через try/except без аварийного завершения.
8.  Функция main(), docstring у классов, комментарии к основным блокам.

**Краткие теоретические сведения**

Класс и объект. Класс — шаблон, описывающий атрибуты (данные) и методы (операции) объекта. Экземпляр создаётся вызовом класса. Метод \_\_init\_\_ задаёт начальное состояние, параметр self — ссылка на текущий объект. Специальный метод \_\_str\_\_ задаёт строковое представление объекта для print().

Инкапсуляция. Сокрытие внутреннего состояния и доступ к нему через контролируемый интерфейс. Атрибуты с \_ — защищённые, с \_\_ — приватные (name mangling). Для проверки значений при присваивании применяют свойства @property и сеттер @имя.setter.

Наследование и полиморфизм. Класс-потомок расширяет или изменяет поведение базового класса; обращение к базовому — через super(). Полиморфизм — возможность работать с объектами разных классов через единый интерфейс: код вызывает метод, а конкретная реализация выбирается по типу объекта.

Tkinter. Приложение строится из окна tk.Tk, виджетов (ttk.Label, ttk.Button, ttk.Entry, ttk.Combobox, ttk.Progressbar, ttk.Treeview, tk.Canvas и др.) и обработчиков событий. Выполнение определяется событиями: главный цикл mainloop() ожидает события и вызывает обработчики. Периодические действия организуются методом after(мс, функция); time.sleep() в обработчике недопустим — он «замораживает» окно. Связанные переменные StringVar, DoubleVar, IntVar автоматически обновляют виджеты. Диалоги ошибок — messagebox.showerror(), messagebox.showwarning().

Принцип проектирования. Логика предметной области (классы модели) не должна зависеть от виджетов. Окно — отдельный класс-наследник tk.Tk, который хранит ссылку на объект модели, передаёт ему команды и отображает состояние. Это позволяет тестировать модель без интерфейса.

**Код программы**

```python
import tkinter as tk
from tkinter import ttk, messagebox


class Robot:
    """Модель робота парка: идентификатор, имя, заряд, статус."""

    VALID_STATUSES = ("Свободен", "В работе", "На обслуживании")

    def __init__(self, robot_id, name, battery=100.0, status="Свободен"):
        self.robot_id = robot_id
        self.name = name
        self._battery = 0.0
        self.battery = battery
        self._status = "Свободен"
        self.status = status

    @property
    def battery(self):
        """Заряд батареи, %."""
        return self._battery

    @battery.setter
    def battery(self, value):
        try:
            value = float(value)
        except (TypeError, ValueError):
            raise ValueError("Заряд должен быть числом")
        if not 0.0 <= value <= 100.0:
            raise ValueError("Заряд должен быть в диапазоне 0...100 %")
        self._battery = value

    @property
    def status(self):
        """Текущий статус робота."""
        return self._status

    @status.setter
    def status(self, value):
        if value not in self.VALID_STATUSES:
            raise ValueError(
                f"Недопустимый статус: {value}. "
                f"Допустимо: {', '.join(self.VALID_STATUSES)}")
        self._status = value

    def needs_charge(self):
        """Полиморфный метод: нужен ли роботу заряд."""
        return self._battery < 20.0

    def assign(self):
        """Назначить робота на работу."""
        if self._battery <= 0.0:
            raise ValueError("Нельзя назначить робота с нулевым зарядом")
        self.status = "В работе"

    def release(self):
        """Снять робота с работы."""
        self.status = "Свободен"

    def __str__(self):
        return (f"[{self.robot_id}] {self.name}: заряд={self._battery:.1f} %, "
                f"статус={self._status}")


class InspectionRobot(Robot):
    """Инспекционный робот: дополнительное поле — зона инспекции."""

    def __init__(self, robot_id, name, zone, battery=100.0, status="Свободен"):
        super().__init__(robot_id, name, battery, status)
        self.zone = zone

    def needs_charge(self):
        """Инспекционному роботу заряд нужен раньше — порог 30 %."""
        return self._battery < 30.0

    def __str__(self):
        base = super().__str__()
        return f"{base}, зона={self.zone}"


class Fleet:
    """Коллекция роботов: добавление, поиск, статистика."""

    def __init__(self):
        self._robots = []

    def add(self, robot):
        """Добавить робота с проверкой уникальности идентификатора."""
        if self.find(robot.robot_id) is not None:
            raise ValueError(f"Робот с id={robot.robot_id} уже существует")
        self._robots.append(robot)

    def find(self, robot_id):
        """Найти робота по идентификатору (или None)."""
        for r in self._robots:
            if r.robot_id == robot_id:
                return r
        return None

    def all(self):
        return list(self._robots)

    def average_battery(self):
        """Средний заряд парка, %."""
        if not self._robots:
            return 0.0
        return sum(r.battery for r in self._robots) / len(self._robots)

    def charge_needed(self):
        """Список роботов, которым нужен заряд."""
        return [r for r in self._robots if r.needs_charge()]

    def busy_count(self):
        """Количество роботов, находящихся в работе."""
        return sum(1 for r in self._robots if r.status == "В работе")

    def __len__(self):
        return len(self._robots)


class FleetApp(tk.Tk):
    """Главное окно приложения «Парк роботов»."""

    def __init__(self, fleet):
        super().__init__()
        self.title("Парк роботов")
        self.resizable(False, False)
        self.fleet = fleet
        self.selected_id = tk.StringVar()
        self.avg_var = tk.StringVar(value="Средний заряд парка: —")
        self._build_widgets()
        self._refresh()

    def _build_widgets(self):
        add_frame = ttk.LabelFrame(self, text="Добавление робота")
        add_frame.grid(row=0, column=0, columnspan=2, sticky="ew", padx=5, pady=5)

        ttk.Label(add_frame, text="ID:").grid(row=0, column=0, sticky="w")
        self.entry_id = ttk.Entry(add_frame, width=8)
        self.entry_id.grid(row=0, column=1, padx=3, pady=2)

        ttk.Label(add_frame, text="Имя:").grid(row=0, column=2, sticky="w")
        self.entry_name = ttk.Entry(add_frame, width=15)
        self.entry_name.grid(row=0, column=3, padx=3, pady=2)

        ttk.Label(add_frame, text="Заряд, %:").grid(row=0, column=4, sticky="w")
        self.entry_battery = ttk.Entry(add_frame, width=8)
        self.entry_battery.grid(row=0, column=5, padx=3, pady=2)

        ttk.Label(add_frame, text="Тип:").grid(row=0, column=6, sticky="w")
        self.combo_type = ttk.Combobox(
            add_frame, values=["Robot", "InspectionRobot"],
            state="readonly", width=16)
        self.combo_type.current(0)
        self.combo_type.grid(row=0, column=7, padx=3, pady=2)

        ttk.Label(add_frame, text="Зона (для инспекц.):").grid(row=0, column=8, sticky="w")
        self.entry_zone = ttk.Entry(add_frame, width=10)
        self.entry_zone.grid(row=0, column=9, padx=3, pady=2)

        ttk.Button(add_frame, text="Добавить",
                   command=self._on_add).grid(row=0, column=10, padx=5)

        sel_frame = ttk.LabelFrame(self, text="Выбор робота")
        sel_frame.grid(row=1, column=0, sticky="nsew", padx=5, pady=5)
        self.combo_select = ttk.Combobox(
            sel_frame, textvariable=self.selected_id,
            state="readonly", width=28)
        self.combo_select.pack(padx=5, pady=5)
        self.combo_select.bind("<<ComboboxSelected>>", self._on_select)

        ttk.Button(sel_frame, text="Назначить на работу",
                   command=self._on_assign).pack(fill="x", padx=5, pady=2)
        ttk.Button(sel_frame, text="Снять с работы",
                   command=self._on_release).pack(fill="x", padx=5, pady=2)
        ttk.Button(sel_frame, text="Разрядить на 10 %",
                   command=self._on_discharge).pack(fill="x", padx=5, pady=2)
        ttk.Button(sel_frame, text="Зарядить до 100 %",
                   command=self._on_charge).pack(fill="x", padx=5, pady=2)

        self.bar = ttk.Progressbar(sel_frame, maximum=100, length=200)
        self.bar.pack(fill="x", padx=5, pady=5)
        self.info = tk.StringVar(value="Робот не выбран")
        ttk.Label(sel_frame, textvariable=self.info).pack(anchor="w", padx=5)

        tree_frame = ttk.LabelFrame(self, text="Таблица статусов")
        tree_frame.grid(row=1, column=1, sticky="nsew", padx=5, pady=5)
        columns = ("id", "name", "battery", "status", "zone")
        self.tree = ttk.Treeview(tree_frame, columns=columns,
                                 show="headings", height=8)
        for col, title, width in (
                ("id", "ID", 50), ("name", "Имя", 120),
                ("battery", "Заряд, %", 80), ("status", "Статус", 100),
                ("zone", "Зона", 90)):
            self.tree.heading(col, text=title)
            self.tree.column(col, width=width, anchor="center")
        self.tree.pack(fill="both", expand=True, padx=5, pady=5)

        ttk.Label(self, textvariable=self.avg_var).grid(
            row=2, column=0, columnspan=2, pady=5)

    def _selected_robot(self):
        """Вернуть выбранного робота или None (с предупреждением)."""
        robot = self.fleet.find(self.selected_id.get().split(" — ")[0])
        if robot is None:
            messagebox.showwarning("Внимание", "Сначала выберите робота")
        return robot

    def _on_add(self):
        """Добавление робота с проверкой ввода через try/except."""
        try:
            rid = self.entry_id.get().strip()
            name = self.entry_name.get().strip()
            if not rid or not name:
                raise ValueError("ID и имя не должны быть пустыми")
            battery = float(self.entry_battery.get().replace(",", "."))
            rtype = self.combo_type.get()
            if rtype == "InspectionRobot":
                zone = self.entry_zone.get().strip()
                if not zone:
                    raise ValueError("Для инспекционного робота укажите зону")
                robot = InspectionRobot(rid, name, zone, battery)
            else:
                robot = Robot(rid, name, battery)
            self.fleet.add(robot)
        except ValueError as err:
            messagebox.showerror("Ошибка ввода", str(err))
            return
        self.entry_id.delete(0, tk.END)
        self.entry_name.delete(0, tk.END)
        self.entry_battery.delete(0, tk.END)
        self.entry_zone.delete(0, tk.END)
        self._refresh()

    def _on_select(self, event=None):
        robot = self.fleet.find(self.selected_id.get().split(" — ")[0])
        if robot is None:
            return
        self.bar["value"] = robot.battery
        self.info.set(str(robot))

    def _on_assign(self):
        """Назначить выбранного робота на работу."""
        robot = self._selected_robot()
        if robot is None:
            return
        try:
            robot.assign()
        except ValueError as err:
            messagebox.showerror("Ошибка", str(err))
            return
        self._on_select()
        self._refresh()

    def _on_release(self):
        """Снять выбранного робота с работы."""
        robot = self._selected_robot()
        if robot is None:
            return
        robot.release()
        self._on_select()
        self._refresh()

    def _on_discharge(self):
        """Уменьшить заряд выбранного робота на 10 %."""
        robot = self._selected_robot()
        if robot is None:
            return
        try:
            robot.battery = robot.battery - 10.0
        except ValueError as err:
            messagebox.showerror("Ошибка", str(err))
            return
        self._on_select()
        self._refresh()

    def _on_charge(self):
        """Зарядить выбранного робота до 100 %."""
        robot = self._selected_robot()
        if robot is None:
            return
        robot.battery = 100.0
        self._on_select()
        self._refresh()

    def _refresh(self):
        """Обновление таблицы, Combobox и среднего заряда."""
        robots = self.fleet.all()
        self.combo_select["values"] = [f"{r.robot_id} — {r.name}" for r in robots]
        for item in self.tree.get_children():
            self.tree.delete(item)
        for r in robots:
            zone = getattr(r, "zone", "—")
            self.tree.insert("", tk.END, values=(
                r.robot_id, r.name, f"{r.battery:.1f}", r.status, zone))
        self.avg_var.set(
            f"Средний заряд парка: {self.fleet.average_battery():.1f} % "
            f"(роботов: {len(self.fleet)}, в работе: {self.fleet.busy_count()}, "
            f"требуют заряда: {len(self.fleet.charge_needed())})")


def main():
    """Точка входа: создание парка и запуск окна."""
    fleet = Fleet()
    fleet.add(Robot("R1", "Погрузчик", 80.0))
    fleet.add(Robot("R2", "Курьер", 15.0, status="В работе"))
    fleet.add(InspectionRobot("I1", "Инспектор", "Склад A", 45.0))
    app = FleetApp(fleet)
    app.mainloop()


if __name__ == "__main__":
    main()
```
**Результаты выполнения программы:**

**![](data:image/png;base64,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)**

**Выводы**

В ходе выполнения лабораторной работы изучены основы объектно-ориентированного программирования в Python и получены практические навыки разработки настольного приложения на Tkinter.

Разработано приложение «Парк роботов» (Вариант 12), в котором:

реализованы три класса модели — Robot, InspectionRobot (наследник с вызовом super() и переопределённым методом needs\_charge() — полиморфизм) и Fleet (коллекция с поиском и статистикой);

продемонстрирована инкапсуляция: свойство battery с сеттером, проверяющим диапазон 0...100 %, и защищённый атрибут \_battery;

метод \_\_str\_\_ реализован в обоих классах роботов, причём в потомке он расширяет представление базового класса;

логика модели полностью отделена от интерфейса: классы модели не импортируют tkinter, что позволяет тестировать их без окна;

интерфейс использует более четырёх типов виджетов: ttk.Entry, ttk.Combobox, ttk.Button, ttk.Label, ttk.LabelFrame, ttk.Progressbar, ttk.Treeview;

некорректный ввод (нечисловой заряд, выход за диапазон, пустые поля, дубликат ID, разряд ниже нуля) обрабатывается через try/except с выводом диалоговых сообщений без аварийного завершения программы;

имеются функция main(), docstring у всех классов и комментарии к основным блокам.

Таким образом, цель работы достигнута: освоены принципы ООП (инкапсуляция, наследование, полиморфизм) и приёмы построения событийно-управляемого оконного приложения на Tkinter с отделением модели от представления.
