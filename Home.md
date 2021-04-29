Welcome to the wedevs wiki!

This project functions to features
     
*  Token based auth
*  Category
*  products
*  Orders
*  users

Very simple to use 

Clone the project using bellow command

`git clone https://github.com/atikhashmee/wedevs.git`

[download this sql ](https://github.com/atikhashmee/wedevs/tree/master/db)

import it to your PHPMyadmin
copy the database name and create `.env` file. copy content from `.env.example`
replace database name 

`INSERT INTO `users` (`id`, `username`, `password`, `auth_token`, `role`, `email`, `phone`, `created_at`, `updated_at`) VALUES (NULL, 'admin', MD5('12345678'), NULL, 'admin', 'admin@gmail.com', NULL, '2021-04-29 17:02:40', NULL);`

run this query  for creating testing admin. so that you can set up your admin panel. 

now go to Project root directory and open the Gitbash or your favourit Command Line
to run the project 

`php -s localhost:8000`

## Serious Note:


could not work on API documentation on POST. but all APIs are postman tested. 
but I am listing API here

