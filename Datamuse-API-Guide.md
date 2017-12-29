# What is Datamuse API?

Datamuse is a freely-available semantic network, an alternative to ConceptNet API. We will be using this service while doing searches and recommendations in order to increase our efficiency. For example, when a person likes heritage items related to football, we will be recommending them heritage items related to football and other sports as well.

The reason we stopped using ConceptNet API and started to use Datamuse API is that ConceptNet was unstable. Datamuse results are not as good as ConceptNet, but it works 100% of the time.

# How do we use it?

Datamuse has a REST API at https://api.datamuse.com/words where you can get data JSON format.

To get items related to something, for example "music", we make a GET request to this URL:
`https://api.datamuse.com/words?ml=music`

If our query has multiple words, such as "antic city", the URL is like this:
`https://api.datamuse.com/words?ml=antic+city`

The API will give us a response in JSON format. The following is the first part of the response for "music".

````JSON
[
    {
        "word":"euphony",
        "score":86409,
        "tags":["syn","n"]
    },
]

````

The part we are interested in are "word" and "score". The API result is already sorted by the scores, so we don't need to check for it.

Contact Mehmet if there are any problems.
