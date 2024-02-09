# Класс ZkJsonException

Исключение.

### Поля

- `public const int CannotUpdateArray = 1;` - значение `HResult` при попытке обновления массива.
- `public const int IncrementalCycle = 2;` - значение `HResult` при наличии циклической зависимости команд `<prefix>:base`.
- `public const int IncrementalBasePropertyValueKind = 3;` - значение `HResult` при указании команды `<prefix>:base` на терминальный элемент.
- `public const int IncrementalOutOfTree = 4;`
- `public const int IncrementalInvalidScript = 5;` - значение `HResult` при обнаружении неизвестной команды `<prefix>:<unknown>`.
- `public const int IncrementalValueOfObject = 6;` - значение `HResult` при указании команды `<prefix>:value` на нетерминальный элемент.
- `public const int GetDataFailed = 7;` - значение `HResult` при ошибке чтения из `Zookeeper`.
- `public const int IncrementalInvalidPathArg = 8;` - значение `HResult` при неподходящем параметре команды `<prefix>:path`.

**Раньше:** ([ZkStub](ZkStub-ru)) **Начало:** ([Обзор](Обзор)) **Дальше:** ([Демо:ZkJsonDemo](Демо-ZkJsonDemo))
