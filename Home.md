Welcome to the upgrade wiki!

Tips for 2.x, 3.x, 4.x see [Tips](Tips).

## Important notes

### Be explicit about namespace

Use `--namespace=App` if you want to exclude all plugins inside an app for upgrading only the main app.

Then use `bin/cake upgrade ... /path/to/app/plugins/PluginName --namespace=PluginName` to upgrade each of the app's plugins one by one.
