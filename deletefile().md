# Delete a file

## Code
```js
deletefile(path);
```

### Variables
- `path` = Path of the desired file to delete [String]

### Example
```js
deletefile("C:/Documents and Settings/pi.txt");
deletefile("C:/Documents and Settings/");
```

## Explanation
deletefile() allows you to delete a file or directory within IOfs.  
Note: Files inside a directory won't be deleted, only the directory itself. Imagine the directory being a portal. You just have to recreate the portal to see your files again. You'd have to delete the files individually.