# Настройка сервера

## 10. Ansible

Проект Ansible находится в каталоге `ansible/` репозитория
[`devops-course-2026`](https://github.com/danydunaev/devops-course-2026). Управляющий узел — macOS
с Ansible Core 2.16 или новее; управляемый узел — Ubuntu Server 24.04 amd64 с Host-only SSH на
порту 22. В inventory указан адрес `192.168.56.101`; замените его на фактический адрес VM, если он
отличается.

`inventory/bootstrap.ini` подключает пользователя `student` для первоначальной настройки.
`inventory/prod.ini` подключает пользователя `devops` по ключу `~/.ssh/devops_vm`; парольная
аутентификация отключается только после установки открытого ключа. Если у ключа есть парольная
фраза, до запуска добавьте его в SSH-агент командой `ssh-add ~/.ssh/devops_vm`. Пароли и закрытый
ключ в репозитории не хранятся.

Роли:

- `base` проверяет платформу, устанавливает базовые пакеты и Docker Engine из официального
  репозитория Docker;
- `ssh` создаёт пользователя `devops`, устанавливает открытый ключ, настраивает sudo, SSH и UFW;
- `nginx` настраивает reverse proxy на порту 80 и проверяет конфигурацию перед перезагрузкой;
- `app` загружает версионированный образ, запускает контейнер и проверяет его health endpoint.

В `group_vars/all.yml` закреплён образ
`ghcr.io/danydunaev/devops-ci-app:73874ad0d19cf9800375c6af09557c5b47512eeb`. Этот полный SHA
соответствует прошедшей CI проверке и опубликованному в GHCR манифесту. Порт хоста `5000`
перенаправляется только на `127.0.0.1:5000` хоста к порту контейнера `8000`; приложение слушает
порт `8000` согласно `Dockerfile` и настройке Gunicorn. Внешний доступ проходит через Nginx на
порту `80`. Проверка доступности: `/health`.

Первый запуск из каталога проекта:

```bash
ansible-galaxy collection install -r ansible/requirements.yml
cd ansible
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass
```

Последующие развёртывания выполняются с inventory `prod.ini`, выбранным в `ansible.cfg`:

```bash
ansible-playbook site.yml
```

Read-only аудит:

```bash
ansible-playbook verify.yml
```

После первичного применения проверьте повторный запуск и аудит: `site.yml` должен быть
идемпотентен, а `verify.yml` должен только проверять состояние без изменения конфигурации.
