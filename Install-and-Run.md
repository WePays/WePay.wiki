
### How to Install

make sure that you have [python](https://www.python.org/downloads/) in your computer

first, clone [**this repository**](https://github.com/Tezigudo/ku-polls) by type this command in your terminal at your choosen path

```sh
git clone https://github.com/WePays/WePay.git WePay
```

go to project directory

```sh
cd WePay
```

next, you have to create file name `.env` to configuration **note that you may get your secretkeys [here](https://djecrety.ir)** or you will generated using python shell command below

```py
>>> from django.core.management.utils import get_random_secret_key
>>> get_random_secret_key()
# your secret key will appear here
````

`.env` file template looks like [sample.env](https://github.com/WePays/WePay/blob/main/sample.env) you can modify value and copy it into `.env`

by running [`setup.sh`](https://github.com/WePays/WePay/blob/main/setup.sh) will set everythings ready for you to running the application by typing this command

you can initialize the polls by

```sh
bash setup.sh
```


### How to run

#### activate the virtual environment by typing this

in mac/linux

```sh
>> source env/bin/activate
```

Windows
```sh
>> env\Scripts\activate
```

#### now to run server by type this

```sh
python manage.py runserver
```

go to `http://127.0.0.1:8000/` for application.  
