1. The select statement converts Book entries into Data Transfer Objects
2. The Reference() method (when a book is queried through Http Post) Reference loads the Author name through the DTO foreign key.

3. The Include() method adds the author name when an Http Get command is executed in the query string. This method links the two data types, Author and Authorname.  