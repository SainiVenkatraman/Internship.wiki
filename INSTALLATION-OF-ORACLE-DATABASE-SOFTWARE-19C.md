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

### **• Copy the LINUX.X64_193999_db_home.zip file to the destined locationas given below.**

### **• As well as change the ownership and mod for directory ‘/u01’ and ‘/u02’.**