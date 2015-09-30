# Welcome to the Ap-Transport-API wiki!
### The api currently supports three operations
1. Get Vehicle Details - `\details?regno=[regno of vehicle]`
2. Get NOC(No Objection Certificate) `\noc?regno=[regno of vehicle]`
3. Get Road Tax Details `\tax?regno=[regno of vehicle]`

All the requests methods are `GET` with `regno` = [regno of vechicle]

The response type is `json` with required fields.

**Query**: `http://transportapi.herokuapp.com/details?regno=AP21G5036`

**Response**: 

`
{  
  "regno": "AP21G5036",  
  "fueltype": "PETROL",  
  "ownername": "MALLIKARJUNA REDDY  R",  
  "vehicleclass": "MOTOR CYCLE",  
  "mfgdate": "01/10/2001",  
  "makerclass": "TVS XL SUPER",  
  "aadhaar": ""  
}  
`