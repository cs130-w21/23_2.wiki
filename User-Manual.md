# Set Up

For set-up, you can also refer [here](https://github.com/cs130-w21/23_2#build-and-deploy-instructions) under **Build and Deploy Instructions**

## Go to an environment 
* You will need an Amazon AWS account to build and deploy the application.

* Click the [link to AWS](https://console.aws.amazon.com/cloud9/home?region=us-east-1#).

* Sign in to your AWS account and navigate to the Cloud9 service.

* Create your own environment by navigating AWS Cloud9 -> Your environments -> Create environment.

* Fill in your environment name and description and complete creating an environment with following options:

> * Environment type <br>
Create a new EC2 instance for environment (direct access) <br>
> * Instance type <br>
t2.micro (1 GiB RAM + 1 vCPU) <br>
> * Platform <br>
Amazon Linux 2 (recommended) <br>
> * Cost-saving Setting <br>
After 30 minutes (default) <br>

* Once you complete the above steps, the environment should be created and you should be in an online IDE with a terminal near the bottom of the page.

## Pre-requisites

* In the bash terminal, you need to clone the repository: <br>
`git clone https://github.com/cs130-w21/23_2.git` 

* Then, you need to install several packages and create the database. In the bash terminal, type the following commands: (while installing, type y for confirmation)<br><br>
`rvm install "ruby-2.3.0"` <br>
`gem update --system 3.0.9` <br>
`gem install bundler -v "2.2.12"`<br><br>
`cd 23_2` <br>
`sudo yum install -y openssl-devel`<br>
`sudo yum install postgresql-devel`<br>
`sudo yum install ImageMagick`<br>
`bundle config build.puma --with-cflags="-Wno-error=implicit-function-declaration"`<br>
`sudo yum install libpq-dev`<br>
`bundle install`<br><br>
`rails db:drop`<br>
`rails db:create`<br>
`rails db:migrate`<br><br>
 Note that <br>
`db:drop` - will drop database. <br>
`db:create` - will create database (host/db/password will be taken from config/database.yml) <br>
`db:migrate` - will run existing migrations from directory (db/migration/.rb)*. <br>


* Use the file explorer on the left of the page to navigate to  /23_2/app/assets/javascript and manually create a folder called _channels_ there (Note that this is because git does not allow the additional of an empty folder, but our application requires one.)<br>
<img src="https://github.com/cs130-w21/23_2/blob/master/wiki_images/pic1.png" width="500">

## Start the server

* Before starting the server, make sure that if you are in the correct directory:<br>
`ec2-user:~/environment $ cd 23_2`

* Start the server:<br>
`ec2-user:~/environment/23_2 $ rails server`

* Click the following button to pop out into new window:<br>
<img src="https://github.com/cs130-w21/23_2/blob/master/wiki_images/pic2.png" width="750">

* If you get a red page stating "require_tree argument must be a directory", use the file explorer on the left of the page to navigate to /23_2/app/assets/javascripts and create a folder called channels.

* Otherwise, you should see the following sign up page:<br>
<img src="https://github.com/cs130-w21/23_2/blob/master/wiki_images/pic3.png" width="750">

# How to use the application

## Create an account 

* Fill in your email and password, then you should be in pangaea page.

## Create Profile

* Click _Create Profile_ on the upper right of page

* Fill in your profile as the following:<br>
<img src="https://github.com/cs130-w21/23_2/blob/master/wiki_images/Create%20Profile.png" width="750"><br>
Then you will see your profile:<br>
<img src="https://github.com/cs130-w21/23_2/blob/master/wiki_images/before_profile_change.png" width="750">

## Edit Profile

* Click _Profile_ on the upper right of page and click _Edit Profile_<br>
<img src="https://github.com/cs130-w21/23_2/blob/master/wiki_images/edit_profile_revised.png" width="750">

* Update your file as you wish. Suppose you changed your profile picture, then after the change:
<img src="https://github.com/cs130-w21/23_2/blob/master/wiki_images/after_profile_change.png" width="750">

## Create Post (Group chat)


