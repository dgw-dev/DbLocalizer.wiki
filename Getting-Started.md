## Some General Assumptions
The base version of the app makes the assumption that localizable database data has been organized in the following way. Each base content table has a corresponding "Localized" table which stores localized string data and a culture code identifier. Even though this is the design we'll use in the setup example, the application can be customized to work with any Db table design.

See below for the example schema we'll be using to demonstrate how to use the application. 

### Simple Db Schema Design

Lets assume we have a Products table which contains two localizable fields, "ProductName" and "ProductDetails".

![Products Table](https://github.com/user-attachments/assets/b8f2b670-4443-4e9a-9ee3-80a8300c1e16)

We would also have a Localized version of this data stored in a table such as below.

![Products Localized Table](https://github.com/user-attachments/assets/cb07f5cb-fddf-4f9c-93d8-dee84337d41a)

Given the following SQL query, we can easily return the values for our products in any culture that is supported.

## Configuration
### appSettings.Development.json
For the moment lets just change the ConnectionStrings and CorsOrigins values. However before you change the connection string, you will need to configure the _dbCredentials Dictionary in the DbCredentialsManager class, which can be found in the Entities/DAL directory.
So that we don't expose the database username and password in the appSettings file, we store these values in the _dbCredentials Dictionary. These values will be injected when we build the Database objects later. We'll use the example included in the code.

`private readonly Dictionary<string, DbCredentials> _dbCredentials = new Dictionary<string, DbCredentials>()
{
    {
        "LocalizationTest", new DbCredentials() { Username = "TestUser", Password = "@MyTestPassword#"}
    }
};`

Now that you've specified the connectionstring name, username and password values in the DbCredentialsManager class, you can now update the appSettings.Development.json "ConnectionStrings" collection. Be sure to leave the string format placeholders in place of user id and password in your connection string.

`"ConnectionStrings": {
  "LocalizationTest": "Server=localhost;Initial Catalog=LocalizationTest;User Id={0};Password={1};MultipleActiveResultSets=True;TrustServerCertificate=True"
},`

You can also specify the correct development URL for "CorsOrigins". The other settings we will cover later.

### Cultures.json