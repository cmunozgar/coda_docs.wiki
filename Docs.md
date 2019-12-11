**List docs**
```
client.docs.all
```

**Get a doc**
```
client.docs.find(doc_id)
```

**Create a doc**

Optional keyword params:
* `timezone:` - defaults to 'America/Los_Angeles'
* `source:` - doc ID from which to create a copy.
* `folder_id:`
* `title:`

```
client.docs.create
```