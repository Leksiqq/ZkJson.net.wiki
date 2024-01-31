# Демо ZkJsonDemo

Утилита для чтения, записи и удаления данных ZooKeeper. Для простоты реализована без аутентификации и авторизации.

Исходники лежат [здесь](../tree/master/ZkJsonDemo).

Скомпилированные приложения для Windows (net8.0, net6.0) можно скачать [здесь](../releases/download/v1.3.0/ZkJsonDemo.zip).

Это консольное приложение, можно перейти в каталог с файлом ZkJsonDemo.exe и запустить его без параметров.

![run0](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d2e84160-ff33-4ecb-8660-be39e862932a)


Возьмём файл test.json:
````
{
  "para1": {
    "name": "zkeditor1",
    "args": [
      1,
      2,
      3,
      4
    ]
  },
  "para2": {
    "name": "zkeditor2",
    "args": [
      1,
      2,
      3,
      4
    ],
    "done": false
  }
}
````
и загрузим его в `ZooKeeper` в каталог `/ZkJsonDemo/test1`. Сначала проверим, что его там нет:

![vm0](https://github.com/Leksiqq/ZkJson.net/assets/103742789/a1032c65-ef5d-45db-a00a-4c614fb8f458)

Запустим приложение на запись из файла `test.json` в `ZooKeeper`:

![run1](https://github.com/Leksiqq/ZkJson.net/assets/103742789/799d4cda-3e7a-4d7c-a25c-45301d6b4bb3)

Получили исключение, так как не выполнили требование, что хотя бы родительский узел того, к которому происходит обращение, должен уже присутствовать ([ZkJson](ZkJson-ru), описание свойства `Root`)! 

Так что создадим его руками:

![vm1](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d855bb41-196a-4abc-b9ce-a3157190ec49)

Снова запустим запись из файла `test.json` в `ZooKeeper`:

![run2](https://github.com/Leksiqq/ZkJson.net/assets/103742789/dbc464fb-7552-4a7f-888d-e4ec1932ebb6)

Успешно!

Посмотрим в `ZooKeeper`:


![vm2](https://github.com/Leksiqq/ZkJson.net/assets/103742789/c783c4f4-37c9-43cb-a5f6-7f4f056ee46d)

Видим, что какая-то похожая на наши данные структура появилась.

Теперь прочитаем данные из `ZooKeeper` на консоль:

![run3](https://github.com/Leksiqq/ZkJson.net/assets/103742789/5713e6ae-89ac-44fa-87fb-b7c3ea7a0e39)

Получили точно такой же файл, как исходный.

Как было сказано в [Обзоре](Обзор), можно читать поддеревья:

![run3a](https://github.com/Leksiqq/ZkJson.net/assets/103742789/8bc6998e-256d-4713-b6c9-348c5e54ef8b)

, но нельзя читать узлы, не относящиеся к ранее загруженным Json-объектам:

![run3b](https://github.com/Leksiqq/ZkJson.net/assets/103742789/942c8fd2-bdda-40c1-8fce-90129794b42e)

Возьмём файл update.json:
````
{
  "para1": {
    "name": "zkeditor1-new"
  },
  "para2": null
}
````
и загрузим его в качестве **изменения** в `ZooKeeper` в каталог `/ZkJsonDemo/test1`.

![run5](https://github.com/Leksiqq/ZkJson.net/assets/103742789/58bce793-3b6d-4377-bf40-81a0d42165bc)

Посмотрим, что получилось:

![run6](https://github.com/Leksiqq/ZkJson.net/assets/103742789/69423a9e-92ab-46d8-a222-acc4d8e89ef3)

Как и ожидалось, изменилось значение `./para1/name` и удалился `./para2`.

Теперь попробуем удалить результаты наших экспериментов:

![run4](https://github.com/Leksiqq/ZkJson.net/assets/103742789/9def4fb4-30af-4c53-af9b-640252de44e1)
![vm3](https://github.com/Leksiqq/ZkJson.net/assets/103742789/912d8192-197b-4073-856d-6e9e736de1bb)

Ничего не осталось.

**Раньше:** ([ZkJsonException](ZkJsonException-ru)) **Начало:** ([Обзор](Обзор)) **Дальше:** ([Демо:TestProject1](Демо-TestProject1))

