Welcome to the episode2!

Today we will create an Minecraft server.

## **Update your server:**
sudo yum update

## **Install the latest version of Java (HEADLESS)**
yum list jdk*
sudo yum install jdk-"latest version"-headless.aarch64

**## Add firewall rules to your web to allow trafic and press Enter.**
sudo firewall-cmd --permanent --zone=public --add-port=25565/tcp
sudo firewall-cmd --permanent --zone=public --add-port=25565/udp
sudo firewall-cmd --reload


**## Download Minecraft: Java Edition Server from:** 
https://www.minecraft.net/en-us/download/server
Copy the link address from your browser and past it on the terminal. 
Like this 👇🏼

wget https://piston-data.mojang.com/v1/objects/c9df48efed58511cdd0213c56b9013a7b5c9ac1f/server.jar

**## Run the Minecraft server with the following command.**
java -Xmx1024M -Xms1024M -jar server.jar nogui

**## Accept the EULA by editing eula and change from false to true.**
nano eula.txt 
Change from false to true and save it.



