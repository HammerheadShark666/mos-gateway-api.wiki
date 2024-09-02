### Gateway Api (**mos-gateway-api**)
 
&nbsp;  
   
![Gateway Api](https://github.com/user-attachments/assets/0e21570d-740a-4432-ab12-2e925242c6e1)

&nbsp; 

The Gateway Api provides a way to access the endpoints of the six Apis through a singular URL. 
  
The Ocelot Gateway Api project is used to route HTTP requests and authenticate the requests.

When a request is made to the Gateway Api, the request is authenticated with the jwt token, if successful the request is redirected to
the appropriate Api.
 
The Gateway Api is based on .NET 8.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure App Service.
 
### Code

The code for **mos-gateway-api** can be found at [code](https://github.com/HammerheadShark666/mos-gateway-api)
