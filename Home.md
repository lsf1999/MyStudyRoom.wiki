# Welcome to the MyStudyRoom wiki!

We will be providing a step-by-step tutorial on setting up this project. Before we start, let's take a look at our system architecture and directory structure.

## System Architecture
The following diagram shows the system architecture of our program. We will be using AWS services, such as hosting the server on Amazon EC2, storing data into DynamoDB and using Amazon Polly for scheduling program. 
* **red line:** shows how sensor values are passed after received from Raspberry Pi (RPi) and Arduino Uno
* **green line:** shows how the server on EC2 remote control the actuator on RPi and Arduino
* **yellow line:** shows how the form data (e.g. DHT normal range form and scheduling form) are retreived and saved
* **purple line:** shows how the scheduling program work
![system architecture](https://user-images.githubusercontent.com/61367983/75102545-310f7a80-5628-11ea-96c2-b4cda992ebc7.png)

## Directory Structure
The following diagram shows the directory structure in this project. The blue boxes refer to directories while the yellow boxes refer to files. The filenames in black colour are provided in this repo while the filenames in red colour mean the files require user to create while doing Step 5 to Step 7. After completing Step 7, user will need to move the ‘ec2’ folder to EC2 instance and ‘rpi’ folder to RPI. User will not need to move the ‘arduino’ folder as the arduino_ldr.ino will be uploaded to Arduino in Step 2.

![directory structure](https://user-images.githubusercontent.com/61367983/75102677-66b56300-562a-11ea-88c8-1f468b22b8ea.png)

# Step-by-Step Tutorial Starts!
You are required to complete **all steps** below when first time setting up the program. If your program is setted up already, you are only required to do **step 7 and 8** everytime when you want to run the program.

## Step 1: Download the code as well as prepare hardware and software needed
### Download the code.
Download the code in this repo onto your local PC. 
### Prepare the hardware listed below.
Note: The 8 female-to-male jumper wires are used for connecting ultrasonic sensor to breadboard. We can use 4 wires only as the extra 4 jumper wires are used to extend the original 4 wires for ultrasonic sensor. The wire extension is to make sure the wires are long enough for the ultrasonic sensor to be put on the top of the laptop such as in front of the laptop front camera.
1. 1 DHT11 sensor
2. 1 common anode RGB LED
3. 1 Light Dependent Resistor (LDR)
4. 1 LED
5. 1 ultrasonic sensor
6. 2 buzzer
7. 20 male-to-male jumper wires
8. 8 female-to-male jumper wires
9. 4 10kΩ resistors
10. 4 220Ω resistors
11. 1 Raspberry Pi 3
12. 1 Arduino Uno 
13. 1 T-Clobber Breadboard
14. 1 breadboard
15. 1 USB cable
16. 1 speaker, headphone or earpiece 

### Install software needed on local PC.
Install from the links provided if your local PC does not have the software.
1. Arduino IDE (https://www.arduino.cc/en/Main/Software)
2. PuTTY with PuTTYgen (http://www.chiark.greenend.org.uk/~sgtatham/putty/)
3. WinSCP (https://winscp.net/eng/download.php)

## Step 2: Setup Arduino
**1. Connect the Arduino to the laptop directly through a USB cable.**
![image](https://user-images.githubusercontent.com/61367983/75103155-f4e11780-5631-11ea-811d-f0112e084d54.png)

**2. Launch Arduino IDE and upload arduino_ldr.ino file to Arduino.**
   1. Open Arduino IDE, Click ‘Tool’ and make sure you have selected ‘Arduino Uno’ as ‘Board’ and selected a serial port. For this example, the serial port selected will be ‘COM6’.
<br>![image](https://user-images.githubusercontent.com/61367983/75103144-d2e79500-5631-11ea-9f93-908b5cd36896.png)
   2. Next, click ‘File’ > ‘Open’ and select arduino_ldr.ino file in ‘Source Code’/arduino directory.
<br>![image](https://user-images.githubusercontent.com/61367983/75103221-b9931880-5632-11ea-9443-4f181cac4eb6.png)
   3. You will see a pop out window as shown in the figure below. Click ‘OK’ to proceed.
<br>![image](https://user-images.githubusercontent.com/61367983/75103228-cb74bb80-5632-11ea-8729-fec99f26a778.png)
   4. After that, you will see a new Arduino window pop up and show the arduino_ldr.ino code. In the new pop up window, click this icon to upload the arduino_ldr.ino file to Arduino.
<br>![image](https://user-images.githubusercontent.com/61367983/75103230-d3ccf680-5632-11ea-9356-6b361e69626d.png)
   5. You will receive a message indicating the arduino_ldr.ino file is uploaded successfully.
<br>![image](https://user-images.githubusercontent.com/61367983/75103232-daf40480-5632-11ea-8044-51747ae21e7e.png)


## Step 3: Setup Hardware and Configure RPi
### Setup Hardware
Here's the fritzing diagram of our hardware setup. As we’re using common anode RGB LED, we will be attaching the longest lead to power 3.3V, which is the positive terminal. If you want to use common cathode RGB LED, you will need to attach the longest lead to ground instead. 
![fritzing diagram](https://user-images.githubusercontent.com/61367983/75102856-96b23580-562d-11ea-8dd6-4ec7064229dd.png)
### Configure RPi
We will need to configure RPi to allow connection from Arduino as well as installed libraries needed in RPi, including AWS library, Advanced Python Scheduler (APScheduler) Python library and Telepot library. Follow the following steps to configure RPi and installed these libraries.
1. Go to Raspberry Pi Configuration
![image](https://user-images.githubusercontent.com/61367983/75102882-193af500-562e-11ea-9e58-2fbf3597d514.png)
2. Under the ‘Interface’ tab, make sure ‘I2C’ and ‘Serial’ are enabled.
![image](https://user-images.githubusercontent.com/61367983/75102890-2fe14c00-562e-11ea-9ea5-df25485426c9.png)
3. Restart RPI. After restart, open a terminal and run the following commands. 
<br>`sudo apt-get install python-serial`
<br> `sudo pip install pyserial`

4. Next, run this command `ls /dev/tty*` to find out which tty is attached to Arduino through a USB port. You can find the tty that is named as /dev/ttyACM<number> or /dev/ttyUSB<number>. For this example, the tty will be ‘/dev/ttyUSB0’.
![image](https://user-images.githubusercontent.com/61367983/75102909-7767d800-562e-11ea-9177-a2b4adc609ba.png)

5. If you are unsure about which is the correct tty, you can disconnect the USB cable that is attached to Arduino and run this command `ls /dev/tty*` and then connect back the USB cable and run the same command again. Compare the outputs retrieved from these two commands to find for the tty added.

6. If your tty is not ‘/dev/ttyUSB0’, open the ‘Source Code’/ rpi/utils.py and change the line that consists of ‘/dev/ttyUSB0’ to your own tty. The line is under setupArduino function.
<br>`ser=serial.Serial("/dev/ttyUSB0",9600)`

7. Install the latest AWS python library and other libraries with these commands.
<br> `sudo pip install --upgrade --force-reinstall pip==9.0.3`
<br> `sudo pip install AWSIoTPythonSDK --upgrade --disable-pip-version-check`
<br> `sudo pip install --upgrade pip`
<br> `sudo pip install paho-mqtt`
<br> `sudo pip install awscli`
<br> `sudo pip install awscli --upgrade`
<br> `sudo pip install boto3`
<br> `sudo pip install telepot`
<br> `sudo pip install apscheduler`

## Step 4: Setup Telegram bot
We will setup a telegram bot for two purposes. First purpose is to send alert messages to users when the temperature and/or humidity is not within the normal range. Another purpose is for users to check their schedules. Please ensure you already have a Telegram account before proceeding with the following steps.

**1. Create a new chatbot**
   1. Open the Telegram app (in mobile phone or laptop) and search for “BotFather”. <br> 
![image](https://user-images.githubusercontent.com/61367983/75103325-5904db00-5634-11ea-96f3-881df723ac53.png)
   2. Start a conversation with the botfather to define the name and username for the bot, which is shown in the figure below. You are free to change the name and the username. <br>
![image](https://user-images.githubusercontent.com/61367983/75103327-5f935280-5634-11ea-854a-9e2a144ca5a8.png)
   3. You will receive a message indicating the bot is successfully created alongside an access token. Note down the access token as we will be using it later. <br>
![image](https://user-images.githubusercontent.com/61367983/75103329-6752f700-5634-11ea-928d-46eee2f0b78a.png)

**2. Modify and run the telegrambot.py file**
   1. Look for the following line of code in ‘Source Code’/rpi/telegrambot.py file. <br> `my_bot_token = '104XXXXXXXXXXXXXXXXXXXXXXXXXXXAU5Y'`
   2. Replace ‘my_bot_token’ value with your own access token and save the file.
   3. Copy this file into your RPI and run it.

**3. Load up chatbot from Telegram and get the chat ID**
   1. While running the telegrambot.py in RPI, open Telegram (in mobile phone or laptop) app and search for the bot by using the bot username. <br>
![image](https://user-images.githubusercontent.com/61367983/75103337-746fe600-5634-11ea-97c6-783ba5ed1241.png)
   2. Start a conversation with the bot and get the chat ID, which is shown in the figure below. The chat ID you received might be different from the screenshot below. Note down the chat ID as we will be using it later. <br>
![image](https://user-images.githubusercontent.com/61367983/75103351-7cc82100-5634-11ea-984b-8c9e5ddb7323.png)
   3. You can stop running the telegrambot.py in RPI after receiving the chat ID.

**4. Modify sensor.py and scheduler.py file**
   1. Look for the following line of code in sendAlertSMS function in ‘Source Code’/rpi/sensor.py and ‘Source Code’/rpi/scheduler.py files. <br>
`my_bot_token = '104XXXXXXXXXXXXXXXXXXXXXXXXXXXAU5Y'`<br>`chat_id = 6XXXXXXX6`
   2. Replace ‘my_bot_token’ value with your own access token and ‘chat_id’ value with the chat ID you received from the bot.
   3. Save the file.

## Step 5: Setup AWS and DynamoDB
We will be using AWS Educate account. If you do not have an AWS Educate account, you can register through this link https://www.awseducate.com/signin/SiteLogin. 

**1. Login to AWS Management Console on local PC.**
   1.  Login to Your AWS Educate account and click ‘AWS Account’. <br>
![image](https://user-images.githubusercontent.com/61367983/75103481-180dc600-5636-11ea-8acb-512cfd921b62.png)
   2. On the left navigation pane of IoT Core, click ‘Manage’ and select ‘Things’. <br>
![image](https://user-images.githubusercontent.com/61367983/75103484-1e9c3d80-5636-11ea-8f5f-5194742d8559.png)

**2. Create and register RPI as a Thing**
   1. In the AWS Management Console, click the ‘Services’ tab. Search for ‘IoT Core’ and click on it. <br>
![image](https://user-images.githubusercontent.com/61367983/75103485-278d0f00-5636-11ea-9e68-bf5af99faa23.png)
   2. On the left navigation pane of IoT Core, click ‘Manage’ and select ‘Things’. <br>
![image](https://user-images.githubusercontent.com/61367983/75103491-3378d100-5636-11ea-8fa6-2a1008040ee7.png)
   3. If you never create any Thing before, you will see a page display ‘You don't have any things yet’ as shown in the figure below, choose ‘Register a thing’ to proceed. If you created a Thing before, choose ‘Create’. <br>
![image](https://user-images.githubusercontent.com/61367983/75103493-396eb200-5636-11ea-8139-eaa2eec13981.png)
   4. Next, click ‘Create a single thing’ and name your Thing as ‘MyRaspberryPi’. Click ‘Next’ to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75103497-412e5680-5636-11ea-930d-574526bae86a.png)
   5. Choose ‘Create certificate’ button for ‘One-click certificate creation’ to generate an X.509 certificate and key pair. <br>
![image](https://user-images.githubusercontent.com/61367983/75103504-4d1a1880-5636-11ea-9c0f-0b353ad1d572.png)
   6. You will be redirected to the page shown in the figure below. Download all the files. <br>
![image](https://user-images.githubusercontent.com/61367983/75103507-560aea00-5636-11ea-8a24-02e792e8c606.png)
   7. When you click ‘download’ for root CA, you will be redirected to another page to select the root CA that you wish to download. Choose ‘Root CA1’ and download it. <br>
![image](https://user-images.githubusercontent.com/61367983/75103509-5d31f800-5636-11ea-9c99-db9be7fef7b5.png)
   8. Rename all the downloaded files to the name listed below and put these files into ‘Source Code’/rpi and ‘Source Code’/ec2 directories.
      * Certificate: certificate.pem.crt
      * Public key: public.pem.key
      * Private key: private.pem.key
      * Root CA: rootca.pem
   9. Then, click the ‘Activate’ button and you will see a message that indicates the certificate is activated successfully. Click ‘Done’ to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75103517-66bb6000-5636-11ea-88d7-bc02b7303223.png)
   10. You will see your Thing is created now. <br>
![image](https://user-images.githubusercontent.com/61367983/75103520-6de26e00-5636-11ea-85ae-9f56920bf921.png)

**3. Create and attach a security policy to ‘MyRaspberryPi’**
   1. On the left navigation pane of IoT Core, click ‘Secure’ and select ‘Policies’. <br>
![image](https://user-images.githubusercontent.com/61367983/75103589-8a32da80-5637-11ea-93f3-230e4fbcbf4b.png)
   2. If you never create any policy before, you will see a ‘Create new policy’ button. Click on the button to proceed. If you created a policy before, choose ‘Create’. <br>
![image](https://user-images.githubusercontent.com/61367983/75103591-90c15200-5637-11ea-9bfd-66746f60ac50.png)
   3. Fill in the field as shown in the figure below and click ‘Create’ to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75104064-5f4c8480-563f-11ea-92cd-62e373d590cc.png)
   4. You will see your policy is created now. <br>
![image](https://user-images.githubusercontent.com/61367983/75103596-acc4f380-5637-11ea-9d22-618f1c261fbd.png)
   5. Next, we will attach the ‘MyRaspberryPiSecurityPolicy’ policy to the X.509 certificate. On the left navigation pane of IoT Core, click ‘Secure’ and select ‘Certificates’. You will see the X.509 certificate you created earlier. Click the checkbox inside the certificate box then click ‘Actions’ and select ‘Attach policy’. <br>
![image](https://user-images.githubusercontent.com/61367983/75103598-b51d2e80-5637-11ea-9f4f-1b9f54fd7245.png)
   6. Check the ‘MyRaspberryPiSecurityPolicy’ you created earlier and click the ‘Attach’ button. <br>
![image](https://user-images.githubusercontent.com/61367983/75103631-3eccfc00-5638-11ea-8346-ef05d51432d8.png)
   7. Next, we will attach the ‘MyRaspberryPi’ Thing to the X.509 certificate. On the same page, click the checkbox inside the certificate box then click ‘Actions’ and select ‘Attach thing’. <br>
![image](https://user-images.githubusercontent.com/61367983/75103633-455b7380-5638-11ea-9789-d858d4718a69.png)
   8. Check the ‘MyRaspberryPi’ Thing you created earlier and click the ‘Attach’ button. <br>
![image](https://user-images.githubusercontent.com/61367983/75103634-4be9eb00-5638-11ea-9639-81c69b47bf9c.png)

**4. Copy REST API endpoint of your ‘MyRaspberryPi’ Thing**
   1. On the left navigation pane of IoT Core, click ‘Manage’, select ‘Things’ and click on ‘MyRaspberryPi’. <br>
![image](https://user-images.githubusercontent.com/61367983/75103680-f4984a80-5638-11ea-8244-9810a1a7e84a.png)
   2. Next, you will see the page as shown in the figure below. On the left navigation panel of ‘MyRaspberryPi’ Thing, select ‘Interact’. You will see your Rest API Endpoint. Note it down as we will use it later. <br>
![image](https://user-images.githubusercontent.com/61367983/75103683-fbbf5880-5638-11ea-91a4-f520f9029f16.png)

**5. Modify server.py and utils.py**
   1. Look for the following line of code in ‘Source Code’/ec2/server.py and setupAWS function in ‘Source Code’/rpi/utils.py files. <br>
`host = "a26XXXXXXXXmrk-ats.iot.us-east-1.amazonaws.com"`
   2. Replace ‘host’ value with your own Rest API Endpoint. 
   3. Save the file.

**6. Set up a ‘role’ before create rule**
<br> This step is for users who are using AWSEducate account. Skip this step if you are using a paid AWS account. <br>
   1. In the AWS Management Console, click the ‘Services’ tab. Search for ‘IAM’ and click on it. <br>
![image](https://user-images.githubusercontent.com/61367983/75103700-548ef100-5639-11ea-84fc-9e9d176c082d.png)
   2. On the left navigation pane of IAM, select ‘Roles’ Then click ‘Create role’ button. <br>
![image](https://user-images.githubusercontent.com/61367983/75103702-5b1d6880-5639-11ea-9ba0-566c195bbfd2.png)
   3. Next, choose ‘AWS service’ and select ‘IoT’. <br>
![image](https://user-images.githubusercontent.com/61367983/75103709-64a6d080-5639-11ea-99c1-1a347aeaf02a.png)
   4. Under ‘Select your use case’, choose ‘IoT’ and click ‘Next: Permissions’. <br>
![image](https://user-images.githubusercontent.com/61367983/75103710-6b354800-5639-11ea-8f4d-ff0e55f9f5a7.png)
   5. Click ‘Next: Tags’ and ‘Next: Review’ until you see the page as shown in the figure below. Key in ‘iotrole’ as the role name. Click the ‘Create role’ button once you are done. <br>
![image](https://user-images.githubusercontent.com/61367983/75103712-738d8300-5639-11ea-9032-0e884706f608.png)

**7. Create DynamoDB tables**
   1. In the AWS Management Console, click the ‘Services’ tab. Search for ‘DynamoDB’ and click on it. <br>
![image](https://user-images.githubusercontent.com/61367983/75103725-b5b6c480-5639-11ea-9220-cba2d006815d.png)
   2. On the left navigation pane of DynamoDB, select ‘Dashboard’  and then click the ‘Create table’ button.<br>
![image](https://user-images.githubusercontent.com/61367983/75103726-bc453c00-5639-11ea-928d-60760ad67fe5.png)
   3. Create a table called ‘dht_values’ with the details shown in the figure below. After that, click the ‘Create’ button to proceed.<br>
![image](https://user-images.githubusercontent.com/61367983/75103730-c404e080-5639-11ea-92e4-75faae72bdcc.png)
   4. Now, repeat the steps (from 7.2 to 7.3) to create 4 more tables with the details listed below. 

| **Table Name**  | **Partition Key (number)** | **Sort Key (String)**|
| :--------:      |   :--------------------:   | :------------------: |
| dht_option      |          deviceid          | lastupdated_datetime |
| light_values    |          deviceid          |       datetime       |
| distance_values |          deviceid          |       datetime       |
| schedules       |          deviceid          |      setdatetime     |
   5. We will predefine the normal range for temperature and humidity first. Go to the ‘dht_option’ table, click the ‘Create item’ button in the ‘Items’ tab. <br>
![image](https://user-images.githubusercontent.com/61367983/75103735-d3842980-5639-11ea-91b5-15c390697c43.png)
   6. Insert the data shown in the figure below and click the ‘Save’ button to save it. The ‘_t’ refers to temperature while the ‘_h’ refers to humidity. You can change all the values below except for devideid.  <br>
![image](https://user-images.githubusercontent.com/61367983/75103737-d97a0a80-5639-11ea-8cde-bebd8c6efad2.png)

**8. Create rule to store MQTT message to DynamoDB**
   1. Go to AWS IoT Core, on the left navigation panel, choose ‘Act’ and select ‘Create a rule’ <br>
![image](https://user-images.githubusercontent.com/61367983/75103888-835a9680-563c-11ea-89a9-8d1e7cd184b3.png)
   2. On the Create a rule page, fill in the details as shown in the figure below. <br>
![image](https://user-images.githubusercontent.com/61367983/75103892-89507780-563c-11ea-9222-43ea4b3c4a7d.png)
   3. Scroll down and key in the SQL query for ‘Rule query statement’, which is shown in the figure below. <br>
![image](https://user-images.githubusercontent.com/61367983/75103894-90778580-563c-11ea-9281-2736e3ca7e6f.png)
   4. Next, click ‘Add action’ button under ‘Set one or more actions’ section. <br>
![image](https://user-images.githubusercontent.com/61367983/75103895-9705fd00-563c-11ea-8c5e-9fefe124393e.png)
   5. On the ‘Select an action’ page, select this action and click on ‘Configure action’ button to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75103896-9e2d0b00-563c-11ea-823d-f99c51c32600.png)
   6. On the ‘Configure action’ page, choose ‘dht_values’ as table name and ‘iotrole’ as role. Click the ‘Update Role’ button beside the ‘iotrole’ to update the role. Then, click ‘Add action’ button to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75103898-a84f0980-563c-11ea-9631-de936c9302fe.png)
   7. It will redirect you back to the ‘Create a Rule’ page. Click the ‘Create Rule’ button at the bottom right hand side of the screen to finalise the steps in creating this rule. 
   8. Next, we will repeat steps from step 8.2 to 8.7 for creating 2 more rules for storing data received to other DynamoDB tables. The changes that are needed for creating these rules are listed below.

| **Rule** | **Step 8.2 (Name)** | **Step 8.2 (Description)** |**Step 8.3 (Rule Query Statement)** | **step 8.6 (Table Name)**|**step 8.6(Role)**|
|:--------:|:---------:|:--------:|:--------:|:-----:|:-------:|
|Rule 1| DynamoDBRule_light_values | Rule to send the data received to DynamoDB ‘light_values’ table | SELECT * FROM 'sensors/light' | light_values | iotrole |
|Rule 2| DynamoDBRule_distance_values | Rule to send the data received to DynamoDB ‘distance_values’ table | SELECT * FROM 'sensors/distance' WHERE distance <= 25 | distance_values | iotrole |

## Step 6: Setup server on EC2
**1. Create EC2 Instance**
   1. In the AWS Management Console, click the ‘Services’ tab. Search for ‘EC2’ and click on it. <br>
![image](https://user-images.githubusercontent.com/61367983/75104113-147f3c80-5640-11ea-9c34-d77b656a301e.png)
   2. In the EC2 Dashboard, scroll down and click on the ‘Launch instance’ dropdown button and select ‘Launch instance’. <br>
![image](https://user-images.githubusercontent.com/61367983/75104114-19dc8700-5640-11ea-985a-c2244b8645a3.png)
   3. Choose the AMI shown in the figure below and click ‘Select’. <br>
![image](https://user-images.githubusercontent.com/61367983/75104127-3f699080-5640-11ea-9d21-18d52e1f0f12.png)
   4. Choose the default machine for instance type as it is under free-tier category. Click ‘Next: Configure Instance Details’ to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75104139-5314f700-5640-11ea-87b8-483ef04350f9.png)
   5. Click ‘Next’ for the next two pages until you see the page below. Click ‘Add Tag’ to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75104143-5dcf8c00-5640-11ea-841b-c9596b57e01c.png)
   6. Key in the details for ‘Key’ and ‘Value’ as shown in the figure below. Click ‘Next: Configure Security Group’ to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75104146-66c05d80-5640-11ea-80fb-5c5825d6c2e7.png)
   7. Click the ‘Add Rule’ button to add the 4 rules with the details shown in the figure below. Next, click ‘Review and Launch’ button to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75104151-70e25c00-5640-11ea-9b32-c9cfe1d8e22e.png)
   8. In the next page, click ‘Launch’ button to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75104154-7b045a80-5640-11ea-8b2b-2f3877b4765a.png)
   9. You will see a pop up window like this. Select ‘Create a new key pair’ and name the key pair as ‘ec2keypair’. Click ‘Download Key Pair’ before clicking ‘Launch Instance’ button to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75104156-8788b300-5640-11ea-945f-f377b232a03b.png)
   10. You will see the page shown in the figure below that indicates the instance launches have been initiated. <br>
![image](https://user-images.githubusercontent.com/61367983/75104162-92dbde80-5640-11ea-8700-260c4d18eaac.png)
   11. On the left navigation pane of EC2, click ‘Instance’. You will see the EC2 instance you have created. Note down the ‘Public DNS (IPv4)’ as we will use it later. <br>
![image](https://user-images.githubusercontent.com/61367983/75104164-9c654680-5640-11ea-884a-0cda3a812bd7.png)

**2. Convert key pair from .pem to .ppk format**
   1. Open your PuTTYgen on local PC. Make sure you have chosen 2048 bits RSA key. Click ‘File’ and select ‘Load private key’.
![image](https://user-images.githubusercontent.com/61367983/75104191-0bdb3600-5641-11ea-8028-3f5f019f30c5.png)
   2. You will be required to select the ec2keypair.pem you have downloaded in the last step. Select ‘All Files(*.*)’ as the file extension and click ‘Open’ button. <br>
![image](https://user-images.githubusercontent.com/61367983/75104195-14337100-5641-11ea-96ba-810665edd46c.png)
   3. Click ‘OK’ if you see the pop up window shown in the figure below. <br>
![image](https://user-images.githubusercontent.com/61367983/75104197-1b5a7f00-5641-11ea-8476-ba6399126447.png)
   4. Click ‘Save private key’ to save the key in .ppk format. <br>
![image](https://user-images.githubusercontent.com/61367983/75104198-20b7c980-5641-11ea-9373-621126c3eae1.png)
   5. If you see the pop up window shown in the figure below after clicking ‘Save private key’ button, click ‘yes’ to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75104202-27464100-5641-11ea-8e1e-e75a0d653368.png)
   6. Save this new key as ‘ec2keypair.ppk’.

**3. Connect to EC2 instance and install libraries needed.**
   1. Open PuTTY on local PC. Under ‘Session’ category, put the ‘ec2-user@M<Public DNS (IPv4)>’ as Host Name, where Public DNS (IPv4) is the DNS of your EC2 instance. <br>
![image](https://user-images.githubusercontent.com/61367983/75104219-6bd1dc80-5641-11ea-9a26-dba7a6334d4f.png)
   2. Next, on the left panel of PuTTY Configuration,  go to ‘Connection’ > ‘SSH’ > ‘Auth’ and browse to select the .ppk key file you have generated in the previous step. Click ‘Open’ to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75104224-71c7bd80-5641-11ea-8d0b-5b8294578368.png)
   3. You will see a PuTTY security alert window pop up if this is the first time you have connected to this instance. Click ‘yes’ to proceed.
   4. You will see interface like this after SSH into EC2 instance successfully. <br>
![image](https://user-images.githubusercontent.com/61367983/75104226-7b512580-5641-11ea-8868-4eac0ee07d2c.png)
   5. Run the following commands after SSH into EC2 instance.
<br> `sudo yum update -y`
<br> `sudo yum install python-pip`
<br> `sudo pip install gevent`
<br> `sudo pip install --upgrade --force-reinstall pip==9.0.3`
<br> `sudo pip install AWSIoTPythonSDK --upgrade --disable-pip-version-check`
<br> `sudo pip install --upgrade pip`
<br> `sudo pip install paho-mqtt`
<br> `sudo pip install awscli`
<br> `sudo pip install awscli --upgrade`
<br> `sudo pip install boto`
<br> `sudo pip install flask`
<br> `sudo pip install numpy`

**4. Transfer files from local PC to EC2 instance**
   1. Open WinSCP on local PC. Choose ‘SCP’ as file protocol and key in your EC2 Public DNS (IPv4) as host name, 22 as port number and ‘ec2-user’ as username. Click ‘Advanced’ button to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75104227-83a96080-5641-11ea-8f0b-d1f84824c736.png)
   2. On the left navigation panel, go to SSH > Authentication and select the ec2keypair.pkk as your private key file. <br>
![image](https://user-images.githubusercontent.com/61367983/75104231-9328a980-5641-11ea-8924-f1ae893aa44c.png)
   3. You will see a ‘warning’ window pop up if this is the first time you have connected to this instance. Click ‘yes’ to proceed.
   4. After connected successfully, transfer the whole ‘ec2’ folder into it.

## Step 7: Create AWS credentials and configs files
**1. Login to AWS Educate account on local PC.**
   1. Login to Your AWS Educate account and click ‘AWS Account’. <br>
![image](https://user-images.githubusercontent.com/61367983/75104262-fdd9e500-5641-11ea-867c-d037344332b7.png)
   2. You will be redirected to a page as shown in the figure below. Click ‘Account details’ button to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75104265-05998980-5642-11ea-8218-eff916a0f6ec.png)

**2. Copy AWS Credentials.**
   1. Next, you will see a pop up like this. Click ‘Show’ button to proceed. <br>
![image](https://user-images.githubusercontent.com/61367983/75104267-0c280100-5642-11ea-9366-91d400fa05b6.png)
   2. You will see your AWS credentials. Copy the code that is given to you as we will need to use it later. <br>
![image](https://user-images.githubusercontent.com/61367983/75104268-12b67880-5642-11ea-9f04-71eac70ed2d6.png)

**3. Edit the .aws/credentials file in RPI and EC2.**
   1. If this is your first time copying creating credentials file, you will need to create .aws folder in EC2 instance and RPI first.
   2. On local PC, create a file called ‘credential’ and without any file extension. Paste the AWS credentials you have copied just now into this file.
   3. Next, transfer this credential file into .aws folders in EC2 instance and RPI through WinSCP. If this is not the first time you are creating credentials file, make sure you have removed the old credentials file.
   4. The credentials file needs to be renewed for every new session.

**4. Edit the .aws/configs file in RPI.**
   1. In RPI, open a terminal and run this command. If this is your first time creating configs file,  you can skip this step. 
<br> `sudo rm ~/.aws/configs`
   2. Run the following command and paste the following code into the editor, and click Ctrl-O, Ctrl-X to save the changes.
<br> `sudo nano ~/.aws/configs`
<br><br> Code for .aws/configs:
```
[default]
region=us-east-1
output=json
```
   3. Unlike the credentials file, this config file does not have to be edited with each new session.

## Step 8: Run the program
Finally, we will run the program! Before running the program, user needs to ensure:
* ALL AWS rules under 'AWS IoT > Act > Rules' are enabled
* AWS certificate under 'AWS IoT > Secure > Certificates' is activated
* EC2 instance under 'EC2 > Instance' is running

Below are the steps to run the program.
1. SSH into EC2 through PuTTY and run the server.py under ‘ec2’ folder.
2. Browse to **http://x.x.x.x:8001** on your local PC to access the web interface, where the x.x.x.x represents the public IP address of your EC2 instance.
3. In RPI, run the sensor.py, scheduler.py and telegrambot.py separately by running in three terminal windows. These three files are under the ‘rpi’ folder.

### This is the end of our tutorial. Hope you enjoy using our program!
# Reference
Arduino, 2020. _Arduino Howto_ [online]. Available from: https://www.arduino.cc/en/main/howto [Accessed 3 February 2020]
<br> AWS, 2020. _Amazon DynamoDB Step 3: Create, Read, Update, and Delete an Item_ [online]. Available from: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStarted.Python.03.html#GettingStarted.Python.03.06 [Accessed 8 February 2020]
<br> AWS, 2020. _Amazon Polly Python Examples_ [online]. Available from: https://docs.aws.amazon.com/polly/latest/dg/get-started-what-next.html [Accessed 11 February 2020]
<br> AWS, 2020. _Setting Up with Amazon EC2_ [online]. Available from: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html#prepare-for-putty [Accessed 11 February 2020]
<br> AWS, 2020. _Step 2: Connect to Your Amazon EC2 Instance_ [online]. Available from: https://docs.aws.amazon.com/quickstarts/latest/vmlaunch/step-2-connect-to-instance.html#putty [Accessed 11 February 2020]
<br> G., Alex, 2019. _Advanced Python Scheduler_ [online]. Available from: https://apscheduler.readthedocs.io/en/v3.6.3/index.html [Accessed 20 December 2019]
<br> Google Charts, 2019. _Line Charts_ [online]. Available from: https://developers.google.com/chart/interactive/docs/gallery/linechart [Accessed 22 December 2019]
<br> Harvard Kennedy School, 2018. _When the heat is on, student learning suffers_ [online]. Available from: https://www.hks.harvard.edu/announcements/when-heat-student-learning-suffers [Accessed 9 December 2019]
<br> m_29, 2020. _LED Intensity Control Using LDR_ [online]. Available from: https://www.instructables.com/id/LED-Intensity-Control-Using-LDR/ [Accessed 4 February 2020]
<br> michaelkouznetsov, 2019. _Using an RPi to Control an RGB LED_ [online]. Available from: https://www.instructables.com/id/Using-a-RPi-to-Control-an-RGB-LED/ [Accessed 13 December 2019]
<br> Ravi, 2018. _Raspberry Pi Ultrasonic Sensor HC-SR04 Interface Tutorial_ [online]. Available from: https://www.electronicshub.org/raspberry-pi-ultrasonic-sensor-interface-tutorial/ [Accessed 13 December 2019]
<br> Templatemag, 2019. _Dashio – Bootstrap Admin Template_ [online]. Available from: https://templatemag.com/dashio-bootstrap-admin-template/ [Accessed 21 December 2019]
<br> The Robotics Back-End, 2020. _Raspberry Pi Arduino Serial Communication – Everything You Need To Know_ [online]. Available from: https://roboticsbackend.com/raspberry-pi-arduino-serial-communication/ [Accessed 5 February 2020]
<br> Tutorialspoint, 2019. _Flask - Message Flashing_ [online]. Available from:  https://www.tutorialspoint.com/flask/flask_message_flashing.htm [Accessed 24 December 2019]
<br> Tweaking4All, 2015. _Arduino – Playing with a light sensitive resistor (LDR)_ [online]. Available from: https://www.tweaking4all.com/hardware/arduino/arduino-light-sensitive-resistor/ [Accessed 4 February 2020]
<br> W3schools.com, 2019. _How TO - Alerts_ [online]. Available from: https://www.w3schools.com/howto/howto_js_alert.asp [Accessed 27 December 2019]