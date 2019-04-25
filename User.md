# Class User:

***

### IdByUsername

Gets a username by a roblox id.

**Parameters**

- Id (A roblox id)

**Returns**

- A dict including an ID

**Example**
```Python
import robloxapi
rbx = robloxapi.client()
Id = rbx.User.IdByUsername(id)
```

***

###UsernameById

Gets an ID from a Username

**Parameters**

- Username (A roblox username)

**Returns**

-Id 

**Example**

```Python
import robloxapi
rbx = robloxapi.client()
Id = rbx.User.UsernameById(id)
```

***

### getProfile

Get a users profile 

**Parameters**

-Id (A roblox ID)

**Returns**

-Dict:
* username
* id
* avatar_url (Image url of users avatar)
* blurb (User's blurb)
* Dict bc:
   * type (NBC, BC, TBC, OBC)
   * image_url (Image of bc type)
* Dict count:
   * FollowersCount (Number of follows)
   * FollowingsCount (Number of followings)
   * FriendsCount: (Number of friends)
* badges (List of badges user has)


**Example**

```Python
import robloxapi
rbx = robloxapi.client()
profile = rbx.User.getProfile(id)
```

***

#Requires Auth:

***

### send_message

Send a message to a user

**Parameters**

- receiver_id (a roblox id)
- subject (message subject)
- body (message body)

**Returns**

- Dict (Failed or not)

**Example**

```Python
import robloxapi
rbx = robloxapi.client('COOKIE HERE')
profile = rbx.User.send_message(receiver_id, subject, body)
```

***

### block_user

Blocks a roblox user

**Parameters**

- Id (A roblox id)

**Returns**

- True/False

**Example**

```Python
import robloxapi
rbx = robloxapi.client('COOKIE HERE')
profile = rbx.User.block_user(Id)
```



***

### unblock_user

Unblocks a roblox user

**Parameters**

- Id (A roblox id)

**Returns**

- True/False

**Example**

```Python
import robloxapi
rbx = robloxapi.client('COOKIE HERE')
profile = rbx.User.unblock_user(Id)
```

***

### ReportUser (NOT TESTED YET)

reports a user to roblox (it wont they dont read shit)

**Parameters**

- Id (Roblox id)
- Tag: (int)
  *  1 = Inappropriate Language - Profanity & Adult Content
  *  2 = Asking for or Giving Priver Information
  *  3 = Bullying, Harassment, Hate Speech
  *  4 = Dating (wtf)
  *  5 = Exploiting, Cheating, Spamming
  *  6 = Account Theft - Phishing, Hacking, Trading
  *  7 = Inappropriate Content - Place, Image, Model
  *  8 = Real Life Threats & Suicide Threats
  *  9 = Other Rule violation
- Comment (Comment with report)

**Returns**

--None (going to be updated soon)

**



