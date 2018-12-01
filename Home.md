## Planting Base API
### Class Machine
###### Description
> define the machine which you use

###### init

| parameter | type | required | description |
| --- | --- | --- | --- |
| ip | string | true | host address |
| user| string | true | user name |
| password| string | true | password |
| python | string | false | python env |

### Machine.network
**1\. Machine.network.process**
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
| state | str | true | create file when state = ‘file’，create directory when state = ‘dir’ |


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


**8\. Machine.operations.command**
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

**9\. Machine.operations.copy**
###### feature
> copy files from local machine to remote machine

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| src | string | true | local path|
| dest | string | true | remote path |


###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |

**10\. Machine.operations.fetch**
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

**12\. Machine.operations.json_config**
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

**13\. Machine.operations.yaml_config**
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

**14\. Machine.operations.pip**
###### feature
> install package

###### request

| field | type | required | description |
| --- | --- | --- | --- |
| package | string | true | package name |

###### return

| field | type | description |
| --- | --- | --- |
| result | bool | execution status |
