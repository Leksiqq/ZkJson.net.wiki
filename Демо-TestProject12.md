# Демо TestProject1

Показан пример использования для записи данных, созданных программно с помощью `LINQ`.

Исходники лежат [здесь](../tree/v2.0.0/Test/TestProject1).

Здесь мы создаём последовательность нескольких объектов анонимного типа, которую записываем в `ZooKeeper`, затем считываем json-файл.

````
        // Создаём последовательность query
        Random rnd = new Random();
        string[] names = ["order", "subrequest", "surprize", "image"];
        string[] statuses = ["done", "pending", "running"];
        var query = Enumerable.Range(0, 4).Select(i => new
        {
            pos = i,
            name = names[rnd.Next(0, names.Length)],
            longValue = rnd.NextInt64(),
            doubleValue = rnd.NextDouble(),
            status = statuses[rnd.Next(0, statuses.Length)],
            watched = rnd.Next(0, 2) == 0,
            timestamp = new DateTime(rnd.NextInt64(DateTime.MinValue.Ticks, DateTime.MaxValue.Ticks)),
        });
        // Готово
        
        // Соединяемся с кипером
        ...
        // Есть

        ZkJsonSerializer zkJson = new()
        {
            ZooKeeper = zk,
        };
        JsonSerializerOptions options = new()
        {
            WriteIndented = true,
        };
        options.Converters.Add(zkJson);
 
        // Сериализуем последовательность в JsonElement, а его десериализуем в кипер

        JsonSerializer.Deserialize<ZkStub>(JsonSerializer.SerializeToElement(query, options), options);

        // Сбрасываем фабрику

        zkJson.Reset();

        // Читаем из кипера

        MemoryStream ms = new();
        JsonSerializer.Serialize(ms, ZkStub.Instance, options);
        ms.Flush();
        ms.Position = 0;


        Console.WriteLine(new StreamReader(ms).ReadToEnd());

    
````
![test](https://github.com/Leksiqq/ZkJson.net/assets/103742789/44df45f2-ce19-4a2d-b586-ea2168468b91)

В кипере что-то появилось!

![vm4](https://github.com/Leksiqq/ZkJson.net/assets/103742789/b6a88c4d-51cb-46d1-9ac5-a5a21fbec9e5)




**Раньше:** ([Демо:ZkJsonDemo](Демо-ZkJsonDemo2)) **Начало:**([Обзор](Обзор2))
