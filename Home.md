Welcome to the Model-Driven-Prog wiki!

Assessment Hints:

Using pyang tool to list the containers in the ietf-routing module:

\cisco-xe-1693> pyang -f tree .\ietf-routing.yang

The Containers are :

routing-state 

routing

Configure the router you are automating with some example static routes so the Yang data + json data for this config can be viewed using the folowing script :

Run the python script :
RESTCONF GET ietf-routing-routing.py 
to print the JSON data from the RESTCONF GET to the routing instance

The resulting json data is in the yang model format for ietf-routing model and containing the static routing list here we can use this data model to configure the static routes using RESTCONF API calls in a Python script.

For each static route configured in the json data we can configure the destination-prefix, next-hop and the outgoing-interface.

       


