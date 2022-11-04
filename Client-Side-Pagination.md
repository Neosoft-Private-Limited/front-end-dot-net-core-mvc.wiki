### Client-Side Pagination

- As you know, there are no inbuilt Grids in ASP.NET Core. You need to either create your own or use third-party Grids available from the NuGet package. The best option is to use the client-side grid. In this article, so we have used the jQuery DataTables Grid.
For that you can downloaded DataTables Scripts and add it to the project. 
-In this section you can see **client-side pagination** functionality with Datatable.

_We need to follow the steps of Grid DataTable and add this code_

```bash
 var table = $('#table_id').DataTable({
            "lengthMenu": [ [2, 5, 10, -1], [ 2, 5, 10, "All"] ],
            "pageLength": 5
        });
```

*We have an Index(Grid) page which basically requests for the `GetAllCatgories` endpoint from our backend boilerplate project*
![CategoryGrid](https://user-images.githubusercontent.com/88362571/199918544-8be24ff2-3a34-4ecd-90b5-30bb9bdf8871.PNG)


### Export File
- In this section you can see **Exporting** functionality with Datatable. You need to add pluggins in script. The Buttons extension for DataTables provides pluggins that provide overlapping functionality for data export. You can export data in CSV, PDF, Excel, etc. format as well as Copy the table data into clipboard. Please keep in mind these functionality will work only HTML5 supported browsers.
- Here, We have passed copy, excel, csv, pdf and print options into 'button' JavaScript array. 

```bash
 var table = $('#table_id').DataTable({
             dom: 'Bfrtip',
             "buttons": [
                    {
                        extend: 'copy',
                        className: 'btn btn-light rounded-0 border m-1',
                        text: '<i class="fa fa-clipboard"></i> Copy'
                    },
                    {
                        extend: 'excel',
                        className: 'btn btn-light rounded-0 border m-1',
                        text: '<i class="fa fa-file-excel-o"></i> Excel'
                    },
                    {
                        extend: 'pdf',
                        className: 'btn btn-light rounded-0 border m-1',
                        text: '<i class="fa fa-file-pdf-o"></i> Pdf'
                    },
                    {
                        extend: 'csv',
                        className: 'btn btn-light rounded-0 border m-1',
                        text: '<i class="fa fa-file"></i> CSV'
                    },
                    {
                        extend: 'print',
                        className: 'btn btn-light rounded-0 border m-1',
                        text: '<i class="fa fa-print"></i> Print'
                    }
                ]
        });

```

-copy, excel, csv, pdf and print options with datatable :

![ExportFile](https://user-images.githubusercontent.com/88362571/199918787-587a719d-a4a3-4fe1-94b7-c306c635f1e4.png)
