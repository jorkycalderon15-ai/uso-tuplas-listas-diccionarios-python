# Tkinter project

```python
# Ejemplo de Treeview
import tkinter as tk
# type: ignore
from tkinter import ttk
from service.task_service import TaskService

class AppWindow(tk.Tk):

    def __init__(self, task_service: TaskService) -> None:
        super().__init__()
        self._task_service = task_service

        self.title("Tkinter desde POO")
        self.geometry("500x500")
        self.resizable(False, False)

        self.users: list[dict[str, str]] = [
            {"fname": "Juan", "lname": "Santana", "age": "18"},
            {"fname": "Carlos", "lname": "Rodríguez", "age": "37"},
            {"fname": "María", "lname": "Rosario", "age": "28"},
        ]

        # Widgets
        self.create_widgets()
        self.tree.bind("<<TreeviewSelect>>", self.on_select)

    def create_widgets(self) -> None:
        label = tk.Label(self, text="Bienvenido a mi App")
        label.pack()

        label_fname = tk.Label(self, text="Nombre: ")
        label_fname.pack()
        self.fname = tk.Entry(self)
        self.fname.pack()

        label_lname = tk.Label(self, text="Apellido: ")
        label_lname.pack()
        self.lname = tk.Entry(self)
        self.lname.pack()

        label_age = tk.Label(self, text="Edad: ")
        label_age.pack()
        self.age = tk.Entry(self)
        self.age.pack()

        self.tree = ttk.Treeview(self, columns=("Column1", "Column2"))
        self.tree.column("#0", width=150)
        self.tree.column("Column1", width=150, anchor="center")
        self.tree.column("Column2", width=150, anchor="center")

        self.tree.heading("#0", text="Nombre")
        self.tree.heading("Column1", text="Apellido")
        self.tree.heading("Column2", text="Edad")

        button = tk.Button(self, text="Insertar usuarios",
                           command=self.get_user)
        button.pack()

    def get_user(self):
        fname = self.fname.get()
        lname = self.lname.get()
        age = self.age.get()

        self.users.append({"fname": fname, "lname": lname, "age": age})

        self.show_table()
        self.clear_inputs()

    def show_table(self):
        self.clear_table()

        for user in self.users:
            self.tree.insert(
                "", "end", text=f"{user["fname"]}", values=(f"{user["lname"]}", f"{user["age"]}"))

        self.tree.pack()

    def clear_table(self):
        for item in self.tree.get_children():
            self.tree.delete(item)

    def clear_inputs(self):
        self.fname.delete(0, "end")
        self.lname.delete(0, "end")
        self.age.delete(0, "end")

    def on_select(self, event: tk.Event) -> None:
        selected_item = self.tree.selection()  # IDs seleccionados

        if selected_item:
            item_id = selected_item[0]

            item_text = self.tree.item(item_id, "text")  # texto del nodo
            # item_values = self.tree.item(item_id, "values")  # Opciones del nodo
            print("Seleccionaste:", item_values)
```

## Otros widgets

> Clase del día 26-03-26

```python
import tkinter as tk
from service.task_service import TaskService

class AppWindow(tk.Tk):

    def __init__(self, task_service: TaskService) -> None:
        super().__init__()
        self._task_service = task_service

        self.title("Tkinter desde POO")
        self.geometry("500x500")
        self.resizable(False, False)

        # Widgets
        self.create_widgets()

    def create_widgets(self) -> None:
        label = tk.Label(self, text="Bienvenido a mi App")
        label.pack()

        pl = [(1, "Python"), (2, "Java"), (3, "C++"), (4, "C#")]

        #! List box
        self.lb = tk.Listbox(self)
        for i, lp in pl:
            self.lb.insert(i, lp)

        self.lb.pack()

        #! Radio button
        self.gender = tk.IntVar()
        tk.Radiobutton(self, text="Hombre",
                       variable=self.gender, value=0).pack()

        tk.Radiobutton(self, text="Mujer",
                       variable=self.gender, value=1).pack()

        #! Check button
        tk.Label(self, text="¿Cuáles lenguajes de programación dominas?").pack()
        # Python
        self.python_value = tk.IntVar()

        self.python_checkbutton = tk.Checkbutton(
            self, text="Python", variable=self.python_value)
        self.python_checkbutton.pack()

        # PHP
        self.php_value = tk.IntVar()

        self.php_checkbutton = tk.Checkbutton(
            self, text="PHP", variable=self.php_value)
        self.php_checkbutton.pack()

        # Java
        self.java_value = tk.IntVar()

        self.java_checkbutton = tk.Checkbutton(
            self, text="Java", variable=self.java_value)
        self.java_checkbutton.pack()

        self.button = tk.Button(self, text="Capturar",
                                command=self.get_value)
        self.button.pack()

    def get_value(self):
        for i in self.lb.curselection():  # type:ignore
            print(self.lb.get(i))  # type:ignore
        # gender = self.gender.get()

        # if gender == 0:
        #     print("Dios bendiga a los hombre de este grupo")
        # else:
        #     print("Son el ser más apreciado que Dios creo.")

        # python = self.python_value.get()
        # php = self.php_value.get()
        # java = self.java_value.get()

        # print("PHP", python)
        # print("Python", php)
        # print("Java", java)

```

## Grid

```python
import tkinter as tk
from service.task_service import TaskService

class AppWindow(tk.Tk):

    def __init__(self, task_service: TaskService) -> None:
        super().__init__()
        self._task_service = task_service

        self.title("Tkinter desde POO")
        self.geometry("500x500")
        self.resizable(False, False)

        # Widgets
        self.create_widgets()

    def create_widgets(self) -> None:
        for row in range(3):
            for col in range(3):
                tk.Button(self, text=f"Celda ({row}, {col})", width=10, height=5).grid(
                    row=row, column=col)

        self.grid_rowconfigure(0, weight=1)
        self.grid_rowconfigure(1, weight=1)
        self.grid_rowconfigure(2, weight=1)

        self.grid_columnconfigure(0, weight=1)
        self.grid_columnconfigure(1, weight=1)
        self.grid_columnconfigure(2, weight=1)
        # # ? Nombre
        # label_name = tk.Label(self, text="Nombre: ")
        # label_name.grid(row=0, column=0)

        # input_name = tk.Entry(self)
        # input_name.grid(row=0, column=1)

        # # ? Edad
        # label_age = tk.Label(self, text="Edad: ")
        # label_age.grid(row=1, column=0)

        # input_age = tk.Entry(self)
        # input_age.grid(row=1, column=1)

```
