### Conexión Python - Firebase

Dadas las configuraciones de las APIs de cada uno de los compañeros se envíaron datos propios de la siguiente manera;
Dada una configuración:

```python
config = {
  "apiKey" :  os.getenv('API_KEY'),
  "authDomain" : os.getenv('AUTH'),
  "databaseURL" : os.getenv('DB_URL'),
  "projectId" : os.getenv('PID'),
  "storageBucket" : os.getenv('SB'),
  "messagingSenderId" : os.getenv('MID'),
  "appId" : os.getenv('APP_ID')
}
```
Nota: los valores se obtuvieron desde un archivo .env, por seguriad utilizando la libreria dotenv (getenv)

Se configuró cada una de las bases de datos con la configuración propia

```python
    #create authetication
    firebase = pyrebase.initialize_app(config)
    firebase1 = pyrebase.initialize_app(config1)
    firebase2= pyrebase.initialize_app(config2)
    firebase3 = pyrebase.initialize_app(config3)
    firebase4 = pyrebase.initialize_app(config4)
    firebase5 = pyrebase.initialize_app(config5)
    firebase6 = pyrebase.initialize_app(config6)
    #accesing database in firebase
    db = firebase.database()
    db1 = firebase1.database()
    db2 = firebase2.database()
    db3 = firebase3.database()
    db4 = firebase4.database()
    db5 = firebase5.database()
    db6 = firebase6.database()
```

Posteriormente se hizo un push de datos propios, obtenidos de la computadora,  a cada una de las 
bases de datos, en un tópico con nuestro Nombre:
``` python

    data = {"nuc": psutil.cpu_count(),
    "frec":psutil.cpu_freq()[0],
    "uso":psutil.cpu_percent(4),
    "mem":psutil.virtual_memory()[0],
    "proc":tmp_proc
    }
    db.child("users").child("Alan").push(data)
    db1.child("users").child("Alan").push(data)
    db2.child("users").child("Alan").push(data)
    db3.child("users").child("Alan").push(data)
    db4.child("users").child("Alan").push(data)
    db5.child("users").child("Alan").push(data)
    db6.child("users").child("Alan").push(data)

    print("Data added to real time database ")
    time.sleep(120)

```
Todo esto de manera periódica (cada 2 minutos)

Video del funcionamiento:


[![Video](https://img.youtube.com/vi/lxdiAYuM1jk/0.jpg)](https://www.youtube.com/watch?v=lxdiAYuM1jk)


