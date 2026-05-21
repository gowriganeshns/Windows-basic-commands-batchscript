# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT
<img width="752" height="271" alt="image" src="https://github.com/user-attachments/assets/4b6cfe30-053e-4531-acbd-72460cce947e" />
Remove the directory "my-folder"

## COMMAND AND OUTPUT
<img width="1037" height="453" alt="image" src="https://github.com/user-attachments/assets/4e648d39-5a96-4559-8eb7-ee193646abd6" />
Create the file Rose.txt

## COMMAND AND OUTPUT
<img width="1005" height="431" alt="image" src="https://github.com/user-attachments/assets/948a154f-6aa1-4a9e-84c4-e72fb85d428e" />

Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT
<img width="1185" height="137" alt="image" src="https://github.com/user-attachments/assets/2306547f-c1f9-43ff-8218-b7f59066c575" />
Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT
<img width="1091" height="173" alt="image" src="https://github.com/user-attachments/assets/d5c69596-5cab-43dc-994e-a04ee1d5b2ff" />

Remove the file hello1.txt

## COMMAND AND OUTPUT
<img width="947" height="268" alt="image" src="https://github.com/user-attachments/assets/46fbe375-e0a6-4745-9348-de0baa368a44" />

List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT
<img width="836" height="785" alt="image" src="https://github.com/user-attachments/assets/e8305329-6860-40ce-8072-3e2180d9f493" />

List out all the associated file extensions 

## COMMAND AND OUTPUT
<img width="877" height="755" alt="image" src="https://github.com/user-attachments/assets/29521c35-47c3-4e27-a7ac-6ab30891786b" />


Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT
<img width="983" height="233" alt="image" src="https://github.com/user-attachments/assets/096b9fbd-566b-43b2-9c52-4a30f80d0f13" />

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".
<img width="856" height="97" alt="image" src="https://github.com/user-attachments/assets/cf4b1a16-105f-44de-aab6-0b5721a09118" />





## OUTPUT
<img width="860" height="311" alt="image" src="https://github.com/user-attachments/assets/a5288e9f-6333-42ed-a739-104932657272" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT
<img width="857" height="312" alt="image" src="https://github.com/user-attachments/assets/d98aa5fc-ad45-4c9d-b8c8-62042884ee97" />




Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.




## OUTPUT

<img width="855" height="252" alt="image" src="https://github.com/user-attachments/assets/3ccc91b2-ecdb-400a-8952-6a7d781629c9" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT

<img width="853" height="126" alt="image" src="https://github.com/user-attachments/assets/c5a69774-c57e-413f-bbf1-742853dd4369" />

Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT
<img width="883" height="538" alt="image" src="https://github.com/user-attachments/assets/c7dc779e-a527-4295-b7d5-e50dd4369bc7" />



# RESULT:
The commands/batch files are executed successfully.

