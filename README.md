# Практичне заняття «Робота з Dockerfile та Docker Compose»
## Виконав: *Віктор Биков з грпи ІПЗ 2.03*

###  Демонстрація виконаної роботи
**1. Успішне створення та запуск контейнерів у Docker командою ``docker compose up --build``.**

![image](./scrins/1_1.jpg)

![image](./scrins/1_2.jpg)

![image](./scrins/1_3.jpg)

**2. Код з Dockerfile.**

```Dockerfile
FROM python:3.9
ENV PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
COPY app.py .
RUN pip install -r requirements.txt
EXPOSE 5000
CMD ["python", "app.py"]
```

**3. Перевірка роботи сайту у браузері.**

![image](./scrins/3.jpg)

### Висновок
Під час виконання практичного завдання я навчився створювати Dockerfile для Python-додатків, а також використовувати Docker Compose для керування багатоконтейнерними додатками. Це дозволяє ефективно розгортати та масштабувати додатки в ізольованому середовищі.