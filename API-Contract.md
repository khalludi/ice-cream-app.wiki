API Contract (rough)

/get-home GET

-> Return random ice cream picture and title
{
prod_id: int
title: string
picture: BLOB
}

/search GET

-> params: 
\-> rating: 0 - 5
\-> brand: [“bj”, “breyers”, “hd”, “”talenti]
\-> allergy: “nuts”
\-> text: “search text”

Return array of objects limit 5
Each object has:
- picture
- product_id
- title
- rating
- brand

/product GET

-> params:
prod_id: “bj_02”

Return JSON object
- title
- brand
- image
- rating
- product description
- reviews (limit top 5 helpful)
- review_arr = array of objects
{
author: string,
Stars: number,
Date: string,
text: string
}

/add-review POST

-> params:
Name: string
text: review
Rating: int

Return 200 OK if successful

/my-reviews GET

-> params:
review_author: string

-> Returns;
Limit latest 5 reviews
Array of JSON objects
{
product_id: string
product_title: string
review_text: string
}