### Сессия пользователя
1. Регистрация
2. Авторизация
3. Игра
4. Выход

### Решистрация
**Frontend**
- Страница с вводом email, login и passsword

**Backend**
- Сервлет обработки запроса
- Класс AccountService с методом регистрации
- Класс UserProfile с полями: login, email, password
- Карта <login, UserProfile>

### Авторизация
**Frontend**
- Страница с входом: login, password

**Backend**
- Сервлет обработки запроса
- Класс AccountService с методом авторизации
- Поиск UserProfile в карте по login
- Карта <HTTPSession, UserProfile>

### Учетная запись 
**Frontend**
- Страница после логина

**Backend**
- Сервлет обработки запроса страницы
- Получение HttpSession из request-a
- Поиск UserProfile в карте по HttpSession

### Выход
**Frontend**
- Кнопка выхода

**Backend**
- Сервлет обработки запроса 
- Получение HttpSession из requst-a
- Удаление UserProfile в карте из HttpSession

### Generics
Generic programming - тип переменной как параметр

**Проверка типов во время компиляции**
- вставка разных типов в runtime 
- нет необходимости в использовании ключевого слова cast

**Универсальные алноритмы**
- N алгоритмов, M типов данных = N на M реализаций
- алгоритмы работают с шаблонами => N реализаций

**Упрощение кода**
- меньше кода
- понятнее

#### Класс с generic типом
``` java
public class GenericExample<T> {
	private T value;

	public GenericExample(T value) {
		this.value = value;
	}

	public T getT() {
		return value;
	}

	public static void main (String[] args) {
		GenericExample<Integer> intObjec = new GenegicExample<>(1);
		Integer valueInteger = intObject.getT();

		GenericExample<String> stringObject = new GenericExample<>("word");
		String valueString = stringObject.getT();
	}
}
```

#### Метод с generic типом
``` java
public class GenericExample {
	public static <T> T getFirst(List<T> list) {
		list.get(0);
	}

	public static void main (String[] args) {
		List<Integer> listOfInts = new ArrayList<>();
		listOfInts.add(0);
		Integer intValue = getFirst(listOfInts);

		List<String> listOfStrings = new ArrayList<>();
		listOnStrings.add("Java");
		String stringValue = getFirst(listOfStrings);
	}
}
```

#### Типизация generic значений 
``` java
public static Object getFirstValue(List list) {
	return list.get(0);
}

public static String getFirstStringValue(List<String> list) {
	return list.get(0);
}

public static void main (String[] args) {
	List<Intger> listOfNumbers = new ArrayList<>();
	listOfNumbers.add(42);

	String name1 = (String) getFirstValue(listOfNumbers); // Runtime error
	String name2 = getFIrstStringValue(listOfNumbers); // Compile error
}
```

### Generics. Примеры синтаксиса
- List<String> students = new ArrayList<String>();
- Map<Integer, String> indexToName = new HashMap<Ingeger, String>();
- void printCollection (List<Integer> collection) { ... }
- void orintCollection (List<?> collection) { ... }
- void drawShape (List<Shape> shapes) { ... }
- void drawShape (List<? extends Shape> shapes) { ... }

#### Сужение области параметра
``` java
public class GenericExample <T extends Number> {
	private T value;

	public GenericExample (T value) {
		this.value = value;
	}

	public T getT() {
		return value;
	}

	public static void main (String[] srgs) {
		// Integer extends Number -> OK
		GenericExample<Integer> intValue = new GenericExample<>(1);
		Integer value = intValue.getT();

		// String does not extend Number -> ERROR
		GenericExample<String> stringNumber = new GenericExample("word");
		String value = stringValue.getT();
	}
}
```

### Специфическое использование
- Использование без типизации - deprecated
List
Можно передавать - List<Object>, ArrayList<Integer>, LinkedList<String> ...
- Использование Object в качестве параметра 
List<Object> 
Можно передвать коллекции только от Object
- Произвольный тип в качестве параметра
List<?>
Можно передавать любые коллекции, но вставка не возможна 

### Wildcards
- List<? extends Number> 
Можно передавать List<Integer>, ArrayList<Long>, LinkedList<Number> ...
- List<? super Integer>
Можно передавать List<Integer>, ArrayList<Number>, LinkedList<Object> ... 

### Generics vs inheritance
**Наследование**
Принцип "разновидность чего-то" (is a)

**Шаблон**
Принцип "специализируется на" (of something)

Пример:
class Ветеринар<T extends Животное> extends Человек 
T: слон, собака ... 
В случае Т: Человек, получаем ветеринара по людям - врача

### class LongId<T>
Для того, что бы при написании сервера не запутаться с Id сущностей, для удобства можно использовать generic-class LongId<T>.
``` java
public class LongId<T> {
	private long id;
	
	public LongId(long id) {
		this.id = id;
	}

	public long getLong() {
		return id;
	}
}

public void manyIdsInParams(long userId, long serverId, ....) { ... }

public void manyIdsInParams(LongId<User> userId, LongId<Server> serverId, LongId<Address> addressId, ...) { ... }
```