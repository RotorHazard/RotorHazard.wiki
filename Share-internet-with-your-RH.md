# How to share your internet connection with RotorHazard on Win7/10
RH connected by cable and Internet is available by WiFi/4G LTE USB Modem/Mobile Phone through USB or WiFi

1. Connect to the network with internet access.

    To check it try: Win-R->cmd->Enter->ping 8.8.8.8->Enter

    Press Ctrl-C to interrupt

    ![photo_2024-12-19_20-15-31](https://github.com/user-attachments/assets/be21039f-c652-4a09-93f9-84faa32c0b2b)

2. Turn on RotorHazard, connect it to your computer through LAN cable

3. Win-R->ncpa.cpl->Enter

    For now you can see all your network connections, in my case it is 
    
    -Ethernet Unknown Network(with RotorHazard) and Wireless Network ASUS_RM_5G(WiFi router with Internet)

    ![photo_2024-12-19_20-15-39](https://github.com/user-attachments/assets/dbbf77b5-5bcc-4443-b65e-fe870fe374aa)

4. Right mouse button on connection with Internet and choose Properties
    
    ![photo_2024-12-19_20-15-46](https://github.com/user-attachments/assets/46112cf8-d8a2-4803-9768-bf40eb5e5373)

    Go to Sharing and set Allow for both settings. -> press Ok.
    
    ![photo_2024-12-19_20-15-52](https://github.com/user-attachments/assets/b3cf1228-643e-4379-81a4-748686b6a3c3)

5. After that you can check internet access on your pc again like we did in the beggining
    
    To check it try: Win-R->cmd->Enter->ping 8.8.8.8->Enter

6. Try to ping your RH - ping raspberrypi.local

    ![photo_2024-12-19_20-16-03](https://github.com/user-attachments/assets/b2b70a56-6f10-4e24-bf2b-fdbcb0ca5e37)

7. Connect to RH with ssh, i am using putty.
    
    ![photo_2024-12-19_20-16-14](https://github.com/user-attachments/assets/7efb496e-b5d6-43e9-a4d8-94ee8848ad1e)

8. Check internet access on it by pinging internet website for example.
    
    
    ![photo_2024-12-19_20-16-07](https://github.com/user-attachments/assets/7b4ff124-81cd-4bd5-9235-06727ef9574a)


Well done!