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

Remove the directory "my-folder"
<img width="780" height="136" alt="image" src="https://github.com/user-attachments/assets/8ac8e0aa-d210-45f1-8db4-94c18cf5acee" />

## COMMAND AND OUTPUT


Create the file Rose.txt
<img width="962" height="367" alt="image" src="https://github.com/user-attachments/assets/d8bc69d7-a562-40a8-b6ec-0a03ae761a6e" />


## COMMAND AND OUTPUT


Create the file hello.txt using echo and redirection
<img width="890" height="120" alt="image" src="https://github.com/user-attachments/assets/0a826966-4003-41af-a185-7702248b09c0" />


## COMMAND AND OUTPUT

Copy the file hello.txt into the file hello1.txt
<img width="917" height="146" alt="image" src="https://github.com/user-attachments/assets/f5ee2dd1-aaba-480c-92c0-e60d7d6485df" />


## COMMAND AND OUTPUT

Remove the file hello1.txt

<img width="891" height="236" alt="image" src="https://github.com/user-attachments/assets/3e291733-c75d-4846-a002-627bd60d8b1a" />


## COMMAND AND OUTPUT

List out the file hello1.txt in the current directory

<img width="579" height="181" alt="image" src="https://github.com/user-attachments/assets/22beada7-0936-4540-adc4-4fbd8ce2e927" />


## COMMAND AND OUTPUT

List out all the associated file extensions 
<img width="856" height="912" alt="image" src="https://github.com/user-attachments/assets/527b2caf-f120-4936-8a5b-dd7d9a2fc286" />


## COMMAND AND OUTPUT


Compare the file hello.txt and rose.txt

<img width="726" height="222" alt="image" src="https://github.com/user-attachments/assets/617f697b-53c2-4fa3-9ab3-c9efdacad62e" />


## COMMAND AND OUTPUT

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".

```
@echo off
set name=John
echo Hello, %name%!
pause

```



## OUTPUT

<img width="623" height="95" alt="image" src="https://github.com/user-attachments/assets/7c72d040-c24c-48a5-8e5a-6b011166b6bb" />


Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.

```
@echo off
:main
set /p number=Enter a number: 
rem Calculate remainder when divided by 2
set /a remainder=%number% %% 2
if %remainder%==1 (
    echo %number% is an odd number.
) else (
    echo %number% is not an odd number.
)
:choice
set /p continue=Do you want to check another number? (Y/N): 
if /i "%continue%"=="Y" goto main
if /i "%continue%"=="N" goto end
echo Invalid choice, please enter Y or N.
goto choice
:end
echo Thank you for using the odd number checker!
pause


```


## OUTPUT

<img width="861" height="241" alt="image" src="https://github.com/user-attachments/assets/4984917d-643d-4c4a-9c8a-b7a949402aed" />



Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.
```
@echo off
for %%i in (1 2 3 4 5) do (
    echo Number: %%i
)
pause

```



## OUTPUT
<img width="748" height="184" alt="image" src="https://github.com/user-attachments/assets/6d3b057b-7679-4c70-867e-96b0c4688bad" />




Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):


```
@echo off
if exist sample.txt (
    echo sample.txt exists.
) else (
    echo sample.txt does not exist.
)
pause

```
## OUTPUT
<img width="905" height="228" alt="image" src="https://github.com/user-attachments/assets/71be72fb-0e26-465e-9db4-dda8a44280da" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.
```
@echo off
:menu
echo 1. Say Hello
echo 2. Create a File
echo 3. Exit
set /p choice=Choose an option: 
if "%choice%"=="1" goto hello
if "%choice%"=="2" goto createfile
if "%choice%"=="3" goto end

:hello
echo Hello, World!
goto menu

:createfile
echo Creating a file...
echo This is a new file > newfile.txt
goto menu
:end
echo Goodbye!
pause

```

## OUTPUT

<img width="707" height="423" alt="image" src="https://github.com/user-attachments/assets/13be1fa2-0b7f-4415-b329-2670bd8a68ac" />


# RESULT:
The commands/batch files are executed successfully.

