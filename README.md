# DATASTALGO-ORIENT

New project group
Monolith -> everything is in one place, easier to maintain
Microservice -> different backgrounds, different backends, harder to maintain 

react.dev -> frontend library, a library of javascript, not a framework. This is what we will use for frontend ONLY.


library - more on user interface only
framework -  it has logic inside already, it has everything (nextjs, django)
 we can us jsx or tsx. ONLY JSX IN ALL 

 We now use DJANGO REST FRAMEWORK

uses an API application programming interface. its like the cashier that receives from front end to talok to backend.


1 react project and 1 django rest framework


vercel.com -> use this to deploy frontend of the project ONLY

for backend deployment:
render
railway
netify

you can use this to build components (navbar, search bar) of a website
bootstrap
tailwind
shadcn -> recommended 
bulmacss
chakra
aceternity


you cannot propose an e-commerce
you need AI integration (chatbot, prediction model, automation)
you need payment such as paypal API
no same project (first come, first serve)

# First Lesson
react.js only uses one html. Uses javascript. Everything in the html is loaded already. 

Almost everything shouldnt load or chang but should only change when data is passed through. 

download node.js in their website

to create project:
npm create vite@latest my-react-app

to edit and show changes to website:
npm run dev


component and screens - screens have components (nav bar, tabs, main logo, settings or something)
install react es7 extension to make it easier to do coding
install prettier ESLint -> makes the code easier especially the indentations
install auto rename tag -> auto creates 
install rainbow indents -> makes it easy to read indents

add a components folder and put Header.jsx

to add react bootstrap:
npm install react-bootstrap bootstrap

download the bootstrap stylesheet in the bootswatch.com website and drag the file in the src folder

you can now copy paste from bootstrap and import 

you can now put the css code in index.css 

some skills:
-do not remove error lines make them into comments
-ctrl + d to replace every same word


# Second Lesson
made screens folder and put homescreen.jsx. put the images in the public and the products.js in src 

products.js
has an array of sets
make product map that is like a for loop to render out the products in products.js

single, quote, double quote, and back ticks, back ticks render $ as a function and not a string

search for cdnjs. font-awesome to borrow icons and paste the link in index.html. remove referrer, integrity, policy etc.


# Third Lesson
December 14, 2026
From last meeting we did components, assets, and screens

one screen, one route. using react-router

npm install react-router-dom react-router-bootstrap

then
import react router in app jsx


<Router> now contains the entire header to footer  in app jsx.

Router 
Routes -> combination of routes
Route 



Product screen
above the return is 

const { id } = useParams();
const proudct = products.find((p) => p._id === id);

12 columns 



<Routes>
   <Route path="/" element={<HomeScreen />} exact />



you can use link conytainer that basically 





NEW LESSON - BACKEND
API - group of endpoints . it has no dependent ui.


when you make something, make it scaleable to many people (vertical and horizontal). what is scaleable.
vertical - upgrade features only. vertical is preferred.
horizontal - add new features. horizontal scaling is add8ng new instance. if more concurrent users.

backt to backend

API - anyone can use. spotify has a music player api
first make VENV
same root as frontend
create venv: python -m venv .venv
then activate it

install django using pip install django
make project: django-admin startproject backend
cd backend and runserver to check if it is running

going back apps are like lego whoch builds the website

make an app called base

make urls
include it in apps




pipinstall djangorestframework
and in views 

from rest framework decorators mport api view

from rest framework responde omport response


@api_view([get])
put it on top of def in views 




