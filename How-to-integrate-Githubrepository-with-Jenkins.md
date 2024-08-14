## Github with jenkins
### Step
1. Issuance of token on Github
2. install Jenkins
3. setting Github Server
4. Jenkins item and Environment setting

### Issuance of token on Github
- Github main page -> Settings -> Developer setting -> Personal access token -> Generate new token
- Writing the token name, expire date setting -> Generate token
- **！Please note your token, You can't verify your token code again！**

### Install Jenkins
- [Official Documentation link](https://www.jenkins.io/doc/book/installing/linux/)
- You can also verify How to install jenkins on your device

### Jenkins plugin
- Access Jenkins 
![스크린샷 2024-08-14 오후 12 55 04](https://github.com/user-attachments/assets/bd80fc50-3e8f-447c-8222-9d291aa97fef)

![스크린샷 2024-08-14 오후 12 56 33](https://github.com/user-attachments/assets/f469143c-fc79-4ba1-8a8d-fd4ba78b3e87)

- Available plugin -> Github Integration Plugin check and then install

### Jenkins Credential setting for 'github access'
![image](https://github.com/user-attachments/assets/5a653938-f200-4fbf-846b-cbf9f4920c51)

![image](https://github.com/user-attachments/assets/c66d911d-6d87-48c8-a8c0-4a64bae4f0d3)
- Domain -> add credential

![image](https://github.com/user-attachments/assets/612191f2-dbce-42ba-9941-91bc39724bee)

- Make the credential like that.
- Kind : Secret text scope. 
- Secret is your github token.

### Create another credential for 'github account'
![image](https://github.com/user-attachments/assets/2448dbcb-0c6f-4d42-806a-fc008b4e2280)
- Kind : Username with password
- Scope: global
- Username: your github account. It's not your github email. please write your exact github account name(nickname)
- Password: your github password.


### Setting github server
![image](https://github.com/user-attachments/assets/545600c0-df95-4cb2-9a63-8b04a625a0c2)
![image](https://github.com/user-attachments/assets/280b1e58-cd73-4823-a121-36129b700fe8)

### Setting jenkins item
![image](https://github.com/user-attachments/assets/fd5ad6c5-4fc7-4f99-a526-eef320eb349e)
![스크린샷 2024-08-14 오후 1 18 16](https://github.com/user-attachments/assets/7d34f1e4-ced9-4985-9c5d-17344fbd3eb1)
![image](https://github.com/user-attachments/assets/dc738a11-35e2-4544-94e0-2817ae1b82a1)
![image](https://github.com/user-attachments/assets/d9539f54-1d36-4151-9ef8-ec2d93f2df56)

### Setting github webhook
- Access your repository -> setting -> webhooks
![image](https://github.com/user-attachments/assets/5b9ce885-9eca-4395-a0f5-0b40fb3a6d2c)

**You should write /github-webhook/ after your jenkins server URL.**
and You can also take static jenkins server URL by ngrok.
You don't use 'localhost' address 


