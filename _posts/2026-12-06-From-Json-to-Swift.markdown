---
layout: post
title:  "From JSON to Swift: Understanding API Data Modeling"
date:   2026-12-06 14:03:30 -0400
categories: Development Blog
---

![Heres Jonny, blog introduction image]({{ '/images/BlogLogo.png' | relative_url }})<br>
*How mobile applications transform raw API data into structured, reliable, and usable data.*

## How does an app understand network responses?
Have you ever wondered how your favorite social media app knows what order to put your post’s in, or how it remembers everyone who commented on your photo? When an application requests information from a server, it does not automatically return a beautifully crafted user interface. Instead, it returns data that developers are responsible for interpreting and organizing called JSON. JSON is a data type that stores structured information in a human readable form. Once the server responds, you create a model that describes the expected structure of incoming data. The usage of proper data modeling makes applications easier to access, validate, and maintain.

## Understanding JSON – The Language of APIs
We now know that when you interact with a server, your application does not automatically update but returns data in the form of JSON. JavaScript Object Notation, or JSON, consists of name-value pairs and arrays that represent formatted data. The benefit of the servers returning data in this format is that many common programing languages include software that can generate and parse JSON-formatted data.  Lets take a look at an example social media post in JSON:

```json
{
  "id": 377892,
  "username": "jonny_dev",
  "content": "Learning about API data modeling!",
  "likes": 125,
  "isLiked": false,
  "tags": ["swift", "ios", "development"]
}
```

Like we discussed, the data is stored in Key-Pair values or as an array of objects. By observing the value’s type, we can begin to infer what type of data is being returned for this variable. The next step would be to create a local model that matches the structure of the JSON. 
Take a look at the comparison below. Notice how each property in the JSON response corresponds to a property in our Swift model. Although the syntax differs between the two data types, the underlying information still remains the same. 

![JSON to Swift model mapping]({{ 'images/data-modeling/JSON to Swift Model Mapping.png' | relative_url }})

## Modeling Data in Swift
When you begin to create a model from the API response in Swift, you likely will be storing the data inside of a struct rather than a class. While they both can store the same data, the key difference is how they manage that information. Structs are value types which means that when a value is assigned to another variable, each variable holds an independent value. Classes on the other hand are reference types, which means multiple variables can reference and modify the same instance. 

This distinction is particularly useful when working with API responses. By using structs, we can pass data throughout the application without worrying about another component unexpectedly modifying the value. Structs also work naturally with Swift’s Decodable and Encodable protocols, making them the ideal choice for representing structured API data in swift.

## Codable vs Decodable vs. Encodable
We previously mentioned Decodable, and Encodable but when should they be used?

| Protocol | Purpose | Example |
|-------|--------|---------|
| Decodable | used to convert incoming data into Swift models | GET response |
| Encodable | used to convert Swift models into data | Post/ Patch Reqeust |
| Codable | supports both Encodable and Decodable | Local JSON Storage |


You might think that the easiest thing to do is to make every model Codable but this is not always the appropriate approach. When you are sending an update request, you may not need or want the user to be able to update all of the different properties. By providing a separate encodable model, it provides structure for what the application will send while decodable models represent what the server returns. These models don’t need to always be identical. 


![Encodable, Decodable example]({{ 'images/data-modeling/Animated Post Update API Flow (0.25x).gif' | relative_url }})

## Beyond Decoding – Turning Data Into Meaning
Understanding how to work with API data is an essential skill for any developer. JSON provides a standardized way for applications and servers to exchange information and it is our responsibility as developers to ensure that information is accurately represented within our applications. 
By creating strongly typed models and utilizing Swift’s Codable, Encodable, and Decodable protocols we can simplify how our applications communicate with external services while maintaining readable and predictable code. As an application grows these foundational concepts become increasingly important for handling more complex data structures and ensuring our applications behave reliably. 

Of course, we have only scratched the surface of what Swift’s data modeling is capable of. If you’re interested in diving deeper, I encourage you to explore [Apple's documentation on encoding and decoding custom types](https://developer.apple.com/documentation/foundation/encoding-and-decoding-custom-types). There you can learn more about custom coding keys, nested containers, and advanced serialization techniques that were not covered in this article. <br>
It is important to remember that a successful API request provides us with data, but thoughtful data modeling is what transforms that information into valuable insights. 

***

Resources:

[Apple - Decodable](https://developer.apple.com/documentation/swift/decodable)

[Apple - Encodable](https://developer.apple.com/documentation/swift/encodable)

***