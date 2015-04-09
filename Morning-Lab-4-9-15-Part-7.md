1. The attribute to perform a one way data bind is the "data-bind" attribute.

2.  <ul class="list-unstyled" data-bind="foreach: books">
          <li>
            <strong><span data-bind="text: AuthorName"></span></strong>: <span data-bind="text: Title"></span>
            <small><a href="#">Details</a></small>
          </li>
        </ul>  This code creates the list of the elements.  The ul attribute creates the unordered list, and the li attribute orders the elements.

3. The URL that loads the data from the server is the var booksUri = /api/books.  The method called in the server code is function  ajaxhelper(uri, method, data).  



