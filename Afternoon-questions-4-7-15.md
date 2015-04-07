1. To display SQL query in the debug console, run the program.  When the program loads in the broswer, call the API by adding /API/Books to the URL.  The XML or JSON data appears on the screen and also in the debug console.  

2. public virtual Author Author {get; set;}.  Lazy loading allows for related entries to be loaded simultaneously.
3. The Id (author) and AuthorId columns link the two databases.
4. EF maps key references by cross referencing columns between models.  Model object properties are the properties defined under Book and Author models.  AuthorID property of Book links the Author and Book models and databases.
5. Circular references cause format exceptions when XML or JSON tries to serialize the models.  The program gets confused as to which value is which (Id or authorId).