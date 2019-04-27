# Step One!
Read [this](https://github.com/wherkamp/tuxjsql/wiki/Creating-your-first-TuxJSQL-SQLBuilder)
After that you can create a TOConnection with the following code
```java
TOConnection connection = new TOConnection(sqlBuilder);
```
# Actually using TuxORM
Every TuxORM class must have a @DBTable. And each field you want in the table must have a @TableColumn
Lists are supported. And you can reference other objects. Just make sure they have a primary key. 
```java
@DBTable
public class OverallClass {
    @TableColumn(primary = true, autoIncrement = true)
    private int id;
    @TableColumn
    private String name;
}
```