📘 Home
PHP + MongoDB CRUD Application
This project is a simple PHP CRUD (Create, Read, Update, Delete) API connected to MongoDB. The entity used is cars. API requests are tested using Postman.

Language: PHP

Database: MongoDB

Testing Tool: Postman

Local Server: XAMPP (Apache)

MongoDB Shell: Mongosh

🏗️ Project Setup
✅ Install XAMPP

✅ Install MongoDB (ensure mongod service is running)

✅ Install MongoDB PHP Driver:

bash
Copy
Edit
pecl install mongodb
✅ Add to php.ini:

ini
Copy
Edit
extension=mongodb
✅ Restart Apache

✅ Create folder in htdocs:

makefile
Copy
Edit
C:\xampp\htdocs\php-mongo-crud\
✅ Create index.php file with full CRUD logic.

✅ Start MongoDB:

bash
Copy
Edit
mongosh
use car_database
db.createCollection("cars")
🧪 Postman API Testing
▶️ Create (POST)
Method: POST

URL: http://localhost/php-mongo-crud/index.php

Body (raw JSON):

json
Copy
Edit
{
  "make": "Toyota",
  "model": "Corolla",
  "year": 2020,
  "price": 15000
}
📄 Read (GET)
Method: GET

URL: http://localhost/php-mongo-crud/index.php

🔁 Update (PUT)
Method: PUT

URL: http://localhost/php-mongo-crud/index.php

Body (raw JSON):

json
Copy
Edit
{
  "_id": "6819bc51e906d8cd69b5f899",
  "make": "Honda",
  "model": "Civic",
  "year": 2022,
  "price": 19000
}
❌ Delete (DELETE)
Method: DELETE

URL: http://localhost/php-mongo-crud/index.php

Body (raw JSON):

json
Copy
Edit
{
  "_id": "6819bc51e906d8cd69b5f899"
}



