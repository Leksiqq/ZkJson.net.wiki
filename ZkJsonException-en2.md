**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class ZkJsonException

Exception.

### Fields

- `public const int CannotUpdateArray = 1;` - the value of `HResult` when trying to update the array.
- `public const int IncrementalCycle = 2;` - the value of `HResult` if there is a cyclic dependency of commands `<prefix>:base`.
- `public const int IncrementalBasePropertyValueKind = 3;` - the value of `HResult` when specifying the `<prefix>:base` command on a terminal element.
- `public const int IncrementalOutOfTree = 4;`
- `public const int IncrementalInvalidScript = 5;` - the value of `HResult` when an unknown command `<prefix>:<unknown>` is detected.
- `public const int IncrementalValueOfObject = 6;` - the value of `HResult` when specifying the `<prefix>:value` command on a non-terminal element.
- `public const int GetDataFailed = 7;` - the value of `HResult` in case of a reading error from `Zookeeper`.
- `public const int IncrementalInvalidPathArg = 8;` - the value of `HResult` if the command parameter `<prefix>:path` is inappropriate.

**Previously:** ([ZkStub](ZkStub-en2)) **Start:** ([Overeview](Overeview2)) **Next:** ([Demo:ZkJsonDemo](Demo-ZkJsonDemo2))