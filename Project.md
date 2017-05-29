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

## Problem statement

  There’s always a moment that we are tired of eating outside and willing to try something new by ourselves at home. The problem here is that most of the time we don’t have the ready-to-go recipe in hand and confused about where to find the ingredient to cook. There might be other moment that we discover a great recipe and want to share it with others, but lack the platform to share it. Another problem is that some ingredients are hard to find, they are owned by local stores but local stores also lack the platform to sell them.

## Proposed solution

  The solution to the above problem is creating a platform where gourmands could find the wanted recipe and know places to buy the ingredients. Recipe owners could share their recipes and instruction videos. Ingredient store sellers could post their stores and ingredients they have.

## Potential domain

Recipe: Recipes include ingredients, Nutrition facts
Ingredient: ingredients of recipe
Nutrition facts
Local store: local store location sells ingredients
Instruction Video: recipe instruction
Human users

Admin: full access to the website, do CRUD on content
Gourmand: guest
Recipe owner: create and share recipes
Ingredient seller: list available ingredients in his/her store
Anonymous: view recipe, view ingredient, view store information
Goals for each human User

## Admin:

CRUD webpages
CRUD other users
CRUD posts
Gourmand:

Find recipes
Find places to buy ingredients
Know nutrition facts
Comment recipes
like recipes
Recipe Owner:

Share recipes
Share instruction videos
have all access that a Gourmand user has
Ingredient local seller:

Post contact info
Post ingredients items price
have all access that a Gourmand user has
Anonymous:

View recipes
View ingredients
View store information
Relation with another user

Admin->other:

1~4. CRUD other type users

Gourmand->others:

follow recipe owner
like local ingredient seller
Recipe owner->others:

like/comment local ingredient seller
follow other recipe owners.
Local Ingredient seller -> Other:

Like/comment recipes
Like/comment recipe
Anonymous -> Other

view Local Ingredient seller profile
view Recipe owner profile.
Relations with the domain objects

Admin->Object:

CRUD receipts page
CRUD ingredients page
Gourmand->object:

like/comment receipts
like/comment ingredients
Recipe owner->object:

CRUD receipts
CRUD instruction video.
Local Ingredient seller -> object:

CRUD ingredients.
CRUD store information.
Anonymous -> object

view receipts
view ingredients
Object -> Object

Recipe: includes Ingredient, includes nutrition facts.
Ingredient: contains a list of the recipe have the ingredients, contains nutritious facts.
Nutrition facts: contains a list of recipe that has the nutritious facts. contains a list of ingredients that have the nutritious facts.
Local store: list available ingredients. list of the relevant recipes.
Online Video: list of ingredient, a list of nutrition.