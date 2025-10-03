Welcome to the TxText wiki!

This project can be loaded in Pharo with:

```smalltalk
Metacello new
	baseline: 'TxText';
	repository: 'github://tinchodias/TxText:master/src';
	load
```

For an unknown reason, keymapping doesn't work until I evaluate this sentence: `KMPragmaKeymapBuilder uniqueInstance reset`.