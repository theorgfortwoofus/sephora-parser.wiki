# Welcome to the sephora-parser wiki!

***



# About
Sephora-parser is an app that
* parses prices and name of the product from Sephora online shop
* gives you an opportunity to register and subscribe to price update of different product from Sephora online shop
* updates prices per hour and stores them in database

# Plans for the project
* add telegram bot that will be convenient way to use our app
* add opportunity to add price you want to pay for the product
* add notifications when the good price is equal or less than price you want to pay

# Modules and packages we used  
* Main:  
  * Docker-compose
* Get and parse info from website:  
  * requests  
  * BeautifulSoup  
* Web framework:  
  * FastAPI  
* Task queue:  
  * Celery  
  * Redis  
  * Flower  
* DB and ORM:  
  * SQLAlchemy  
  * PostgreSQL  
* Tests:  
  * pytest  
  * pytest-asyncio  
