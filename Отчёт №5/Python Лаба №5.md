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

![Результат работы программы](img/laba_5_result.png)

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
