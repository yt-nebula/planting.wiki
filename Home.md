## Planting Base API
### Class Machine
###### Description
> define the machine which you use

###### init

| parameter | type | required | description |
| --- | --- | --- | --- |
| ip | string | true | host address |
| user| string | false | user name |
| password| string | false | password |

### Machine.network
**1\. Machine.network.process**
###### Feature
> get status of processes

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| process | list | true | process list |

###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |
| status | dict | processes status |

**2\. Machine.network.port**
###### feature
> get status of port

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| port | list | true | port number list |

###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |
| status | dict | ports status |

### Machine.operations
**1\. Machine.operations.download**
###### feature
> download file

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| src | string | true | file source |
| dest | string | true | file destination |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

**2\. Machine.operations.unarchiver**
###### feature
> unarchiver

###### request

| parameter | type | required | description |
| --- | --- | --- | --- |
| src | string | true | source |
| dest | string | true | destination |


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

**5\. Machine.operations.create**
###### feature
> create file or directory

###### request

| parameter | type | required | description |
| --- | --- | --- | --- |
| path | string | true | location of created file or directory |
| state | ='dir'/'file' | true | create file or directory |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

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

**7\. Machine.operations.config**
###### feature
> modify config file

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| path | string | true | config file path |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |
| src | json | config file |

**8\. Machine.operations.lineinfile**
###### feature
> ensures a particular line is in a file, or replace an existing line using a back-referenced regular expression 

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| path | string | true | file path |
| regexp | string | true | regular expression |
| line | string | true | line to insert/replace into the file |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

**9\. Machine.operations.command**
###### feature
> execute ansible raw command

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| tasks | dict | true | task list |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

**10\. Machine.operations.remote_copy**
###### feature
> copy files from remote machine to remote machine

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| machine A | string | true | machine A |
| machine B | string | true | machine B |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

**11\. Machine.operations.kill_port**
###### feature
> kill port

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| port | int | true | port |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

**12\. Machine.operations.kill_process**
###### feature
> kill process

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| process | int | true | process |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

**13\. Machine.operations.json_config**
###### feature
> json config

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| path | string | true | process |
| key | string | true | process |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

**14\. Machine.operations.yaml_config**
###### feature
> yaml config

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| path | string | true | process |
| key | string | true | process |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

**15\. Machine.operations.remote_pip**
###### feature
> install package

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| package | string | true | process |

###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |