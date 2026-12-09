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

