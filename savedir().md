# Create a directory

## Code
```js
savedir(path);
```

### Variables
- `path` = Path of the desired folder destination [String]

### Example
```js
savedir("C:/hackerman/");
```

## Explanation
savedir() creates a new directory. It will do nothing if the folder already exists. Use a "/" at the end where possible ("C:/hackerman`/`" instead of "C:/hackerman")