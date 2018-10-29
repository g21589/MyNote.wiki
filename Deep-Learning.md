# Models
Mean teachers are better role models  
https://github.com/CuriousAI/mean-teacher  
https://stackoverflow.com/questions/43368241/student-teacher-model-in-keras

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
### XLA
https://autodiff-workshop.github.io/slides/JeffDean.pdf  
https://developers.googleblog.com/2017/03/xla-tensorflow-compiled.html  

### Nightly Build
http://ci.tensorflow.org/  
https://ci.tensorflow.org/view/Nightly/job/nightly-matrix-linux-gpu/TF_BUILD_IS_OPT=OPT,TF_BUILD_IS_PIP=PIP,TF_BUILD_PYTHON_VERSION=PYTHON2,label=gpu-linux/

### tfexample_decoder
https://github.com/warmspringwinds/tensorflow_notes  
http://warmspringwinds.github.io/tensorflow/tf-slim/2016/12/21/tfrecords-guide/  
https://github.com/tensorflow/tensorflow/blob/master/tensorflow/contrib/slim/python/slim/data/tfexample_decoder.py

### Slim walkthrough multi-gpus
https://github.com/woodthom2/models/blob/766b1c10a1d9f98194396bc8a0b990587d5e1e0c/slim/slim_walkthrough_multi_gpu.ipynb


https://www.f2pool.com/eth/0x67ac912d4862d9dfad6a088509f0cb1f116939ac