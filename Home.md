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
https://ci.tensorflow.org/view/Nightly/job/nightly-matrix-linux-gpu/TF_BUILD_IS_OPT=OPT,TF_BUILD_IS_PIP=PIP,TF_BUILD_PYTHON_VERSION=PYTHON2,label=gpu-linux/

### tfexample_decoder
https://github.com/warmspringwinds/tensorflow_notes  
http://warmspringwinds.github.io/tensorflow/tf-slim/2016/12/21/tfrecords-guide/  
https://github.com/tensorflow/tensorflow/blob/master/tensorflow/contrib/slim/python/slim/data/tfexample_decoder.py