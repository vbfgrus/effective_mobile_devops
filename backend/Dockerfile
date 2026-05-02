# Используем минимальный Python образ
FROM python:3.12-slim

# Создаём рабочую директорию
WORKDIR /app

# Создаем непривилегированного пользователя
RUN addgroup --system --gid 1000 appgroup && \
    adduser --system --uid 1000 --gid 1000 --no-create-home appuser

# Копируем код
COPY --chown=appuser:appgroup app.py .

# Переключаемся на непривилегированного пользователя
USER appuser

# Документируем порт, который использует контейнер
EXPOSE 8080

# Запускаем сервер
CMD ["python", "app.py"]