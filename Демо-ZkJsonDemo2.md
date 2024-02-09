# Демо ZkJsonDemo

Утилита для чтения, записи и удаления данных ZooKeeper. Для простоты реализована без аутентификации и авторизации.

Исходники лежат [здесь](../tree/v2.0.0/ZkJsonDemo).

Скомпилированные приложения для Windows (net8.0, net6.0) можно скачать [здесь](../releases/download/v2.0.0/ZkJsonDemo.zip).

Это консольное приложение, можно перейти в каталог с файлом ZkJsonDemo.exe и запустить его без параметров.

![run0](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d7d7dd88-49b3-4435-93c1-6e3960ef6ddb)


Возьмём файл config.json:
````
{
  "kafka": {
    "config1": {
      "bootstrap.servers": "vm-kafka:9092",
      "message.max.bytes": "10000000"
    }
  },
  "imapreaders": {
    "config1": {
      "host": "mail.office.lan",
      "port": 143,
      "varpath": "/leksi/microservices_demo/var/imapreaders",
      "storage": {
        "$:base": "../../storage/config1"
      }
    },
    "finance@translog.org": {
      "$:base": "config1",
      "login": "finance1",
      "password": "",
      "storage": {
        "$:base": "../../storage/config1"
      },
      "logging": {
        "$:base": "../../Logging"
      },
      "kafka": {
        "$:base": "../../kafka/config1",
        "topics": [
          "finance-e-mails",
          "all-incoming"
        ],
        "sender": "$:eval($:path(-4, 1):$:path(-3, 1))"
      },
      "test": "$:value(../../Logging/LogLevel/Default)",
      "test1": "$:value(kafka/bootstrap.servers)",
      "test2": "$:path(-2, 1)",
      "test3": "$:eval($:path(-3, 1):$:path(-2, 1)   $:value(../../Logging/LogLevel/Default))",
      "test4": "$:value(port)"
    }
  },
  "storage": {
    "config1": {
      "endpoint": "vm-kafka:9000",
      "accessKey": "microservices_demo",
      "secretKey": "microservices#_demo",
      "bucket": "bucket1",
      "folder": "/leksi/microservices_demo/storage/incoming"
    }
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.Hosting.Lifetime": "Information",
      "Debug": "Debug"
    },
    "Console": {
      "None": "None"
    },
    "Kafka": {
      "logger": {
        "$:base": "../../kafka/config1"
      }
    }
  }
}
````
и загрузим его в `ZooKeeper` в каталог `/leksi/microservices_demo/config`. Сначала проверим, что его там нет:

![vm0](https://github.com/Leksiqq/ZkJson.net/assets/103742789/189bb3d3-110f-451e-a4d7-489a286d1bf1)

Запустим приложение на запись из файла `config.json` в `ZooKeeper`:

![run1](https://github.com/Leksiqq/ZkJson.net/assets/103742789/c6f47da6-850b-433d-baff-d2af0e548ddd)

Получили исключение, так как не выполнили требование, что хотя бы родительский узел того, к которому происходит обращение, должен уже присутствовать ([ZkJson](ZkJson-ru2), описание свойства `Root`)! 

Так что создадим его руками:
![vm1](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d55d49c5-9b54-4ebd-8fad-2c05439a6883)


Снова запустим запись из файла `config.json` в `ZooKeeper`:

![run2](https://github.com/Leksiqq/ZkJson.net/assets/103742789/b3e429ac-03bb-4a98-b7de-f37a2c3842d1)

Успешно!

Посмотрим в `ZooKeeper`:


![vm2](https://github.com/Leksiqq/ZkJson.net/assets/103742789/fc0063ea-d602-4305-a383-89bc9af0d7a5)

Видим, что какая-то похожая на наши данные структура появилась.

Теперь прочитаем данные из `ZooKeeper` на кон
![vm1](https://github.com/Leksiqq/ZkJson.net/assets/103742789/4bf61960-3bf9-4cd8-87c1-5c3ba47b9a41)
соль:

![run3](https://github.com/Leksiqq/ZkJson.net/assets/103742789/aaa04e83-32a6-4977-a580-653f3a282320)

Получили точно такой же файл, как исходный.

Как было сказано в [Обзоре](Обзор2), можно читать поддеревья:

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

**Раньше:** ([ZkJsonException](ZkJsonException-ru2)) **Начало:** ([Обзор](Обзор2)) **Дальше:** ([Демо:TestProject1](Демо-TestProject12))

