## Setting up Grid

_We have used Data Table for creating a Grid._

DataTables is a powerful Javascript library for adding interaction features to HTML tables, and while simplicity is a core design principle for the project as a whole, it can appear quite daunting to get started. However, taking those first steps and getting DataTables running on your web-site is actually quite straightforward forward as you need only include two additional files on your page:

**Steps to add DataTable**

**Step 1:** Add the class Library DataTable.
image

**Step 2:** Initialising DataTables

All that is now required is to add a few lines of Javascript:
```bash
$(document).ready( function () {
    $('#table_id').DataTable();
} );
```