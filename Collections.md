# Collections

This page is specially made for instructions on how to use the new collections feature of Melody.

## Creating Collections

* Collections have 2 scopes: `guild` and `personal`.
* All collection commands work on the `personal` scope by default, to create/manage server's collections, you must provide the `guild` word in your command.
* Use the `new` argument for creating new collections.

#### Example:
* `.collection new favourites`
* `.collection new guild orchestra`

#### Limitations:
* You can have up to 5 personal collections.
* Each server can have up to 2 collections.

## Viewing Collections

* Collections can be viewed from the `.collection list` command
* Use `.collection list guild` to view your server's collections.

#### Example:
* `.collection list`
* `.collection list guild`

## Deleting Collections

* `.collection delete <collection name>` deletes the collection from our database (Use the command carefully, we can't recover the collection once removed).
* `.collection delete guild <collection name>` deletes a server collection. (Note: We will soon be adding permission requirements for server collections so that only moderators can use specific collection commands for the server)

#### Example:
* `.collection delete favourites`
* `.collection delete guild orchestra`

## Managing a Collection

Collection specific commands can be used by `.collection <collection name>` command. Use the following sub-commands for adding, viewing and playing songs from the collection.

### Adding Songs: 

* `.collection <collection name> add <song/url>` Adds songs to the collection.
* You can also add playlists by `.collection <collection name> add <playlist url>`
* Playlists count for a single item in your collections. So don't worry about crossing your limit by adding a playlist in the collection.

#### Examples:
* `.collection favourites add lenka everything` 
* `.collection favourites add faded`

#### Limitations:
* Any collection can have up to 50 items.
* A playlist item will not be stored with it's actual name, instead you will find the item with the name `YouTube Playlist` or `Spotify PlayList` respectively in your collection.

### Viewing Songs:

* `.collection <collection name> list` lists all the items in the collection.

#### Examples:
* `.collection favourites list`
* `.collection guild orchestra list`

### Deleting Songs:
* `.collection <collection name> delete <serial number>` deletes the item with that index. 
* You can use the [list](https://github.com/melody-bot/Melody/wiki/Collections#viewing-songs) command to view the index of your items
* Deleted items are not recoverable, use the command wisely.

#### Examples:
* `.collection favourites delete 3`
* `.collection guild orchestra delete 7`

### Playing Songs:
* `.collection <collection name> play all` adds all the items from the collection to queue.
* `.collection <collection name> play <serial number>` plays the song with the index provided.

#### Examples:
* `.collection favourites play all`
* `.collection guild orchestra play 10`
