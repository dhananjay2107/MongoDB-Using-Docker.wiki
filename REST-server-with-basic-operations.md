# Creating a REST server using python and fastapi

### 1. Import required libraries to our main.py file
```
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from motor.motor_asyncio import AsyncIOMotorClient
```

### 2. Initialize the app with fastapi
```
app = FastAPI()
```

### 3. Connect to the mongodb server
```
client = AsyncIOMotorClient("mongodb://<username>:<password>@localhost:27017") # Change username and password
db = client.<db_name> # Change db name
restaurant_collection = db[<collection_name>] # change collection name
```

### 4. Implementing get and post methods

> Considering a restaurant management system that stores the restaurant details like name, address,image. So based on the requirement create a model for implementing the get and post methods.

```
# Pydantic models
class Restaurant(BaseModel):
    id: Optional[str] = None
    name: str
    address: str
    image: Optional[str] = None

class RestaurantInput(BaseModel): # for post method
    name: str
    address: str
    image: Optional[str] = None
```

> The get method can be to display all the restaurants in the database:
```
@app.get("/restaurants", response_model=List[Restaurant])
async def get_restaurants():
    try:
        restaurants = await restaurant_collection.find().to_list(length=100)
        return restaurants
    except Exception as e:
        raise HTTPException(status_code=500, detail="Server error")
```

> The post method to add a restaurant to the database
```
@app.post("/restaurants", response_model=Restaurant)
async def add_restaurant(restaurant: RestaurantInput):
    try:
        new_restaurant = restaurant.dict()
        new_restaurant["id"] = str(await restaurant_collection.count_documents({}) + 1)  # auto-increment ID
        await restaurant_collection.insert_one(new_restaurant)
        return new_restaurant
    except Exception as e:
        raise HTTPException(status_code=500, detail="Server error")
```

### 5. Execute the rest-server 

```
uvicorn main:app --reload
```
![server-execute](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/server-execute.png)

>Open the server url in the browser and route to /restaurants

![server-execute](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/show-restaurant.png)

### 6. Testing the post operation 

> Create an http request to the server url
```
import httpx

new_restaurant = {
    "name": "Ceylon Bake house",
    "address": "Menaka, Ernakulam",
    "image": "string"
}
response = httpx.post("http://127.0.0.1:8000/restaurants", json=new_restaurant)
print(response.json())
```
### 7. Access the implemented api documentation from the /docs path

![swagger-ui](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/swagger-ui.png)