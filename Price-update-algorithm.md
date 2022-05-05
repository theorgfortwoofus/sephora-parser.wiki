## Add task into the updation queue
Every new product that is not in database will be added in database.
Function `get_info_about_product` adds product information will invoke function `update_info_about_product` that will be restarting itself every hour by recursion.

## Updation process
Every time update function is invoked, Celery adds in queue this function and then it is performing by the worker with arguments that are passing to the function. 

## New things we want to implement
We want to change updation algorithm. Recursion is not enough effective for the expected load (stack overflow problem).  