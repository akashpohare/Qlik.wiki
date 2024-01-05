The QVF file and sample source file has been added to the code section. You can change the source file as per your requirement. 
Here, I have used the SMTP connector available in the Qlik Web connector package tool.

## Setting up the connection using Web Connector

From the data load editor in the HUB, select "Web File" as data source.

In the URL, provide the base URL of the web connector i.e. - https://dns.domain.com:5555/ and give connection name as "qwc".

Next, login to web connector portal and select "SMTP Connector" from standard connectors list.

Provide the authentication details as shown below:
![image](https://github.com/akashpohare/Qlik/assets/63837561/820f7de7-7224-4dfe-84d0-1800dec40c7e)

Keep HTML and Ignore proxy check box enabled and click on Save Inputs and Run. If authentication is successful, it will return the connection string.

You can use this connection string and replace it in the code, make sure that variables are kept as it.