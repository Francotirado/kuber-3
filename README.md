# Домашнее задание к занятию «Сетевое взаимодействие в K8S»

## Задание 1

Проверка работы доступности подов деплоймента изнутри кластера при помощи команды `curl`:

![Ответ на задание 1](https://github.com/Francotirado/kuber-3/blob/main/img/1.jpg)

Проверка работы доступности подов деплоймента через сервис NodePort на локальном компьютере:

![Ответ на задание 1](https://github.com/Francotirado/kuber-3/blob/main/img/2.jpg)

Ссылка на манифесты:

[deployment-multi-container.yml](https://github.com/Francotirado/kuber-3/blob/main/service/deployment-multi-container.yml)

[service-clusterip.yml](https://github.com/Francotirado/kuber-3/blob/main/service/service-clusterip.yml)

[service-nodeport.yml](https://github.com/Francotirado/kuber-3/blob/main/service/service-nodeport.yml)

## Задание 2

Проверка работы ingress-контроллера на локальном компьютере:

![Ответ на задание 2](https://github.com/Francotirado/kuber-3/blob/main/img/3.jpg)

![Ответ на задание 2](https://github.com/Francotirado/kuber-3/blob/main/img/4.jpg)

Ссылка на манифесты:

[deployment-frontend.yml](https://github.com/Francotirado/kuber-3/blob/main/ingress/deployment-frontend.yml)

[deployment-backend.yml](https://github.com/Francotirado/kuber-3/blob/main/ingress/deployment-backend.yml)

[service-frontend.yml](https://github.com/Francotirado/kuber-3/blob/main/ingress/service-frontend.yml)

[service-backend.yml](https://github.com/Francotirado/kuber-3/blob/main/ingress/service-backend.yml)

[ingress.yml](https://github.com/Francotirado/kuber-3/blob/main/ingress/ingress.yml)
