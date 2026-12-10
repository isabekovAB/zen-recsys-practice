\# Данные Дзена



Исабеков Аян



\## Подготовка данных на Windows



Команды выполняются в PowerShell из корня репозитория.



```powershell

New-Item -ItemType Directory -Force .\\hw2\\data | Out-Null

curl.exe -L --fail --retry 3 "https://www.dropbox.com/s/5ugsinj434yzmu6/zen\_dataset.tar.gz?dl=1" -o .\\hw2\\data\\zen\_dataset.tar.gz

Get-FileHash .\\hw2\\data\\zen\_dataset.tar.gz -Algorithm SHA256

tar.exe -xzf .\\hw2\\data\\zen\_dataset.tar.gz -C .\\hw2\\data zen\_dataset/user\_ratings.gz zen\_dataset/item\_meta.gz

```



SHA256 архива: `fccb1606c88648bfb991a92d15f94fa0fd789ccb0e1f74111f14915c28dcfeb3`.



\## Как связаны файлы



В `user\_ratings.gz` одна строка соответствует пользователю. Поле `trainRatings`

содержит словарь, в котором ключ — ID статьи, а значение — оценка.

Поле `testRatings` оставлено для итоговой проверки рекомендаций.



В `item\_meta.gz` по полю `itemId` можно найти заголовок `title` и текст `content`.



У пользователя `-993675863667353526` в `trainRatings` записано 193 оценки.

Одна из них — оценка 0 для статьи `-5222866277752422391`.

Заголовок этой статьи: «ВСТАВЬ ЗАГОЛОВОК ИЗ ВЫВОДА».

