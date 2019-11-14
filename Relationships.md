# What's Relationships?

When creating a database, common sense dictates that we use separate tables for different types of entities. 
Some examples are customers, orders, items, messages, etc... But we also need to have relationships between these tables. For instance, customers make orders, and orders contain items. These relationships need to be represented in the database. Also, when fetching data with SQL, we need to use certain types of JOIN queries to get what we need. SqfEntity ORM shows its ability here, allowing you to easily access the related parent or child entities of any entity, without JOIN with INNER, OUTER, LEFT, or RIGHT, etc..

# How to add relationship columns?