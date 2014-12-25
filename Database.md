# Compart.io Database

## Countries
- **_id**
- **name** (string)

## Cities
- **_id**
- **[country](#countries)** (_id)
- **name** (required, string)
- **slug** (string)
- **postalCode** (string)
- **isActive** (boolean, default: false)
- **created** (date) 
- **updated** (date) 


## Users
- **_id**
- **firstName** (string)
- **lastName** (string)
- **screen_name** (**firstName** + **lastName**)
- **username** (required, unique)
- **email** (required, unique)
- **sign_up_stamp** (date, default: date.now)
- **last_sign_in_stamp** (date, default: date.now)
- **password_hash** (string)
- **karma** (number, default: 0)
- **street** (string)
- **[city](#cities)** (_id)



## Compartios (objects)
- **_id**
- **title** (string)
- **description** (string)
- **[category](#categories)** (_id)
- **use** (used,new,broken)
- **[giverUser](#users)** (_id) - user who gives
- **[receiverUser](#users)** (_id) - user who receives
- **[interestedUsers](#users)** (_id) - array of users who make "like" action
- **status** (published|canceled|finished)
- **isDonation** (boolean)
- **url_images** (string) - array of relative urls
- **created** (date)
- **location** (string) - [lat,lng])

## Categories
- **_id**
- **title** (string)
- **description** (string)
- **url_image** (string) - relative url

## Messages
- **_id**
- **[user](#users)** (_id)
- **[compartio](#compartios)** (_id)
- **content** (string)
- **created** (date)
- **url_image** (string) - relative url
