## Wikidata REST API

Base url: https://www.wikidata.org/w/rest.php/wikibase/v0

Swagger: https://doc.wikimedia.org/Wikibase/master/js/rest-api/

To make authenticated requests against the Wikibase REST API for Wikidata, you must first set up an OAuth 2.0 client (formerly known as "consumer").

Once the OAuth 2.0 is set up you can start using this REST API
![image](https://github.com/bounswe/bounswe2024group8/assets/75091412/8aa7a28b-4389-40a6-bc30-472b87c6a701)



# Wikidata API

## Wikidata API VS Wikipedia API
While the Wikipedia API allows you to query the content that you find on the actual Wikipedia page, the Wikidata API allows you to query the data behind that is used to build content across the MediaWiki organisation (wikitravel, wikipedia, wikispecies, etc.).

So, with the Wikidata API, you can, in a way query the Wikipedia content, but with wikipedia, you may not be able to query some of the data in wikidata.


You can test some endpoints in this Sandbox: https://www.wikidata.org/wiki/Special:ApiSandbox#action=wbsearchentities&search=alphabet&language=en

Example request: https://www.wikidata.org/w/api.php?action=wbsearchentities&format=json&search=Google&language=en

## Two main action types:

### Wbsearchentities:
The wbsearchentities searches for entities using labels and aliases. This helps you to discover the entity ID using free text.
For example, using the search term “Google” to find that it’s entity ID is Q9366.


### Wbgetentities:
The wbgetentities action helps you get the data for the Wikibase entities for which you know the ID.
This helps you query all the data available for a given wikidata ID.
The wikidata ID is either found with the Wbsearchentities API, or in the URL or the title of the Wikidata page.


Ref:
https://www.wikidata.org/wiki/Wikidata:REST_API

https://www.jcchouinard.com/wikidata-api-python/#:~:text=The%20Wikidata%20API%20is%20an%20Open%20API%20that%20allows%20you,required%20and%20in%20which%20format.