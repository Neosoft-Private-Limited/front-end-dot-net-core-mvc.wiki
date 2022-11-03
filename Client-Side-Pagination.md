## Client-Side Pagination

***We have implemented Client Side Pagination on Grid using DataTable***

_We need to follow the steps of Grid DataTable and add this code_

```bash
 var table = $('#table_id').DataTable({
            "lengthMenu": [ [2, 5, 10, -1], [ 2, 5, 10, "All"] ],
            "pageLength": 5
        });
```

*We have an Index(Grid) page which basically requests for the `GetAllCatgories` endpoint from our backend boilerplate project*
![Category Grid](https://user-images.githubusercontent.com/92164758/198330585-c8f892b3-63f4-4cb8-9763-bc6dfb38cf1d.png)
