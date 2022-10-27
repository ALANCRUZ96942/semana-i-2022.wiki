### Dia 1

Se realizaron pruebas con el protocolo mqtt

Primero se envió información de nuestra computadora a los tópicos de nuestros compañeros.
Siendo una de ellas, los programas en memoria, obtenidos mediante la función:

```python


def getListOfProcessSortedByMemory():
    '''
    Get list of running process sorted by Memory Usage
    '''
    listOfProcObjects = []
    # Iterate over the list
    for proc in psutil.process_iter():
       try:
           # Fetch process details as dict
           pinfo = proc.as_dict(attrs=['pid', 'name', 'username'])
           pinfo['vms'] = proc.memory_info().vms / (1024 * 1024)
           # Append dict to list
           listOfProcObjects.append(pinfo);
       except (psutil.NoSuchProcess, psutil.AccessDenied, psutil.ZombieProcess):
           pass
    # Sort list of dict by key vms i.e. memory usage
    listOfProcObjects = sorted(listOfProcObjects, key=lambda procObj: procObj['vms'], reverse=True)
    return listOfProcObjects
```
Posteriormente nos conectamos a un broker mqtt como clientes.

``` python
client = paho.Client()
client.connect("broker.mqttdashboard.com", 1883)
client.loop_start()
proc = getListOfProcessSortedByMemory()
```

