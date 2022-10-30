## How to Install
1. Clone this repository
    ``` sh
    git clone https://github.com/WePays/WePay.git
    ```
2. Go to files directory
    ``` sh
    cd WePay
    ```
3. Create Virtual Environment by:
    ``` sh
    python -m venv env
    ```
4. Start virtual environment in bash or zsh
    ``` sh
    . env/bin/activate
    ```
5. Install requirements.txt
    ``` sh
    pip install -r requirements.txt
    ```
6. Run migrations
    ``` sh
    python manage.py migrate
    ```
7. Load Dumpdata from datafixtures
    ``` sh
    python manage.py loaddata data.json
    ```
8. Follow the instructions in sample.env then create ```.env``` file name to configuration. (you can get secret key [here](https://djecrety.ir/))
## How to Run
1. Run server by (Must run in WePay directory.):
    ``` sh
    python manage.py runserver
    ```
2. Use this URL for application
    ``` sh
    http://127.0.0.1:8000/
    ```