GUI для создания Ansible hosts.yml

Полнофункциональное приложение на Tkinter со всеми уровнями вложенности: проекты → стенды → кластеры/серверы, переменные на каждом уровне, экспорт YAML, сохранение проекта в JSON.

Установка зависимостей

```bash
pip install pyyaml
```

Код (inventory_builder.py)

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Ansible Inventory Builder — GUI для создания hosts.yml

Структура инвентаря:
  all
  └── <Проект>          (vars)
      └── <Стенд>       (vars)
          ├── <Сервер> standalone  (vars: ansible_host и др.)
          └── <Кластер> (vars)
              └── <Сервер>          (vars: ansible_host и др.)
"""

import json
import tkinter as tk
from tkinter import ttk, filedialog, messagebox, simpledialog
import yaml


ICONS = {"project": "▣", "stand": "◆", "cluster": "◇", "server": "●"}
KIND_NAMES = {"project": "Проект", "stand": "Стенд",
              "cluster": "Кластер", "server": "Сервер"}


# ---------------------------- Модель данных ----------------------------
class Node:
    def __init__(self, kind, name, vars=None, parent=None):
        self.kind = kind
        self.name = name
        self.vars = dict(vars) if vars else {}
        self.children = []
        self.parent = parent

    def to_dict(self):
        return {"kind": self.kind, "name": self.name, "vars": self.vars,
                "children": [c.to_dict() for c in self.children]}

    @staticmethod
    def from_dict(d):
        n = Node(d["kind"], d["name"], d.get("vars", {}))
        n.children = [Node.from_dict(c) for c in d.get("children", [])]
        for c in n.children:
            c.parent = n
        return n


# ------------------------------- GUI -----------------------------------
class App(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Ansible Inventory Builder")
        self.geometry("1280x820")
        self.root_nodes = []
        self.current_file = None
        self.node_map = {}
        self._build_ui()
        self._create_sample()
        self.refresh_tree()

    # ---------- UI ----------
    def _build_ui(self):
        menubar = tk.Menu(self)
        fm = tk.Menu(menubar, tearoff=0)
        fm.add_command(label="Новый", command=self.new_file, accelerator="Ctrl+N")
        fm.add_command(label="Открыть…", command=self.open_file, accelerator="Ctrl+O")
        fm.add_command(label="Сохранить", command=self.save_file, accelerator="Ctrl+S")
        fm.add_command(label="Сохранить как…", command=self.save_file_as)
        fm.add_separator()
        fm.add_command(label="Экспорт hosts.yml…", command=self.export_yaml)
        fm.add_separator()
        fm.add_command(label="Выход", command=self.destroy)
        menubar.add_cascade(label="Файл", menu=fm)
        self.config(menu=menubar)

        self.bind_all("<Control-n>", lambda e: self.new_file())
        self.bind_all("<Control-o>", lambda e: self.open_file())
        self.bind_all("<Control-s>", lambda e: self.save_file())
        self.bind_all("<Delete>", self._on_delete_key)

        # Toolbar
        tb = ttk.Frame(self); tb.pack(fill=tk.X, padx=6, pady=6)
        ttk.Button(tb, text="+ Проект",  command=self.add_project).pack(side=tk.LEFT, padx=2)
        ttk.Button(tb, text="+ Стенд",   command=self.add_stand).pack(side=tk.LEFT, padx=2)
        ttk.Button(tb, text="+ Кластер", command=self.add_cluster).pack(side=tk.LEFT, padx=2)
        ttk.Button(tb, text="+ Сервер",  command=self.add_server).pack(side=tk.LEFT, padx=2)
        ttk.Separator(tb, orient=tk.VERTICAL).pack(side=tk.LEFT, fill=tk.Y, padx=6)
        ttk.Button(tb, text="Удалить", command=self.delete_node).pack(side=tk.LEFT, padx=2)
        ttk.Separator(tb, orient=tk.VERTICAL).pack(side=tk.LEFT, fill=tk.Y, padx=6)
        ttk.Button(tb, text="Экспорт hosts.yml", command=self.export_yaml).pack(side=tk.LEFT, padx=2)

        main = ttk.PanedWindow(self, orient=tk.HORIZONTAL)
        main.pack(fill=tk.BOTH, expand=True, padx=6, pady=6)

        # Левая панель — дерево
        left = ttk.Frame(main); main.add(left, weight=1)
        ttk.Label(left, text="Структура инвентаря:").pack(anchor="w")
        tf = ttk.Frame(left); tf.pack(fill=tk.BOTH, expand=True)
        self.tree = ttk.Treeview(tf, show="tree", selectmode="browse")
        sb = ttk.Scrollbar(tf, orient="vertical", command=self.tree.yview)
        self.tree.configure(yscrollcommand=sb.set)
        self.tree.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
        sb.pack(side=tk.RIGHT, fill=tk.Y)
        self.tree.bind("<<TreeviewSelect>>", self.on_select)

        # Правая панель — редактор + предпросмотр
        right = ttk.PanedWindow(main, orient=tk.VERTICAL)
        main.add(right, weight=2)

        # Редактор
        ed = ttk.Frame(right); right.add(ed, weight=3)
        info = ttk.LabelFrame(ed, text="Свойства узла")
        info.pack(fill=tk.X, padx=4, pady=4)
        ttk.Label(info, text="Имя:").grid(row=0, column=0, sticky="w", padx=5, pady=3)
        self.name_var = tk.StringVar()
        ttk.Entry(info, textvariable=self.name_var).grid(row=0, column=1, sticky="ew", padx=5, pady=3)
        info.columnconfigure(1, weight=1)
        ttk.Label(info, text="Тип:").grid(row=1, column=0, sticky="w", padx=5, pady=3)
        self.kind_var = tk.StringVar()
        ttk.Label(info, textvariable=self.kind_var).grid(row=1, column=1, sticky="w", padx=5, pady=3)

        vf = ttk.LabelFrame(ed, text="Переменные (YAML)")
        vf.pack(fill=tk.BOTH, expand=True, padx=4, pady=4)
        ttk.Label(vf, foreground="gray",
                  text="Например:\nansible_host: 10.0.0.1\nansible_user: root\nrole: web\n\n"
                       "Списки/вложенные структуры тоже поддерживаются (YAML)."
                  ).pack(anchor="w", padx=6, pady=3)

        tfx = ttk.Frame(vf); tfx.pack(fill=tk.BOTH, expand=True, padx=6, pady=6)
        self.vars_text = tk.Text(tfx, height=10, wrap="none",
                                 font=("Consolas", 10), undo=True)
        vsb = ttk.Scrollbar(tfx, orient="vertical", command=self.vars_text.yview)
        self.vars_text.configure(yscrollcommand=vsb.set)
        self.vars_text.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
        vsb.pack(side=tk.RIGHT, fill=tk.Y)

        bf = ttk.Frame(ed); bf.pack(fill=tk.X, padx=4, pady=4)
        ttk.Button(bf, text="Применить", command=self.apply_changes).pack(side=tk.RIGHT)

        # Предпросмотр
        pv = ttk.LabelFrame(right, text="Предпросмотр hosts.yml")
        right.add(pv, weight=2)
        self.preview_text = tk.Text(pv, height=12, wrap="none",
                                    font=("Consolas", 10), state="disabled")
        psb = ttk.Scrollbar(pv, orient="vertical", command=self.preview_text.yview)
        self.preview_text.configure(yscrollcommand=psb.set)
        self.preview_text.pack(side=tk.LEFT, fill=tk.BOTH, expand=True, padx=(6, 0), pady=6)
        psb.pack(side=tk.RIGHT, fill=tk.Y, padx=(0, 6), pady=6)

    def _create_sample(self):
        p = Node("project", "myproject")
        s = Node("stand", "prod", vars={"env": "prod"}, parent=p); p.children.append(s)
        c = Node("cluster", "web", vars={"role": "web"}, parent=s); s.children.append(c)
        c.children.append(Node("server", "web01", vars={"ansible_host": "10.0.0.1"}, parent=c))
        c.children.append(Node("server", "web02", vars={"ansible_host": "10.0.0.2"}, parent=c))
        s.children.append(Node("server", "db01", vars={"ansible_host": "10.0.0.10"}, parent=s))
        self.root_nodes.append(p)

    # ---------- Дерево ----------
    def get_selected_node(self):
        sel = self.tree.selection()
        return self.node_map.get(sel[0]) if sel else None

    def refresh_tree(self, select_node=None):
        if select_node is None:
            select_node = self.get_selected_node()
        self.tree.delete(*self.tree.get_children())
        self.node_map = {}
        for p in self.root_nodes:
            self._insert_tree("", p)
        if select_node is not None:
            for iid, n in self.node_map.items():
                if n is select_node:
                    self.tree.selection_set(iid)
                    self.tree.see(iid)
                    break
        self.refresh_preview()

    def _insert_tree(self, parent_iid, node):
        icon = ICONS.get(node.kind, "?")
        label = f"{icon} {node.name}"
        if node.kind == "server" and node.vars.get("ansible_host"):
            label += f"  [{node.vars['ansible_host']}]"
        iid = self.tree.insert(parent_iid, "end", text=label, open=True)
        self.node_map[iid] = node
        for ch in node.children:
            self._insert_tree(iid, ch)

    # ---------- Выбор узла ----------
    def on_select(self, event=None):
        n = self.get_selected_node()
        self.vars_text.delete("1.0", tk.END)
        if not n:
            self.name_var.set(""); self.kind_var.set(""); return
        self.name_var.set(n.name)
        self.kind_var.set(KIND_NAMES.get(n.kind, n.kind))
        if n.vars:
            try:
                self.vars_text.insert(
                    "1.0", yaml.safe_dump(n.vars, sort_keys=False,
                                          allow_unicode=True,
                                          default_flow_style=False))
            except Exception:
                pass

    # ---------- Применение изменений ----------
    def apply_changes(self):
        n = self.get_selected_node()
        if not n:
            messagebox.showwarning("Не выбрано", "Сначала выберите узел"); return
        name = self.name_var.get().strip()
        if not name:
            messagebox.showerror("Ошибка", "Имя не может быть пустым"); return
        try:
            vars_dict = self._parse_vars(self.vars_text.get("1.0", tk.END))
        except Exception as e:
            messagebox.showerror("Ошибка", f"Некорректные переменные:\n{e}"); return
        n.name = name
        n.vars = vars_dict
        self.refresh_tree(select_node=n)

    @staticmethod
    def _parse_vars(text):
        text = text.strip()
        if not text:
            return {}
        data = yaml.safe_load(text)
        if data is None:
            return {}
        if not isinstance(data, dict):
            raise ValueError("Ожидается YAML-словарь (key: value)")
        return data

    # ---------- Добавление ----------
    def _find_ancestor(self, node, kind):
        while node is not None:
            if node.kind == kind:
                return node
            node = node.parent
        return None

    def add_project(self):
        name = simpledialog.askstring("Новый проект", "Имя проекта:", parent=self)
        if not name or not name.strip():
            return
        n = Node("project", name.strip())
        self.root_nodes.append(n)
        self.refresh_tree(select_node=n)

    def add_stand(self):
        project = self._find_ancestor(self.get_selected_node(), "project")
        if not project:
            messagebox.showwarning("Нет проекта",
                                   "Выберите проект (или узел внутри проекта)"); return
        name = simpledialog.askstring("Новый стенд", "Имя стенда:", parent=self)
        if not name or not name.strip():
            return
        n = Node("stand", name.strip(), parent=project)
        project.children.append(n)
        self.refresh_tree(select_node=n)

    def add_cluster(self):
        stand = self._find_ancestor(self.get_selected_node(), "stand")
        if not stand:
            messagebox.showwarning("Нет стенда",
                                   "Выберите стенд (или узел внутри стенда)"); return
        name = simpledialog.askstring("Новый кластер", "Имя кластера:", parent=self)
        if not name or not name.strip():
            return
        n = Node("cluster", name.strip(), parent=stand)
        stand.children.append(n)
        self.refresh_tree(select_node=n)

    def add_server(self):
        node = self.get_selected_node()
        parent = self._find_ancestor(node, "cluster") or self._find_ancestor(node, "stand")
        if not parent:
            messagebox.showwarning("Нет родителя",
                                   "Выберите стенд или кластер"); return
        name = simpledialog.askstring("Новый сервер", "Имя хоста (hostname):", parent=self)
        if not name or not name.strip():
            return
        n = Node("server", name.strip(),
                 vars={"ansible_host": ""}, parent=parent)
        parent.children.append(n)
        self.refresh_tree(select_node=n)

    # ---------- Удаление ----------
    def delete_node(self):
        n = self.get_selected_node()
        if not n:
            return
        parent = n.parent
        msg = f"Удалить '{n.name}'"
        cnt = self._count_descendants(n)
        msg += f" и все вложенные элементы ({cnt})?" if cnt else "?"
        if not messagebox.askyesno("Удаление", msg):
            return
        if n.parent is None:
            self.root_nodes.remove(n)
        else:
            n.parent.children.remove(n)
        self.refresh_tree(select_node=parent)

    def _count_descendants(self, n):
        return sum(1 + self._count_descendants(c) for c in n.children)

    def _on_delete_key(self, event):
        if self.focus_get() is self.tree:
            self.delete_node()

    # ---------- Построение ansible-инвентаря ----------
    def build_ansible_inventory(self):
        children = {p.name: self._build_project(p) for p in self.root_nodes}
        return {"all": {"children": children}} if children else {"all": {}}

    def _build_project(self, n):
        d = {}
        if n.vars:
            d["vars"] = dict(n.vars)
        if n.children:
            d["children"] = {c.name: self._build_stand(c)
                             for c in n.children if c.kind == "stand"}
        return d

    def _build_stand(self, n):
        d = {}
        if n.vars:
            d["vars"] = dict(n.vars)
        hosts, children = {}, {}
        for c in n.children:
            if c.kind == "server":
                hosts[c.name] = dict(c.vars) if c.vars else {}
            elif c.kind == "cluster":
                children[c.name] = self._build_cluster(c)
        if hosts:
            d["hosts"] = hosts
        if children:
            d["children"] = children
        return d

    def _build_cluster(self, n):
        d = {}
        if n.vars:
            d["vars"] = dict(n.vars)
        hosts = {c.name: dict(c.vars) if c.vars else {}
                 for c in n.children if c.kind == "server"}
        if hosts:
            d["hosts"] = hosts
        return d

    # ---------- Предпросмотр / экспорт ----------
    def refresh_preview(self):
        try:
            text = yaml.safe_dump(self.build_ansible_inventory(),
                                  sort_keys=False, allow_unicode=True,
                                  default_flow_style=False)
        except Exception as e:
            text = f"# Ошибка: {e}"
        self.preview_text.configure(state="normal")
        self.preview_text.delete("1.0", tk.END)
        self.preview_text.insert("1.0", text)
        self.preview_text.configure(state="disabled")

    def export_yaml(self):
        path = filedialog.asksaveasfilename(
            defaultextension=".yml", initialfile="hosts.yml",
            filetypes=[("YAML", "*.yml *.yaml"), ("Все файлы", "*.*")])
        if not path:
            return
        try:
            with open(path, "w", encoding="utf-8") as f:
                yaml.safe_dump(self.build_ansible_inventory(), f,
                               sort_keys=False, allow_unicode=True,
                               default_flow_style=False)
            messagebox.showinfo("Готово", f"Сохранено в:\n{path}")
        except Exception as e:
            messagebox.showerror("Ошибка", str(e))

    # ---------- Файловые операции ----------
    def new_file(self):
        if not messagebox.askyesno("Новый", "Создать новый инвентарь? "
                                   "Несохранённые изменения будут потеряны."):
            return
        self.root_nodes, self.current_file = [], None
        self.name_var.set(""); self.kind_var.set("")
        self.vars_text.delete("1.0", tk.END)
        self.refresh_tree()

    def save_file(self):
        if not self.current_file:
            self.save_file_as(); return
        try:
            with open(self.current_file, "w", encoding="utf-8") as f:
                json.dump({"projects": [p.to_dict() for p in self.root_nodes]},
                          f, indent=2, ensure_ascii=False)
            messagebox.showinfo("Готово", f"Сохранено в:\n{self.current_file}")
        except Exception as e:
            messagebox.showerror("Ошибка", str(e))

    def save_file_as(self):
        path = filedialog.asksaveasfilename(
            defaultextension=".json",
            filetypes=[("Inventory JSON", "*.json"), ("Все файлы", "*.*")])
        if not path:
            return
        self.current_file = path
        self.save_file()

    def open_file(self):
        path = filedialog.askopenfilename(
            filetypes=[("Inventory JSON", "*.json"), ("Все файлы", "*.*")])
        if not path:
            return
        try:
            with open(path, encoding="utf-8") as f:
                data = json.load(f)
            self.root_nodes = [Node.from_dict(p) for p in data.get("projects", [])]
            self.current_file = path
            self.refresh_tree()
        except Exception as e:
            messagebox.showerror("Ошибка", str(e))


if __name__ == "__main__":
    App().mainloop()
```

Что умеет

Возможность Описание
Иерархия Проект → Стенды → Кластеры → Серверы + standalone-серверы в стендах
Переменные на любом уровне Вводятся в YAML (словарь), отображаются как vars: в соответствующей группе
Хосты Имя хоста + ansible_host и любые другие переменные (ansible_user, ansible_port, ansible_ssh_private_key_file…)
Live preview Правый нижний блок показывает итоговый hosts.yml в реальном времени
Экспорт Файл hosts.yml с валидной ansible-структурой all → children
Сохранение/загрузка Проект целиком в JSON (удобно версионировать, редактировать позже)
Удаление Delete или кнопка, с подтверждением и подсчётом вложенных элементов

Пример результата

Для структуры, созданной по умолчанию, экспортируется:

```yaml
all:
  children:
    myproject:
      children:
        prod:
          vars:
            env: prod
          hosts:
            db01:
              ansible_host: 10.0.0.10
          children:
            web:
              vars:
                role: web
              hosts:
                web01:
                  ansible_host: 10.0.0.1
                web02:
                  ansible_host: 10.0.0.2
```

Такой инвентарь сразу пригоден для ansible-playbook -i hosts.yml ..., при этом переменные автоматически наследуются по уровням (проект → стенд → кластер → хост).


_____
_____


Обновлённая версия — с импортом существующих инвентарей

Добавлена поддержка:

· Импорт YAML (hosts.yml, hosts.yaml, JSON — как подмножество YAML)
· Импорт INI (классический hosts: [group], [group:vars], [group:children])
· Авто-определение формата по содержимому (пробует YAML → INI)
· Универсальный тип group — импортированные структуры произвольной вложенности редактируются так же, как ручные
· Выбор: заменить текущий инвентарь или дополнить его

inventory_builder.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Ansible Inventory Builder — GUI для hosts.yml
Поддерживает: создание, редактирование, импорт YAML/INI, экспорт YAML.
"""

import json
import tkinter as tk
from tkinter import ttk, filedialog, messagebox, simpledialog
import yaml


ICONS = {"project": "▣", "stand": "◆", "cluster": "◇",
         "group": "▤", "server": "●"}
KIND_NAMES = {"project": "Проект", "stand": "Стенд",
              "cluster": "Кластер", "group": "Группа", "server": "Сервер"}


# ============================ Модель ============================
class Node:
    def __init__(self, kind, name, vars=None, parent=None):
        self.kind = kind
        self.name = name
        self.vars = dict(vars) if vars else {}
        self.children = []
        self.parent = parent

    def to_dict(self):
        return {"kind": self.kind, "name": self.name, "vars": self.vars,
                "children": [c.to_dict() for c in self.children]}

    @staticmethod
    def from_dict(d):
        n = Node(d["kind"], d["name"], d.get("vars", {}))
        n.children = [Node.from_dict(c) for c in d.get("children", [])]
        for c in n.children:
            c.parent = n
        return n


# ============================ GUI ==============================
class App(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Ansible Inventory Builder")
        self.geometry("1320x840")
        self.root_nodes = []
        self.current_file = None
        self.node_map = {}
        self._build_ui()
        self._create_sample()
        self.refresh_tree()

    # -------- UI --------
    def _build_ui(self):
        menubar = tk.Menu(self)

        fm = tk.Menu(menubar, tearoff=0)
        fm.add_command(label="Новый",         command=self.new_file, accelerator="Ctrl+N")
        fm.add_command(label="Открыть проект…", command=self.open_file, accelerator="Ctrl+O")
        fm.add_command(label="Сохранить",     command=self.save_file, accelerator="Ctrl+S")
        fm.add_command(label="Сохранить как…", command=self.save_file_as)
        fm.add_separator()
        fm.add_command(label="Импорт инвентаря (hosts.yml / hosts)…",
                       command=self.import_inventory)
        fm.add_command(label="Экспорт hosts.yml…", command=self.export_yaml)
        fm.add_separator()
        fm.add_command(label="Выход", command=self.destroy)
        menubar.add_cascade(label="Файл", menu=fm)

        hm = tk.Menu(menubar, tearoff=0)
        hm.add_command(label="О программе", command=lambda: messagebox.showinfo(
            "О программе",
            "Ansible Inventory Builder\n\n"
            "Иерархия: проект → стенд → кластер → сервер\n"
            "Переменные на любом уровне.\n"
            "Импорт: YAML (hosts.yml), INI (hosts).\n"
            "Экспорт: hosts.yml."))
        menubar.add_cascade(label="Справка", menu=hm)
        self.config(menu=menubar)

        self.bind_all("<Control-n>", lambda e: self.new_file())
        self.bind_all("<Control-o>", lambda e: self.open_file())
        self.bind_all("<Control-s>", lambda e: self.save_file())
        self.bind_all("<Delete>", self._on_delete_key)

        # Toolbar
        tb = ttk.Frame(self); tb.pack(fill=tk.X, padx=6, pady=6)
        ttk.Button(tb, text="+Проект",  command=self.add_project).pack(side=tk.LEFT, padx=2)
        ttk.Button(tb, text="+Стенд",   command=self.add_stand).pack(side=tk.LEFT, padx=2)
        ttk.Button(tb, text="+Кластер", command=self.add_cluster).pack(side=tk.LEFT, padx=2)
        ttk.Button(tb, text="+Группа",  command=self.add_group).pack(side=tk.LEFT, padx=2)
        ttk.Button(tb, text="+Сервер",  command=self.add_server).pack(side=tk.LEFT, padx=2)
        ttk.Separator(tb, orient=tk.VERTICAL).pack(side=tk.LEFT, fill=tk.Y, padx=6)
        ttk.Button(tb, text="Удалить", command=self.delete_node).pack(side=tk.LEFT, padx=2)
        ttk.Separator(tb, orient=tk.VERTICAL).pack(side=tk.LEFT, fill=tk.Y, padx=6)
        ttk.Button(tb, text="Импорт…", command=self.import_inventory).pack(side=tk.LEFT, padx=2)
        ttk.Button(tb, text="Экспорт hosts.yml", command=self.export_yaml).pack(side=tk.LEFT, padx=2)

        main = ttk.PanedWindow(self, orient=tk.HORIZONTAL)
        main.pack(fill=tk.BOTH, expand=True, padx=6, pady=(0, 6))

        # Левая панель — дерево
        left = ttk.Frame(main); main.add(left, weight=1)
        ttk.Label(left, text="Структура инвентаря:").pack(anchor="w")
        tf = ttk.Frame(left); tf.pack(fill=tk.BOTH, expand=True)
        self.tree = ttk.Treeview(tf, show="tree", selectmode="browse")
        sb = ttk.Scrollbar(tf, orient="vertical", command=self.tree.yview)
        self.tree.configure(yscrollcommand=sb.set)
        self.tree.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
        sb.pack(side=tk.RIGHT, fill=tk.Y)
        self.tree.bind("<<TreeviewSelect>>", self.on_select)

        # Правая панель — редактор + предпросмотр
        right = ttk.PanedWindow(main, orient=tk.VERTICAL)
        main.add(right, weight=2)

        ed = ttk.Frame(right); right.add(ed, weight=3)
        info = ttk.LabelFrame(ed, text="Свойства узла")
        info.pack(fill=tk.X, padx=4, pady=4)
        ttk.Label(info, text="Имя:").grid(row=0, column=0, sticky="w", padx=5, pady=3)
        self.name_var = tk.StringVar()
        ttk.Entry(info, textvariable=self.name_var).grid(row=0, column=1, sticky="ew", padx=5, pady=3)
        info.columnconfigure(1, weight=1)
        ttk.Label(info, text="Тип:").grid(row=1, column=0, sticky="w", padx=5, pady=3)
        self.kind_var = tk.StringVar()
        ttk.Label(info, textvariable=self.kind_var).grid(row=1, column=1, sticky="w", padx=5, pady=3)

        vf = ttk.LabelFrame(ed, text="Переменные (YAML)")
        vf.pack(fill=tk.BOTH, expand=True, padx=4, pady=4)
        ttk.Label(vf, foreground="gray",
                  text="Например:\nansible_host: 10.0.0.1\nansible_user: root\nrole: web\n\n"
                       "Поддерживается любой YAML-словарь (списки, вложенные структуры)."
                  ).pack(anchor="w", padx=6, pady=3)
        tfx = ttk.Frame(vf); tfx.pack(fill=tk.BOTH, expand=True, padx=6, pady=6)
        self.vars_text = tk.Text(tfx, height=10, wrap="none",
                                 font=("Consolas", 10), undo=True)
        vsb = ttk.Scrollbar(tfx, orient="vertical", command=self.vars_text.yview)
        self.vars_text.configure(yscrollcommand=vsb.set)
        self.vars_text.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
        vsb.pack(side=tk.RIGHT, fill=tk.Y)

        bf = ttk.Frame(ed); bf.pack(fill=tk.X, padx=4, pady=4)
        ttk.Button(bf, text="Применить", command=self.apply_changes).pack(side=tk.RIGHT)

        pv = ttk.LabelFrame(right, text="Предпросмотр hosts.yml")
        right.add(pv, weight=2)
        self.preview_text = tk.Text(pv, height=12, wrap="none",
                                    font=("Consolas", 10), state="disabled")
        psb = ttk.Scrollbar(pv, orient="vertical", command=self.preview_text.yview)
        self.preview_text.configure(yscrollcommand=psb.set)
        self.preview_text.pack(side=tk.LEFT, fill=tk.BOTH, expand=True, padx=(6, 0), pady=6)
        psb.pack(side=tk.RIGHT, fill=tk.Y, padx=(0, 6), pady=6)

        # Статус-бар
        self.status_var = tk.StringVar(value="Готово")
        ttk.Label(self, textvariable=self.status_var, relief=tk.SUNKEN,
                  anchor="w", padding=(6, 2)).pack(fill=tk.X, side=tk.BOTTOM)

    def _create_sample(self):
        p = Node("project", "myproject")
        s = Node("stand", "prod", vars={"env": "prod"}, parent=p); p.children.append(s)
        c = Node("cluster", "web", vars={"role": "web"}, parent=s); s.children.append(c)
        c.children.append(Node("server", "web01", vars={"ansible_host": "10.0.0.1"}, parent=c))
        c.children.append(Node("server", "web02", vars={"ansible_host": "10.0.0.2"}, parent=c))
        s.children.append(Node("server", "db01", vars={"ansible_host": "10.0.0.10"}, parent=s))
        self.root_nodes.append(p)

    # -------- Дерево --------
    def get_selected_node(self):
        sel = self.tree.selection()
        return self.node_map.get(sel[0]) if sel else None

    def refresh_tree(self, select_node=None):
        if select_node is None:
            select_node = self.get_selected_node()
        self.tree.delete(*self.tree.get_children())
        self.node_map = {}
        for p in self.root_nodes:
            self._insert_tree("", p)
        if select_node is not None:
            for iid, n in self.node_map.items():
                if n is select_node:
                    self.tree.selection_set(iid)
                    self.tree.see(iid)
                    break
        self.refresh_preview()

    def _insert_tree(self, parent_iid, node):
        icon = ICONS.get(node.kind, "?")
        label = f"{icon} {node.name}"
        if node.kind == "server" and node.vars.get("ansible_host"):
            label += f"  [{node.vars['ansible_host']}]"
        iid = self.tree.insert(parent_iid, "end", text=label, open=True)
        self.node_map[iid] = node
        for ch in node.children:
            self._insert_tree(iid, ch)

    def on_select(self, event=None):
        n = self.get_selected_node()
        self.vars_text.delete("1.0", tk.END)
        if not n:
            self.name_var.set(""); self.kind_var.set(""); return
        self.name_var.set(n.name)
        self.kind_var.set(KIND_NAMES.get(n.kind, n.kind))
        if n.vars:
            try:
                self.vars_text.insert(
                    "1.0", yaml.safe_dump(n.vars, sort_keys=False,
                                          allow_unicode=True,
                                          default_flow_style=False))
            except Exception:
                pass

    def apply_changes(self):
        n = self.get_selected_node()
        if not n:
            messagebox.showwarning("Не выбрано", "Сначала выберите узел"); return
        name = self.name_var.get().strip()
        if not name:
            messagebox.showerror("Ошибка", "Имя не может быть пустым"); return
        try:
            vars_dict = self._parse_vars(self.vars_text.get("1.0", tk.END))
        except Exception as e:
            messagebox.showerror("Ошибка", f"Некорректные переменные:\n{e}"); return
        n.name = name
        n.vars = vars_dict
        self.refresh_tree(select_node=n)
        self.status_var.set(f"Изменено: {n.name}")

    @staticmethod
    def _parse_vars(text):
        text = text.strip()
        if not text:
            return {}
        data = yaml.safe_load(text)
        if data is None:
            return {}
        if not isinstance(data, dict):
            raise ValueError("Ожидается YAML-словарь (key: value)")
        return data

    # -------- Добавление --------
    def _find_ancestor(self, node, kind):
        while node is not None:
            if node.kind == kind:
                return node
            node = node.parent
        return None

    def _nearest_group(self, node):
        while node is not None:
            if node.kind != "server":
                return node
            node = node.parent
        return None

    def add_project(self):
        name = simpledialog.askstring("Новый проект", "Имя проекта:", parent=self)
        if not name or not name.strip():
            return
        n = Node("project", name.strip())
        self.root_nodes.append(n)
        self.refresh_tree(select_node=n)

    def add_stand(self):
        node = self.get_selected_node()
        parent = self._find_ancestor(node, "project") or self._find_ancestor(node, "group")
        if not parent:
            messagebox.showwarning("Нет родителя", "Выберите проект или группу"); return
        name = simpledialog.askstring("Новый стенд", "Имя стенда:", parent=self)
        if not name or not name.strip():
            return
        n = Node("stand", name.strip(), parent=parent)
        parent.children.append(n)
        self.refresh_tree(select_node=n)

    def add_cluster(self):
        node = self.get_selected_node()
        parent = self._find_ancestor(node, "stand") or self._find_ancestor(node, "group") \
                 or self._find_ancestor(node, "project")
        if not parent:
            messagebox.showwarning("Нет родителя", "Выберите стенд, проект или группу"); return
        name = simpledialog.askstring("Новый кластер", "Имя кластера:", parent=self)
        if not name or not name.strip():
            return
        n = Node("cluster", name.strip(), parent=parent)
        parent.children.append(n)
        self.refresh_tree(select_node=n)

    def add_group(self):
        parent = self._nearest_group(self.get_selected_node())
        if not parent:
            messagebox.showwarning("Нет родителя",
                                   "Выберите группу или создайте проект"); return
        name = simpledialog.askstring("Новая группа", "Имя группы:", parent=self)
        if not name or not name.strip():
            return
        n = Node("group", name.strip(), parent=parent)
        parent.children.append(n)
        self.refresh_tree(select_node=n)

    def add_server(self):
        parent = self._nearest_group(self.get_selected_node())
        if not parent:
            messagebox.showwarning("Нет родителя",
                                   "Выберите группу (проект / стенд / кластер / группа)"); return
        name = simpledialog.askstring("Новый сервер", "Имя хоста (hostname):", parent=self)
        if not name or not name.strip():
            return
        n = Node("server", name.strip(),
                 vars={"ansible_host": ""}, parent=parent)
        parent.children.append(n)
        self.refresh_tree(select_node=n)

    def delete_node(self):
        n = self.get_selected_node()
        if not n:
            return
        parent = n.parent
        cnt = self._count_descendants(n)
        msg = f"Удалить '{n.name}'"
        msg += f" и все вложенные элементы ({cnt})?" if cnt else "?"
        if not messagebox.askyesno("Удаление", msg):
            return
        if n.parent is None:
            self.root_nodes.remove(n)
        else:
            n.parent.children.remove(n)
        self.refresh_tree(select_node=parent)

    def _count_descendants(self, n):
        return sum(1 + self._count_descendants(c) for c in n.children)

    def _on_delete_key(self, event):
        if self.focus_get() is self.tree:
            self.delete_node()

    # -------- Построение ansible-инвентаря --------
    def _build_node(self, n):
        d = {}
        if n.vars:
            d["vars"] = dict(n.vars)
        hosts, children = {}, {}
        for c in n.children:
            if c.kind == "server":
                hosts[c.name] = dict(c.vars) if c.vars else {}
            else:
                children[c.name] = self._build_node(c)
        if hosts:
            d["hosts"] = hosts
        if children:
            d["children"] = children
        return d

    def build_ansible_inventory(self):
        children = {p.name: self._build_node(p) for p in self.root_nodes}
        return {"all": {"children": children}} if children else {"all": {}}

    # -------- Предпросмотр / экспорт --------
    def refresh_preview(self):
        try:
            text = yaml.safe_dump(self.build_ansible_inventory(),
                                  sort_keys=False, allow_unicode=True,
                                  default_flow_style=False)
        except Exception as e:
            text = f"# Ошибка: {e}"
        self.preview_text.configure(state="normal")
        self.preview_text.delete("1.0", tk.END)
        self.preview_text.insert("1.0", text)
        self.preview_text.configure(state="disabled")

    def export_yaml(self):
        path = filedialog.asksaveasfilename(
            defaultextension=".yml", initialfile="hosts.yml",
            filetypes=[("YAML", "*.yml *.yaml"), ("Все файлы", "*.*")])
        if not path:
            return
        try:
            with open(path, "w", encoding="utf-8") as f:
                yaml.safe_dump(self.build_ansible_inventory(), f,
                               sort_keys=False, allow_unicode=True,
                               default_flow_style=False)
            self.status_var.set(f"Экспортировано в {path}")
            messagebox.showinfo("Готово", f"Сохранено в:\n{path}")
        except Exception as e:
            messagebox.showerror("Ошибка", str(e))

    # -------- Файловые операции (проект JSON) --------
    def new_file(self):
        if not messagebox.askyesno("Новый", "Создать новый инвентарь? "
                                   "Несохранённые изменения будут потеряны."):
            return
        self.root_nodes, self.current_file = [], None
        self.name_var.set(""); self.kind_var.set("")
        self.vars_text.delete("1.0", tk.END)
        self.refresh_tree()
        self.status_var.set("Новый инвентарь")

    def save_file(self):
        if not self.current_file:
            self.save_file_as(); return
        try:
            with open(self.current_file, "w", encoding="utf-8") as f:
                json.dump({"projects": [p.to_dict() for p in self.root_nodes]},
                          f, indent=2, ensure_ascii=False)
            self.status_var.set(f"Сохранено в {self.current_file}")
            messagebox.showinfo("Готово", f"Сохранено в:\n{self.current_file}")
        except Exception as e:
            messagebox.showerror("Ошибка", str(e))

    def save_file_as(self):
        path = filedialog.asksaveasfilename(
            defaultextension=".json",
            filetypes=[("Inventory JSON", "*.json"), ("Все файлы", "*.*")])
        if not path:
            return
        self.current_file = path
        self.save_file()

    def open_file(self):
        path = filedialog.askopenfilename(
            filetypes=[("Inventory JSON", "*.json"), ("Все файлы", "*.*")])
        if not path:
            return
        try:
            with open(path, encoding="utf-8") as f:
                data = json.load(f)
            self.root_nodes = [Node.from_dict(p) for p in data.get("projects", [])]
            self.current_file = path
            self.refresh_tree()
            self.status_var.set(f"Открыт проект {path}")
        except Exception as e:
            messagebox.showerror("Ошибка", str(e))

    # ============================================================
    #                        ИМПОРТ ИНВЕНТАРЯ
    # ============================================================
    def import_inventory(self):
        path = filedialog.askopenfilename(
            title="Импорт Ansible инвентаря",
            filetypes=[
                ("Ansible inventory", "*.yml *.yaml *.json *.ini *.cfg *.hosts hosts"),
                ("YAML / JSON",       "*.yml *.yaml *.json"),
                ("INI / hosts",       "*.ini *.cfg *.hosts hosts"),
                ("Все файлы",         "*.*"),
            ])
        if not path:
            return
        try:
            with open(path, encoding="utf-8") as f:
                text = f.read()
        except Exception as e:
            messagebox.showerror("Ошибка чтения", str(e)); return
        if not text.strip():
            messagebox.showwarning("Пусто", "Файл пустой"); return

        # Авто-определение формата
        nodes, fmt, err = self._parse_inventory_auto(path, text)
        if err:
            messagebox.showerror("Ошибка импорта", err); return
        if not nodes:
            messagebox.showwarning("Пусто", "Не найдено ни групп, ни хостов"); return

        # Спросить: заменить или дополнить
        if self.root_nodes:
            ans = messagebox.askyesnocancel(
                "Импорт",
                f"Распознан формат: {fmt}.\n"
                f"Найдено корневых групп: {len(nodes)}.\n\n"
                "«Да»  — заменить текущий инвентарь\n"
                "«Нет» — добавить к текущему\n"
                "«Отмена» — отменить")
            if ans is None:
                return
            if ans:
                self.root_nodes = []

        self.root_nodes.extend(nodes)
        self.current_file = None
        self.refresh_tree()
        self.status_var.set(f"Импортировано из {path} ({fmt})")

    def _parse_inventory_auto(self, path, text):
        """Возвращает (nodes, format, error_msg)."""
        # 1) YAML / JSON
        yaml_err = None
        try:
            data = yaml.safe_load(text)
            if isinstance(data, dict):
                return self._parse_yaml_data(data), "YAML/JSON", None
            yaml_err = f"верхний уровень — не словарь ({type(data).__name__})"
        except Exception as e:
            yaml_err = str(e)

        # 2) INI
        try:
            nodes = self._parse_ini(text)
            # Эвристика: если INI вернул пусто и есть YAML-ошибка — вероятно не INI
            if not nodes and yaml_err:
                raise ValueError("не найдено ни одной группы/хоста")
            return nodes, "INI", None
        except Exception as ini_err:
            return [], None, (f"Не удалось распознать формат файла.\n\n"
                              f"YAML: {yaml_err}\nINI:  {ini_err}")

    # ---------- YAML / JSON ----------
    def _parse_yaml_data(self, data):
        if not isinstance(data, dict):
            raise ValueError("Ожидается YAML/JSON словарь на верхнем уровне")
        roots = []
        if "all" in data:
            all_data = data["all"] or {}
            if not isinstance(all_data, dict):
                raise ValueError("'all' должен быть словарём")
            all_vars = all_data.get("vars") or {}
            all_hosts = all_data.get("hosts") or {}
            all_children = all_data.get("children") or {}

            # 'all' с собственными vars/hosts — оборачиваем в группу "all"
            if all_vars or all_hosts:
                node = Node("group", "all", all_vars)
                self._yaml_add_hosts(node, all_hosts)
                for gname, gdata in all_children.items():
                    node.children.append(self._parse_yaml_group(gname, gdata))
                for c in node.children:
                    c.parent = node
                roots.append(node)
            else:
                for gname, gdata in all_children.items():
                    roots.append(self._parse_yaml_group(gname, gdata))
        else:
            # Топ-уровень — сразу группы
            for gname, gdata in data.items():
                if gname in ("vars", "hosts"):
                    continue
                roots.append(self._parse_yaml_group(gname, gdata))
        return roots

    def _yaml_add_hosts(self, node, hosts):
        if isinstance(hosts, dict):
            for hname, hvars in hosts.items():
                node.children.append(Node("server", hname,
                                          hvars or {}, node))
        elif isinstance(hosts, list):
            for h in hosts:
                if isinstance(h, str):
                    node.children.append(Node("server", h, {}, node))
                elif isinstance(h, dict):
                    for hname, hvars in h.items():
                        node.children.append(Node("server", hname,
                                                  hvars or {}, node))

    def _parse_yaml_group(self, name, data):
        node = Node("group", name)
        if data is None:
            return node
        # Список хостов вместо словаря
        if isinstance(data, list):
            self._yaml_add_hosts(node, data)
            for c in node.children:
                c.parent = node
            return node
        if not isinstance(data, dict):
            raise ValueError(f"Группа '{name}': ожидается словарь")

        node.vars = data.get("vars") or {}
        self._yaml_add_hosts(node, data.get("hosts") or {})

        children = data.get("children") or {}
        if isinstance(children, dict):
            for cname, cdata in children.items():
                node.children.append(self._parse_yaml_group(cname, cdata))
        elif isinstance(children, list):
            for cname in children:
                if isinstance(cname, str):
                    node.children.append(self._parse_yaml_group(cname, None))

        for c in node.children:
            c.parent = node
        return node

    # ---------- INI (hosts) ----------
    def _parse_ini(self, text):
        groups = {}          # name -> {"hosts":[(name,vars)], "vars":{}, "children":[]}
        ungrouped = []       # [(name, vars)]
        current = None
        mode = "hosts"

        def ensure(g):
            return groups.setdefault(g, {"hosts": [], "vars": {}, "children": []})

        for raw in text.splitlines():
            line = raw.strip()
            if not line or line.startswith("#") or line.startswith(";"):
                continue

            if line.startswith("[") and line.endswith("]"):
                header = line[1:-1].strip()
                if ":" in header:
                    gname, mode = header.rsplit(":", 1)
                    gname = gname.strip(); mode = mode.strip()
                else:
                    gname, mode = header, "hosts"
                ensure(gname)
                current = gname
                continue

            # Хост вне секции
            if current is None:
                ungrouped.append(self._parse_ini_host_line(line))
                continue

            if mode == "hosts":
                ensure(current)["hosts"].append(self._parse_ini_host_line(line))
            elif mode == "vars":
                if "=" in line:
                    k, v = line.split("=", 1)
                    ensure(current)["vars"][k.strip()] = self._coerce(v.strip())
            elif mode == "children":
                child = line.strip()
                if child:
                    ensure(current)["children"].append(child)
                    ensure(child)  # чтобы не потерять ссылку
            else:
                # Неизвестный режим — игнорируем строку
                pass

        if not groups and not ungrouped:
            return []

        # Вычисляем «корневые» группы (не встречаются как чьи-либо дети)
        all_children = set()
        for g in groups.values():
            all_children.update(g["children"])
        roots_names = [n for n in groups if n not in all_children]

        # Особый случай [all]: продвигаем его детей в корень
        if "all" in roots_names:
            roots_names.remove("all")
            for c in groups["all"]["children"]:
                if c in groups and c not in roots_names:
                    roots_names.append(c)
            # хосты из [all] = ungrouped
            for hname, hvars in groups["all"]["hosts"]:
                ungrouped.append((hname, hvars))

        result = []

        if ungrouped:
            ug = Node("group", "ungrouped", {})
            for hname, hvars in ungrouped:
                ug.children.append(Node("server", hname, hvars, ug))
            result.append(ug)

        def build(name, parent):
            g = groups[name]
            node = Node("group", name, g["vars"], parent)
            for hname, hvars in g["hosts"]:
                node.children.append(Node("server", hname, hvars, node))
            for cname in g["children"]:
                if cname in groups:
                    node.children.append(build(cname, node))
            return node

        for rn in roots_names:
            result.append(build(rn, None))
        return result

    @staticmethod
    def _parse_ini_host_line(line):
        parts = line.split()
        if not parts:
            return (line, {})
        hname = parts[0]
        hvars = {}
        for tok in parts[1:]:
            if "=" in tok:
                k, v = tok.split("=", 1)
                hvars[k] = App._coerce(v)
        return (hname, hvars)

    @staticmethod
    def _coerce(v):
        lv = v.lower()
        if lv in ("true", "yes"):    return True
        if lv in ("false", "no"):    return False
        try:                         return int(v)
        except ValueError:           pass
        try:                         return float(v)
        except ValueError:           pass
        return v


if __name__ == "__main__":
    App().mainloop()
```

Что нового по сравнению с первой версией

Функция Как работает
Импорт YAML/JSON hosts.yml разбирается в дерево: all → children → группы, у групп читаются vars, hosts, children. Поддерживаются и словари, и списки хостов.
Импорт INI Классический hosts: секции [group], [group:vars], [group:children], хосты с inline-переменными (web01 ansible_host=1.2.3.4 ansible_port=22), «бесхозные» хосты → группа ungrouped, [all] разворачивается в корень.
Авто-определение Сначала пробуется YAML/JSON (JSON — подмножество YAML), при неудаче — INI. Ошибки обоих парсеров показываются вместе.
Универсальный group Импортированные группы становятся узлами ▤, к ним применимы все операции: +Группа, +Сервер, +Стенд, +Кластер, удаление, редактирование переменных. Экспорт не различает «семантические» и «импортированные» узлы — структура одна.
Замена / дополнение При импорте поверх существующего дерева — диалог «Да (заменить) / Нет (дополнить) / Отмена».
Статус-бар Показывает источник последнего импорта и текущее действие.

Пример: INI hosts → наш GUI → hosts.yml

Исходный hosts (INI):

```ini
db01 ansible_host=10.0.0.10

[web]
web01 ansible_host=10.0.0.1 ansible_user=root
web02 ansible_host=10.0.0.2

[prod:children]
web

[prod:vars]
env=prod
```

После «Импорт инвентаря» → «Экспорт hosts.yml»:

```yaml
all:
  children:
    ungrouped:
      hosts:
        db01:
          ansible_host: 10.0.0.10
    prod:
      vars:
        env: prod
      children:
        web:
          hosts:
            web01:
              ansible_host: 10.0.0.1
              ansible_user: root
            web02:
              ansible_host: 10.0.0.2
```

Файл готов к ansible-playbook -i hosts.yml … — оба формата равнозначны для Ansible, а в GUI структуру удобно править визуально.

____
____
____

Полный Docker-проект

Структура:

```
ansible-inventory-builder/
├── app/
│   └── inventory_builder.py      ← из предыдущего ответа + микро-патч (ниже)
├── data/                         ← монтируется, здесь .json проекты
│   └── .gitkeep
├── output/                       ← монтируется, здесь hosts.yml
│   └── .gitkeep
├── Dockerfile
├── docker-compose.yml            ← VNC-режим (по умолчанию, для всех ОС)
├── docker-compose.x11.yml        ← X11-режим (Linux, нативное окно)
├── entrypoint.sh
├── requirements.txt
├── .dockerignore
└── README.md
```

GUI в контейнере работает через Xvfb + x11vnc + noVNC — открывается по адресу http://localhost:6080/vnc.html в любом браузере (включая Windows/macOS/headless-сервер). Опционально есть X11-режим для нативного окна на Linux.

---

Небольшой патч для app/inventory_builder.py

Возьмите файл из предыдущего ответа и примените 4 правки, чтобы файловые диалоги открывались сразу в /data и /output:

1. В начале файла добавьте os:

```python
import os
import json
import tkinter as tk
# ... остальные импорты
```

2. Сразу после констант (KIND_NAMES = ...) добавьте helper:

```python
def _initial_dir(env_name):
    d = os.environ.get(env_name, "").strip()
    return d if d and os.path.isdir(d) else None
```

3. В методе export_yaml() — добавьте initialdir:

```python
path = filedialog.asksaveasfilename(
    defaultextension=".yml", initialfile="hosts.yml",
    initialdir=_initial_dir("EXPORT_DIR"),          # ← добавить
    filetypes=[("YAML", "*.yml *.yaml"), ("Все файлы", "*.*")])
```

4. В save_file_as(), open_file() и import_inventory() — по аналогии:

```python
# save_file_as()
path = filedialog.asksaveasfilename(
    defaultextension=".json",
    initialdir=_initial_dir("PROJECTS_DIR"),        # ← добавить
    filetypes=[("Inventory JSON", "*.json"), ("Все файлы", "*.*")])

# open_file()
path = filedialog.askopenfilename(
    initialdir=_initial_dir("PROJECTS_DIR"),        # ← добавить
    filetypes=[("Inventory JSON", "*.json"), ("Все файлы", "*.*")])

# import_inventory()
path = filedialog.askopenfilename(
    title="Импорт Ansible инвентаря",
    initialdir=_initial_dir("IMPORT_DIR") or _initial_dir("EXPORT_DIR"),  # ← добавить
    filetypes=[
        ("Ansible inventory", "*.yml *.yaml *.json *.ini *.cfg *.hosts hosts"),
        ("YAML / JSON",       "*.yml *.yaml *.json"),
        ("INI / hosts",       "*.ini *.cfg *.hosts hosts"),
        ("Все файлы",         "*.*")])
```

Больше ничего в приложении менять не нужно.

---

Dockerfile

```dockerfile
FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive \
    DISPLAY=:1 \
    RESOLUTION=1400x900x24 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

# Базовый Python, Tk, виртуальный дисплей, VNC, noVNC, WM
RUN apt-get update && apt-get install -y --no-install-recommends \
        python3 \
        python3-pip \
        python3-tk \
        xvfb \
        x11vnc \
        novnc \
        websockify \
        fluxbox \
        x11-utils \
        ca-certificates \
        tini \
    && rm -rf /var/lib/apt/lists/*

# Зависимости Python
RUN pip3 install --no-cache-dir pyyaml==6.0.2

WORKDIR /app

COPY app/ /app/app/
COPY entrypoint.sh /app/entrypoint.sh
RUN chmod +x /app/entrypoint.sh

# Непривилегированный пользователь
RUN useradd -m -u 1000 -s /bin/bash appuser \
    && mkdir -p /data /output \
    && chown -R appuser:appuser /app /data /output

USER appuser
WORKDIR /home/appuser

EXPOSE 6080

# tini как PID 1 — корректная обработка сигналов и зомби
ENTRYPOINT ["/usr/bin/tini", "--", "/app/entrypoint.sh"]
```

Почему Ubuntu, а не python:3.11-slim? В slim-образе Python собран в /usr/local без tkinter, и apt install python3-tk кладёт модуль в системный Python — _tkinter не найдётся. Ubuntu 22.04 с системным Python 3.10 даёт рабочий Tkinter «из коробки».

---

docker-compose.yml (VNC-режим, по умолчанию)

```yaml
services:
  inventory-builder:
    build: .
    image: ansible-inventory-builder:latest
    container_name: ansible-inventory-builder

    ports:
      - "6080:6080"          # noVNC (веб-интерфейс)

    environment:
      RESOLUTION: "1400x900x24"
      PROJECTS_DIR: "/data"
      EXPORT_DIR:   "/output"
      IMPORT_DIR:   "/output"

    # Позволяет избежать проблем с правами на смонтированных каталогах.
    # По умолчанию — UID/GID текущего пользователя хоста:
    user: "${UID:-1000}:${GID:-1000}"

    volumes:
      - ./data:/data
      - ./output:/output

    restart: unless-stopped

    healthcheck:
      test: ["CMD-SHELL", "bash -c '</dev/tcp/127.0.0.1/6080' || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s
```

Запуск:

```bash
mkdir -p data output
UID=$(id -u) GID=$(id -g) docker compose up --build -d
```

Открыть: http://localhost:6080/vnc.html → кнопка Connect.

---

docker-compose.x11.yml (нативное окно, только Linux)

```yaml
services:
  inventory-builder-x11:
    build: .
    image: ansible-inventory-builder:latest
    container_name: ansible-inventory-builder-x11

    environment:
      DISPLAY_MODE: "x11"
      DISPLAY: "${DISPLAY}"
      PROJECTS_DIR: "/data"
      EXPORT_DIR:   "/output"
      IMPORT_DIR:   "/output"

    user: "${UID:-1000}:${GID:-1000}"

    volumes:
      - /tmp/.X11-unix:/tmp/.X11-unix:rw
      - ./data:/data
      - ./output:/output

    # Нужно для корректной работы X11 на некоторых системах
    network_mode: host

    restart: "no"
```

Запуск (сначала разрешаем контейнеру доступ к X-серверу):

```bash
xhost +local:docker
UID=$(id -u) GID=$(id -g) docker compose -f docker-compose.x11.yml up --build
```

После — окно приложения откроется прямо на рабочем столе. Отозвать доступ:

```bash
xhost -local:docker
```

---

entrypoint.sh

```bash
#!/bin/bash
# Точка входа контейнера.
# Режимы:
#   DISPLAY_MODE=vnc  (по умолчанию) — Xvfb + x11vnc + noVNC на :6080
#   DISPLAY_MODE=x11                — прямое подключение к X-серверу хоста

set -e

MODE="${DISPLAY_MODE:-vnc}"
RESOLUTION="${RESOLUTION:-1400x900x24}"

# На случай запуска с произвольным UID — HOME может быть недоступен
export HOME="${HOME:-/tmp}"
[ -w "$HOME" ] || export HOME=/tmp

# ----------------------------- X11-режим -----------------------------
if [ "$MODE" = "x11" ]; then
    echo "=== X11 forwarding mode (DISPLAY=$DISPLAY) ==="
    exec python3 /app/app/inventory_builder.py
fi

# ------------------------------ VNC-режим ----------------------------
echo "=== Xvfb :1 (${RESOLUTION}) ==="
Xvfb :1 -screen 0 "${RESOLUTION}" -nolisten tcp &
XVFB_PID=$!
sleep 1

echo "=== fluxbox (window manager) ==="
fluxbox >/tmp/fluxbox.log 2>&1 &
sleep 0.5

echo "=== x11vnc :5900 (localhost only) ==="
x11vnc -display :1 -forever -shared -nopw -localhost -rfbport 5900 \
       -o /tmp/x11vnc.log &
sleep 1

echo "=== noVNC/websockify :6080 ==="
websockify --web=/usr/share/novnc/ 6080 localhost:5900 \
           >/tmp/websockify.log 2>&1 &
sleep 1

cat <<EOF

╔══════════════════════════════════════════════════╗
║  Ansible Inventory Builder запущен               ║
║                                                  ║
║  Откройте в браузере:                            ║
║     http://localhost:6080/vnc.html               ║
║                                                  ║
║  Рабочие каталоги внутри контейнера:             ║
║     /data    — проекты (.json)                   ║
║     /output  — hosts.yml                         ║
╚══════════════════════════════════════════════════╝

EOF

# Запуск самого GUI-приложения
DISPLAY=:1 exec python3 /app/app/inventory_builder.py
```

Файл должен быть исполняемым (chmod +x entrypoint.sh — уже сделано в Dockerfile через RUN chmod).

---

requirements.txt

```txt
pyyaml==6.0.2
```

---

.dockerignore

```
.git
.gitignore
__pycache__/
*.pyc
*.pyo
data/
output/
*.json
*.yml
*.yaml
README.md
docker-compose*.yml
```

data/ и output/ в .dockerignore, потому что они монтируются volume'ами — в образ их копировать не нужно.

---

README.md

```markdown
# Ansible Inventory Builder (Docker)

GUI для создания и редактирования `hosts.yml` для Ansible.
Иерархия: **проект → стенд → кластер/группа → сервер**, переменные
на любом уровне, импорт YAML/INI, экспорт YAML, сохранение в JSON.

## Быстрый старт (VNC, работает везде)

```bash
mkdir -p data output
UID=$(id -u) GID=$(id -g) docker compose up --build -d
```

Откройте **http://localhost:6080/vnc.html**, нажмите **Connect**.

Логи:

```bash
docker compose logs -f
```

Остановка:

```bash
docker compose down
```

## Каталоги

| Хост         | В контейнере | Назначение                        |
|--------------|--------------|-----------------------------------|
| `./data`     | `/data`      | Проекты (`*.json`)                |
| `./output`   | `/output`    | Экспортированные `hosts.yml`      |

В файловых диалогах приложения сразу открывается соответствующий каталог.

## X11-режим (Linux, нативное окно)

```bash
xhost +local:docker
UID=$(id -u) GID=$(id -g) docker compose -f docker-compose.x11.yml up --build
xhost -local:docker
```

## Переменные окружения

| Переменная       | По умолчанию     | Описание                            |
|------------------|------------------|-------------------------------------|
| `DISPLAY_MODE`   | `vnc`            | `vnc` или `x11`                     |
| `RESOLUTION`     | `1400x900x24`    | Разрешение виртуального дисплея     |
| `PROJECTS_DIR`   | `/data`          | Дефолтный каталог для `*.json`      |
| `EXPORT_DIR`     | `/output`        | Дефолтный каталог для `hosts.yml`   |
| `IMPORT_DIR`     | `/output`        | Дефолтный каталог для импорта       |

## Права на файлы

Контейнер запускается под UID/GID текущего пользователя (через
`UID=$(id -u) GID=$(id -g) docker compose up`), поэтому файлы в `./data`
и `./output` будут принадлежать вам, а не root.

Если UID хоста != 1000, всё равно передавайте `UID`/`GID` в `docker compose` —
это уже предусмотрено в `docker-compose.yml`.

## Импорт / экспорт

- **Импорт**: меню *Файл → Импорт инвентаря* — принимает `hosts.yml`,
  `hosts` (INI), JSON. Формат определяется автоматически.
- **Экспорт**: меню *Файл → Экспорт hosts.yml* или кнопка на панели.

## Структура проекта

```
.
├── app/inventory_builder.py   # GUI-приложение
├── data/                      # проекты (volume)
├── output/                    # hosts.yml (volume)
├── Dockerfile
├── docker-compose.yml
├── docker-compose.x11.yml
├── entrypoint.sh
└── requirements.txt
```
```

---

Проверка после сборки

```bash
# 1. Собрать и запустить
UID=$(id -u) GID=$(id -g) docker compose up --build -d

# 2. Логи (там будет URL)
docker compose logs -f

# 3. Открыть http://localhost:6080/vnc.html → Connect
# 4. Создать проект, нажать «Экспорт hosts.yml» — файл появится в ./output/hosts.yml
# 5. Проверить на хосте:
cat output/hosts.yml

# 6. Импорт: тот же файл через «Файл → Импорт инвентаря» — дерево восстановится
```

Если браузер не открывается — проверьте, что порт не занят: ss -tlnp | grep 6080. Если занят, измените в docker-compose.yml на "16080:6080" и открывайте http://localhost:16080/vnc.html.

______
______
______
______
______

Добавляем nginx перед noVNC

Архитектура

```
Браузер → nginx:80 → websockify:6080 → x11vnc:5900 → Xvfb → GUI
          ↑
          публикуем на 6080 (та же ссылка, что и раньше)
```

Что получаем:

· HTTP Basic Auth (включается двумя переменными в .env)
· Gzip для статики noVNC
· Корректный WebSocket-upgrade с длинными таймаутами
· proxy_buffering off — обязательно для плавного VNC
· /healthz для healthcheck в compose
· Редирект / → /vnc.html
· inventory-builder больше не торчит наружу — только через nginx

Итоговая структура

```
ansible-inventory-builder/
├── app/inventory_builder.py          ← без изменений
├── nginx/                            ← НОВОЕ
│   ├── Dockerfile
│   ├── templates/
│   │   └── default.conf.template
│   └── docker-entrypoint.d/
│       └── 10-gen-auth.sh
├── data/.gitkeep
├── output/.gitkeep
├── Dockerfile
├── docker-compose.yml                ← обновлён
├── docker-compose.x11.yml            ← без изменений (X11 напрямую, nginx не нужен)
├── entrypoint.sh                     ← обновлён (текст-баннер)
├── requirements.txt
├── .dockerignore                     ← обновлён
├── .env.example                      ← НОВОЕ
└── README.md                         ← обновлён
```

---

nginx/Dockerfile

```dockerfile
FROM nginx:1.27-alpine

# Скрипт генерации .htpasswd — запускается штатным entrypoint'ом nginx
# ДО этапа envsubst (штатный порядок: /docker-entrypoint.d/*.sh → envsubst)
COPY docker-entrypoint.d/10-gen-auth.sh /docker-entrypoint.d/10-gen-auth.sh
RUN chmod +x /docker-entrypoint.d/10-gen-auth.sh

# Конфиг-шаблон → nginx сам подставит переменные в /etc/nginx/conf.d/default.conf
COPY templates/default.conf.template /etc/nginx/templates/default.conf.template

# Удаляем дефолтный server, чтобы не было конфликта listen 80
RUN rm -f /etc/nginx/conf.d/default.conf

EXPOSE 80
```

Официальный образ nginx:alpine сам прогоняет envsubst над /etc/nginx/templates/*.template → /etc/nginx/conf.d/*.conf. Нам не нужен кастомный entrypoint.

---

nginx/docker-entrypoint.d/10-gen-auth.sh

```bash
#!/bin/sh
set -e

# Если заданы BASIC_AUTH_USER и BASIC_AUTH_PASSWORD — включаем Basic Auth.
# Иначе — выключаем. Результат экспортируется как AUTH_BASIC_LINE,
# который подставится в шаблон через envsubst.

if [ -n "${BASIC_AUTH_USER:-}" ] && [ -n "${BASIC_AUTH_PASSWORD:-}" ]; then
    echo "[auth] Basic auth ON for user '${BASIC_AUTH_USER}'"
    HASH="$(openssl passwd -apr1 "${BASIC_AUTH_PASSWORD}")"
    printf '%s:%s\n' "${BASIC_AUTH_USER}" "${HASH}" > /etc/nginx/.htpasswd
    chmod 640 /etc/nginx/.htpasswd
    export AUTH_BASIC_LINE='auth_basic "Ansible Inventory"; auth_basic_user_file /etc/nginx/.htpasswd;'
else
    echo "[auth] Basic auth OFF"
    export AUTH_BASIC_LINE='auth_basic off;'
fi
```

---

nginx/templates/default.conf.template

```nginx
# Upstream — websockify/noVNC в контейнере inventory-builder
upstream novnc_backend {
    server inventory-builder:6080;
    keepalive 32;
}

# WebSocket upgrade (на уровне http-контекста, т.е. в этом файле)
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name _;

    # --- Gzip для статики noVNC ---
    gzip on;
    gzip_types text/plain text/css application/javascript application/json
               application/xml image/svg+xml;
    gzip_min_length 1024;

    # --- Basic Auth (подставляется из AUTH_BASIC_LINE) ---
    ${AUTH_BASIC_LINE}

    # --- Health-check для docker-compose (без авторизации) ---
    location = /healthz {
        auth_basic off;
        access_log off;
        return 200 "ok\n";
    }

    # --- Удобный редирект на страницу noVNC ---
    location = / {
        return 302 /vnc.html;
    }

    # --- Проксирование websockify/noVNC ---
    location / {
        proxy_pass http://novnc_backend;
        proxy_http_version 1.1;

        # WebSocket upgrade
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Долгие таймауты для VNC-сессии через WebSocket
        proxy_read_timeout    7d;
        proxy_send_timeout    7d;
        proxy_connect_timeout 10s;

        # Критично для интерактивных WebSocket-сессий
        proxy_buffering         off;
        proxy_request_buffering off;

        client_max_body_size 10m;
    }
}
```

envsubst из образа подставляет только переменные окружения контейнера. nginx-переменные ($host, $http_upgrade, $connection_upgrade, $remote_addr, $scheme) в env нет — они остаются нетронутыми и интерпретируются уже самим nginx.

---

docker-compose.yml (обновлённый)

```yaml
services:
  inventory-builder:
    build: .
    image: ansible-inventory-builder:latest
    container_name: ansible-inventory-builder

    # Порт НЕ публикуем на хост — только внутри сети
    expose:
      - "6080"

    environment:
      RESOLUTION:   "1400x900x24"
      PROJECTS_DIR: "/data"
      EXPORT_DIR:   "/output"
      IMPORT_DIR:   "/output"

    user: "${UID:-1000}:${GID:-1000}"

    volumes:
      - ./data:/data
      - ./output:/output

    networks:
      - inventory-net

    restart: unless-stopped

    healthcheck:
      test: ["CMD-SHELL", "bash -c '</dev/tcp/127.0.0.1/6080' || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s

  nginx:
    build:
      context: ./nginx
    image: ansible-inventory-builder-nginx:latest
    container_name: ansible-inventory-builder-nginx

    ports:
      - "6080:80"                 # та же ссылка, что и в первой версии

    environment:
      BASIC_AUTH_USER:     "${BASIC_AUTH_USER:-}"
      BASIC_AUTH_PASSWORD: "${BASIC_AUTH_PASSWORD:-}"

    networks:
      - inventory-net

    depends_on:
      inventory-builder:
        condition: service_healthy

    restart: unless-stopped

    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1/healthz"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s

networks:
  inventory-net:
    driver: bridge
```

---

.env.example (новый)

```bash
# --- UID/GID (чтобы файлы в ./data и ./output принадлежали вам) ---
UID=1000
GID=1000

# --- HTTP Basic Auth ---
# Оставьте оба пустыми — авторизация выключена.
# Заполните оба — nginx будет спрашивать логин/пароль перед noVNC.
BASIC_AUTH_USER=
BASIC_AUTH_PASSWORD=
```

Скопируйте в .env и при необходимости отредактируйте:

```bash
cp .env.example .env
# (по желанию) включить Basic Auth:
# sed -i 's/^BASIC_AUTH_USER=.*/BASIC_AUTH_USER=admin/' .env
# sed -i 's/^BASIC_AUTH_PASSWORD=.*/BASIC_AUTH_PASSWORD=s3cret/' .env
```

---

entrypoint.sh — обновлённый баннер

```bash
#!/bin/bash
# Точка входа контейнера.
#   DISPLAY_MODE=vnc  (по умолчанию) — Xvfb + x11vnc + noVNC на :6080
#   DISPLAY_MODE=x11                 — прямое подключение к X-серверу хоста

set -e

MODE="${DISPLAY_MODE:-vnc}"
RESOLUTION="${RESOLUTION:-1400x900x24}"

export HOME="${HOME:-/tmp}"
[ -w "$HOME" ] || export HOME=/tmp

if [ "$MODE" = "x11" ]; then
    echo "=== X11 forwarding mode (DISPLAY=$DISPLAY) ==="
    exec python3 /app/app/inventory_builder.py
fi

echo "=== Xvfb :1 (${RESOLUTION}) ==="
Xvfb :1 -screen 0 "${RESOLUTION}" -nolisten tcp &
sleep 1

echo "=== fluxbox ==="
fluxbox >/tmp/fluxbox.log 2>&1 &
sleep 0.5

echo "=== x11vnc :5900 (localhost only) ==="
x11vnc -display :1 -forever -shared -nopw -localhost -rfbport 5900 \
       -o /tmp/x11vnc.log &
sleep 1

echo "=== websockify/noVNC :6080 (internal) ==="
websockify --web=/usr/share/novnc/ 6080 localhost:5900 \
           >/tmp/websockify.log 2>&1 &
sleep 1

cat <<EOF

╔══════════════════════════════════════════════════════════╗
║  Ansible Inventory Builder запущен                       ║
║                                                          ║
║  Открыть (через nginx):                                  ║
║     http://localhost:6080/vnc.html                       ║
║                                                          ║
║  Внутри сети: inventory-builder:6080 (websockify)        ║
║                                                          ║
║  Каталоги:                                               ║
║     /data    — проекты (.json)                           ║
║     /output  — hosts.yml                                 ║
╚══════════════════════════════════════════════════════════╝

EOF

DISPLAY=:1 exec python3 /app/app/inventory_builder.py
```

---

.dockerignore (обновлённый)

```
.git
.gitignore
__pycache__/
*.pyc
*.pyo
data/
output/
nginx/
.env
.env.example
*.yml
*.yaml
*.md
```

nginx/ исключён из контекста сборки app-образа — он собирается отдельно со своим контекстом ./nginx.

---

Запуск

```bash
# 1. Подготовка
mkdir -p data output
cp .env.example .env
# (опционально) включить basic auth в .env

# 2. Сборка и запуск (docker compose сам прочитает .env)
docker compose up --build -d

# 3. Открыть
#    http://localhost:6080/vnc.html
```

Проверка nginx

```bash
# Смотрим статус обоих сервисов
docker compose ps

# Логи nginx (увидим «Basic auth ON/OFF»)
docker compose logs nginx

# health-check изнутри
docker compose exec nginx wget -qO- http://127.0.0.1/healthz
# → ok

# редирект
curl -sI http://localhost:6080/ | head -n 1
# → HTTP/1.1 302 Moved Temporarily

# Basic Auth при включённых переменных
curl -sI http://localhost:6080/vnc.html | head -n 1
# → HTTP/1.1 401 Unauthorized
curl -sI -u admin:s3cret http://localhost:6080/vnc.html | head -n 1
# → HTTP/1.1 200 OK
```

X11-режим

Файл docker-compose.x11.yml не меняется — там нет noVNC/nginx, окно рисуется напрямую на X-сервере хоста:

```bash
xhost +local:docker
docker compose -f docker-compose.x11.yml up --build
xhost -local:docker
```

Что изменилось по сравнению с предыдущей версией

Пункт Было Стало
Публикуемый порт inventory-builder: 6080 nginx: 6080 → :80, app-порт только внутренний
Авторизация нет HTTP Basic Auth через .env
Сжатие статики нет gzip в nginx
WebSocket-таймауты по умолчанию proxy_read_timeout 7d
Буферизация default proxy_buffering off
/ зависело от websockify 302 на /vnc.html
Health-check только app + nginx /healthz
Ссылка для пользователя http://localhost:6080/vnc.html та же самая