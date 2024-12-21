1. # As a user, I want the API to execute my commands efficiently, with response times of less than 2 seconds for simple queries, ensuring that my interactions with the system are smooth and responsive


![Screenshot (119)](https://github.com/user-attachments/assets/86c5ab10-7072-42cc-8fb9-707502fdd8ac)
![Screenshot (118)](https://github.com/user-attachments/assets/221cf07f-5954-42b8-b2dc-ead40b66b6e3)

Application was under stress-test by JMeter with 10 users configured simultaniously to perform simple queries, e.g. Get-ADUser. As You can see on the sreenshots, application did not pass the test. That leads to future work on the application design. 

2. # As a user, I want the system to handle at least 100 API requests per minute without delays so that I can rely on it during peak usage times. 

Application was under stress-test where it was loaded 100+ API requests per minute. As You can see on the sreenshots, application did not pass the test. That leads to future work on the application design. 

![Screenshot (121)](https://github.com/user-attachments/assets/b08c9eb2-8107-44b6-a807-270097e97ffb)
![Screenshot (120)](https://github.com/user-attachments/assets/e0c0c277-3fb5-4031-8cca-47fd8165b735)
