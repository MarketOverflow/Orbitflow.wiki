Lead API can be used to submit a lead to Orbitflow for processing/selling. The resource is secured using Http Basic Auth. 

URL: https://orbitflow.com.au/api/lead

### [Authentication](https://github.com/MarketOverflow/Orbitflow/wiki/Authentication)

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
   "monthlyIncome": 6000,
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
| employmentStatus     | string  | **Required.**<br>Values:<br>Full Time<br>Part Time<br>Self-Employed<br>Centrelink<br>Unemployed<br>Casual |
| employmentDuration   | string  | **Required.**<br>Values:<br>Less than 3 months<br>3 months to 1 year<br>More than 1 year |
| employerName         | string  | Optional if Employment Status is Centrelink or Unemployed, otherwise required                  |
| jobTitle             | string  | Optional if Employment Status is Centrelink or Unemployed, otherwise required                |
| monthlyIncome        | decimal | Optional if Employment Status is Centrelink or Unemployed, otherwise required                 |
| paymentFrequency     | string  | Optional if Employment Status is Centrelink or Unemployed, otherwise required <br>Values:<br>Weekly<br>Fortnightly<br>Monthly |
| paymentMethod        | string  | Optional if Employment Status is Centrelink or Unemployed, otherwise required <br>Values:<br>Direct Deposit<br>Paper Cheque |
| nextPayDateUtc       | date    | Optional if Employment Status is Centrelink or Unemployed, otherwise required <br> See conditional on employment section.                 |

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

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Success Response
```json
{
   "data":{
      "leadId":17,
      "offers":{
         "loanAmount":300,
         "lenderResult":[
            {
               "name":"Jacaranda SACC",
               "loanAmount":"$2,100 - $10,000",
               "loanTerm":"1 - 2 years ",
               "interestRate":"From 12% p.a.",
               "comparisonRate":"From 17.44%",
               "decimalComparisonRate":17.44,
               "decimalInterestRate":12,
               "decimalLoanAmount":2100,
               "decimalLoanTerm":1,
               "securedLoanOption":true,
               "disclaimer":"This comparison rate is true only for the examples given and may 
not include all fees and charges. Different terms, fees or other loan amounts might result in a different comparison rate with the lender that finances your loan.",
               "criteria":[
                  "Requested Loan Amount",
                  "Minimum Age",
                  "Minimum Credit Score",
                  "Minimum Length of Employment",
                  "Purpose of Loan"
               ],
               "links":[
                  {
                     "href":"https://localhost:4455/api/lead/offers?LeadId=MTc&LenderId=MQ",
                     "rel":"lead_post_offer",
                     "method":"POST"
                  }
               ]
            }
         ]
      },
      "links":[
         {
            "href":"https://localhost:4455/offers?lead=MTc",
            "rel":"lead_offers",
            "method":"GET"
         }
      ]
   },
   "errors":[
      
   ],
   "status":"Success",
   "statusCode":"0"
}
```
| Parameter                                        | Data Type | Description                                                                             |
|--------------------------------------------------|-----------|-----------------------------------------------------------------------------------------|
| data                                             | object    | the container of the response value                                                     |
| data.leadId                                      | int       | lead ID for reference                                                                   |
| data.offers                                      | object    | the containers of offers response                                                       |
| data.offers.loanAmount                           | int       | the loan amount                                                                         |
| data.offer.lenderResult                          | array     | list of lenders and their loan informations                                             |
| data.offer.lenderResult[].name                   | string    | name of lender                                                                          |
| data.offer.lenderResult[].loanAmount             | string    | range of loan amount                                                                    |
| data.offer.lenderResult[].loanTerm               | string    | loan terms                                                                              |
| data.offer.lenderResult[].interestRate           | string    | interest rate                                                                           |
| data.offer.lenderResult[].comparisonR ate        | string    | comparison rate                                                                         |
| data.offer.lenderResult[].decimalCom parisonRate | decimal   | comparison rate                                                                         |
| data.offer.lenderResult[].decimalInter estRate   | decimal   | interest rate                                                                           |
| data.offer.lenderResult[].decimalLoan Amount     | decimal   | loan amount                                                                             |
| data.offer.lenderResult[].securedLoan Option     | bool      | secured loan option                                                                     |
| data.offer.lenderResult[].disclaimer             | string    | disclaimer                                                                              |
| data.offer.lenderResult[].criteria               | array     | list of criteria for loaning                                                            |
| data.offer.lenderResult[].links                  | object    | container of url you can post or navigate to                                            |
| data.offer.lenderResult[].links.href             | string    | url where you can post data to orbitflow in case you want to create your own offer page |
| data.offer.lenderResult[].links.rel              |           | rel                                                                                     |
| data.offer.lenderResult[].links.method           |           | http method                                                                             |
| links                                            | object    | the containers of url you can post or navigate to                                       |
| links.href                                       | string    | url of offer page in case you want to use orbitflow offer page                          |
| links.rel                                        | string    | rel                                                                                     |
| links.method                                     | string    | http method                                                                             |
| errors                                           | array     | error messages if any                                                                   |
| status                                           | string    | status of the request                                                                   |
| statusCode                                       | string    | status code if applicable                                                               |

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. Validation Error Response
```json
{
   "data":null,
   "errors":[
      "First name is required."
      "LoanReason is invalid."
   ],
   "status":"Error",
   "statusCode":"99"
}
```
When id parameters are invalid.
```json
{
   "data":null,
   "errors":[
      "Invalid id."
   ],
   "status":"Error",
   "statusCode":"99"
}
```
When the data is already submitted to the lender.
```json
{
   "data":null,
   "errors":[
      "We're already in the process of submitting your data to this lender. We'll notify you when this is completed.."
   ],
   "status":"Error",
   "statusCode":"99"
}
```

When updating the loan amount is not allowed for the client
```json
{
   "data":null,
   "errors":[
      "Update loan amount not allowed."
   ],
   "status":"Error",
   "statusCode":"99"
}
```


| Parameter   | Data Type | Description                         |
|-------------|-----------|-------------------------------------|
| data        | object    | the container of the response value |
| errors      | array     | error messages if any               |
| status      | string    | status of the request               |
| statusCode  | string    | status code if applicable           |

### Conditional on employment
If employment status is unemployed or centerlink, parameter is optional, otherwise it's required.

### Update loan amount
After submitting a lead, you can get new offers by updating the loan amount.

URL: "api/lead/updateloanamount"

```json
{
   "leadId": 1,
   "loanAmount": 20
}
```
| Parameter  | Data type | Description             |
|------------|-----------|-------------------------|
| leadId     | integer   | id of the existing lead |
| loanAmount | integer   |                         |

See response section for references.

### Status Codes
| Status Code | Description       |
|-------------|-------------------|
| 0           | Success           |
| 99          | Error             |