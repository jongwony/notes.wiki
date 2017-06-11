
https://stackoverflow.com/questions/8087184/problems-installing-python3-on-rhel

```
wget https://www.python.org/ftp/python/3.6.1/Python-3.6.1.tar.xz
tar xf Python-3.6.1.tar.xz
cd Python-3.6.1
./configure
make
sudo make install
```

## Make시 zlib 오류

```
sudo yum install zlib-devel
```
