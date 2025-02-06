I'll try to breakdown a bit what we discussed in last meeting, in which I also have tried to translate it into issues in our gitlab Project:
 
This is the logic behind:
 
Based on the grade of the project:
 
![image](https://github.com/user-attachments/assets/dcf21190-0e1b-4bb7-9e4c-45cca2fec004)

 
We need the functionalities, and the functionalities requested are:
 
![image](https://github.com/user-attachments/assets/ae190fe1-1ca4-46b5-87cd-7c5d3edb42b2)

 
based on this I have  updated our board, most of this tasks  we  had created before, some of them I just renamed them, others I created new ones. Again, we might need more whilst we are working on them., feel free to add subtasks/updated/amend
 
 
1 - Seller Profiles
  1 .1 - Seller profile: User Registration & Profile Creation (Form)
  1.2 - Seller Profile: Landing page.  Layout & UI 
    1.2.1 Seller Profiles: Create product page information
  1.3: Seller Profile: Authentication & login
2 - Product listing
3 - Home Page
  3.1 - Homepage: Create Nav bar compenent
  3.2 - Homepage: Create Footer component
  3.3 - Homepage: Create "Content Area" component
  3.4 -  Homepage: Create "Hero" component
  3.5 - Homepage: Create a "About" landing page
4 - Backend
  4.1 -  Backend: Design Database scheme
  4.2 - Backend: Connect to Vercel & Database
  4.3 - Backend: Responsive across all devices
  4.4 : Backend: - Accessibility
  4.5 -  Backend: File and Image Organisation
Learn Tailwind
 
 
A summary of the website, its functionalities and how they work together:
 
 
Types of Users: The website will be used for two types of people : Artisans/Sellers (Authenticated), Users/Buyers. (No need to be authenticated)
 
Core components/features of the website: 
Homepage
Artisan profile
Products
Product grid
Product reviews/comments
Product Filtering by category
Register process
Login process
Cart / Buying process ??

Artisans/Sellers: Any registered user who wants to  show their handcrafts. They need to be logged in. 
 
What they can do?
Create a profile: In the profile, they can upload a profile picture, a bios, and list their  products. To create a profile, they need to click on "Register" and populate a form with basic details: Name, surname, bios, profile picture (Only Name and surname is required for registration, once register artisans  can edit the profile)
Profile sections: Photo, Full name, BIOS, Product grid
 
List products.
- Artisan  will be able to  click on a button in their profile like "add product" or "list product", then  populate a form with name, category, description, a story of the product? and  images. Once product is added, it will show up on their profile.
 
Browse, write and review/comment in products. (Need to be logged in). Each product will have reviews and comments by authenticated users so it is not anonymous. 
 
Buy product. Each product will show a "add to the cart" button. (I know it would make sense to complete all the buying process, although it is not specifically requested and would take as a lot of time to create the whole process, not sure we should invest time on it, we could ask the the teacher I guess)
 
Users/Buyers: It would be any user that visit the website and it is not authenticated.
What they can do? 
Browse products:  They can browse products and see artisans product, although they can't comment or review. 
 
Authentication: After account  is registered, user can log in with a Username and password.
 
Homepage: IT will contain a navBar, Hero, Content Area and Footer. 
 
Navbar: Logo, Home, Shop or Buy, My profile, About, Register or Login
Home: Redirect to home
Shop: Will display a landing page where user can browse and filter products.
Register: Will bring up the form to create an account
Login: Form to login an authenticate
About: Redirect to a landingpage with information about the site. 

We need to go in details whilst we start working on tasks. I'll try to list all the react component  (Or at least the ones I can think of) Also, because it's based on them that this whole project is about. Once we know the react components we need to create, then we can re-used them in different parts of the site. 