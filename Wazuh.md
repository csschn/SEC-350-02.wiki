# Wazuh Server Installation

1. Use curl on wazuh server to download the correct package, 4.7.
![image](https://github.com/user-attachments/assets/b57f05d5-748c-4fd7-a14a-003f702c17fc)

2. From there, you can access the dashboard via a machine within the domain by accessing the ip of the machine wazuh was downloaded on.
![image](https://github.com/user-attachments/assets/1f51dc1f-24c8-43ca-b7ec-0d1fc7edee3c)

3. Log in using the username/password given to you after installation.

4. Create new group called Linux from groups screen.

5. To deploy a new agent, navigate to the agents screen on the Wazuh dashboard and use rpm linux, the ip address of the wazuh server, the group name, the machine name, then use the commands provided by the Wazuh dashboard to install the agent on the desired machine.  

6. After installation, you should be able to see the connected agent on the dashboard.  
![image](https://github.com/user-attachments/assets/1c33eef7-6299-495c-9c0f-08b7978df448)

# Wazuh File Path
![image](https://github.com/user-attachments/assets/524cf896-5101-4c81-a223-7da7b4d8cc0f)

