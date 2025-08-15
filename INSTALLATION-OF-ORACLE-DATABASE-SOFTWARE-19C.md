### **After the complete installation of OEL (Oracle Enterprise Linux) 7.9**
### **Go to ‘Devices’ and select ‘Insert Guest Additions CD images’**

<img width="675" height="376" alt="image" src="https://github.com/user-attachments/assets/2ea5c809-e1fe-4147-a255-82028fac6814" />

### **Click on ‘Run'**

<img width="615" height="441" alt="image" src="https://github.com/user-attachments/assets/3c3f8d1a-5851-4968-87e0-a2a1eb4f4177" />

### **Wait for the process to end and hit Enter.**

<img width="683" height="561" alt="image" src="https://github.com/user-attachments/assets/89a0f898-513c-42f1-9fc9-e05eae175a81" />

### **Again, go to the ‘Devices’ menu and:**

**• Choose ‘bidirectional’ option in ‘drag and drop’ segment.**

**• Choose ‘bidirectional’ option in ‘shared clipboard’ segment.**

<img width="711" height="409" alt="image" src="https://github.com/user-attachments/assets/da4e112f-4f6f-48a6-ba75-5ec6cfe6f67c" />

<img width="719" height="419" alt="image" src="https://github.com/user-attachments/assets/a20ae4a9-4c64-4a04-8aa1-6f608f90eecd" />

### **Now open a terminal and restart your machine.**

**init 6 – For rebooting your VM**

**init 0 – For Shutting down your VM**

<img width="658" height="484" alt="image" src="https://github.com/user-attachments/assets/aef299ee-0ef1-4080-ba6e-4b04790cff74" />

<img width="648" height="361" alt="image" src="https://github.com/user-attachments/assets/bbb014ed-b03c-4d36-8da4-00f8588d9cfd" />

### **Now login to your machine and:**

### **Get to the ‘Devices’ menu again** 

**• Choose ‘Shared folders settings’ in the ‘Shared Folders’ option.**

<img width="620" height="494" alt="image" src="https://github.com/user-attachments/assets/d2643fc3-ad45-4ae3-bea2-60caf0e88479" />

<img width="695" height="409" alt="image" src="https://github.com/user-attachments/assets/b3e3a802-cdbb-449a-8f95-83f7d1d37b5b" />

### **Now click on ‘+folder’ Icon.**

### **Select the software from the location and check on**

### **AUTOMOUNT & MAKE PERMANENT**

<img width="720" height="521" alt="image" src="https://github.com/user-attachments/assets/60db40a9-19df-43ae-bad5-7db1707d741b" />

### **Enable the wired for internet connectivity.**

<img width="720" height="198" alt="image" src="https://github.com/user-attachments/assets/ef6544cc-34bd-431f-9c82-e38dfd6252e2" />

### **Login with “root” user.**

### **Now check the connection by using ‘ping google.com’**

### **Open the link given below and find the command as shown below**

https://oracle-base.com/articles/19c/oracle-db-19c-installation-on-oracle-linux-7

<img width="719" height="268" alt="image" src="https://github.com/user-attachments/assets/01e254c8-916c-4979-b198-dcd2463d6416" />

### **Set the password for the “oracle” user.**

### **Set secure Linux to “permissive” by editing the "/etc/selinux/config " file, making sure the SELINUX flag isset as follows.**

<img width="693" height="216" alt="image" src="https://github.com/user-attachments/assets/5ae523f7-f838-4009-988b-2ef7b78b6b99" />

<img width="696" height="328" alt="image" src="https://github.com/user-attachments/assets/012e875a-74ac-41ad-8cbc-1fc47bb30fde" />

### **Find the commands from the above link and execute them as follows:**

<img width="689" height="163" alt="image" src="https://github.com/user-attachments/assets/6462f5b3-8f9b-4252-86d0-34e26b03b623" />

### **Use command to select the location of the software: ‘ df -h ’**

<img width="720" height="482" alt="image" src="https://github.com/user-attachments/assets/f6cd17a0-96e5-4a81-be89-b2af6ba3aac0" />


### **• Copy the LINUX.X64_193999_db_home.zip file to the destined location as given below.**

### **• As well as change the ownership and mod for directory ‘/u01’ and ‘/u02’.**

<img width="720" height="130" alt="image" src="https://github.com/user-attachments/assets/f83ef467-a694-44d0-aba8-f5d3a11c5876" />

### **Now switch the user from ‘root’ to ‘oracle’ and unzip the .zip file that is copied in the new location.**

<img width="719" height="185" alt="image" src="https://github.com/user-attachments/assets/e2f2f25a-4b63-44b2-924e-2ef7c6dff59f" />

### **Now run the Run Installer file : “ ./runInstaller ”**

<img width="1281" height="615" alt="image" src="https://github.com/user-attachments/assets/8ce6f75d-6830-4def-bf1d-36b8fec61b4b" />

### **Select on: ‘Setup software only’. Click Next**

<img width="720" height="475" alt="image" src="https://github.com/user-attachments/assets/03adc722-3f39-4f05-9917-c628a150bf00" />

### **Select “Single instance database installation” option and click Next.**

<img width="701" height="539" alt="image" src="https://github.com/user-attachments/assets/4df8d692-1a51-4fdf-bc94-1713d29f33a5" />

### **Select ‘Enterprise Edition’ & Click on Next.**

<img width="700" height="517" alt="image" src="https://github.com/user-attachments/assets/a58d24e7-14e7-4bc3-93da-918f32ac46d2" />

### **Click on Next.**

<img width="702" height="533" alt="image" src="https://github.com/user-attachments/assets/6a05e60a-6f41-49c7-b16f-83558bb1bcd0" />

### **Click on Next again.**

<img width="648" height="506" alt="image" src="https://github.com/user-attachments/assets/44b56c31-a3cc-47f2-a665-8e8c7a1a58cb" />

### **Click on Next again.**

<img width="682" height="505" alt="image" src="https://github.com/user-attachments/assets/7180dc10-0bd4-497a-bf8e-501b3d5b34b2" />

### **Check ‘Automatically run configuration scripts’ and provide the password for ‘root’ user .Click Next.**

<img width="720" height="537" alt="image" src="https://github.com/user-attachments/assets/d0952c31-77d3-4c1d-921f-41024b8afc98" />

### **Check IGNORE ALL & Click on Next.**

<img width="719" height="511" alt="image" src="https://github.com/user-attachments/assets/50872b98-c2c1-44f4-a08d-5d95f951cead" />

### **Click on ‘Yes’.**

<img width="720" height="513" alt="image" src="https://github.com/user-attachments/assets/6e89193b-ff44-43f3-aa27-980239411198" />

### **Click INSTALL.**

<img width="720" height="558" alt="image" src="https://github.com/user-attachments/assets/c6e885de-63ae-4fb4-a321-bd8d40a95d36" />

### **Now the following screen will appear & it will take time to install the  software.**

<img width="720" height="548" alt="image" src="https://github.com/user-attachments/assets/f5d420ac-290b-44e9-8ece-20158a01e849" />

### **Click on ‘Yes’.**

<img width="699" height="481" alt="image" src="https://github.com/user-attachments/assets/428a4a9d-0429-4dde-aad4-f1a997c2c2b2" />

### **Now select ‘CLOSE’.**

<img width="720" height="542" alt="image" src="https://github.com/user-attachments/assets/aed96707-ae22-48d7-8817-9ab98585ef95" />

### **Run the following highlighted scripts as shown below .**

**• Open a New Terminal**

**• Login as ROOT user**

**• Run the scripts**

<img width="720" height="546" alt="image" src="https://github.com/user-attachments/assets/012372eb-08e6-4cfa-9f70-cf976e7ef028" />


