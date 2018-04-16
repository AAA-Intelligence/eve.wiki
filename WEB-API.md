# Introduction

Welcome to the EVE Wiki, the Chat-Bot API! This documentation should help you familiarise yourself with the resources available and how to consume them with HTTP requests. Read through the getting started section before you dive in. Most of your problems should be solved just by reading through it.

# Getting Started

Let's make our first API request to the EVE API!
Open up a terminal and use curl or httpie to make an API request for a resource. In the example below, we're trying to get all Profile Images possible for a Bot:

```sh
http eve.de//getImages?sex=0
```
Here is the response we get:
```json
[{"ImageID":26,"Gender":0,"Path":"/static/botimages/male001.png"},{"ImageID":27,"Gender":0,"Path":"/static/botimages/male002.png"},{"ImageID":28,"Gender":0,"Path":"/static/botimages/male003.png"},{"ImageID":29,"Gender":0,"Path":"/static/botimages/male004.png"},{"ImageID":30,"Gender":0,"Path":"/static/botimages/male005.png"},{"ImageID":31,"Gender":0,"Path":"/static/botimages/male006.png"},{"ImageID":32,"Gender":0,"Path":"/static/botimages/male007.png"},{"ImageID":33,"Gender":0,"Path":"/static/botimages/male008.png"},{"ImageID":34,"Gender":0,"Path":"/static/botimages/male009.png"},{"ImageID":35,"Gender":0,"Path":"/static/botimages/male010.png"},{"ImageID":36,"Gender":0,"Path":"/static/botimages/male011.png"},{"ImageID":37,"Gender":0,"Path":"/static/botimages/male012.png"},{"ImageID":38,"Gender":0,"Path":"/static/botimages/male013.png"},{"ImageID":39,"Gender":0,"Path":"/static/botimages/male014.png"},{"ImageID":40,"Gender":0,"Path":"/static/botimages/male015.png"},{"ImageID":41,"Gender":0,"Path":"/static/botimages/male016.png"},{"ImageID":42,"Gender":0,"Path":"/static/botimages/male017.png"},{"ImageID":43,"Gender":0,"Path":"/static/botimages/male018.png"},{"ImageID":44,"Gender":0,"Path":"/static/botimages/male019.png"},{"ImageID":45,"Gender":0,"Path":"/static/botimages/male020.png"},{"ImageID":46,"Gender":0,"Path":"/static/botimages/male021.png"},{"ImageID":47,"Gender":0,"Path":"/static/botimages/male022.png"},{"ImageID":48,"Gender":0,"Path":"/static/botimages/male023.png"},{"ImageID":49,"Gender":0,"Path":"/static/botimages/male024.png"},{"ImageID":50,"Gender":0,"Path":"/static/botimages/male025.png"},{"ImageID":51,"Gender":0,"Path":"/static/botimages/male026.png"},{"ImageID":52,"Gender":0,"Path":"/static/botimages/male027.png"},{"ImageID":53,"Gender":0,"Path":"/static/botimages/male028.png"},{"ImageID":54,"Gender":0,"Path":"/static/botimages/male029.png"},{"ImageID":55,"Gender":0,"Path":"/static/botimages/male030.png"}]
```


### User Registration and Login
"/createUser" 

### create a Bot
"/createBot"

### delete a Bot 
"/deleteBot"

### Get a random Name for the Bot
"/getRandomName"

### Get a random Image for the Bot
"/getRandomImage"

### Get all possible Images for a Bot
"/getImages"

"/ws"