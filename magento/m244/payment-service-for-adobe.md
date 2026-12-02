payment setting before install
![alt text](image.png)

![alt text](image-1.png)
Go To Payment Service Dashboard
![alt text](image-2.png)

Login Adobe Commerce
![alt text](login-adobe-commerce.png)
Navi to API portal
![alt text](image-3.png)
Get Private key
![alt text](image-4.png)
![alt text](image-5.png)

Go To Commerce Services Connector
`AdminGraphQlServer, ServiceProxy, QueryXml` 这3个模块, 必须被enable
```bash
bin/magento module:enable Magento_GraphQlServer Magento_AdminGraphQlServer Magento_ServiceProxy Magento_QueryXml

bin/magento setup:upgrade --keep-generated

bin/magento cache:flush
```
![alt text](image-6.png)
![alt text](image-7.png)

![alt text](image-8.png)

![alt text](image-9.png)
![alt text](image-10.png)
![alt text](image-11.png)

Go back to Payment Services Dashboard
![alt text](image-12.png)

Start Onboarding Flow
![alt text](image-13.png)
![alt text](image-14.png)
![alt text](image-15.png)
![alt text](image-16.png)

You can customize under `Payment Service` Panel
![alt text](image-17.png)
Or under `Payment Method` Panel as always.

![alt text](image-18.png)

![alt text](image-19.png)

Buyer Experience
![alt text](image-20.png)
![alt text](image-21.png)
![alt text](image-22.png)
![alt text](image-23.png)
![alt text](image-24.png)
![alt text](image-25.png)

![alt text](image-26.png)