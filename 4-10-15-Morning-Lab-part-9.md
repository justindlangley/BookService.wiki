1. KO creates the new book object through the self.newBook command, and binds the elements by assigning Author title Genre etc with koObservable.

2. The object gets sent to the server with the self.AddBook command through ajaxhelper self.book.push(item)

3.  The http verb used in this process is POST
