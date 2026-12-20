FROM python:3.14-slim
WORKDIR /app

# Установите зависимости из requirements.txt
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Скопируйте файлы, нужные серверу во время работы, включая расписание
COPY server.py tools.py schedule.json ./

# Задайте команду запуска сервера так, чтобы он принимал соединения извне контейнера
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]