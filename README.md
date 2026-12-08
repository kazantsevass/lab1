# Лабораторная работа 1 — REST API

Компании публикуют вакансии, соискатели отправляют отклики, работодатели читают их и приглашают кандидатов. Стек проекта — Ruby 3.3, Rails 8.1 и PostgreSQL 17.

## Запуск

В PowerShell из папки проекта выполните команды ниже. Для PostgreSQL задайте пароль через `PGPASSWORD` или `pgpass.conf`.

```powershell
bundle install
ruby bin/rails db:prepare
if (!(Test-Path config/admin.key)) {
  ruby -rsecurerandom -e "File.write('config/admin.key', SecureRandom.hex(32))"
}
$env:APP1_ADMIN_TOKEN = (Get-Content -Raw config/admin.key).Trim()
ruby bin/rails server -p 3000
```

## Запросы

Откройте [список вакансий](http://localhost:3000/v1/jobs) или импортируйте [коллекцию Postman](postman/recruitment.postman_collection.json). В первой папке запросы идут по порядку от регистрации компании до приглашения соискателя.

В защищённых запросах вставляйте токен вручную в **Authorization → Bearer Token → Token**. Для компании и соискателя скопируйте значение **Headers → X-Access-Token** из ответа на регистрацию (запросы 01 и 04 соответственно). Эти токены действуют 30 дней. Для публикации вакансии укажите в Body ID той же компании. Для административных запросов используйте содержимое локального файла `config/admin.key`.

Тесты: `ruby bin/rails test`.
