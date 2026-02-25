##FROM ubuntu:18.04
##COPY . /app
#
##FROM ubuntu:latest
##RUN apt-get update && apt-get install -y python3
##COPY . /app
##WORKDIR /app
##ENV PYTHONUNBUFFERED=1
##CMD ["python3", "app.py"]
#
#FROM python:3.7.2-alpine3.8
#LABEL maintainer="jeffmshale@gmail.com"
#ENV ADMIN="jeff"
#RUN apk update && apk upgrade && apk add bash
#COPY . ./app
#ADD https://raw.githubusercontent.com/discdiver/pachy-vid/master/sample_vids/vid1.mp4 \
#/my_app_directory
#RUN ["mkdir", "/a_directory"]
#CMD ["python", "./my_script.py"]
#
## на основе облегчённой версии python 3.7.2
#FROM python:3.7.2-alpine3.8
#
## Метаинфо (с кем можно связаться для консультации по этому образу)
#LABEL maintainer="jeffmshale@gmail.com"
#
## добавляем переменную окружения на глобальный уровень всего образа.
## Не в .env файла, а именно глобально на весь образ
## НИКОГДА НЕ ПЕРЕДАЁМ СЮДА РЕАЛЬНЫЕ ЗНАЧЕНИЯ, СТАВИМ ТОЛЬКО ЗАГЛУШКИ!!!!!
## Эти переменные можно и в частых случаях нужно переопределять при запуске
#ENV ADMIN="jeff"
#
## Запускает n команд для:
## apk update -- подтянуть обновлённые индексы для пакетов
## apk upgrade -- установит новые апдейты
## apk add bash -- добавит bash терминал(если его нет)
## shell формат. Зависит от оболочки. Поддерживат работу с || && | >
## за счёт этого можно описывать сложные команды. Но есть зависимость
## от оболочки, нужно быть внимательным
#RUN apk update \
#    && apk upgrade \
#    && apk add bash
## скопируй всё из точки запуска в некую папку /app (создай её, если ещё нет)
##COPY <from local> <to image>
#COPY . ./app
#
## похожа на команду COPY, но ADD так же умеет распаковывать архивы,
## скачивать данные по ссылкам (!!!!! Лучше самому отдельно скачать
## ресурс, добавить его через COPY !!!!!)
## ADD <что> <куда(в образ)>
#ADD https://raw.githubusercontent.com/discdiver/pachy-vid/master/sample_vids/vid1.mp4 \
#/my_app_directory
#
## создание новой дирректории(папки)
## этот формат RUN -- exec форма (массив с аргументами)
## Нет возможности работать с || && | >. Их просто нет.
## Нет зависимости от оболочки. Команда выполняется напрямую в OS
#RUN ["mkdir", "/a_directory"]
#
## Определяет команду, которая должна будет запуситься при docker run.
## То, что мы определяем в CMD на этапе docker run можно переопределить
#CMD ["python", "./my_script.py"]

#FROM debian:12.13-slim
#RUN apt-get update && \
#    apt-get install -y --no-install-recommends \
#    curl \
#    ca-certificates && \
#    rm -rf /var/lib/apt/lists/* \
#RUN useradd -ms /bin/bash appuser \
#WORKDIR /app \
#ENV EXAMPLE_LINC=https://example.com \
#    TARGET=/data
#COPY --chown=appuser:appuser datafetch.sh .
#RUN mkdir -p/data && \
#    chown -R appuser:appuser /data && \
#    chmod +x datafetch.sh
#
#VOLUME /data
#USER /appuser
#
#ENTRYPOINT ["/app/datafetch.sh"]

FROM maven:3.6.0-jdk-8 AS build
COPY src /home/app/src
COPY pom.xml /home/app
RUN mvn -f /home/app/pom.xml clean package -Dmaven.test.skip=true


#
# Package stage
#
FROM openjdk:8-jdk-slim
COPY --from=build /home/app/target/project-0.0.1-SNAPSHOT.jar /usr/local/lib/accounting.jar
EXPOSE 8099
ENTRYPOINT ["java","-jar","/usr/local/lib/accounting.jar"]