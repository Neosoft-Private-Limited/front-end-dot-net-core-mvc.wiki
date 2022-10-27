### Description

We have used **jQuery DataTables Grid** for table visual presentation. DataTables is a powerful Javascript library for adding interaction features to HTML tables. In its basic implementation it allows the user to _view, filter and order_ the data with ease.

### Dependencies
DataTables has only one library dependency: [jQuery](https://jquery.com/). Being a jQuery plug-in, DataTables makes use of many of the excellent features that jQuery provides, and hooks into the jQuery plug-in system.
So, we need to add DataTables jQuery library in our application to use DataTables.

We have implemented **server-side pagination, searching, and sorting** in DataTable.

### What is Server-side processing?

* There are many ways to get your data into DataTables, and if you are working with seriously large databases, you might want to consider using the server-side options that DataTables provides. 
* With server-side processing enabled, all paging, searching, ordering actions that DataTables performs are handed off to a server where an SQL engine (or similar) can perform these actions on the large data set. As such, each draw of the table will result in a new Ajax request being made to get the required data.

**The Pagination would look like this;**

![Pagination1](https://user-images.githubusercontent.com/80381121/198289890-3b69f345-7948-4425-be24-97388e2a9dcd.png)

**We can also perform server-side sorting like this;**

![Pagination2](https://user-images.githubusercontent.com/80381121/198289883-ccbb2932-f6a5-46bc-a16e-7786a97158d8.png)

**Also, we have implemented searching.**

![Pagination3](https://user-images.githubusercontent.com/80381121/198289887-2e0f2596-e664-4bf4-9b0e-f639471de9fc.png)



