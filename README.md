# AssetEditor plugin template

A working sample plugin for [AssetEditor](https://github.com/donkeyProgramming/TheAssetEditor), to copy when starting
your own. It adds a text editor for `.hello` files, a 3D editor, a menu, a setting and a startup task.

## Set up

You need Windows, [Git](https://git-scm.com) and the [.NET 10 SDK](https://dotnet.microsoft.com/download).

AssetEditor's source comes along as a submodule, because plugins are built against it. Some of its files have long
names, so let Git use long paths first:

```
git config --global core.longpaths true
git clone --recurse-submodules --shallow-submodules <your repo's address>
```

If you already cloned without the submodule, run `git submodule update --init --depth 1`.

## Try it

Run `run.cmd`. It builds AssetEditor and the plugin, then starts AssetEditor with the plugin loaded. The first build
takes a few minutes. The two editors are under **Tools**, and **Settings > Plugins** lists the plugin.

Close AssetEditor before you build again, because it keeps the plugin's DLL open.

To run the tests: `dotnet test HelloEditor.sln`

## Make it yours

1. Rename the `HelloEditor` and `Test.HelloEditor` folders and projects, the solution, and the namespaces. The DLL is
   named after the project, and two plugins with the same DLL name can't load together, so pick a distinctive name.
2. Set the id, name, description, author and version in the `.csproj`. The id must match the one in `HelloPlugin.cs`,
   and no other plugin may use it. Don't change it once people have your plugin.
3. Change the editor ids in `HelloPlugin.cs`, and the matching keys in the `Language_*.json` files.
4. Remove the parts you don't need.
5. Put your name in `LICENSE`.

What each part does, and what else a plugin can add, is in AssetEditor's
[plugin developer guide](https://github.com/donkeyProgramming/TheAssetEditor/blob/master/AiDocumentation/plugin-developer-guide.md).

## Give it to someone

Build it with `dotnet build HelloEditor.sln -c Release`, then zip the `DevPlugins\hello` folder. They unzip it into
`%USERPROFILE%\AssetEditor\Plugins\`, so that `plugin.json` is in `Plugins\hello\`, and restart AssetEditor.

## When a new AssetEditor comes out

AssetEditor's code changes between releases, so plugins usually need a rebuild for each one. Move the submodule to the
new release, then build and test:

```
cd TheAssetEditor
git fetch --depth 1 origin tag <release tag>
git checkout <release tag>
```
