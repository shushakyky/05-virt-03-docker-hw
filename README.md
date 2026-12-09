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

