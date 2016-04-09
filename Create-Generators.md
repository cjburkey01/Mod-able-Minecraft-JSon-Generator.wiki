Creating generators is arguably easier that installing them.

Open the Generator Creator program.  By default, the Basic Item generator fields are filled in, you can clear them.

The first field is the name, for example, if you wanted to create a block, you could name it `Basic Block Model`.

The second field are the required values.  For a block model, you need the `modid` and the `unlocalized name`, so you'd add: `Mod ID,Block Name`.  **Notice the comma separating the values you need**.

The third field is the JSon that will generate.  For the block model, the JSon looks like this:
```
{
	"parent": "block/cube_all",
	"textures": {
		"all": "basic:blocks/basic_block"
	}
}
```

If you want to substitute some values from the fields in, just surround their names with percent signs, like this:
```
{
	"parent": "block/cube_all",
	"textures": {
		"all": "%%Mod ID%%:blocks/%%Block Name%%"
	}
}
```

Make sure they're all typed in the exact same as their names are defined in the second field.

Finally, the fourth field is where you define the output default file name.  This is the second most simple part of creating generators.

For example, for our block, just set the output name to the block's unlocalized name:
`%%Block Name%%.json`

This is what mine looks like at this stage:
![My Program View.](http://i.imgur.com/lkz6mst.png)

Click `Create Generator`, then you're done!  Upload it to DropBox or MediaFire and give the download away on the forum post or somewhere else!

Make sure to tell them how to install the generators or send a link to the Wiki!

This is what the main program looks like after installing our generator:
![My Program View.](http://i.imgur.com/NO4mECb.png)