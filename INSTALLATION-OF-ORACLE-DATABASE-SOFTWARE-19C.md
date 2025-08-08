### **After the complete installation of OEL (Oracle Enterprise Linux) 7.9**
### **Go to ‘Devices’ and select ‘Insert Guest Additions CD images’**

### **Click on ‘Run'**

### **Wait for the process to end and hit Enter.**

### **Again, go to the ‘Devices’ menu and:**

**• Choose ‘bidirectional’ option in ‘drag and drop’ segment.**

**• Choose ‘bidirectional’ option in ‘shared clipboard’ segment.**

### **Now open a terminal and restart your machine.**

**init 6 – For rebooting your VM**

**init 0 – For Shutting down your VM**

### **Now login to your machine and:**

### **Get to the ‘Devices’ menu again** 

**• Choose ‘Shared folders settings’ in the ‘Shared Folders’ option.**

### **Now click on ‘+folder’ Icon.**

### **Select the software from the location and check on**

### **AUTOMOUNT & MAKE PERMANENT**

### **Enable the wired for internet connectivity.**

### **Login with “root” user.**

### **Now check the connection by using ‘ping google.com’**

### **Open the link given below and find the command as shown below**

https://oracle-base.com/articles/19c/oracle-db-19c-installation-on-oracle-linux-7

### **Set the password for the “oracle” user.**

### **Set secure Linux to “permissive” by editing the "/etc/selinux/config " file, making sure the SELINUX flag isset as follows.**

### **Find the commands from the above link and execute them as follows:**

### **Use command to select the location of the software: ‘ df -h ’**

### **• Copy the LINUX.X64_193999_db_home.zip file to the destined location as given below.**

### **• As well as change the ownership and mod for directory ‘/u01’ and ‘/u02’.**

### **Now switch the user from ‘root’ to ‘oracle’ and unzip the .zip file that is copied in the new location.**

### **Now run the Run Installer file : “ ./runInstaller ”**

### **Select on: ‘Setup software only’. Click Next**

### **Select “Single instance database installation” option and click Next.**

### **Select ‘Enterprise Edition’ & Click on Next.**

### **Click on Next.**

### **Click on Next again.**

### **Click on Next again.**

### **Check ‘Automatically run configuration scripts’ and provide the password for ‘root’ user .Click Next.**

### **Check IGNORE ALL & Click on Next.**

### **Click on ‘Yes’.**

### **Click INSTALL.**

### **Now the following screen will appear & it will take time to install the  software.**

### **Click on ‘Yes’.**

### **Now select ‘CLOSE’.**

### **Run the following highlighted scripts as shown below .**

**• Open a New Terminal**

**• Login as ROOT user**

**• Run the scripts**