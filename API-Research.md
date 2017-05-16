# **What is an API?**

API stands for the abbreviation application programming interface. As is already apparent from the term, APIs are essentially interfaces. An interface allows communication and interaction between two systems. In this way, the user is able to communicate with the user via a computer.
However, when APIs are spoken of in the Internet, so-called web service APIs or Web APIs are often meant, interfaces to and from websites and web applications. The best example is twitter api.

# **TWITTER API**
## **How to install and use the Twitter-API**

First you need to go https://apps.twitter.com/ and login with your twitter account. Then you can create an application and get a API key related to that application and our twitter account. Beware consumer key(API key) should never be human readable in your application because people can get the private data in your twitter account with that key.
After we get our key we can start using the API. In this tutorial I will use python and related twitter library. If you are a first time user like me you can easily download the library by using pip package manager or a program like that. For **pip** the related terminal command is gonna be:
```
pip install twitter
```
Here is the detailed documentation about the python twitter library.

https://pypi.python.org/pypi/twitter

After that we have everything to use twitter API in our favorite programming language **Python**. 
##Terminal usage
As well as we can use the API in the program we created, we can directly access the API using our terminal. An example terminal feed is:
```
Hakans-MacBook-Pro:twitterAPI hakansirin$ twitter
Hi there! We're gonna get you all set up to use the Command-Line Tool.

In the web browser window that opens please choose to Allow
access. Copy the PIN number that appears on the next page and paste or
type it here:

Opening: https://api.twitter.com/oauth/authorize?oauth_token=siJNUQAAAAAAAiceAAABWjctXWk

Please enter the PIN: *******

That's it! Your authorization keys have been written to /Users/hakansirin/.twitter_oauth.
@cnnturk RT @CNNTURKSpor Vitoria Guimaraes - Porto: 0-2 (Maç Özeti) https://t.co/IZ3Yf7yC9Y https://t.co/FkpGcZtmFt
@ahmethc RT @turan_karlidag Güzel ifade etmişsiniz elinize sağlık @ahmethc https://t.co/uA5EIv4fqH
@ntv ABD'nin en pahalı üniversiteleri belli oldu https://t.co/hIj64lPFV7 https://t.co/GmsIsqPInn
@cnnturk RT @cnnturktekno Gördüğünüz bu tavşan aslında 'tavşan' değil https://t.co/L5TITt1QEn https://t.co/OOCHqtAZQS
@cnnturk RT @CNNTURKSpor İşte Hamit Altıntop'un yeni takımındaki ilk maçı (Maç Özeti) https://t.co/cQCnsfAj1z https://t.co/cq8CE1tRKY
@ntv Cumhurbaşkanı Erdoğan: DEAŞ Müslümanların yüz karasıdır https://t.co/wVf88x0w8N https://t.co/mSDcOzxVQZ
@ntvspor Eyof'ta yarışlar başladı
https://t.co/1geJMeZS0S https://t.co/KLElnOSICg
@cnnturk RT @cnnturkoto Honda daralan pazarda Civic’le genişliyor https://t.co/gV7ldT1kSg https://t.co/L579ctUE0o
@cnnturk RT @CNNTURKSpor Dursun Özbek'i İETT'ye bu fotoğrafla şikayet ettiler https://t.co/eN3hb9PDd9 İETT gerçek sandı https://t.co/YMesNy8X2j
@cnnturk RT @CNNTURKSpor Mehmet Demirkol Galatasaray'ı eleştirdi: Başka yerde paket ederler  https://t.co/IiiMbbL6qj https://t.co/MTKvjeWGvg
@cnnturk İstanbul'da 'Çarkıfelek' operasyonu: Polis bile gözaltına alındı https://t.co/KLpl08Amqw https://t.co/JkihHfLL7Y
@cnnturk RT @cnnturkrenk Resmen gülümseyen 30 hayvan https://t.co/Iomizfo3tU https://t.co/ahMLB0o8pw
@cnnturk Antalya'da DEAŞ operasyonu: 9 Suriyeli gözaltında https://t.co/6Zion7rixe https://t.co/PrVWtz2XZO
@cnnturk Yavru kedi salça kutusuna sıkıştı itfaiye kurtardı https://t.co/iidlWkEwXA https://t.co/9ge5NNv2IL
@ntv #WhatsApp'ın yeni güvenlik özelliği nasıl aktif hale getirilir? https://t.co/I5cNPulI3Z https://t.co/55t6QNDmrG
@cnnturk RT @CNNTURKSpor Arda Turan'ın Şampiyonlar Ligi talihsizliği https://t.co/0IoInt8VDW https://t.co/rqPUmvxSDO
@ntvspor Güneş, Hapoel 11'ini belirledi
https://t.co/h5U9jHWbvQ https://t.co/WCdYvKgIiY
@cnnturk İşte #SevgililerGünü öncesi "gerçek aşk"ı bizlere hatırlatan Türkiye'nin unutulmaz aşkları https://t.co/4rnkdpIvan https://t.co/JzucGUocXt
@beINSPORTS_TR İşte Aslan'ın yeni otobüsü https://t.co/Eh4xciO72q https://t.co/jAbxRskl16
@cnnturk Sağlık Bakanlığı Suriye'ye yeni hastaneler kuracak https://t.co/Itr0RyRW6P https://t.co/5UcGopmXQU
```
As well as you can see this is the most basic command you can write and it returns the recently shared tweets. You can also do more complicated commands. Here is the "Hello World" for Twitter API.
```
twitter set "hello world"
```
And here is the proud result
![](https://cloud.githubusercontent.com/assets/13136199/22882322/30eb1b46-f1f3-11e6-9d2d-2b05dbcdacc9.png)

##**Another Twitter API Library for Python**
 
Tweepy is open-sourced, hosted on https://github.com/tweepy/tweepy and enables Python to communicate with Twitter platform and use its API.

Installing tweepy is easy: pip install tweepy

##**Using Tweepy**

Tweepy supports accessing Twitter via Basic Authentication and the newer method, OAuth. Twitter has stopped accepting Basic Authentication so OAuth is now the only way to use the Twitter API.

Here is a sample of how to access the Twitter API using tweepy with OAuth:
![tweepy_oauth](https://www.dropbox.com/s/egywusn2owob0ta/tweepy_ss.png?dl=1)

And here, I have some projects which I used Tweepy Twitter API:  
[TwitterBot](https://github.com/frknilisu/PyCharmProjects/tree/master/TwitterBot)  
[Twitter_Commenter](https://github.com/frknilisu/PyCharmProjects/tree/master/twitter_commenter) 

#**What can we do with the Twitter-API?**

##**Introduction to Twitter Streaming API**

When we want to have access to tweets and notifications in real time from Twitter, we use the Twitter Streaming API. Although it sounds useful, since we are trying to get a stream of data, it requires high-performance and a steady connection.

Three different versions of the Twitter Streaming API are the following.

1. The Public Stream: It is used to access public data. It is generally used to access public tweeets, hashtag filters, etc.
2. The User Stream: It is used to follow the authenticated user's data stream. However, it shouldn't be used to connect to multiple users from the same machine.
3. Site Streams: It allows services to access information about a large number of users. It is used extensively by web sites or mobile push services. It requires approval from Twitter to use this service, however since they are in closed beta, they are not accepting applications now.

The goal of the streaming application is useful for recording the received information about user(s) as fast as possible. While doing this, REST API can be used to get extensive information. This process is also called "hydrating".

The REST API cannot be used extensively since it is subjected to different kind of limits by Twitter. However, there is no need for such limits for the Streaming API since the data is send to your server as it is received.

##**Twitter Search API**

The Search API is part of REST API of Twitter. It allows user to search a query and returns related tweets. It is similar to search in Twitter's webpage except it just searches past week's tweets. In order to access tweets older than one week, Streaming API can be more beneficial.

Search API is easy to use. We just need to replace below code's \<query\> part with a valid query.
```
https://api.twitter.com/1.1/search/tweets.json?q=<query>
```
### **Query Examples**
+ \#haiku \#poetry
+ "happy hour" :)

Queries should be url encoded before copied to \<query\> paramater.

### **Url Encoded Examples**
+ %23haiku+%23poetry
+ %22happy%20hour%22%20%3A%29

***

## **TWITTER API USE CASE:**
### **Sending email of tweets which include our keywords with IBM Bluemix NodeRed**

IBM Bluemix is a cloud platform that fits into the PaaS in "aaS" categories. Bluemix has so many solutions with using many great APIs and therefore developing an app is so easy in Bluemix. 

One of the use case of Bluemix is sending tweet emails. We can describe the scenario as; If someone twits a tweet that includes your predefined keywords, your app will send you an email of this tweet. In NodeRed interface, you can plug one API to another in Bluemix. So our use case chart look like this:

![](https://cloud.githubusercontent.com/assets/17744226/22898615/9aa4c54a-f230-11e6-9095-1a5d79b9ef57.png)

Twitter API gets the tweets that include keywords and give these outputs to function part which includes JavaScript codes and HTML text for email view. And the function part gives the HTML email output to email part as an input. This is an example of the function part's content:

![](https://cloud.githubusercontent.com/assets/17744226/22898733/0a54bbb6-f231-11e6-860e-cce7561f1632.png)

In twitter part, there is no code for authentication. When you click the "Twitter ID" pencil image, it will redirect you to Twitter page. When you enter your Twitter account, simultaneously your API authentication also will be handled. This is my test account ID and my test keywords in "for" section:

![](https://cloud.githubusercontent.com/assets/17744226/22898816/61898e2a-f231-11e6-81ab-bbb98cff7c11.png)

When Bluemix catch a tweet with Twitter API, it will send an email. You need a gmail account to send these emails. This is the email part of the NodeRed, "To" section is for which email addresses you want to send the emails and "Userid - Password" sections for information of sender gmail account:

![](https://cloud.githubusercontent.com/assets/17744226/22898616/9aa59bbe-f230-11e6-82c7-846a84ccafc6.png)

I used "test123123" as an keyword and I got this email. I am putting this as an example email view:

![](https://cloud.githubusercontent.com/assets/17744226/22898906/a7f91dc6-f231-11e6-8f5a-e24490dfcd6b.png)

That was one of the simple use of the Twitter API.

References: 

* [https://www.ibm.com/cloud-computing/bluemix/](https://www.ibm.com/cloud-computing/bluemix/)
* [https://console.ng.bluemix.net/catalog/services/insights-for-twitter](https://console.ng.bluemix.net/catalog/services/insights-for-twitter)
* [https://dev.twitter.com/rest/reference](https://dev.twitter.com/rest/reference)

***

## **History of the Twitter API**

On September 20, 2006 Twitter introduced the Twitter API to the world with that blog post:

[https://blog.twitter.com/2006/introducing-the-twitter-api]

The first version of Twitter’s API was a free-for-all and instant hit. It opened up a lot of the social network’s inner workings to developers, enabling full access to tweets and content published by users on Twitter. Any developer could use the API — they simply needed to authenticate using the username/password combination of their regular Twitter account. No further limitations were imposed.

Almost from the very beginning, API usage generated more traffic than end-users did. In 2007, Twitter’s API traffic amounted to ten times that of Twitter’s main site, which had reportedly increased to twenty times the main site by 2009.In 2010, ProgrammableWeb reported that a staggering 75% of Twitter’s traffic came from third-party applications.

Among the early third party apps, TinyURL and bit.ly enabled URL shortening within tweets, Summize offered up the first full-text search engine on top of Twitter, TwitPic let Twitter users share pictures, and Tweetie — not Twitter — built the first Twitter iPhone client.



***

# **INSTAGRAM API**

Instagram is one of the popular social media platforms. Apart from the social media feature of the Instagram, it is a very successful startup that we as computer engineering students should take as a model. Instagram is founded in 2010 and is sold to Facebook for 1 billion dollars. 

Instagram also has a very useful API as many big companies does.We, as users, can interact with data such as user info, likes, comments etc. For example, we can search for images that are taken at a specific location and time. To explain further, we can search for images that are taken around Blue Mosque in specific time.

Thanks to Instagram's excellent API, many useful applications have been developed such as witness finding app for crimes etc. API allows us to **post comments** or **like specific media**, but unfortunately, we can not upload media for now. To take information about full functionalities of Instagram API, you can always look at [the documentation](https://instagram.com/developer/endpoints/). 

## **References**

https://www.quora.com/What-is-an-API-4

https://dev.twitter.com/overview/api

https://apps.twitter.com/

https://www.youtube.com/watch?v=Ur2AQKoGbbA

https://code.tutsplus.com/tutorials/building-with-the-twitter-api-getting-started--cms-22192

https://dev.twitter.com/streaming/

https://dev.twitter.com/rest/public/search

https://www.sitepoint.com/conquering-instagram-with-php-and-the-instagram-api/

https://www.instagram.com/developer/

http://pythoncentral.io/introduction-to-tweepy-twitter-for-python/

https://en.wikipedia.org/wiki/Twitter

http://nordicapis.com/twitter-10-year-struggle-with-developer-relations/

http://computationalculture.net/article/objects-of-intense-feeling-the-case-of-the-twitter-api