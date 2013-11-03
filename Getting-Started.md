### Installation

The easiest way to get a project up and running using HaxeUI is to first install the library via haxelib using the following command:

```
haxelib install haxeui
```

This will install the latest version of HaxeUI into you local haxelib repository. If you have already installed a previous version of HaxeUI simply use the following haxelib command to update to the latest version:

```
haxelib update haxeui
```

### Include in OpenFL project

HaxeUI relies on OpenFL for drawing, therefore is is essential to first haven an OpenFL project. Inside the OpenFL projects "application.xml" add the following:

```xml
<haxelib name="haxeui" />
```

And thats it! You now have a skeleton OpenFL project ready to use HaxeUI.

**What Next:**
* [A Hello World Example](https://github.com/ianharrigan/haxeui/wiki/A-%22Hello-World%22-Example)

**See Also:**
* [Using haxelib](http://haxe.org/doc/haxelib/using_haxelib)
* [OpenFL](http://www.openfl.org/)