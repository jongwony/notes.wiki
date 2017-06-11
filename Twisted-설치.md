## cryptography 설치 안되는 현상 해결

```
sudo yum -y install gcc gcc-c++ kernel-devel
sudo yum -y install python-devel libxslt-devel libffi-devel openssl-devel
pip install cryptography
```
###### https://gist.github.com/kenzo0107/f204c7af2b764d15a6c6

## 기본 설치

```
virtualenv .py2
source .py2/bin/activate
pip install twisted[tls]
```
###### http://twistedmatrix.com/trac/


## zsh 오류

`zsh`는 특수문자를 정규식 처리에 우선합니다.

```
bash -c "pip install twisted[tls]"
```

## 기본적인 클라이언트와 서버

```python
from twisted.internet import protocol, reactor

class Echo(protocol.Protocol):
    def dataReceived(self, data):
        self.transport.write(data)

class EchoFactory(protocol.Factory):
    def buildProtocol(self, addr):
        return Echo()

reactor.listenTCP(8000, EchoFactory())
reactor.run()
```
###### server.py

```python
from twisted.internet import reactor, protocol

class EchoClient(protocol.Protocol):
    def connectionMade(self):
        self.transport.write("Hello World")

    def dataReceived(self, data):
        print("Server said {}".format(data))
        self.transport.loseConnection()


class EchoFactory(protocol.Protocol):
    def doStart(self):
	pass

    def startedConnecting(self, connectorInstance):
	print(connectorInstance)

    def buildProtocol(self, addr):
        return EchoClient()

    def clientConnectionFailed(self, connector, reason):
        print("Connection failed")
        reactor.stop()

    def clientConnectionLost(self, connector, reason):
        print("Connection lost")
        reactor.stop()

    def doStop(self):
	pass

reactor.connectTCP("localhost", 8000, EchoFactory())
reactor.run()
```
###### client.py

`Factory` 클래스는 *interface*로 구현되었습니다. `protocol.py`를 참조하시길 바랍니다.

```python
from zope.interface import implementer
```
###### protocol.py


---

[yum에 도움되는 포스팅](https://www.lesstif.com/pages/viewpage.action?pageId=6979667)