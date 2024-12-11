## Support:
None of the code posted here comes with any official support from Cisco

## Abbreviations of product names:
* AMP - Secure Endpoint (formerly AMP for Endpoints)
* FP - Secure Firewall Threat Defense Manager (formerly Firepower Management Center)
* INV - Umbrella Investigate
* TG - Secure Malware Analytics (formerly Threat Grid)
* TR - Cisco XDR Investigate
* STW - Secure Network Analytics (formerly Cisco Stealthwatch)
* SX - Cisco XDR
* SXO - Cisco XDR Automate
* UMB - Umbrella
* SPL - Splunk
* TE - Thousand Eyes

## Naming Requirements:
All names are lower case and delimited by - (minus, dec 45, escapde code \x2D)  

Names are broken into 3 sections:  
(product abbreviation) - (level) - (descriptive name)

For example: **tg-04-indicator-to-ips-domains**  

| product abbreviation| level | descriptive name |
| :---: | :---: | :---: |
| tg | 04 | indicator-to-ips-domains |

When two or more products are leveraged the product abbreviations will be in the order the APIs are queried. If the order the APIs are queried does not matter the product abbreviations will be in alphabetical order.

For example: **tg-amp-03-get-samples-add-to-scd**

| product abbreviation| level | descriptive name |
| :---: | :---: | :---: |
| tg-amp | 03 | get-samples-add-to-scd |

## Levels:
**01**: The absolute basics. Each script does exactly one very basic thing with only one product. For example: Queries a single endpoint and prints the response. These are in no way comprehensive, they do not explore every possible parameter for a given endpoint. They will typically include the minimum number parameters for a given endpoint. 

**02**: These scripts do something with the data returned from the 01 scripts. They will only use one product. These scripts are built ontop / are an extension of the 01 scripts. Most frequently these are showing the logic required to parse out one specific element from the returned JSON.

**03**: Scripts that combine multiple 01 and 02 elements with as little extra code as possible, typically ignoring best practices (functions, line length, etc...) to increase readability. Often the absolute basics of a use case. The scripts may combine APIs from multiple products.

**04**: Scripts that do a thing or solve a use case. May be an extension of an 03 script or may be a stand alone script. May include functions, use config files, classes, etc. Will have been run against pylint. It may be compound queries against a single product API or leverage multiple product APIs.

**05**: ‘Mature’ scripts that have error handling, use the logging framework, may use a configuration file. These are examples of how to do something in production. They have a specific purpose and output. While they do not have an official support are considered production ready.


