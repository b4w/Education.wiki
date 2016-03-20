Содержание:
* [Термины и сокращения](#termins)
* [JDBC](#JDBC)
* [Connection](#connection)
* [Statements](#statements)
* [ResultSet](#resultset)
* [Close Connection](#closeconnections)
* [Lambda](#lambda)
* [Паттерн Executor](#executor)
* [Update Statement](#statement)
* [Типизация](#types)
* [Transactions](#transactions)

<a href="termins"/>
### Термины и сокращения 
**JDBC** - Java Database Connectivity. Входит в состав стандартной библиотеки (поставляется вместе с JRE или JDK). Собраны все необходимые классы и интерфейсы для работы с БД. Некоторая API, которая находиться между программистом и разработчиком БД. 

**ORM** - Object Relational Mapping. С одной стороны - объекты, с другой - реляционные схемы. ORM - это то, что перекладывает одно в другое. 

**JPA** - Java Persistency API. Часть стандартной библиотеки, является набором интерфейсов, классов и аннотаций, которые разработчики языка дали для разработчиков ORM-решений. Как в примере выше, JPA - прослойка между программистом и разработчиком ORM-решений.

**Hibernate** - популярная библиотека для ORM, implements JPA. 

**DAO** - Data Access Object. Объект, позволяющий нам получить доступ к данным либо записать наши данные в базу. 

<a href="JDBC"/>
### JDBC
Java Database Connectivity - API для работы с БД из приложения.
- предназначена для работы с реляционными БД
- предоставляет методы для получения и обновления данных в БД
- не зависит от конкретного типа БД

JDBC - придумана для работы с реляционными БД. При работе с JDBC становится не важно с какой именно БД нам приходится работать. 

**JDBC API:**
- **Connection** - объект отвечает за соединение с БД и режим работы с ней. 
- **Statement** - объект представляет выражение обращение к БД. 
- **ResultSet** - объект с результатом запроса, который вернула БД. 

**JDBC Driver Manager**

Название класса драйвера: ```com.mysql.jdbc.Driver.```
Удобно создавать объект класса Driver через reflection, т.к. сам путь к драйверу можно перенести в config и при необходимости поменять его на другой.  
Создаем объект класса при помощи reflection:
```java
(Driver) Class.forName("com.mysql.jdbc.Driver").newInstance();
```

java.sql.DriverManager - класс helper для работы с драйверами
Регистрируем драйвер:
```java
DriverManager.registerDriver(driver);
```

<a href="connection"/>
### Connection
Пример подключения к БД:
```java
Driver driver = (Driver) Class.forName("com.mysql.jdbc.Driver).newInstanse();
DriverManager.registerDriver(driver);

StringBuilder url = new StringBUilder();

url
.append("jdbc:mysql://")	//db type
.append("localhost:")		//host name
.append("3306/")		//port
.append("db_example?")		//db name
.append("user=tully&")		//login
.append("password=tully");	//password

// URL: "jdbc:mysql://localhost:2206/db_example?user=tully&password=tully"
Connection connection = DriverManager.getConnection(url.toString());
```

<a href="statements"/>
### Statements
JDBC позволяет создавать и выполнять запросы к БД
- Update statements: CREATE, DELETE, INSERT ...
- Query statements: SELECT

Интерфейсы
- Statement (Обычный запрос к БД. Может быть любого типа Update or Query). 
- PreparedStatement (Возможность сделать некий шаблон запроса и подставляя в него конкретные значения исполнять его. Вначале приготовились, затем исполнили).
- CallableStatement (Нужен для работы с хранимыми процедурами).

Query statements - возвращают ResulSet
Update statement - возвращают число измененных строк

<a href="resultset"/>
### ResultSet
Содержит результат запроса.
Перемещение по строкам:
- next();
- previous();
- isLast();

Доступ к полям текущей строки:
- По имеи колонки: getBoolean(StringName), getLong(StringName) ...
- По индексу колонки: getBoolean(int index), getLong(int index) ...

<a href="closeconnection"/>
### Close Connection
Все обращения необходимо закрывать вручную или использовать AutoClosable
- resultSet.close();
- statement.close();
- connection.close(); (Connection к БД мы должны закрывать при закрытии нашего приложения)

<a href="lambda"/>
### Lambda
Функция в качестве переменной. "Библиотечный" код подготавливает данные для вызова метода и вызывает его. Какой именно метод будет вызван решает "пользователь" библиотеки.

**Решение в Java 7**
```java
List<String> names = Arrays.asList("peter", "anna", "mike", "xenia");
// передать в метод анонимный класс
Collection.sort(names, new Comparator<String>() {
	@Override
	public int compare(String a, String b) {
		return a.compareTo(b);
	}
});
```

**Решение Java 8***
```java
List<String> names = Arrays.asList("peter", "anna", "mike", "xenia");
// анонимный класс не нужен
Collections.sort(names, 
		(String a, String b) -> {return a.compareTo(b);}
);
```

Упрощение
```java
List<String> names = Arrays.asList("peter", "anna", "mike", "xenia");
// кавычки и типы тоже можно не писать
Collections.sort(names,
                (a, b) -> a.compareTo(b);
);
```

<a href="executor"/>
### Executor
Специальный паттерн для работы с БД.
Для лучшего чтения кода и дальнейшего расширения необходимо отделить изменяемую часть кода от неизменяемой (неизменяемая часть - создание statement, стандартная работа с ним, исполнение statement и закрытие statement). Executor - это та самая общая часть для всех запросов.
Объект, котрый содержит методы для работы с запросами.

- Обработка запроса на создание, вставку, обновление и удаление. На выходе получаем поличество измененных строк. 
```java
execUpdate(Connection connection, String update);
```

- Обработка дапросов на получение данных. ResultHandler - объект класса содержащего функцию, которая поработает с resultSet-ом. Все это придумано для того, что бы не возвращать из execQuery resultSet. Если мы будем возвращать resultSet из execQuery - то мы не сможем в этом методе закрыть все подключения (точнее перекладываем закрытие всех подключений на того, кто использует метод) 
```java
execQuery(Connection connection, String query, ResultHandler handler);

public interface ResultHandler {
	void handle(ResultSet result) throws SQLException;
}
```

<a href="statement"/>
### Update Statement
```java
public static int execUpdate(Connection connection, String update) {
	Statement stmt = connection.createStatement();
	stmt.execute(update);
	int updated = stmt.getUpdateCount();
	stmt.close();
	return updated;
}

Примеры:
```java
execUpdate(connection, "create table users (id bigint auto_increment, name varchar(256), primary key (id))");
execUpdate(connection, "insert into users (name) values ('tully')");
```

<a href="types"/>
### Типизация
```java
public interface TResultHandler<T> {
	T handle(ResultSet resultSet) throws SQLException;
}

public class TExecutor {
	public <T> T execQuery(Connection connection, 
				String query,
				TResulthandler<T> handler) throws SQLException {
		Statement stmt = connection.createStatement();
		stmt.execute(query);
		ResultSet result = stmt.getResultSet();
		T value = handler.handle(result);
		result.close();
		stmt.close();
		return value;
	}
}
```
**Пример запроса Java 7:**
```java
TExecutor execT = new TExecutor();
String query = "select user_name from users where id=1";
String name = execT.execQuery(
	connection,
	query,
	new TResultHandler<String> () {
		public String handle(ResultSet result) throws SQLException {
			result.next();
			return result.getString("user_name");
		}
	});

System.out.append("User: " + name + "\n"); 
```	

**Пример запроса Java 8:**
```java 
Texecutor execT = new TExecutor();
String query = "select user_name from users where id=1";
String name = execT.execQuery(
	connection,
	query,
	result -> {
		result.next();
		return result.getString("user_name");
	}
);

System.out.append("User: " + name + "\n");
```

<a href="transactions"/>
### Transactions
**Транзакции** - это действия, которые могут быть выполнены либо целиком (атомарно), либо не выполнены совсем. Т.е. если мы какие-либо изменения должны выполнить транзакционно, то это означает, что мы все эти действия применяем, либо если мы отменяем эти действия, то отменяем их полностью. Транзакции должны быть поддержаны самой БД.
 **Auto-commit** - это режим, когда после каждого нашего statement на изменение БД получает указание на сохранение этого изменения на диске (запись в БД).
По-умолчанию auto-commit включен и выполняется после каждого statement-a.

Некоторые методы для работы:
- void setAutoCommit(boolean autoCommit) - вкл./выкл. auto-commit-а
- void commit();
- void rollback();

**Пример (Statement):**
public void execUpdate(Connection connection, String[] updates) {
	try {
		connection.setAutoCommit(false);
		for (String update: updates) {
			Statement stmt = conenction.createStatement();
			stmt.execute(update);
			stmt.close();
		}
		connection.commit();
	} catch (SQLException e) {
		try {
			connection.rollback();
			connection.setAutoCommit(true);
		} catch (SQLException ignore) {}
	}
}
```

**Пример (Prepared Statement):**
```java
public void exectUpdate(Connection connection, Map<Integer, String> idToName) {
	try { 
		String update = "insert into users(id, user_name) vaues (?, ?)";
		PreparedStatemend stmt = connection.preparedStatemend(update);

		for (Integer id: idToName.keySet()) {
			stmt.setInt(1, id);
			stmt.setString(2, idToName.get(id);
			stmt.executeUpdate();
		}

		stmt.close();
	} catch (SQLException e) {
		e.printStackTrace();
	}
} 
```