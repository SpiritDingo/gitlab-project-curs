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