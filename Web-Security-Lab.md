# Activities

## XSS

### File Upload XSS

<img width="341" height="139" alt="image" src="https://github.com/user-attachments/assets/56daedec-adfb-49e9-94a6-5a9721f99612" />

First, I created a script to upload to Gruyere through an HTML file.

<img width="2521" height="296" alt="image" src="https://github.com/user-attachments/assets/2a5c20d6-56dd-46a3-ae12-1809c493b7d1" />

My HTML file was uploaded at this URL.

<img width="2559" height="606" alt="image" src="https://github.com/user-attachments/assets/37843a05-390c-484d-8480-3e7069591e8c" />

Once the user visited this page, my script could be executed.

### Reflected XSS

With reflected XSS, you can execute script through the URL.


<img width="2556" height="321" alt="image" src="https://github.com/user-attachments/assets/5606a546-ce1d-4fe1-be82-02ad37181479" />


<img width="2559" height="178" alt="image" src="https://github.com/user-attachments/assets/e9444f2c-8557-430f-b06c-dc038bb7b9a4" />


<img width="2559" height="571" alt="image" src="https://github.com/user-attachments/assets/0836cdae-cad9-49e7-a22f-c81623a7950e" />

### Stored XSS

Stored XSS allows me to embed a script within a snippet on the website.


<img width="260" height="71" alt="image" src="https://github.com/user-attachments/assets/ab2d6a3d-fe73-49af-8d2e-064b6a71bc12" />


<img width="565" height="121" alt="image" src="https://github.com/user-attachments/assets/ce557f13-190f-4c2a-9037-f2163bca1698" />

When the user hovers the mouse over the snippet title, it will execute my script.

<img width="2555" height="559" alt="image" src="https://github.com/user-attachments/assets/318ec601-6a8d-4dd3-8b26-54a63e62b2e6" />


## Client-State Manipulation

### Elevation of Privilege


<img width="479" height="48" alt="image" src="https://github.com/user-attachments/assets/f1350a98-52bb-48c5-8a6a-b92ab3ee74af" />

I've given my account admin privileges on Gruyere.

## Cross-Site Request Forgery (XSRF)

### XSRF Challenge

Here, I load my script into the user icon, allowing it to delete the end user's snippets as soon as the image is loaded onto their webpage.

<img width="716" height="43" alt="image" src="https://github.com/user-attachments/assets/e3e1d244-af0a-48c5-b6aa-e631d7665186" />


<img width="2557" height="577" alt="image" src="https://github.com/user-attachments/assets/922bac6d-480b-4729-b181-17c3584a59b2" />

