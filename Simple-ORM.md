### Overview
This page discribes Simple ORM tool, which is implemented in Alice. This tool is designed to simplify the process of implementing services for database access and convertion from cursor to Java objects.

### Key features
* Two modes of storing data: relational(as in traditional applications) and JSON-based (object is converted to JSON string)
* Automatic table creation
* API is similiar to Hibernate
* Automatic convertion from Cursor to Java object
* The ability to inherit columns from parent objects
* Provides query builders to create complex clause selections
* Complex object inside entity could be stored in DB without necessity to add any relations or tables
* Easy to use, good performance

### Annotations
To work with database Alice provides `Alice.databaseTools` utility and set of annotations:
* `Entity` - indicates that given class can be used as database entity
* `Column` - applies to property to discribe column in database. You can also specify the datatype of column in database if you want. By default, Alice will automatically choose most appropriate variant.
* `Id` - indicates that this property should be used as identifier of entity

### EntityManager
EntityManager is the interface, that declares methods to access database. They are CRUD operations and their extensions to work with multiple objects. Alice provides entity managers for Relational-like database and JSON (NoSQL) -like database. To create an instance of EntityManager, you need to extend appropriate abstract variant of entity manager (Relational or NoSQL) and implement only one method, which returns list of entity classes, which this manager responsible for.

### Provider
As in each Android application with DB access, you need to implement `ContentProvider`. To create a provider using Alice ORM tool, you need to extend appropriate (Relational or NoSQL) provider and implement two methods:
* `getEntityClasses()` - returns the collection of entities, which can be stored in database
* `createDatabaseHelper()` - creates AliceDatabaseHelper (anextension of SQLiteOpenHelper). AliceDatabaseHelper implements the logic for table creation. Please notice, that there are two variants of database helpers: Relational and NoSQL.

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
    public class SampleProvider extends AliceRelationalProvider {
        @Override
        protected AliceRelationalDatabaseHelper createDatabaseHelper() {
            return new AliceRelationalDatabaseHelper(getContext(), "AliceSampleDB.db", null, Contract.DATABASE_VERSION) {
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
    public class SampleEntityManager extends AliceRelationalEntityManager {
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

You also can user AliceQueryBuilder to access database.

    AliceQueryBuilder<SubSubItem> builder = entityManager.getQueryBuilder(SubSubItem.class);
    Restriction restriction = builder.notEqual(BaseColumns._ID, "51");
    Restriction restriction3 = builder.notIn(BaseColumns._ID, new String[]{"52", "53"});
    AliceQuery<SubSubItem> query = builder
                        .and(restriction)
                        .and(restriction3).build();

    long start = System.currentTimeMillis();
    List<SubSubItem> itemsList = entityManager.findByQuery(query);

### Important notes.
1. EntityManager works using Java reflection, so it's not recommended to use it from Main thread. In future releases we are going to implement API for async calls.
2. Entity object MUST have one Id and one column, which name is `BaseColumns._ID` and field type is `Long`
3. EntityManager can not work with 1-to-1, 1-to-N, N-to-1 and N-to-M relations yet, but it will be implemented soon.
4. In future releases we also going to extend the entity manager, which will be able to read entities as stream (some kind of stream API in Java 8 or Cursor in Andorid)