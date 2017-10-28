# How To Test

First install dependencies by: 
```console
$ pip install -r requirements/base.txt
$ pip install -r requirements/dev.txt
```

And then run: 
```console
$ ./test.sh
```

The `test.sh` script launches two temporary Docker registry containers (one for anonymous and the other for authenticated tests) in the background before running `pytest`, and deletes them after the testing finishes.