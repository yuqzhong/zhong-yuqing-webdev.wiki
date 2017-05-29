* Description: this app is a multiple use app. It can calculate your BMI based on your age, sex, height, weight, waist and hip scale. And your daily cost of calories. It can calculate daily take of calories and help people lose weight by providing advice of choose of food and recipes.
* user: advisor(give people advice about what to eat and help people eat healthily) user(record food they eat, upload photos..) an advisor can also be a user. 
* functionality: 
1. calculate BMI
2. upload photo to keep track of figure and share it with the community.
3. share healthy recipes.
3. user can follow each other to see their daily food and their weight changing(optional)
4. coach can upload series of videos as courses.
* API:
1. BMI calculator: https://www.programmableweb.com/api/bmi-calculator
2. //mynetdiary-food-search: https://www.programmableweb.com/api/mynetdiary-food-search

// still searching API for recipes
# Project-Description

Project Name: TBD 
Teammate: Chenwei Yin, Chengyang Chen

# Project-Description
**Project Name:<br>** 
TBD <br>
**Team member: <br>**
Chengyang Chen<br>
Chenwei Yin<br>
Yuqing Zhong<br>

# Recipe Class Diagram
![Recipe Class Diagram](https://github.com/ychenwei/yin-chenwei-webdev/blob/master/wiki_attach/Screen%20Shot%202017-05-28%20at%2011.29.27%20PM.png)

# Relation Class Diagram
![Relation Class Diagram](https://github.com/ychenwei/yin-chenwei-webdev/blob/master/wiki_attach/Screen%20Shot%202017-05-28%20at%2011.29.40%20PM.png)

## Potential domain 
1. Recipe: Recipes include ingredients, Nutrition facts
2. Ingredient: ingredients of recipe
3. Nutrition facts
4. Local store: local store location sells ingredients
5. Instruction Video: recipe instruction

## Human users
1. Admin: full access to the website, do CRUD on content
2. Gourmand: guest
3. Recipe owner: create and share recipes
4. Ingredient seller: list available ingredients in his/her store
5. Anonymous: view recipe, view ingredient, view store information

## Relation with another user
### Gourmand->Others:
1. follow recipe owner
2. like local ingredient seller

### Recipe Owner->Others:
1. like/comment local ingredient seller
2. follow other recipe owners. 

### Local Ingredient Seller -> Other:
1. Like/comment recipes 
2. Like/comment recipe

## Relations with the domain objects
### Gourmand->Object:
1. like/comment receipts
2. like/comment ingredients

### Recipe Owner->Object:
1. CRUD receipts
2. CRUD instruction video

### Local Ingredient Seller -> Object:
1. CRUD ingredients.
2. CRUD store information.

## Object -> Object
1. Recipe: includes Ingredient, includes nutrition facts.
2. Ingredient: contains a list of the recipe have the ingredients, contains nutritious facts.
3. Nutrition facts: contains a list of recipe that has the nutritious facts. contains a list of ingredients that have the nutritious facts. 
4. Local store: list available ingredients. list of the relevant recipes. 
5. Online Video: list of ingredient, a list of nutrition.