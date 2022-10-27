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

Finalmente enviamos todos nuestros datos como se observa a continuación, de una manera periódica (cada 30 segundos):

``` python 
while True:
    proc = getListOfProcessSortedByMemory()
    (rc, att) = client.publish("Alan/frec", str(psutil.cpu_freq()[0]), qos = 1)  #se envía la frecuencia de cpu
    (rc, att) = client.publish("Alan/nuc", str(psutil.cpu_count()), qos = 1) #se envía el número de nucleos de la computadora
    (rc, att) = client.publish("Alan/uso", str(psutil.cpu_percent(4)), qos = 1)# se envía el uso del cpu
    (rc, att) = client.publish("Alan/mem", str(psutil.virtual_memory()[0]), qos = 1)#se envía el uso de la memoria
    (rc, att) = client.publish("Alan/proc", str(parseProc()), qos = 1)#se envía el programa que utiliza más memoria

    #se imprimen los datos en consola
    print("frec: ", psutil.cpu_freq()[0])
    print("nuc: ", psutil.cpu_count())
    print("uso: ", psutil.cpu_percent(4))
    print("mem: ", psutil.virtual_memory()[0])
    print("proc: ", parseProc())
    time.sleep(30)
```

![image1](https://github.com/ALANCRUZ96942/semana-i-2022/blob/main/assets/act1.1.jpeg)

