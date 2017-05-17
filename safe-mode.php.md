Safe mode disables the following things:

- Adding threads through the designed entry form (form is replaced by a table stating SAFE MODE)
- Any of the actions in the ACTIONS block.
- The mouseover for the description to Mark or Update threads.
- The global "Update all" and "Update marked" buttons at the bottom of the page.
- The ability to use GET to do any of the previously mentioned.

It does NOT disable these things:
- The ability to block the generated subdirectories when you add a new board (do this manually using a htaccess file or with nginx config).
- Adding threads through direct MySQL or PHPmyAdmin.
- The cron jobs. Most notably, threads can still be added using `cron_monitor.php`. This makes it great as a read-only archiver for generals.