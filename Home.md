# MyNote
## Linux Note
### Find string in all files
```sh
grep -r 'string' /path
```

### Find and replace a string in all files
```sh
find /path -type f -exec sed -i 's/oldstr/newstr/g' {} \;
```

## TensorFlow Note
https://autodiff-workshop.github.io/slides/JeffDean.pdf