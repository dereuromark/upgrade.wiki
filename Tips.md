## Upgrading from 2.x to 3.x

Use all commands in the documented order

## Upgrading 3.x to 3.y

Mainly run "skeleton" task using `-o` (overwrite) if you have version control, as this will
outline any updates you want to put into your application.
Don't forget to sync files like `app.php` which are not necessarily under version control.

Apply https://github.com/rectorphp/rector/tree/master/config/set/cakephp

## Upgrading to 4.x

Apply first everything up to latest 3.x upgrade. Then jump over to 4.x.

- Use https://github.com/rectorphp/rector/tree/master/config/set/cakephp as soon as they exist
- Rector phpunit8 etc can already also be quite helpful
- See how [manual commands](https://github.com/dereuromark/upgrade/wiki/4.x-upgrade-snippets) via sed tool etc can also be quite powerful for upgrading
- ... add yours!

### You want to help?
You can check [awesome list](https://github.com/FriendsOfCake/awesome-cakephp/wiki/4.x-upgraded-ones) and which ones can still be upgraded.

