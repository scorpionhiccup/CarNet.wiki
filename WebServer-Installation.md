> [Wiki](Home) ▸ **WebServer Installation**

1. Install [Django](https://docs.djangoproject.com/en/stable/topics/install/).
2. Install pip.
3. (Optional) Install virtualenvwrapper.
4. (Optional) mkvirtualenv *virtualenv_name* 
5. (Optional) source /usr/local/bin/virtualenvwrapper.sh
5. (Optional) workon *virtualenv_name*
5. Install dependencies. 
   
  `pip install -r requirements.txt`
6. Change working directory to carnet_webserver.

   `cd carnet_webserver/`
7. Start the webserver. 

   `python manage.py runserver`
8. Head to [default page](http://127.0.0.1:8000)


Learn about the [API Services](https://github.com/scorpionhiccup/CarNet/wiki/API-Reference) offered. 