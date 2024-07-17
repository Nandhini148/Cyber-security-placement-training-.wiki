# DAY 02
## BURP SUITE

### What is Burp Suite?

Burp or Burp Suite is a set of tools used for penetration testing of web applications. It is developed by the company named Portswigger, It is the most popular tool among professional web app security researchers and bug bounty hunters.

In Burp, Using Intruder we're gonna perform XSS (Cross-Site Scripting) attack 

### STEPS:

1. First, Install and setup the BurpSuite in your window/linux.

![image](https://github.com/user-attachments/assets/fa10a126-8e96-4a27-927c-405183378fa7)


2.  Click on "Open Browser". This browser was launched by PortSwigger most widely used application security testing software.

![image](https://github.com/user-attachments/assets/cc9e5075-6e07-44bb-a44f-4bebdc4ee370)


3. Search for "testfire.net" is website created by IBM as a simulated online banking environment, designed primarily for educational and training purposes. 

![image](https://github.com/user-attachments/assets/a14e0b66-a69b-447d-a82a-21c43d7a391b)


4.  Navigate to the login page and put your own username and password.

![image](https://github.com/user-attachments/assets/25614281-6ac6-4579-b755-2844f6ddd0cf)


5.  Now come to BurpSuite and enable the interceptor, click on "Intercept is on".

![image](https://github.com/user-attachments/assets/ed185853-bd86-4f62-98d3-1c4771367cb9)


6.  Now you can see the contents captured by the proxy as shown below.

![image](https://github.com/user-attachments/assets/50ce4401-4753-4950-afaf-93bf76652b97)


7.  Right click and select "send to intruder".

![image](https://github.com/user-attachments/assets/f420daff-f492-4e8a-95fa-52be037d90df)


8.  Move to intruder tab and copy the password, click "Add$" button.

![image](https://github.com/user-attachments/assets/e40ed12e-bb85-468c-bc89-753abd39ad79)


9.  Now download the XSS payload-list. And load the wordlist from the intruder list.

![image](https://github.com/user-attachments/assets/72859d9e-0260-4980-9849-77d463ec7a42)


![image](https://github.com/user-attachments/assets/232a3fb7-2363-4fe1-9edd-041938116ceb)




10.  Now you can see the list of words, using this payload, exploit the vulnerabilities.

![image](https://github.com/user-attachments/assets/54590513-35b6-4566-a129-89dbbbd33b15)


11.  Click on "START ATTACK". And you can see the list of requests loading with length and status code. The vulnerability can be exploited by analysing the variance in the lenght. 

![image](https://github.com/user-attachments/assets/1ca3cb8e-2def-4274-a6fd-80a6b6351d23)


 