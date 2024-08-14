### install ngrok and Create account
[Download link](https://dashboard.ngrok.com/get-started/setup/linux)
- Then create your account

### Take your authtoken
- If you create your ngrok account successfully, You would be able to take authtoken

![image](https://github.com/user-attachments/assets/21d4e0f5-bb17-4ebc-9511-5640016946de)

- Type this code on your device's terminal

### take static address
![스크린샷 2024-08-14 오후 2 05 19](https://github.com/user-attachments/assets/07b564dc-1d5b-4726-9537-76521989cdc6)
![image](https://github.com/user-attachments/assets/b67b144c-ecd7-49f6-8909-3190e82cd173)
- Click 'New domain' Then you can take your static address.

### Execute Jenkins server as static address
```
ngrok http --domain=your_static_domain your_jenkins_port
```

