# Set Up

## Go to an environment 
* Click the [link to AWS](https://console.aws.amazon.com/cloud9/home?region=us-east-1#).

<screenshot><br>

* Login with the following account: <br>
Root user email address: ###@gmail.com <br>
Passwords: #####<br>

<screenshot will be there> 

* Use 130 environment on AWS 

## Start the server

* Before starting the server, move to the correct directory:<br>
`ec2-user:~/environment $ cd 23_2`

* Start the server:<br>
`ec2-user:~/environment/23_2 $ rails s`

* Click the following button to pop out into new window:
<screenshot>

If you encounter any issue with connecting to the server, type the following command:

`ec2-user:~/environment $ rails db:drop` <br>
`ec2-user:~/environment $ rails db:create` <br>
`ec2-user:~/environment $ rails db:migrate` <br>

The above commands delete all db information on application(e.g. accounts, posts, etc) and create a new db. <br>

Note that <br>
`db:drop` - will drop database. <br>
`db:create` - will create database (host/db/password will be taken from config/database.yml) <br>
`db:migrate` - will run existing migrations from directory (db/migration/.rb)*. <br>


# How to use your application

..will be continued
