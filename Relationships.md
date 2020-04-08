
![image](https://user-images.githubusercontent.com/18614561/76765799-0a1c1280-67a8-11ea-8bf3-1590683de87c.jpeg)


# What's Relationships?

When creating a database, common sense dictates that we use separate tables for different types of entities. 
Some examples are customers, orders, items, messages, etc... But we also need to have relationships between these tables. For instance, customers make orders, and orders contain items. These relationships need to be represented in the database. Also, when fetching data with SQL, we need to use certain types of JOIN queries to get what we need. SqfEntity ORM shows its ability here, allowing you to easily access the related parent or child entities of any entity, without JOIN with INNER, OUTER, LEFT, or RIGHT, etc..

# How to add relationship columns?

Define these tables to add relationship fields in the next steps
```
// Define the 'tableCategory' constant as SqfEntityTable for the category table
const tableCategory = SqfEntityTable(
  tableName: 'category',
  primaryKeyName: 'categoryId',
  primaryKeyType: PrimaryKeyType.integer_auto_incremental,
  fields: [
    SqfEntityField('name', DbType.text, formIsRequired: true),
    SqfEntityField('isActive', DbType.bool, defaultValue: true)
   ]);

// Define the 'tableProduct' constant as SqfEntityTable for the product table
const tableProduct = SqfEntityTable(
    tableName: 'product',
    primaryKeyName: 'productId',
    primaryKeyType: PrimaryKeyType.integer_auto_incremental,
    useSoftDeleting: true,
    fields: [
      SqfEntityField('name',DbType.text),
      SqfEntityField('description', DbType.text),
      SqfEntityField('price', DbType.real, defaultValue: 0),
      SqfEntityField('isActive', DbType.bool, defaultValue: true),
    ],
    );

const tableProductProperties = SqfEntityTable(
    tableName: 'product_properties',
    // now you do not need to set primaryKeyName If you set RelationshipField as primarykeyfield
    // declare fields
    fields: [
      SqfEntityField('title', DbType.text),
    ]);
```


You can add a relationship column in your table model with the following 3 type

## 1- How to define a one-to-one relationship?

add a SqfEntityFieldRelationship column in tableProductProperties model with RelationType.ONE_TO_ONE and its parentTable must be tableProduct like below: 

SqfEntityFieldRelationship(parentTable: **tableProduct**, deleteRule: DeleteRule.CASCADE, isPrimaryKeyField: true, relationType: **RelationType.ONE_TO_ONE**)

finally your tableProductProperties must be like below:

```
const tableProductProperties = SqfEntityTable(
    tableName: 'product_properties',
    fields: [
      SqfEntityField('title', DbType.text),
      SqfEntityFieldRelationship(parentTable: tableProduct, deleteRule: DeleteRule.CASCADE, 
                                 isPrimaryKeyField: true, relationType: RelationType.ONE_TO_ONE),
    ]);
```

## 2- How to define a one-to-many relationship?

// Define the 'tableProduct' constant as SqfEntityTable for the product table
const tableProduct = SqfEntityTable(
    tableName: 'product',
    primaryKeyName: 'productId',
    primaryKeyType: PrimaryKeyType.integer_auto_incremental,
    useSoftDeleting: true,
    fields: [
      SqfEntityField('name',DbType.text),
      SqfEntityField('description', DbType.text),
      SqfEntityField('price', DbType.real, defaultValue: 0),
      SqfEntityField('isActive', DbType.bool, defaultValue: true),

      /// Relationship column for CategoryId of Product
      SqfEntityFieldRelationship(
          parentTable: tableCategory,
          fieldName: 'categoryId',
          deleteRule: DeleteRule.CASCADE,
          defaultValue: 0,
          //isPrimaryKeyField: true,
          formDropDownTextField:
              'name' // displayText of dropdownList for category. 'name' => a text field from the category table
          ),
    ],
    );



## 3- How to define a many-to-many relationship?


 In Chinook.db there are two tables named Playlist and Track which are related with many to many relations as you can see the figure above.

   And there is a table called PlaylistTrack which is saved ids of those related records here.
   Now, you can define **SqfEntityFieldRelationship** column in one of these tables, like this:

   Define this SqfEntityFieldRelationship column in Track table model with the relationType is MANY_TO_MANY 

   ```
   SqfEntityFieldRelationship(
         parentTable: tablePlaylist,
         deleteRule: DeleteRule.NO_ACTION,
         relationType: RelationType.MANY_TO_MANY,
         manyToManyTableName: 'PlaylistTrack'),
```

 
Note:   
 **manyToManyTableName** parameter is optional. It's the name of the table in which interrelated records will be saved.  SqfEntity will name it if you don't set this parameter

After generate the models you can list related records like this:

(lazy-load) to list Tracks from a Playlist: 

   
 ```
final playlist = await Playlist().getById(1);
 final tracks = await playlist.getTracks().toList();
```

(lazy-load) to list Playlists from a Track:   

```
      final track = await Track().getById(1);
      final playlists = await track.getPlaylists().toList();
```

(pre-load) to list Tracks from a Playlist: 

```
final playlist = await Playlist().getById(1, preload:true);
final tracks = playlist.plTracks;
```

(pre-load) to list Playlists from a Track:   

```
      final track = await Track().getById(1, preload:true);
      final playlists = track.plPlaylists;
```