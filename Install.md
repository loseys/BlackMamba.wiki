> SERVER INSTALL

1º - Download the BlackMamba;
    
2º - Install the PIP packages;

     pip install -r requirements.txt

     PyQt5
     Pillow
     PyAutoGUI
     pytest-shutil
     cryptography
     pynput
     pygame

3º - Open the port 65000 and 65005 in your Gateway or Router (the port number is optional); 

4º - Create an exception in firewall for BlackMamba or disable it;

5ª - Go to "BlackMamba/bin/profile/socket.txt" and input the port number opened;

     SERVER_IP=0.0.0.0
     PORT=65000
     PORT_VIDEO=65005

     IMPORTANT: Do not change the 0.0.0.0.
     
6º (OPTIONAL) - Go to BlackMamba folder and open the "keygen.py" file. Copy the result
key and paste in the "BlackMamba/bin/profile/crypt_key.py";

    The BlackMamba use a default cryptography key, is interesting that you change it.
    
7º - Back to BlackMamba root folder and open the "main.py" file;

    WINDOWS
    python main.py
    
    GNU/LINUX
    sudo chmod 777 main.py
    sudo python3.8 main.py
   
        KALI LINUX
        (sudo chmod 777 main.py)
        (sudo python3 main.py)

8º - Click on the button that have a person icon and plus signal;

9º - Input the path where the Python file will be created, input the both port numbers and 
the IP address (external or local) of your host, then click on the "Create" button.

> CLIENT INSTALL

After create the Client script you'll need to open the script in the host target:

**WINDOWS**

python script.py

**GNU/LINUX**

1º Download the packages:

    scrot -y
    python3-pip -y
    python3-tk -y
    python3-dev -y

2º sudo python3.8 script.py

    KALI LINUX
    (sudo python3 script.py)
  
**IMPORTANT**: The script of client not have persistence, if you want to do a persistence you'll need 
to made by yourself. Another important point is that the client script maybe delay some seconds or few 
minutes for connect/reconnect.