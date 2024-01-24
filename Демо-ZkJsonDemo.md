# Демо ZkJsonDemo

Утилита для чтения, записи и удаления данных ZooKeeper. Для простоты реализована без аутентификации и авторизации.

Исходники лежат [здесь](../tree/master/ZkJsonDemo).

Скомпилированные приложения для Windows (net8.0, net6.0) можно скачать [здесь](../releases/download/v1.0.1/ZkJsonDemo.zip).

Это консольное приложение, можно перейти в каталог с файлом ZkJsonDemo.exe и запустить его без параметров.

![run0](https://github.com/Leksiqq/ZkJson.net/assets/103742789/f836a2d0-7877-4917-9495-bf6cad3b064b)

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

![vm0](https://github.com/Leksiqq/ZkJson.net/assets/103742789/6e567886-9435-4d1c-be0a-32e0fe488255)


