## Lead API
Lead API can be used to submit a lead to Orbitflow for processing/selling. The resource is secured using Http Basic Auth. 

URL: https://orbitflow.com.au/api/lead

### Authentication
Authentication is performed via Http Basic Auth. Provide your credentials by using base64 encoding of username and password joined by a single colon. This value must be supplied in the request header “Authorization: Basic <credentials>”. 

Example Credentials: Username: {yourusername} Password: {yourpassword}

Request Header: Authorization: Basic eW91cnVzZXJuYW1lOnlvdXJwYXNzd29yZA==

### Sample Parameters
```json
{
   "loanAmount":300,
   "loanReason":"Travel/Holiday",
   "isSecured":true,
   "honorific":"Mr",
   "firstName":"John",
   "lastName":"Doe",
   "dateOfBirth":"1989-11-27",
   "mobileNumber":"0412345678",
   "homeNumber":"0412345678",
   "email":"user@example.com",
   "driversLicenseNumber":"A123456",
   "address":"1A 13 Street City, QLD 4000",
   "streetNumber":"13",
   "street":"Street",
   "unitNo":"1A",
   "city":"City",
   "stateCode":"QLD",
   "postCode":"4000",
   "moveInStartDateUtc":"2020-01-01",
   "homeOwnershipStatus":"Own",
   "employerName":"Overflow",
   "jobTitle":"SSE",
   "employmentStatus":"Part time",
   "employmentDuration":"More than 1 year",
   "paymentFrequency":"Weekly",
   "paymentMethod":"Cash",
   "nextPayDateUtc":"2020-11-30"
}
```

### Parameters
| Parameter             | Data Type  | Description                                   |
|-----------------------|------------|-----------------------------------------------|
| loanAmount            | int        | **Required.**                                     |
| loanReason            | string     | **Required.**<br>Values:<br>Business Expenses<br>Car Maintenance/Rego<br>Repaying Existing Debt<br>Child/Dependent Related Expenses<br>Education & Training<br>Entertainment/Leisure/Gifts<br>Everyday Living<br>Home Improvements/Goods/Furniture<br>Luxury Purchase<br>Medical/Dental<br>Mortgage/Rent/Bond<br>Personal Care<br>Travel/Holiday<br>Utilities(e.g.electricity, phone, Internet)<br>Other                                  |
| isSecured             | boolean    | **Required.**                                     |
| honorific             | string     | Optional.<br>Values:<br>Mr<br>Ms<br>Mrs<br>Miss<br>                                     |
| firstName             | string     | **Required.**                                     |
| lastName              | string     | **Required.**                                     |
| dateOfBirth           | date       | **Required.**                                     |
| mobileNumber          | string     | **Required.**                                     |
| homeNumber            | string     | Optional.                                     |
| email                 | string     | **Required.**                                     |
| driversLicenseNumber  | string     | Optional.                                     |
| address               | string     | **Required.**                                     |
| streetNumber          | string     | Optional.                                     |
| street                | string     | **Required.**                                     |
| unitNo                | string     | Optional.                                     |
| city                 | string  | **Required.**                  |
| stateCode            | string  | **Required.**<br>Values:<br>QLD<br>NSW<br>SA<br>TAS<br>VIC<br>WA<br>NT<br>ACT                  |
| postCode             | int     | **Required.**                  |
| moveInStartDateUtc   | date    | Optional.                  |
| homeOwnershipStatus  | string  | **Required.**<br>Values:<br>Rent<br>Own<br>Living with Friends/Family |
| employerName         | string  | Optional.                  |
| jobTitle             | string  | Optional.                  |
| employmentStatus     | string  | **Required.**<br>Values:<br>Full Time<br>Part Time<br>Self-Employed<br>Centrelink<br>Unemployed<br>Casual |
| employmentDuration   | string  | Optional.<br>Values:<br>Less than 3 months<br>3 months to 1 year<br>More than 1 year |
| paymentFrequency     | string  | Optional.<br>Values:<br>Weekly<br>Fortnightly<br>Monthly |
| paymentMethod        | string  | Optional.<br>Values:<br>Direct Deposit<br>Paper Cheque |
| nextPayDateUtc       | date    | Optional.                  |

### Possible Responses
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A. If the lead submitted do not include bank statements
```json
{
   "data":{
      "links":{
         "href":"https://linktobankstatement?param=123",
         "rel":"lead_bankstatement",
         "method":"GET"
      }
   },
   "errors":[
      
   ],
   "status":"Success",
   "statusCode":"0"
}
```
| Parameter     | Data Type | Description                                       |
|---------------|-----------|---------------------------------------------------|
| data          | object    | the container of the response value               |
| links         | object    | the containers of url you can post or navigate to |
| links.href    | string    | url of the bank statement page                    |
| links.rel     | string    | rel                                               |
| links.method  | string    | http method                                       |
| errors        | array     | error messages if any                             |
| status        | string    | status of the request                             |
| statusCode    | string    | status code if applicable                         |

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;B. If the lead submitted have bank statements
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Decline Response
```json
{
   "data":{
      "leadId":14,
      "offers":{
         "loanAmount":300,
         "lenderResult":[            
         
         ]
      },
      "links":{
         "href":"https://linktodeclineofferpage?param=123",
         "rel":"lead_offers",
         "method":"GET"
      }
   },
   "errors":[
      
   ],
   "status":"Success",
   "statusCode":"0"
}
```
| Parameter                | Data Type | Description                                             |
|--------------------------|-----------|---------------------------------------------------------|
| data                     | object    | the container of the response value                     |
| data.leadId              | int       | lead ID for reference                                   |
| data.offers              | object    | the containers of offers response                       |
| data.offers.loanAmount   | int       | the loan amount                                         |
| data.offer.lenderResult  | array     | list of lenders and their loan informations             |
| links                    | object    | the containers of url you can post or navigate to       |
| links.href               | string    | url of offer page where you can change your loan amount |
| links.rel                | string    | rel                                                     |
| links.method             | string    | http method                                             |
| errors                   | array     | error messages if any                                   |
| status                   | string    | status of the request                                   |
| statusCode               | string    | status code if applicable                               |