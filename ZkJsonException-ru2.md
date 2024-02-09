# Класс ZkJsonException

Исключение.

### Поля

- `public const int CannotUpdateArray = 1;` – значение `HResult` при попытке обновления массива.
- `public const int IncrementalCycle = 2;` - значение `HResult`, если есть циклическая зависимость команд `<префикс>:base`.
- `public const int IncrementalBasePropertyValueKind = 3;` – значение `HResult` при указании команды `<prefix>:base` на терминальном элементе.
- `public const int IncrementalOutOfTree = 4;`
- `public const int IncrementalInvalidScript = 5;` - значение `HResult` при обнаружении неизвестной команды `<prefix>:<unknown>`.
- `public const int IncrementalValueOfObject = 6;` – значение `HResult` при указании команды `<prefix>:value` на нетерминальном элементе.
- `public const int GetDataFailed = 7;` — значение `HResult` в случае ошибки чтения от `Zookeeper`.
- `public const int IncrementalInvalidPathArg = 8;` – значение `HResult`, если параметр команды `<prefix>:path` не подходит.

**Раньше:** ([ZkStub](ZkStub-ru2)) **Начало:** ([Обзор](Обзор2)) **Далее:** ([Демо:ZkJsonDemo](Демо-ZkJsonDemo2))