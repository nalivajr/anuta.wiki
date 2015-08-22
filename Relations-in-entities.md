## Overview
This page describes how to use relations in Anuta's ORM for entit objects

### Annotations
For relation mapping, Anuta provides next annotations
* `@RelatedEntity` - can be used for One-To-One or Many-To-One realtionship. You need also specifiy the entity, which holds foreign key column
* `@OneToMany` - can be used for One-To-Many relationship. It's assumed, that related entity holds relation column (foreign key column)
* `@ManyToMany` - can be used for Many-To-Many relationship. You may also provide the name of relation table. Relation table will be generated automatically.

For each of this annotation you may specify the lazy-loading strategy. By default, all related entities are not loaded, when you load entity. To disable lasy load just set lazyFetch = false in mapping. Also you may define, which fields are used in relations, specifying the `relationColumnName` in this entity and `relationReferencedColumnName` which is the name of foreign key column in related entity. By default, if you do not define relation columns, then columns, marked as `@Id` will be used

### Foreign collections
For One-To-Many and Many-To-Many relationships you may use
* Arrays of entities (like `Child[]`)
* Lists of entities (like `List<Child>`)
* Sets of entities (like `Set<Child>`)
* Collections (like `Collection<Child>`)

But you need to specify the type of elements in collection. If you will use just List childs, then error occurs.

### Cascade operations
Anuta supports cascade save and update of entities without limitation of neting levels (untill memory is available). So, you may have `Group` entity, which has many `User`s and users are related with `Game` in Many-To-Many way. So, saving group you will automatically save (or update if user is already saved) users and games.
Anuta think's that entities, which rowId (_id) is null or equal to zero, are not saved. Otherwise they are considered as already saved in database.
Be aware, that using this feature you are responsible for correct object mapping. E.g. user has list of games (`favouriteGames`), but if the game from this list has no user in `fansList`, than relation between this to entities may be removed, as Anuta thinks, that user was removed from `fansList`.

### Cascade deletion
Cascade deletion is not supported by Anuta. To avoid accidental data deletion, Anuta removes only target entity and removes all its relations with other entities.

### Lazy loading and initialization
To increase performance and avoid useless data loading, Anuta supports lazy-loading feature. But if you want to initialize all 'lazy' fields, you may use `AnutaEntitManager.initialize` method. This method will initialize all related entities recursively (and related entities of related entities and so on). Also you may specifiy the level of initialization. E.g. you may initialize related collection of users in group, but do not initialize games for each user.

### Notes
1. Anuta automaticaly created relation tables and relation columns during database initialization. We are going to improve this feature to make it more flexible and configurable
2. It not required to describe forieng key columns in entities. You may have `@OneToMany` collection of user in `Group`, but it is not required to have `@RelatedEntity Group` or `@Column("group_id")` in `User` entity. One annotation is enough.
3. In future release we are going to extend `EntityCursor` possibilities to be used as `Lazy-link` to relared entities and collections of entities. This will help to reduce memory usage and load any related entity on demand