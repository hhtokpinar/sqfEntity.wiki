Define the sqfentity package to dependencies in pubscpec.yaml first.

    dependencies:
      sqfentity: any


# Create a new Table Model

First, create your dbmodel.dart file to define your model and import sqfentity.dart 

    import 'package:sqfentity/sqfentity.dart';

**STEP 1:** define your tables as shown in the example Classes below.
 For example, we have created 2 tables for Category and Product that extended from "SqfEntityTable" as follows:


*Table 1: Category*

    class TableCategory extends SqfEntityTable {
    TableCategory() {
    // declare properties of EntityTable
    tableName = "category";
    modelName = null; // If the modelName (class name) is null then EntityBase uses TableName instead of modelName
    primaryKeyName = "id";
    primaryKeyType = PrimaryKeyType.integer_auto_incremental;
    useSoftDeleting = true;

    // declare fields
    fields = [
      SqfEntityField("name", DbType.text),
      SqfEntityField("isActive", DbType.bool, defaultValue: "true")
    ];

    super.init();
    }
    static SqfEntityTable _instance;
      static SqfEntityTable get getInstance {
        if (_instance == null) {
          _instance = TableCategory();
        }
        return _instance;
      }
    }

If **useSoftDeleting** is true then, The builder engine creates a field named "isDeleted" on the table.
When item was deleted then this field value is changed to "1"  (does not hard delete)
in this case it is possible to recover a deleted item using the recover() method.
If the **modelName** (class name) is null then EntityBase uses TableName instead of modelName

*Table 2: Product*

    class TableProduct extends SqfEntityTable {
    TableProduct() {
    // declare properties of EntityTable
    tableName = "product";
    primaryKeyName = "id";
    primaryKeyType = PrimaryKeyType.integer_auto_incremental;
    useSoftDeleting = true;
    // when useSoftDeleting is true, creates a field named "isDeleted" on the table, 
    // and set to "1" this field when item deleted (does not hard delete)

    // declare fields
    fields = [
      SqfEntityField("name", DbType.text),
      SqfEntityField("description", DbType.text),
      SqfEntityField("price", DbType.real, defaultValue: "0"),
      SqfEntityField("isActive", DbType.bool, defaultValue: "true"),
      SqfEntityFieldRelationship(TableCategory.getInstance, DeleteRule.CASCADE,
          defaultValue: "0"), // Relationship column for CategoryId of Product
      SqfEntityField("rownum", DbType.integer, defaultValue: "0", sequencedBy: SequenceIdentity() /* Example of linking a column to a sequence */),
    ];
    super.init();
    }
    static SqfEntityTable _instance;
    static SqfEntityTable get getInstance {
    if (_instance == null) {
      _instance = TableProduct();
    }
    return _instance;
    }}

If this table (Product) is the child of a parent table (Category), you must declare the SqfEntityFieldRelationship column into fields for Object Relational Mapping.
You can choose one of the following for DeleteRule: **CASCADE, NO ACTION, SET NULL, SET DEFAULT VALUE**
For more information about the rules [Click here](https://www.mssqltips.com/sqlservertip/2365/sql-server-foreign-key-update-and-delete-rules/)
