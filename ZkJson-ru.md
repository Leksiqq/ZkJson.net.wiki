# Класс ZkJson

Основной класс, являющийся фабрикой соответствующего Json-конвертера. Также обладает свойствами, используемыми для настроек. **Важно:** в данном контексте __сериализация__ означает загрузку **из** `ZooKeeper` в Json-файл, а __десериализация__ - загрузку из Json-файла **в** `ZooKeeper`!

### Свойства

- `public ZooKeeper ZooKeeper { get; set; }` - экземпляр `org.apache.zookeeper.ZooKeeper` из библиотеки [ZooKeeperNetEx](https://www.nuget.org/packages/ZooKeeperNetEx). Предполагается что соединение уже установлено, необходимая аутентификация пройдена.
- `public string Root { get; set; } = "/";` - задаёт дополнительное перемещение по дереву относительно первоначального `chroot`. По умолчанию имеет значение `"/"`, соответствующее отсутствию дополнительное смещения.
- `public List<ACL> AclList { get; set; } = [new ACL((int)Perms.ALL, Ids.ANYONE_ID_UNSAFE)];` - задаёт правило доступа ко ВСЕМ узлам создаваемого/обновляемого поддерева. По умолчанию установлен полный доступ.
- `public ZkAction Action { get; set; } = ZkAction.Replace;` - задаёт способ обновления поддерева. В текущей версии реализована только полная замена.

### Методы
- `public void Reset();` - Устанавливает экземпляр `ZkJson` в состояние готовности. Следует вызывать после выполнения сериализации или десериализации при необходимости повторного использования экземпляра.
- `public async Task DeleteAsync();` - вспомогательный метод, не относящийся к сериализации или десериализации, но связанный с внутренней реализацией и к тому же полезный. Удаляет поддерево.

Кроме перечисленного, в классе `ZkJson` реализованы абстрактные методы родительского класса `System.Text.Json.Serialization.JsonConverterFactory`.

### Примеры
#### Общие действия
````
    ZooKeeper zk;
    // Создаётся экземпляр `ZooKeeper`, ожидается соединение с кластером ...
    ...
    // Соединение установлено!
    ZkJson factory = new() 
    {
        ZooKeeper = zk,
    };
````
#### Чтение Json-файла из `ZooKeeper`
````
    JsonSerializerOptions serializerOptions = new()
    {
        WriteIndented = true, // Пусть будет красиво
    };
    // Обязательно добавляем наш экземпляр ZkJson в список конвертеров!
    serializerOptions.Converters.Add(factory);
    // Запишем файл в поток:
    Stream output;
    // Открываем поток как-то
    ...
    // Пишем файл в поток, ZkStub.Instance - просто затычка, serializerOptions - обязательно!
    JsonSerializer.Serialize(output, ZkStub.Instance, serializerOptions);
    // Или в асинхронном коде: await JsonSerializer.SerializeAsync(output, ZkStub.Instance, serializerOptions);

    // Или получим `System.Text.Json.JsonElement`, чтобы его обходить или десериализовать в другой объект:
    // Сначала сбрасываем состояние фабрики
    factory.Reset();
    JsonElement jsonElement = JsonSerializer.SerializeToElement(ZkStub.Instance, serializerOptions);
````
