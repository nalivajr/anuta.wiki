### Overview
This page discribes Simple ORM tool, which is implemented in Anuta. This tool is designed to simplify the process of implementing services for database access and convertion from cursor to Java objects.

### Key features
* Two modes of storing data: relational(as in traditional applications) and JSON-based (object is converted to JSON string)
* Automatic table creation
* API is similiar to Hibernate
* Automatic convertion from Cursor to Java object
* The ability to inherit columns from parent objects
* Provides query builders to create complex clause selections
* Complex object inside entity could be stored in DB without necessity to add any relations or tables
* Ability to work with One-To-One, Onet-To-Many, Many-To-Many relations, cascade save/update and lazy loading
* Easy to use, good performance

### Annotations
To work with database Anuta provides `Anuta.databaseTools` utility and set of annotations:
* `Entity` - indicates that given class can be used as database entity
* `Column` - applies to property to discribe column in database. You can also specify the datatype of column in database if you want. By default, Anuta will automatically choose most appropriate variant.
* `Id` - indicates that this property should be used as identifier of entity

### EntityManager
EntityManager is the interface, that declares methods to access database. They are CRUD operations and their extensions to work with multiple objects. Anuta provides entity managers for Relational-like database and JSON (NoSQL) -like database. To create an instance of EntityManager, you need to extend appropriate abstract variant of entity manager (Relational or NoSQL) and implement only one method, which returns list of entity classes, which this manager responsible for.

### Provider
As in each Android application with DB access, you need to implement `ContentProvider`. To create a provider using Anuta ORM tool, you need to extend appropriate (Relational or NoSQL) provider and implement two methods:
* `getEntityClasses()` - returns the collection of entities, which can be stored in database
* `createDatabaseHelper()` - creates AnutaDatabaseHelper (anextension of SQLiteOpenHelper). AnutaDatabaseHelper implements the logic for table creation. Please notice, that there are two variants of database helpers: Relational and NoSQL.

### How to use?
To use ORM tool you need

1. Implement your own model objects using `@Entity`, `@Column`, `@Id` annotations
2. Implement corresponding DatabaseHelper, Provider and EntityManager
3. Declare provider in application's manifest file

Here the example of ORM usage.

    // model object (entity)
    @Entity(name = Contract.SubSubItem.ENTITY_NAME,
        tableName = Contract.SubSubItem.TABLE_NAME,
        authority = Contract.AUTHORITY,
        inheritColumns = Entity.InheritancePolicy.HIERARCHY)
    public class SubSubItem extends SubItem implements Identifiable<String> {

        @Column("_id")
        private Long rowId;

        @Id
        @Column("subSubItemId")
        private String id;

        @Column
        private String subSubItemData;
        //other fields
        .....
    }

    //Provider
    public class SampleProvider extends AnutaRelationalProvider {
        @Override
        protected AnutaRelationalDatabaseHelper createDatabaseHelper() {
            return new AnutaRelationalDatabaseHelper(getContext(), "AnutaSampleDB.db", null, Contract.DATABASE_VERSION) {
                @Override
                public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
                    deleteEntitiesTables(db);
                    createTables(db);
                }
            };
        }
    
        @Override
        public <T> List<Class<T>> getEntityClasses() {
            List<Class<T>> classes = new ArrayList<Class<T>>();
            classes.add((Class<T>) SubSubItem.class);
            return classes;
        }
    }

    // Entity Manager
    public class SampleEntityManager extends AnutaRelationalEntityManager {
        public SampleEntityManager(Context context) {
            super(context);
        }
    
        @Override
        protected List<Class<?>> getEntityClasses() {
            List<Class<?>> list = new ArrayList<Class<?>>();
            list.add(SubSubItem.class);
            return list;
        }
    }

Now you are ready to use ORM tool via EntityManager.

    SubSubItem ssItem = new SubSubItem();
    EntityManager entityManager = new SampleEntityManager(DatabaseSampleActivity.this);
    entityManager.save(ssItem);

You also can user AnutaQueryBuilder to access database.

    AnutaQueryBuilder<SubSubItem> builder = entityManager.getQueryBuilder(SubSubItem.class);
    Restriction restriction = builder.ge(BaseColumns._ID, "51");
    Restriction restriction3 = builder.notIn(BaseColumns._ID, new String[]{"52", "53"});
    AnutaQuery<SubSubItem> query = builder
                        .and(restriction)
                        .and(restriction3)
                        .build();

    List<SubSubItem> itemsList = entityManager.findByQuery(query);

### Async database access
In version v0.2.0 was added an interface `AnutaAsyncEntityManager` which extends `AnutaEntityManager`. This interface declares methods for acync database access.

`EntityManagerAsyncWrapper` is a simple implementation of `AnutaAsyncEntityManager`. It supports both, synchronous and asynchronous database access. If you want to access database in acync mode, you need to provide an implementation on `ActionCallback` interaface, which will be used to deliver the result of query (or if exception occurred). You may pass `null`, if you don't want to receive result.

### Entity Cursor
One more feature in v.0.2.0 is cursor-like entity iterator. If Android application works with database, developers usually works with cursor, to work with data. Cursors allows to access data on demand. And it seems to be useful, to support this idea in ORM. Anuta's Simple ORM allows you to iterate entities. `AnutaEntityCursor` provides you set of methods, which are similar to methods in `Cursor` interface. You also can register contentObservers the way Android's `Cursor` allows you do that.

To get an instance of `AnutaEntityCursor` you may use `AnutaEntityManager#getEntityCursor(AnutaQuery)`

### Important notes.
1. Entity object MUST have one Id and one column, which name is `BaseColumns._ID` and field type is `Long`.
2. EntityManager works using Java reflection, so it's not recommended to use it from Main thread. We recomended to use `EntityManagerAsyncWrapper` which allows use both sync and async calls.
3. AnutaEntityCursor also uses reflection inside, to convert cursor to entity. So, it may be a problem to use it in main thread. But it seems to be not very heavy operation according to stress tests. We are planning to use caching strategy to improve this.
4. Since version v0.3.0 AnutaEntityManager can not work with 1-to-1, 1-to-N, N-to-1 and N-to-M relations.
5. It may help to increase performance, if entity classes will implement `Persistable` interface, which has get/set methods for property, corresponding _id column