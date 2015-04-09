1. self.getBookDetail "{ajaxhelper (booksUri + item.Id, 'GET').done(function (data) {self.detail(data);});

2. The code knows whether or not to load the details by whether or not the user clicked on the details button.

3. the application loads the details when the details button is clicked.  It uses the command on the index cshtml page data-bind="click: $parent.getbookDetail)"