# WordPress Buian

Розрахунково-графічна робота з операційних систем. Стек розгортається в Ubuntu через Docker Compose. Nginx приймає HTTPS-запити та передає виконання PHP до WordPress. MySQL зберігає дані сайту.

## Запуск у новій копії проєкту

1. Створіть `.env` із шаблону.

   ```bash
   install -m 600 .env.example .env
   ```

   Заповніть `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` і `MYSQL_ROOT_PASSWORD` власними значеннями.

2. Додайте до `/etc/hosts` в Ubuntu рядок `127.0.0.1 maksym-buian.local`.

3. Створіть локальний самопідписаний сертифікат і приватний ключ.

   ```bash
   openssl req -x509 -newkey rsa:2048 -sha256 -nodes -days 365 -keyout nginx-conf/maksym-buian.key -out nginx-conf/maksym-buian.crt -subj '/CN=maksym-buian.local' -addext 'subjectAltName=DNS:maksym-buian.local'
   ```

4. Запустіть контейнери.

   ```bash
   sudo docker compose up -d
   ```

5. Перевірте їхній стан.

   ```bash
   sudo docker compose ps
   ```

6. Відкрийте [https://maksym-buian.local](https://maksym-buian.local) у браузері Ubuntu. Під час першого запуску завершіть встановлення WordPress через вебінтерфейс. Браузер може показати попередження через самопідписаний сертифікат.
