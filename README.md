# Отчёт по лабораторной работе Л06: Ansible roles. Введение в Continuous Integration

**Курс:** Методы и инструменты DevOps
**Студент:** Агафонов Михаил
**Группа:** ИТ-16-2024

---

## 1. Цель работы

1. Написать роль Ansible, которая устанавливает nginx и разворачивает несколько виртуальных сайтов (vhosts), заданных переменной `sites`.
2. Для каждого vhost создать индексную страницу из шаблона `index.html.j2` и конфигурацию веб-сервера из шаблона `vhost.conf.j2`.
3. Проверить работу сайтов с помощью `curl` и подмены DNS (`/etc/hosts`).
4. Настроить CI на GitHub Actions: тестовый пайплайн и линтер `ansible-lint`.
5. Настроить защиту ветки `main` и проверить прохождение проверок в Pull Request.

## 2. Стенд

| Узел | Роль | Адрес |
|---|---|---|
| VM-1 | Control node (здесь установлен Ansible, запускаются плейбуки) | 10.0.2.15 |
| VM-2 | Managed node (здесь разворачивается nginx) | 10.0.2.16 |

Обе виртуальные машины работают в одной NAT-сети VirtualBox (10.0.2.0/24). Доступ с VM-1 на VM-2 выполняется по SSH-ключу под пользователем `runner` (sudo без пароля).

## 3. Структура репозитория

```
devops-lab6-ansible/
├── .github/
│   └── workflows/
│       ├── devops_course_pipeline.yml
│       └── lint.yml
├── roles/
│   └── nginx_vhosts/
│       ├── tasks/main.yml
│       ├── handlers/main.yml
│       └── templates/
│           ├── index.html.j2
│           └── vhost.conf.j2
├── inventory.ini
├── playbook.yml
├── README.md
└── *.png                      (скриншоты для отчёта)
```

Главная страница репозитория на GitHub:

![Главная страница репозитория](06_repo_main.png)

---

## 4. Часть П07-1. Деплой веб-сервера с помощью роли Ansible

### 4.1. Inventory

Файл `inventory.ini`:

```ini
[webservers]
10.0.2.16 ansible_user=runner
```

### 4.2. Плейбук

Файл `playbook.yml`. Плейбук использует только секцию `roles`, без `tasks`. Список виртуальных сайтов задаётся переменной `sites` на уровне play.

```yaml
---
- name: Deploy nginx with virtual hosts
  hosts: webservers
  become: true
  vars:
    sites:
      - mehmat.ru
      - fizfak.ru
      - etis.com
  roles:
    - nginx_vhosts
```

### 4.3. Роль `nginx_vhosts`

#### Задачи: `roles/nginx_vhosts/tasks/main.yml`

```yaml
---
- name: Install nginx
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true

- name: Create sites folders
  ansible.builtin.file:
    path: "/var/www/{{ item }}/"
    state: directory
    mode: "0755"
  loop: "{{ sites }}"

- name: Copy index from template
  ansible.builtin.template:
    src: index.html.j2
    dest: "/var/www/{{ item }}/index.html"
    owner: root
    group: root
    mode: "0644"
  loop: "{{ sites }}"

- name: Copy vhost config from template
  ansible.builtin.template:
    src: vhost.conf.j2
    dest: "/etc/nginx/conf.d/{{ item }}.conf"
    owner: root
    group: root
    mode: "0644"
  loop: "{{ sites }}"
  notify: Restart nginx
```

Что делают задачи:

1. Устанавливают nginx.
2. В цикле по `sites` создают каталог `/var/www/<сайт>/` для каждого виртуального хоста.
3. В цикле создают индексный файл из шаблона `index.html.j2`.
4. В цикле создают конфиг `/etc/nginx/conf.d/<сайт>.conf` из шаблона `vhost.conf.j2` и уведомляют handler о необходимости перезапуска nginx.

#### Handler: `roles/nginx_vhosts/handlers/main.yml`

```yaml
---
- name: Restart nginx
  ansible.builtin.service:
    name: nginx
    state: restarted
    enabled: true
```

Перезапуск через handler выполняется только если конфигурация реально изменилась, поэтому роль остаётся идемпотентной.

#### Шаблон страницы: `roles/nginx_vhosts/templates/index.html.j2`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>{{ item }}</title>
</head>
<body>
  <h1>Hello! Site: {{ item }}</h1>
</body>
</html>
```

#### Шаблон конфига vhost: `roles/nginx_vhosts/templates/vhost.conf.j2`

```nginx
server {
    listen 80;
    server_name {{ item }};
    root /var/www/{{ item }};
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Один шаблон используется для всех сайтов: значение `{{ item }}` подставляется на каждой итерации цикла, а имя итогового файла на сервере задаётся параметром `dest` в задаче.

### 4.4. Запуск плейбука

```bash
ansible-playbook -i inventory.ini playbook.yml
```

Результат: `failed=0`, конфиги vhosts созданы (`changed`), handler `Restart nginx` отработал без ошибок.

![Запуск плейбука](01_playbook_run.png)

### 4.5. Проверка идемпотентности

Повторный запуск той же командой: все задачи в состоянии `ok`, `changed=0`, handler не вызывался, так как конфигурация не менялась.

![Повторный запуск плейбука](02_idempotence.png)

### 4.6. Проверка работы сайтов

Для проверки по имени в `/etc/hosts` на VM-1 добавлены записи:

```
10.0.2.16 mehmat.ru
10.0.2.16 fizfak.ru
10.0.2.16 etis.com
```

Проверка командами:

```bash
curl mehmat.ru
curl fizfak.ru
curl etis.com
```

Каждый виртуальный хост возвращает собственную страницу с именем сайта в заголовке `<h1>`:

![Проверка сайтов через curl](03_curl_sites.png)

---

## 5. Часть П07-2. Добавление функций CI (GitHub Actions)

Репозиторий создан на GitHub (публичный, чтобы Actions были доступны), склонирован на VM-1, в него перенесены плейбук, роль и inventory. Workflow-файлы лежат в каталоге `.github/workflows/`.

### 5.1. Тестовый пайплайн

Файл `.github/workflows/devops_course_pipeline.yml`. Запускается на каждый `push` и показывает, как выглядит runner на стороне GitHub.

```yaml
name: Github Action DevOps course
on: push
jobs:
  DevOps-Course-first-job:
    runs-on: ubuntu-latest
    steps:
      - run: echo "I run my first Github Actions"
      - name: Show uptime
        run: uptime
      - name: Where am I?
        run: pwd
      - name: Who am I?
        run: whoami
```

Результат выполнения: все шаги успешны. `pwd` показывает рабочий каталог `/home/runner/work/...`, `whoami` возвращает `runner`, то есть задание выполняется на отдельной виртуальной машине GitHub.

![Результат тестового пайплайна](07_test_pipeline.png)

### 5.2. Пайплайн линтера

Файл `.github/workflows/lint.yml`. Запускает `ansible-lint` при push в `main` и при создании Pull Request в `main`.

```yaml
name: ansible-lint
on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]
jobs:
  build:
    name: Ansible Lint
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - name: Run ansible-lint
        uses: ansible/ansible-lint@main
```

Список запусков на вкладке Actions: оба пайплайна (`Github Action DevOps course` и `ansible-lint`) отработали успешно на push в `main`, а также на ветке `feature/test` и в Pull Request.

![Запуски workflow на вкладке Actions](04_actions_runs.png)

### 5.3. Защита ветки и Pull Request

Для ветки `main` настроено правило защиты (branch protection): изменения вносятся только через Pull Request, статус проверки `Ansible Lint` является обязательным (`Required`).

Для проверки создана ветка `feature/test` с тестовым изменением и открыт Pull Request #1 в `main`. В Pull Request отображаются статусы пайплайнов: обе проверки пройдены (`All checks have passed`), обязательная проверка `ansible-lint / Ansible Lint (pull_request)` помечена `Required`. Слияние заблокировано до получения одобрения (`Review required`), то есть защита ветки работает.

![Pull Request со статусами проверок](05_pull_request.png)

---

## 6. Возникшие проблемы и их решение

| Проблема | Причина | Решение |
|---|---|---|
| `src and dest are required` в задачах с `template` | В файле `tasks/main.yml` была опечатка `scr:` вместо `src:` | Исправлено на `src:` в обеих задачах с `template` |
| `curl` возвращал страницу из прошлой лабораторной работы, а не `Hello! Site: ...` | В `templates/index.html.j2` лежал старый файл | Шаблон заменён на новый с подстановкой `{{ item }}` |
| Handler `Restart nginx` завершался ошибкой (`Job for nginx.service failed`) | Ошибка в конфигурации nginx на VM-2 | Причина найдена командами `sudo nginx -t` и `journalctl -xeu nginx.service`, конфигурация исправлена, повторный запуск прошёл успешно |

## 7. Вывод

В ходе работы создана роль Ansible `nginx_vhosts`, которая устанавливает nginx и разворачивает произвольный набор виртуальных сайтов, заданный переменной `sites`. Роль идемпотентна: повторный запуск не вносит изменений (`changed=0`), а перезапуск nginx выполняется через handler только при изменении конфигурации. Работа всех трёх сайтов подтверждена командой `curl`.

Для репозитория настроен CI на GitHub Actions: тестовый пайплайн показал работу runner на стороне GitHub, пайплайн `ansible-lint` автоматически проверяет качество кода при push и в Pull Request. Настроена защита ветки `main`: слияние возможно только через Pull Request после прохождения обязательных проверок.
