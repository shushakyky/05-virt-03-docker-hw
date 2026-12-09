# Домашнее задание к занятию 4 «Оркестрация группой Docker контейнеров на примере Docker Compose»

### Выполнил: Шушнов Александр

---

## Стенд

ВМ в VirtualBox (Vagrant, `ubuntu/jammy64`, 2 vCPU / 2 ГБ RAM), Docker 29.10.1, Docker Compose v5.8.1.
Docker установлен из официального репозитория `download.docker.com`, пользователь `vagrant` добавлен в группу `docker`.

---

## Задача 1

Скачан образ `nginx:1.29.0`, собран образ `custom-nginx:1.0.0` с заменённой индекс-страницей.

[Dockerfile](task1/Dockerfile):

```dockerfile
FROM nginx:1.29.0
COPY index.html /usr/share/nginx/html/index.html
```

[index.html](task1/index.html):

```html
<html>
<head>
Hey, Netology
</head>
<body>
<h1>I will be DevOps Engineer!</h1>
</body>
</html>
```

![build](img/01-build.png)

---

## Задача 2

```bash
docker run -d --name ShushnovAA-custom-nginx-t2 -p 127.0.0.1:8080:80 custom-nginx:1.0.0
docker rename ShushnovAA-custom-nginx-t2 custom-nginx-t2
```

![run](img/02-run.png)

Индекс-страница доступна по `curl http://127.0.0.1:8080`.

---

## Задача 3

Подключение к стандартным потокам контейнера — `docker attach custom-nginx-t2`.

![attach](img/03-attach.png)

**Почему контейнер остановился.** `docker attach` подключает терминал к основному процессу контейнера (PID 1 — `nginx`).
Ctrl-C отправил этому процессу сигнал SIGINT, nginx корректно завершился, а контейнер живёт ровно столько,
сколько живёт его главный процесс, — поэтому статус `Exited (0)`.

Контейнер перезапущен (`docker start`), внутри через `docker exec -it custom-nginx-t2 bash` установлен vim
и в `/etc/nginx/conf.d/default.conf` заменено `listen 80` на `listen 81`:

![inside container](img/04-inside-container.png)

После `nginx -s reload` nginx внутри контейнера слушает 81-й порт: `curl 127.0.0.1:80` — отказ, `curl 127.0.0.1:81` — страница.

Проверка с хоста и удаление работающего контейнера без остановки (`docker rm -f`):

![port problem](img/05-port-problem.png)

**Суть проблемы.** Публикация порта задаётся при создании контейнера: `127.0.0.1:8080 → 80/tcp` контейнера.
Docker по-прежнему слушает 8080 на хосте и пробрасывает трафик на 80-й порт контейнера (`docker port` это показывает),
но nginx внутри теперь слушает 81-й, на 80-м никого нет — поэтому `curl http://127.0.0.1:8080` получает `Empty reply from server`.

---

## Задача 4

```bash
docker run -d --name centos-t4 -v $(pwd):/data centos:7 sleep infinity
docker run -d --name debian-t4 -v $(pwd):/data debian:12 sleep infinity
docker exec centos-t4 bash -c 'echo "file from centos container" > /data/from-centos.txt'
echo "file from host" > host-file.txt
docker exec debian-t4 bash -c 'ls -l /data; cat /data/*'
```

Оба контейнера смонтировали один и тот же каталог хоста, поэтому во втором контейнере видны и файл,
созданный в первом контейнере, и файл, созданный на хосте:

![volumes](img/06-volumes.png)

---

## Задача 5

**5.1.** Запущен `compose.yaml`:

![compose up](img/07-compose-up.png)

Если в каталоге несколько файлов с поддерживаемыми именами, Compose берёт один из них по приоритету:
`compose.yaml` — основное (каноническое) имя, а `docker-compose.yaml` поддерживается только для обратной совместимости.
Об этом Compose и пишет в предупреждении: `Found multiple config files ... Using .../compose.yaml`.

**5.2.** Чтобы запускались оба файла, в `compose.yaml` добавлен `include` ([compose.yaml](task5/compose.yaml)):

```yaml
version: "3"
include:
  - docker-compose.yaml
services:
  portainer:
    network_mode: host
    image: portainer/portainer-ce:latest
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

![include](img/08-include.png)

**5.3.** Образ залит в локальный registry как `custom-nginx:latest`:

```bash
docker tag custom-nginx:1.0.0 127.0.0.1:5000/custom-nginx:latest
docker push 127.0.0.1:5000/custom-nginx:latest
```

![registry push](img/09-registry-push.png)

**5.4–5.5.** Начальная настройка Portainer выполнена (создан администратор), выбрано окружение `local`:

![portainer home](img/10-portainer-home.png)

Стек задеплоен через Stacks → Add stack → Web editor:

![web editor](img/11-portainer-web-editor.png)

Задеплоенный стек `netology-nginx`:

![stack](img/12-portainer-stack.png)

**5.6.** Inspect контейнера с nginx, Tree, поле `Config` — от `AppArmorProfile` до `Driver`:

![inspect](img/14-container-inspect.png)

**5.7.** После удаления `compose.yaml` Compose работает только с `docker-compose.yaml`, в котором нет сервиса `portainer`.
Контейнер `task5-portainer-1` при этом остался запущенным и относится к тому же проекту `task5`, поэтому Compose
предупреждает о «сиротском» (orphan) контейнере и предлагает удалить его флагом `--remove-orphans`.
Предложенное действие выполнено, затем проект погашен одной командой `docker compose down`:

![orphans](img/13-orphans-down.png)
