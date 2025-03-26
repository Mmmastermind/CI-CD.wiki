# 📚 Описание методов
## Add
`public static void Add<T>(List<T> list, T item)`

1. Параметры:

* list: Список, в который добавляется элемент
* item: Добавляемый элемент

2. Исключения:

* ArgumentNullException: Если список null

## Remove

`public static void Remove<T>(List<T> list, T item)`
1. Параметры:

* list: Список, из которого удаляется элемент
* item: Удаляемый элемент

2. Исключения:

* ArgumentNullException: Если список null
* ArgumentException: Если элемент не найден

## Contains

`public static bool Contains<T>(List<T> list, T item)`
1. Параметры:

* list: Проверяемый список
* item: Искомый элемент

2. Исключения:

* ArgumentNullException: Если список null
* ArgumentException: Если элемент не найден