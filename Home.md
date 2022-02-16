Welcome to the BreakFastApi wiki!

### **Overview**
---
The most delicious API on the web. Just send a request and you'll receive the most mouth watering dish recipe with estimated cooking time and all the necessary ingredients and instructions.

### **Installation**
---
#### Docker
```
Coming soon!
```

#### Pip
Move to the api directory
```
cd breakfastapi
```
Create Virtual Environment and activate it.
```
python3 -m venv venv
. venv/bin/activate
```
Install dependencies
```
pip install -r requirements.txt
```
Run main.py with python 3
```
python3 main.py
```

### **Sample Requests & Responses**
---
**Get Random Recipe:**
```python
import requests
r = requests.get("https://breakfastapi.fun/")
data = r.json()
```

**Sample response:**

```json
{
    "status": 200,
    "recipe": {
        "id": 11574,
        "name": "Devils Steak Sauce Recipe",
        "total_duration": 15,
        "ingredients": ["brown sugar",
                        "tomato sauce",
                        "raspberry",
                        "worcestershire sauce",
                        "hot pepper",
                        "black pepper",
                        "vinegar"
                        ],
        "directions": "In a saucepan over high heat, blend raspberry jam..."
    }
}
```

**Get Recipe by id:**
```
```

**Get Multiple Recipes:**
```
```

### **Apps Powered by BreakFastApi**
---
- [Kotlin App](https://github.com/MarcLab1/BreakfastAPI) by [MarcLab1](https://github.com/MarcLab1)

- [Console App](https://gist.github.com/nonimportant/4c94795b88c4dce32cf5407b909de389) by [nonimportant](https://gist.github.com/nonimportant)

- [Discord Bot](https://github.com/refekt/Bot-Frost/blob/master/commands/text.py#L588) by [refekt](https://github.com/refekt)

- [Console App](https://gist.github.com/nonimportant/cb71f07fa17430d0751b949dc91ea569) by [nonimportant](https://gist.github.com/nonimportant)


### **File Structure**
---
```
BreakFastApi
│   README.md
│   main.py                       # Main app
│   requirements.txt              # Dependencies
│   LICENSE
└───db                         # Database directory
│   │   database.py            # Database queries
│   │   recipies.db            # Main database
└───models                     # Response Schemas
│   │   recipie.py             # recipe response schemas
│   │   error.py               # error response schemas
└───images                     # Images


```