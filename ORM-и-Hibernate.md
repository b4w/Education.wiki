Содержание: 
* Аннотации
* Пример аннотации @NotNull
* Синтаксис аннотаций
* Обработка аннотаций
* Виды аннотаций
* Аннотации аннотаций
* ORM. Object-Relational Mapping
* Аннотации для DataSet-ов
* DataSet
* DAO
* Hibernate
* Configuration Hibernate
* hibernate.hbm2ddl.auto
* Session Factory
* Session
* Hibernate Query Language

### Аннотации
Аннотации - методанные в коде. Это удобный способ "подписать" наш код (чем-то напоминают комментарии) и передать информацию о нашем коде тому, кому она может быть интересна.  
- Содержат данные о программе не являясь частью программы
- Не влияют непосредственно на работу приложения
- Влияют только на ту функциональность, которая их обрабатывает 
- Могут влиять на работу компилятора, инструментов и библиотек
- "Decorating" or "Wrapping" кслассы в runtime

**Примеры аннотаций**

*Аннотация на класс*
``java
@Deprecated
class OldClass{...}
``

*Аннотация на метод*
``java
@Test
public void unitTestSomething() {...}
``

*Аннотация на поле*
```java
@Nullable
private Object object;
```

*Аннотация на переменную*
```java
public int getUserById(@NotNull User user) {...}
```

### Пример аннотации @NotNull
По задумке аннотация  @NotNull нужна для того, что бы показать разработчику, ОС, среде разработки и компилятору, что поле не является null.
- Ссылка не может быть null.
- Для программиста - указание на то, что на null можно не проверять.
- Для среды разработки - подсветка присваиваний null.
- В runtime - исключение в момент присваивания null.

**Как работает @NotNull?**

На стадии компиляции есть такая стадия, в которой мы запускаем **Annotation preprocessors**.

**Annotation preprocessors :**
- плагины для компилятора
- разбирают аннотации
- могут создать дополнительный код (в том числе новые классы)
- можно написать свои плагины

### Синтаксис Аннотаций
Т.к. аннотации являются своеобразной надстройкой над интерфейсами, то в них не может быть полей. Поля заменили на методы (String author()), которые "работают" как поля. 
- Не может наследовать или быть базовым классом
- Не содержит конструкторов и полей
- Может содержать методы без переменных, которые работают как поля

```java
@interface CreatedBy {
	String author();
	String date();
}

@CreatedBy (author = "tully", date = "01.01.2016")
piblic class MyClass {...}

@CreatedBy (author = "tully", date = "01.01.2016")
public static void main(String[] args) {...}
```

### Обработка Аннотаций
Обработка аннотаций в runtime.
```java
Class myClass = MyClass.class;
Method method = myClass.getMethod("main");

CreatedBy annotationC = (CreatedBy) myClass.getAnnotation(CreatedBy.class);
CreatedBy annotationM = (CreatedBy) myClass.getAnnotation(CreatedBy.class);

log.info("Author of the class: " + annotationC.author());
log.info("Date of Writing the class: " + annotationC.date());
log.info("Author of the method: " + annotationM.author());
log.info("Date of Writing the method: " + annotationM.date()); 
```

### Виды аннотаций
- **RetentionPolicy.SOURCE** - аннотации присутствуют только в коде (в byte-коде ее не будет)
	* Информация для компилятора 
	* Информация для инструментов IDE

- **RetentionPolicy.CLASS** - сохранены в .class, но не доступны в runtime (работает по умолчанию)
	* Доступны при анализе byte-кода
	* Не доступны через reflection

- **RetentionPolicy.RUNTIME** - сохранены в .class и доступны в runtime
	* Аннотации можно получать из getClass() через reflection

### Аннотации аннотаций
@Retention - аннотация для указания типа аннотации

```java
@Retention(RetentionPolicy.RUNTIME)
@interface CreatedBy {
	String author();
	String date();
}
```

### ORM. Object-Relational Mapping
Связь между объектной моделью программы и реляционной моделью базы. 

Пример:
- Методы DAO принимают объекты и сохраняют их в БД
- Методы DAO возвращают объекты собирая из на основе запросов

**DAO** - Data Access Object - объект доступа к данным. DAO - это центральный элемент ORM, задача которого состоит в том, что бы взять объекты и "превратить" их в запрос к БД либо предоставить разработчику функции при вызове которой внутри себя DAO создаст запрос к БД, а разработчику отдаст объекты. 
**DataSet** - Data Set - набор данных.

### Java Persistence API 
Package javax.persistence

#### Аннотации
- @Entity - объект класса можно переложить в таблицу
- @Table - связывает класс и таблицу
- @Id - поле является первичным ключом в таблице
- @Column - связывает поле и колонку в таблице

#### Аннотации для DataSet-ов
```java
import javax.persistence.*;

@Entity
@Table(name="users")
public class UserDataSet {
	@Id
	@Column(name="id");
	@GeneratedValue(strategy=GenerationType.IDENTITY);
	private long id;

	@Column(name="name")
	private String name;

	....
}
```

### DataSet
**DataSet** - объект, содержащий данные одной строки таблицы. При запросе мы получаем целиком всю строку таблицы, со всеми полями (получание данных в виде DataSet-а). В отличае от простого SQL запроса, где мы можем ограничиться несколькими столбцами (Получение данных в виде ResultSet-а). 
- На каждую таблицу свой DataSet.
- Извлечение и вставку удобно проводить через DataSet-ы.
- В терминах JPA DataSet - это Entity.

### DAO
**Data Access Object***
- Объект доступа к данным 
- Шаблон проектирования скрывающий детали работы с БД
- Обычно один DAO на одну таблицу
- Высокоуровневый доступ к данным через DataSet-ы

*Варианты операций над БД:*
- Вставка строки - добавление DataSet
- Поиск строки по ключу - возврат DataSet-a
- Поиск строк по признаку - возврат List<DataSet>
- Удаление строки

Пример DAO:
```java
public interface UsersDAO {
	UsersDataSet get(long id) throws SQLException;
	UsersDataSet getByName(String name) throws SQLException;
	void add(UsersDataSet dataSet) thwrows SQLException;
	void delete(UsersDataSet dataSet) throws SQLException;
}
```

### Hibernate
Hibernate - ORM библиотека для Java.

Добавление зависимости в файл POM:
```xml
<dependency>
	<groupId>org.Hibernate</groupId>
	<artifactId>hibernate-core</artifactId>
	<version>4.3.8.Final</version>
</dependency>
```

#### Configuration Hibernate

```java
Configuration configuration = new org.hibernate.cfg.Configuration();
configuration.setProperty(propertyName, propertyValue);
```

|PropertyName                      | PropertyValue                          |
|----------------------------------|----------------------------------------|
|hibernate.dialect                 | org.hibernate.dialect.MySQLDialect     |
|hibernate.connection.driver_class | com.mysql.jdbc.Driver                  |
|hibernate.connection.url          | jdbc.:mysql://localhost:3306/db_example|
|hibernate.connection.username     | tully                                  |
|hibernate.connection.password     | tully                                  |
|hibernate.show_sql                | true                                   |
|hibernate.hbm2ddl.auto            | update                                 |

**Пояснения некоторых параметров:*
dialect - подсказка hibernate как именно формировать sql запросы.
show_sql - показывает в логах записи о том какие именно запросы сделал к БД hibernate. При разработке удобно использовать, следовательно ставим в true, в продакшене - false.

#### hibernate.hbm2ddl.auto
Автоматически создает или проверяет схему БД при создании SessionFactory.
У hibernate есть некий набор реакций на разные ситуации соответствия или не соответствия DataSet-ов, которые мы ему дали и таблиц, которые он нашел в БД.

- validate - проверяет схему не внося изменений
- update - обновляет схему если находит различия
- create - пересоздает схему
- create-drop - уничтожает схему при закрытии SessionFactory

### Session Factory
Фабрика, которая создает сессии. 
Сессия - это юнит, который позволяет нам делать запросы к БД.
Т.к. создание фабрики - это тяжелый процесс, то мы должны создавать одну фабрику на поток нашего приложения. 

- Одна фабрика на поток
- Одна сессия на запрос

#### Инициализация SessionFactory 
```java
StandartServiceRegistryBuilder builder = new StandartServiceRegistryBuilder();
builder.applySettings(configuration.getProperties());
ServiceRegistry serviceRegistry = builder.buildServiceRegistry();

SessionFacory sessionFactory = configuration.buildSessionFactory(sevriceRegistry);

Session session = sessionFactory.openSession();
Transaction transaction = session.beginTrancaction();

System.out.append(transaction.getKicalStatus().toString());

// ...
// код запросов к БД
// ...

session.close();
sessionFactory.close();
```

Для того, что бы передать аннотированный класс (клачссы) в Hibernate, необходимо перед созданием фабрики в конфигурацию передать все классы всех DataSet-ов которые мы хотим использовать:
```java
configuration.addAnnotatedClass(UserDataSet.class);
``` 
После этого уже создаем фабрику и можно обращаться к БД.

### Session
На каждый запрос к БД мы создаем по сессии.
- Основной интерфейс между приложением и библиотекой
- Время жизни сессии соответствует времени жизни транзакции 
- Задача сессии - работа с объектами проаннотированными как @Entity

Пример:
```java
public void save(UserDataSet dataSet) {
	Session session = sessionFactory.openSession();
	Transaction trx = session.beginTransaction();
	session.save(dataSet);
	trx.commit();
	session.close();
}

public UserDataSet read(long id) {
	Session session = sessionFactory.openSession();
	return (UserDataSet) session.load(UserDataSet.class, id);
}
```

#### Hibernate Query Language
HQL - язык запросов с помощью которого мы формируем задачу для hibernat-а. Если SQL - это язык, с помощью которого мы формируем запросы строкой, то в HQL мы запросы формируем объектами (формируем зарос вызовами методов разных объектов). 

Tutorial по HQL - [hibernate query language](http://www.tutorialspoint.com/hibernate/hibernate_query_language.htm)

При запросе к БД на чистом SQL, hibernate не использует:
- диалекты
- кеширование
- так же могут произойти "странные" эффекты

#### Hibernate Criteria API
Tutorial по Hibernate Criteria API - [hibernate criteria API](http://www.tutorialspoint.com/hibernate/hibernate_criteria_queries.htm)

Примеры запросов:

*Поиск по ключу*
```java
public UserDataSet readByName(String name) {
	Session session = sessionFactory.openSession();
	Criteria criteria = session.createCriteria(UserDataSet.class);
	return (UserDataSet) criteria
		.add(Restrictions.eq("name", name)) // здесь "name" - не имя колонки в БД, а название поля, в котором лежит name внутри UserDataSet-а.
		.uniqueResult();
}
```

*Получение всех записей*
```java
public List<UserDataSet> readAll() {
	Session session = sessionFactory.openSession();
	Criteria criteria = session.createCriteria(UsrDataSet.class);
	return (List<UserDataSet>) criteria.list();
}
```