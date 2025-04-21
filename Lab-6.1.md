# Netplan Configuration for Ubuntu Systems in Environment
![image](https://github.com/user-attachments/assets/4d8bf7d5-d56e-4804-81ce-1a1f80ead31a)
![image](https://github.com/user-attachments/assets/ef0091e5-3af7-4bd9-b04e-ab3f15fb7b60)
![image](https://github.com/user-attachments/assets/74a1b22e-0bdf-480d-be24-08be3f7189de)

# Passwordless User Creation
* Can be done in two ways
> * Can be done by removing password from created user (passwd -d)
> * Can be done by creating user and just not adding password

# Port Forwarding
* nat destination rule on Vyos
![image](https://github.com/user-attachments/assets/4e86037b-938f-4d6d-955e-831ef88e4a3b)

# Key based ssh
* create key on traveler
* scp to jump (may need to have firewall rule there)
* transfer key to .ssh/authorized_keys file