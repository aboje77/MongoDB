# MongoDB Checkpoint: Contact List CRUD

This checkpoint focuses on basic MongoDB CRUD operations using a `contact` database and a `contactlist` collection.

## 1) Create the database and collection

```javascript
use contact

db.createCollection("contactlist")
```

## 2) Insert the documents

```MongoDB compass
db.contactlist.insertMany([
	{ last_name: "Ben", first_name: "Moris", email: "ben@gmail.com", age: 26 },
	{ last_name: "Kefi", first_name: "Seif", email: "kefi@gmail.com", age: 15 },
	{ last_name: "Emilie", first_name: "brouge", email: "emilie.b@gmail.com", age: 40 },
	{ last_name: "Alex", first_name: "brown", age: 4 },
	{ last_name: "Denzel", first_name: "Washington", age: 3 }
])
```

## 3) Display all contacts

```MongoDB compass
db.contactlist.find()
```

## 4) Display one contact by ID

```MongoDB compass
db.contactlist.findOne({ _id: ObjectId("PUT_THE_ID_HERE") })
```

## 5) Display contacts with age > 18

```javascript
db.contactlist.find({ age: { $gt: 18 } })
```

## 6) Display contacts with age > 18 and name containing "ah"

```javascript
db.contactlist.find({
	age: { $gt: 18 },
	first_name: { $regex: /ah/i }
})
```

## 7) Update Kefi Seif to Kefi Anis

```javascript
db.contactlist.updateOne(
	{ first_name: "Seif", last_name: "Kefi" },
	{ $set: { first_name: "Anis" } }
)
```

## 8) Delete contacts aged under 5

```javascript
db.contactlist.deleteMany({ age: { $lt: 5 } })
```

## 9) Display all contacts again

```javascript
db.contactlist.find()
```

## Screenshots

Screen shots saved 
