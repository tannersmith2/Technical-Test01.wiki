## JavaScript Test
Our Company operates distribution centres in two countries, Canada and the United States, operating in two time zones, Eastern Daylight (Toronto and Lancaster) and Mountain Standard (Phoenix).  When Sales Orders are finalized in NetSuite we tag each order with an text attribute "Expected Fulfillment Timestamp", which is stored on the Sales Order as a UTC timestamp.  Using the business logic set out below, please implement a module with one top level public function called "setExpectedFulfillmentTimestamp" that computes the appropriate timestamp.  You are free to implement the function signature as you choose.

## Business Logic
The Expected Fulfillment Timestamp is determined by the sales channel of the order - "Retail" orders are set to 3:00pm EDT and "Wholesale" orders are set to 8:00pm EDT. 
Orders finalized after their sales channels respective cutoff are set to the cutoff of the next business day.
The Canadian distribution centre works Monday-Saturday, while the two US distribution centres work Monday-Friday.

## Expected Interface
Your public interface should return the timestamp to store on the record.  It will be invoked in the following manner:
var expectedFulfillmentTimestamp = setExpectedFulfillmentTimestamp(...);

## Evaluation
You should submit your module as a single JavaScript file called "fulfillmentSLA.js".  It will be tested using Mozilla Firefox and should be compliant with standard ECMAScript 2015, available in all major browsers.   It should have no external dependencies beyond the JavaScript standard library. 