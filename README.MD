Запуск приложения
  перейти в корень проекта
  docker compose up -d --build

Проверка работоспособности
  curl http://localhost
Ожидаемый ответ: Hello from Effective Mobile!
Просмотр логов: docker compose logs -f

Как работает схема
[Клиент] -> [nginx:80] -> [backend:8080, docker network] -> "Hello from Effective Mobile!"
Nginx принимает HTTP-запросы на порту 80
Nginx проксирует `/` на сервис backend по имени контейнера в Docker-сети на порт 8080
Backend возвращает текстовую строку

Использованные технологии
Python 3.12-slim
HTTP-сервер: http.server
Nginx 1.27-alpine
Docker & Docker Compose