# Как подтянуть актуальный код в форк? 

При обновлении кода в исходном репозитории, откуда был сделан форк, необходимо совершить дополнительные шаги, чтобы код из исходного репозитория оказался в вашем форке.

1. Перейдите в папку вашего форка и создайте новый remote
```bash 
git remote add upstream git@github.com:prafdin/devops-course-labs.git
```
2. Получите все ветки из upstream
```bash
git fetch upstream
```
3. Переключитесь на ветку, для которой необходимо получить обновления
```bash
git checkout catty-reminders-app
```
4. Слейте ветку из upstream и вашего форка
```bash
git merge upstream/catty-reminders-app
```
5. Отправьте обновленную ветку в удаленный репозиторий форка
```bash
git push catty-reminders-app
```