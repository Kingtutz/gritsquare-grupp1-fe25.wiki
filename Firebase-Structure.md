# Firebase Structure
## This is how our firebase is built up!
```
/
|-- messages/     # A group of messages that are saved under ids
|   `-- id/            # New id for every post!
|       |-- dislikes/       # Amount of dislikes on the message as a number
|       |-- likes/          # Amount of likes on the message as a number
|       |-- message/        # The message as a string
|       |-- name/           # The name of the person posting the message
|       `-- replies/        # A new group of ids containig the repiles
|           `-- id/                 # New id for every reply
|               |-- dislikes/           # dislikes for the reply (Not in use yet)
|               |-- likes/              # like for the reply (Not in use yet)
|               |-- name/               # The name of the replient as a string
|               `-- message/            # The message as a string
`-- users/         # A group of all the users
    `-- username/
        |-- admin/              # A boolean to see if the user is an admin
        |-- lastSeen/           # The time the user wa last logged in
        |-- online/             # A boolea to see if the user is logged in
        |-- password/           # The users password
        |-- disliked-posts/     # A new group of ids containig the repiles the user have disliked
        |   `-- id/                   # An id of the posts the user have disliked with a boolan state of true if disliked
        `-- liked-posts/        # A new group of ids containig the messages the user have liked
            `-- id/                   # An id of the posts the usser have liked with a boolan state of true if liked
```
