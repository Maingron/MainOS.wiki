# Get a filename

## Code
```js
getFilename(path);
```

### Variables
- `path` = Path of the desired file [String]

### Example
```js
getFilename("C:/Documents and Settings/pi.txt")
```

## Explanation
getFilename() returns the filename of a file. This means that it removes the full path. "C:/Documents and Settings/pi.txt" would become "pi.txt".
If it's a folder, it will return the name of the folder, instead.