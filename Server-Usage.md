## **Client Control Panel**

After you create and execute the script in the host target, the host target will send a fingerprint with some informations to the server, it will possibilite to the host connect with the server. When the host connected with the server it will calLed of client. To update the client list press the circular arrow button in the principal menu.

For every client connected will have a button with name of it, you can check it in the hosts button.

<p align="center">
  <img src="https://user-images.githubusercontent.com/61597947/107510825-6091fc80-6b83-11eb-87e2-9418340470f8.png" width=800=400alt="ST"/> 
</p> </p>

If you click in any client name you'll came across with the control panel, that is basically is a panel to control the specific client.

<p align="center">
  <img src="https://user-images.githubusercontent.com/61597947/107512759-08102e80-6b86-11eb-91d9-a64886706a4c.png" width=800=400alt="ST"/> 
</p> </p>

**①** Client terminal, you can type commands like a real terminal;

**②** Lite terminal, you can do some extra functions. It works together with the client terminal;

**③** Button to update the screenshot of client;

**④** After you update the screenshot it will appear in this window;

**⑤** When you press this button the mouse of client will be "locked", basically the client mouse will going infitly to left and precluding the use of mouse;

**⑥** Unlock the client mouse;

**⑦** Downloads a screenshot of client and save in a specific path of computer;

**⑧** Opens a pop-up window and shows a video streaming of screen of client.

## **Client Terminal**

-clear

     Clear all content in the Client Terminal

-fontsize <int>

     Change the fontsize of Client Terminal
     
     -fontsize 13

-restart 

     Sends a signal to client restart the script

-print

    Saves the terminal output to a text file.

-history                                     Shows the history of commands.

-restore                                     Restores the last STDOUT.

-fput <server_path> /: <client_path>
      
    Fput will create a crypt version of file of server path and will send the bytes to the client. For usage you'll need to set the path of file that 
    you want to send <server_path> and set the path where the file will be saved <client_path>.

    Examples:
     
    -fput /home/kali/desktop/script.ps1 /: C:\Users\Lsy\Desktop\script.ps1

    -fput /home/kali/desktop/sample.exe /: C:/Users/Lsy/Desktop/clickhere.exe

-fget <client_path> /: <server_path>  

     Similar of the Fput, the client will create an encrypted version of the file and send bytes to the server. For usage you'll need to set the path of 
     file that you want to donwload <client_path> and set the path where the file will be saved <server_path>

     Examples:
     
    -fput C:\Users\Lsy\Desktop\image.png /: /home/kali/image.png

    -fput /home/kali/desktop/sample.exe /: C:/Users/Lsy/Desktop/clickhere.exe

## Lite Terminal

-help 
                               
     Displays this help.
-clear    
                           
     Clears the terminal
-info                                Shows informations about host.
-fontsize <int>                      Sets the font size.
-history                             Shows the history of commands.
-softwares                           Lists the softwares installed on host.
-keylogger start                     Start the keylogger function.
-keylogger stop                      Stop the keylogger function.
-keylogger print                     Shows the keylogger log.
-webget <URL> -f <file_path>         Download a file from URL.
-webraw <URL> -f <file_path>         Download content from raw page.
-svideosize <width>:<height>         Sets the size of stream window.


