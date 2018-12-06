## Planting Base API
### Class Machine
###### Description
> define the machine which you use

###### init

| parameter | type | required | description |
| --- | --- | --- | --- |
| ip | string | true | host address |
| remote_user| string | true | user name |
| password| string | true | password |

###### example
```python
node = Machine(ip='XXX', remote_user='XXX', password='XXX')
```

### Machine.network
**1\. Machine.process**
###### Feature
> restart, start or stop processes

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| process | str | true | process |
| state | str | true | process state='restarted','started','stopped' |

###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

###### example
```python
node = Machine(ip='XXX', remote_user='XXX', password='XXX')
node.process(process='nginx', state='started')
```

**2\. Machine.wait_for**
###### Feature
> wait for port to started, stopped, restarted

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| port | str | true | port |
| state | str | true | port state='restarted','started','stopped' |
| timeout | int | true | time of timeout (seconds)|

###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

###### example
```python
node = Machine(ip='XXX', remote_user='XXX', password='XXX')
node.wait_for(port='22', state='started', timeout=10)
```

### Machine.operations
**1\. Machine.download**
###### feature
> download file

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| url | string | true | file source |
| dest | string | true | file destination |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

###### example
```python
node = Machine(ip='XXX', remote_user='XXX', password='XXX')
node.download(url='XXX', dest='/tests/')
```

**2\. Machine.operations.unarchiver**
###### feature
> unarchiver

###### request

| parameter | type | required | description |
| --- | --- | --- | --- |
| src | string | true | source |
| dest | string | true | destination |

###### example
```python
node = Machine(ip='XXX', remote_user='XXX', password='XXX')
node.unarchiver(url='XXX', dest='/tests/')
```

###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

**3\. Machine.operations.move**
###### feature
> move file

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| src | string | true | source |
| dest | string | true | destination |

###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

###### example
```python
node = Machine(ip='XXX', remote_user='XXX', password='XXX')
node.move(src='~/test.py', dest='~/move/)
```

**4\. Machine.operations.remove**
###### feature
> remove file

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| src | string | true | source |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

###### example
```python
node = Machine(ip='XXX', remote_user='XXX', password='XXX')
node.move(src='~/test.py')
```

**5\. Machine.operations.create**
###### feature
> create file or directory

###### request

| parameter | type | required | description |
| --- | --- | --- | --- |
| path | string | true | location of created file or directory |
| state | str | true | create file when state = ‘file’，create directory when state = ‘dir’ |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

###### example
```python
node = Machine(ip='XXX', remote_user='XXX', password='XXX')
node.create(path='~/test.py', state='file')
node.create(path='~/test', state='dir')
```

**6\. Machine.operations.shell**
###### feature
> execute .sh file

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| path | string | true | .sh file path |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

###### example
```python
node = Machine(ip='XXX', remote_user='XXX', password='XXX')
node.shell(command='cd ~/test')
```

**7\. Machine.operations.copy**
###### feature
> copy files

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| src | string | true | local path|
| dest | string | true | remote path |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

###### example
```python
node = Machine(ip='XXX', remote_user='XXX', password='XXX')
node.copy(src='~/test.py', dest='~/copy/test.py')
```

**8\. Machine.operations.fetch**
###### feature
> copy files from remote machine to local machine

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| src | string | true | remote path|
| dest | string | true | local path |

###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

###### example
```python
node = Machine(ip='XXX', remote_user='XXX', password='XXX')
node.fetch(src='~/test.py', dest='~/test/)
```

**9\. Machine.operations.pip**
###### feature
> install package

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| package | string | true | package name |
| executable | string | true | pip version such as pip-3.3 |

###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

###### example
```python
node = Machine(ip='XXX', remote_user='XXX', password='XXX')
node.pip(package='ansible', executable='pip-3.3')
```
**10\. Machine.operations.jsoninfile**
###### feature
> The function jsoninfile sets the KEYS in PATH to VALUE.

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| path | string | true | file path |
| keys | list | true | keys represent the position of val |
| val | - | true | value to set |

###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

###### example-1
```python
node = Machine(ip='XXX', remote_user='XXX', password='XXX')
# infile.conf: {"a": {"b": 1}}
node.jsoninfile(path='/root/infile.conf', keys=["a","b"], val=1)
```
###### example-2
```python
node = Machine(ip='XXX', remote_user='XXX', password='XXX')
# infile.conf: {"a": [{"b": 1}]}
node.jsoninfile(path='/root/infile.conf', keys=["a",0,"b"], val=1)
```