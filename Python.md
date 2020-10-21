# Logging
https://docs.python.org/3/howto/logging-cookbook.html#logging-to-a-single-file-from-multiple-processes

# Pandas
https://medium.com/bigdatarepublic/advanced-pandas-optimize-speed-and-memory-a654b53be6c2

# Async I/O
* https://kknews.cc/zh-tw/code/4vvverq.html
* multiprocessing vs. multithreading vs. asyncio https://stackoverflow.com/questions/27435284/multiprocessing-vs-multithreading-vs-asyncio-in-python-3-4

```python
import asyncio, nest_asyncio
nest_asyncio.apply() # Fix asyncio bug in IPython (RuntimeError: This event loop is already running)

async def example1(): # 定義一個中間會被中斷的協程
    print("Start example1 coroutin.")
    await asyncio.sleep(1) # 中斷協程一秒
    print("Finish example1 coroutin.")

async def example2(): # 定義一個協程
    print("Start example2 coroutin.")
    # do some process...
    print("Finish example2 coroutin.")

tasks = [
    asyncio.ensure_future(example1()),
    asyncio.ensure_future(example2()),
]
    
loop = asyncio.get_event_loop()
loop.run_until_complete(asyncio.wait(tasks))
```

# Plotly
https://pypi.org/project/kaleido/#files

# SQLAlchemy
* https://hackmd.io/@shaoeChen/SJ9x3N9zz?type=view
* https://my.oschina.net/yehun/blog/870947

# FastAPI-with-SqlAlchemy
* https://medium.com/@ahmed.nafies/fastapi-with-sqlalchemy-postgresql-and-alembic-and-of-course-docker-f2b7411ee396

# Kaleido
* https://chromium.googlesource.com/chromium/src/+/lkgr/headless/README.md#usage-as-a-c_library
* https://source.chromium.org/chromium/chromium/src/+/master:headless/app/headless_example.cc
* ./repos/kaleido/cc/kaleido.cc:453
```c++
void OnHeadlessBrowserStarted(headless::HeadlessBrowser* browser)
```
Time: 26.1649 sec
Time: 31.2114 sec

Time: 3.2116 sec
Time: 8.1961 sec

Time: 0.412 sec