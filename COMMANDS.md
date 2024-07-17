# DAY 03

## LINUX COMMANDS 

1. head file.txt  :  head command displays fisrt 10 lines of the text file.

eg : Create a text file and give any content for about 25 lines. Now enter : head <filename>


2.  head -5 file.txt  :  this command is used to display the specific number of lines from the text file.

3.  nl file.txt  :  this command displays the contents along with the numbering.

4.  cd (dir.name) && ls  :  this && symbol combines the two commands and performs at the same time.

![image](https://github.com/user-attachments/assets/a8ffc3ba-773d-4287-aa43-4abca34e7867)


![image](https://github.com/user-attachments/assets/380e2b8f-36fa-490e-aad9-9ad290248dde)




## PROCESS MANAGEMENT 

1.  ps  :  lists processes running in background.

2.  ps aux : lists the used processes. It also displays:

     USER : user who invoked the process
     PID  : process ID
     %CPU : displays the used percentage of CPU in the process.
     %MEM : displays the used percentage of memory in the process.
  COMMAND : name of command that started the process.


![image](https://github.com/user-attachments/assets/05795491-f445-4932-802b-49860b0af0e2)



## SEARCH OPERATIONS


1.  find command : find /etc - type f-name apache2
         find command started at the top of the file system(/), went through every directory looking for apache2 in the file name, and then listed all the instances found.

2.  ps aux | grep apache


![image](https://github.com/user-attachments/assets/029a5b9a-6bf1-4691-97e7-9ca49c0b1b43)


