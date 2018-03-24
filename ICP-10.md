                                             ## Welcome to the ICP 10 wiki!

>  Name : Vineeth Reddy Kottam

>  ClassId: 15

>  LabId : 7-1

> Mail-ID : vkpcw@mail.umkc.edu

>  Professor: YugYung Lee

## The things that cover in this ICP are:

1. Login to Heroku account from command prompt

2. Git init

3. Git commit

4. Heroku Create

5. Git Push

6. Open Application hosted by Heroku 

7. Application uses any of the project services


## 1. Login to Heroku account from command prompt

First, we have to create and Heroku account. Secondly, we have to install Heroku in our laptop and check whether it was installed properly or not by using heroku version command. Later we have to connect to heroku using command prompt with command 

**command: heroku login**

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP10/Documentation/HerokuLogin.PNG)

## 2. Git init

Here we are uploading our complete source code to git repository for that we are using **git init** command to initialize the git.

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP10/Documentation/gitinit.PNG)

## 3. Git commit

After making any changes to our code we have to commit to our git repository. Otherwise the changes will never happen on our web application

**Command:git commit -am "application name”**

https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP10/Documentation/gitcommit.PNG

## 4. Heroku Create

When we use **Heroku create** command it will create one application in our account and host our code in that applicaiton

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP10/Documentation/HerokuCreate.PNG)

## 5. Git Push

After making changes we have to push to the git repository to the master

**Command: git push --set-upstream https://git.heroku.com/rocky-coast-70552.git master**

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP10/Documentation/gitpush.PNG)

## 6. Open Application hosted by Heroku 

Now finally, we have open our application. we have to go to out account and click on the app which was created when we run heroku create command the we have to go to **Deploy -> open app**

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP10/Documentation/herokuwebapp.PNG)

## 7. Application uses any of the project services

Here we have to use the web services required for our application. We are using Google maps API. First we are taking location from the chrome. Based on the current location we are placing map markers on the locations where the pharmacy stores are present. 

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP10/Documentation/webservice.PNG)



