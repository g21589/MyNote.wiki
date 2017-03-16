# MyNote
## Linux Note
### Find string in all files
```sh
grep -r 'string' /path
```
### Compare two dirs (test1, test2)
```sh
diff -rN test1 test2
```

### Find and replace a string in all files
```sh
find /path -type f -exec sed -i 's/oldstr/newstr/g' {} \;
```

### Find the Linux version
```sh
cat /proc/version
uname -a
lsb_release -a
cat /etc/redhat-release
cat /etc/issue
```

## TensorFlow Note
https://autodiff-workshop.github.io/slides/JeffDean.pdf  
https://developers.googleblog.com/2017/03/xla-tensorflow-compiled.html  
http://ci.tensorflow.org/