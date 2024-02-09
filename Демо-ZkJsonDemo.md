# Демо ZkJsonDemo

Утилита для чтения, записи и удаления данных ZooKeeper. Для простоты реализована без аутентификации и авторизации.

Исходники лежат [здесь](../tree/v1.3.4/ZkJsonDemo).

Скомпилированные приложения для Windows (net8.0, net6.0) можно скачать [здесь](../releases/download/v1.3.4/ZkJsonDemo.zip).

Это консольное приложение, можно перейти в каталог с файлом ZkJsonDemo.exe и запустить его без параметров.

![run0](https://github.com/Leksiqq/ZkJson.net/assets/103742789/668ce654-b45c-4849-8148-e7a9d82ae5c2)


Возьмём файл test.json:
````
{
  "common": {
    "base1": {
      "key": "key1",
      "value":  123
    }
  }
  "para1": {
    "name": "zkeditor1",
    "args": [
      1,
      2,
      3,
      4
    ],
    "obj": {
      "base": "../common/base1"
    }
  },
  "para2": {
    "name": "zkeditor2",
    "args": [
      1,
      2,
      3,
      4
    ],
    "done": false,
    "obj": {
      "value": 234,
      "-key": "",
      "base": "../common/base1"
    }
  }
}

````
и загрузим его в `ZooKeeper` в каталог `/ZkJsonDemo/test1`. Сначала проверим, что его там нет:

![vm0](https://github.com/Leksiqq/ZkJson.net/assets/103742789/a1032c65-ef5d-45db-a00a-4c614fb8f458)

Запустим приложение на запись из файла `test.json` в `ZooKeeper`:

![run1](https://github.com/Leksiqq/ZkJson.net/assets/103742789/c9ff84c1-0ead-43ff-b3ff-a31f0fca75e1)

Получили исключение, так как не выполнили требование, что хотя бы родительский узел того, к которому происходит обращение, должен уже присутствовать ([ZkJsonSerializer](ZkJsonSerializer-ru), описание свойства `Root`)! 

Так что создадим его руками:

![vm1](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d855bb41-196a-4abc-b9ce-a3157190ec49)

Снова запустим запись из файла `test.json` в `ZooKeeper`:

![run2](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d7e0fdc2-87df-449c-854e-5b1857f7d1e3)

Успешно!

Посмотрим в `ZooKeeper`:


![vm2](https://github.com/Leksiqq/ZkJson.net/assets/103742789/fc0063ea-d602-4305-a383-89bc9af0d7a5)

Видим, что какая-то похожая на наши данные структура появилась.

Теперь прочитаем данные из `ZooKeeper` на консоль:

![run3](https://github.com/Leksiqq/ZkJson.net/assets/103742789/aaa04e83-32a6-4977-a580-653f3a282320)

Получили точно такой же файл, как исходный.

Как было сказано в [Обзоре](Обзор), можно читать поддеревья:

![run3a](https://github.com/Leksiqq/ZkJson.net/assets/103742789/0de85e50-77ff-4f03-9c1e-fa901b4c6635)

, но нельзя читать узлы, не относящиеся к ранее загруженным Json-объектам:

![run3b](https://github.com/Leksiqq/ZkJson.net/assets/103742789/61cfc924-0886-44b1-9754-05932b3ce4c6)

Теперь прочитаем дерево с учётом наследования. В нашем случае мы обозначили ссылку на родительский объект свойством `"base"`. Для сравнения приводим рядом скриншоты с наследованием и без:

![run3c](https://github.com/Leksiqq/ZkJson.net/assets/103742789/81d0993a-11bd-428c-a961-d98350cec7b2)

- 1 и 2 - ссылки на один и тот же базовый объект.
- 3 - берём свойства базового объекта, но переписываем значение свойства `value` и удаляем свойство `key`.
- 4 - просто копируем свойства базового объекта.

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

![run5](https://github.com/Leksiqq/ZkJson.net/assets/103742789/52c457f3-7f6f-424a-9126-752e2e530865)

Посмотрим, что получилось:

![run6](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d8633ad9-633b-4262-baab-7911868235ee)

Как и ожидалось, изменилось значение `./para1/name` и удалился `./para2`.

Теперь попробуем удалить результаты наших экспериментов:

![run4](https://github.com/Leksiqq/ZkJson.net/assets/103742789/5623c2e0-29b2-48e9-b65a-7b62515798f7)
![vm3](https://github.com/Leksiqq/ZkJson.net/assets/103742789/27efb5f9-c39b-4678-a121-61fd1c7db9aa)

Ничего не осталось.

**Раньше:** ([ZkJsonException](ZkJsonException-ru)) **Начало:** ([Обзор](Обзор)) **Дальше:** ([Демо:TestProject1](Демо-TestProject1))

