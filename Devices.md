For listing all devices in the database, a table is used. We used the table component from the `NextUI` library. The component has a lot of small functions to handle the filtering, searching, etc. The table component structure is as follows:

```javascript
// Devices/index.js

<Table>
   <TableHeader>
      <TableColumn>Column name...</TableColumn>
   </TableHeader>
   <TableBody>
      <TableRow>
         <TableCell>Column value...</TableCell>
      </TableRow>
   </TableBody>
</Table>
```

Above is a very simplified version of the table. The actually table contains a lot more columns, cells, and properties. Also a lot of `on` functions: `onChange`, `onSortChange`, etc.

Let's take a quick look at the rows per page functions in the table.

```javascript
// Devices/index.js

const onRowsPerPageChange = useCallback((e) => {
   setRowsPerPage(Number(e.target.value));
   setPage(1);
}, []);
```

The `onRowsPerPageChange` function is called when the user changes the rows per page (in dropdown). As you can see, two states are updated. These updates are then triggering a `useMemo` which contains the right sliced device data: 

```javascript
// Devices/index.js

const items = useMemo(() => {
   const start = (page - 1) * rowsPerPage;
   const end = start + rowsPerPage;

   return filteredItems.slice(start, end);
}, [page, rowsPerPage, filteredItems]);
```

And the `items` memo on his turn, is triggering the `sortedItems` memo:

```javascript
// Devices/index.js

const sortedItems = useMemo(() => {
   return [...items].sort((a, b) => {
      let first, second;
      if (sortDescriptor.column === 'specs') {
            first = a.specs.map(spec => spec.specName + ' ' + spec.value).join(', ');
            second = b.specs.map(spec => spec.specName + ' ' + spec.value).join(', ');
      } else {
            first = a[sortDescriptor.column];
            second = b[sortDescriptor.column];
      }
      const cmp = first < second ? -1 : first > second ? 1 : 0;

      return sortDescriptor.direction === 'descending' ? -cmp : cmp;
   });
}, [sortDescriptor, items]);
```

As you can see, with the right amount of pages and rows per table, the right numbers will be calculated and the right data will be sliced and sorted.