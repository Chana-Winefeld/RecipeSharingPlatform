# 🍳 Taam Patuach (טעם פתוח)

### *A Community of Recipes*

<div align="center">

🍳 **Recipe Sharing Platform** | 🐍 **Python 3.9+** | 🅰️ **Angular 17+** | ⚗️ **Flask 3.0+** | 📄 **MIT License**

</div>

---

## 📖 About The Project

**Taam Patuach** is a full-stack recipe sharing platform that connects home cooks and food enthusiasts. Users can find recipes based on the ingredients they already have at home, share their own recipes, and browse a community-built recipe gallery.

The backend is a Flask REST API with JWT authentication and role-based access control. The frontend is an Angular single-page application.

### ✨ Key Highlights

- 🔍 **Ingredient-Based Search** - Find recipes using the ingredients you have at home, ranked by match percentage
- 🖼️ **Image Gallery** - Each recipe has 4 images: the original plus 3 variations generated automatically with Pillow
- 👥 **Role-Based Access Control** - Three roles: Reader, Content Creator, and Admin
- 🎯 **Match Score Algorithm** - Recipes are ranked by how many of their ingredients the user already has
- 🔊 **Text-to-Speech** - Listen to recipe instructions
- ⭐ **Rating System** - Rate recipes and sort by rating
- 📱 **Responsive Design** - Works on desktop and mobile screens

---

## 🚀 Features

### For All Users
- Browse the recipe gallery with filtering
- Search recipes by ingredients, with a match percentage for each result
- Filter by preparation time, rating, and kosher type (Dairy/Meat/Parve)
- Sort recipes by rating or preparation time
- View detailed recipe pages with full instructions
- Listen to recipe instructions using text-to-speech

### For Content Creators
- Upload new recipes with an image
- Automatic generation of 3 image variations (black & white, rotated, cropped/filtered)
- Personal profile area
- Manage uploaded recipes

### For Administrators
- Approve content creator requests
- Moderate and delete recipes
- Manage user permissions
- View all pending user requests

---

## 🛠️ Technologies

### Backend
- **Python 3.9+** - Core programming language
- **Flask** - Web framework
- **SQLAlchemy** - ORM for database operations
- **SQLite** - Database (see [Planned Improvements](#-planned-improvements))
- **Pillow (PIL)** - Image processing
- **JWT** - Authentication and authorization

### Frontend
- **Angular 17+** - Frontend framework
- **TypeScript** - Type-safe development
- **RxJS** - Reactive programming
- **Angular Material** - UI components
- **HTML5 & CSS3** - Markup and styling

### Additional Tools
- **Git** - Version control
- **REST API** - Communication between frontend and backend

---

## 🎯 Recipe Matching Algorithm

The core of the search is an ingredient-matching algorithm:

1. **Set Operations** - Python sets are used for efficient ingredient comparison
2. **Intersection** - Finds the ingredients shared between the user's input and each recipe
3. **Match Score** - Calculates the percentage match: `(common ingredients / required ingredients) × 100`
4. **Sorting** - Recipes that need the fewest additional ingredients appear first

**Example:**
- Recipe requires: Flour, Eggs, Sugar, Butter (4 ingredients)
- User has: Flour, Eggs (2 ingredients)
- Match Score: 50%

---

## 📂 Project Structure

```
RecipeSharingPlatform/
├── backend/
│   ├── app.py              # Flask application entry point
│   ├── models/             # Database models (User, Recipe, Ingredient)
│   ├── routes/             # API endpoints
│   └── utils/              # Helper functions (image processing)
│
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/ # Angular components
│   │   │   ├── services/   # API services
│   │   │   ├── models/     # TypeScript interfaces
│   │   │   └── guards/     # Route guards
│   │   └── assets/         # Static files
│   └── angular.json
│
└── README.md
```

The SQLite database file is created locally when the server runs and is not part of the repository.

---

## 🔐 User Roles & Permissions

| Role | Browse Recipes | Search | Rate | Upload Recipes | Delete Recipes | Approve Users |
|------|---------------|--------|------|----------------|----------------|---------------|
| **Reader** | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Content Creator** | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| **Admin** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Permissions are enforced on the server with decorators, and on the client with Angular route guards.

---

## 🖼️ Image Processing

When a Content Creator uploads a recipe image, the server automatically:

1. Saves the original image
2. Generates 3 variations using Pillow (no AI is involved):
   - Black & white version
   - Rotated version
   - Special effect version (e.g., cropped, filtered)
3. Stores all 4 images with unique filenames
4. Saves the file paths in the database as JSON

---

## 💾 Database Schema

### BaseModel
- `id` - Primary key (inherited by all models)
- `save()` - Method to persist data

### User
- `username` - Unique username
- `password` - Hashed password
- `role` - User role (Admin/Uploader/Reader)
- `is_approved_uploader` - Approval status

### Recipe
- `title` - Recipe name
- `description` - Recipe description
- `instructions` - Step-by-step instructions
- `prep_time` - Preparation time in minutes
- `type` - Kosher type (Dairy/Meat/Parve)
- `image_path` - Original image path
- `variation_paths` - JSON array of variation image paths
- `rating` - Average rating
- `user_id` - Foreign key to User

### IngredientEntry
- `recipe_id` - Foreign key to Recipe
- `ingredient_name` - Ingredient name
- `amount` - Quantity
- `unit` - Unit of measurement (cup, gram, etc.)

---

## 🚦 Getting Started

### Prerequisites
- Python 3.9 or higher
- Node.js 18+ and npm
- Angular CLI

### Backend Setup

```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run the Flask server
python app.py
```

The backend server will run on `http://localhost:5000`

### Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Run the Angular development server
ng serve
```

The frontend will run on `http://localhost:4200`

---

## 📝 API Endpoints

### Authentication
- `POST /api/register` - Register new user
- `POST /api/login` - User login
- `POST /api/logout` - User logout

### Recipes
- `GET /api/recipes` - Get all recipes
- `GET /api/recipes/:id` - Get specific recipe
- `POST /api/recipes` - Create new recipe (Content Creator only)
- `DELETE /api/recipes/:id` - Delete recipe (Admin only)
- `POST /api/recipes/search` - Search by ingredients

### Users
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update profile
- `POST /api/users/request-upload` - Request content creator status
- `GET /api/admin/requests` - Get pending requests (Admin only)
- `PUT /api/admin/approve/:id` - Approve user (Admin only)

---

## 📋 API Examples

### Register New User
```json
POST /api/register
{
  "username": "johndoe",
  "password": "securePassword123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "User registered successfully",
  "user_id": 123
}
```

### Search Recipes by Ingredients
```json
POST /api/recipes/search
{
  "ingredients": ["flour", "eggs", "sugar", "butter"]
}
```

**Response:**
```json
{
  "recipes": [
    {
      "id": 45,
      "title": "Classic Chocolate Cake",
      "match_score": 100,
      "prep_time": 45,
      "type": "Dairy",
      "image_path": "/uploads/recipe_45.jpg",
      "missing_ingredients": []
    },
    {
      "id": 12,
      "title": "Simple Pancakes",
      "match_score": 75,
      "prep_time": 15,
      "type": "Dairy",
      "image_path": "/uploads/recipe_12.jpg",
      "missing_ingredients": ["milk"]
    }
  ]
}
```

### Create New Recipe
```json
POST /api/recipes
Content-Type: multipart/form-data

{
  "title": "Grandma's Apple Pie",
  "description": "A traditional family recipe",
  "instructions": "1. Preheat oven to 180°C...",
  "prep_time": 60,
  "type": "Parve",
  "ingredients": [
    {
      "name": "apples",
      "amount": 6,
      "unit": "pieces"
    },
    {
      "name": "flour",
      "amount": 2,
      "unit": "cups"
    }
  ],
  "image": <file>
}
```

**Response:**
```json
{
  "success": true,
  "recipe_id": 78,
  "message": "Recipe created successfully",
  "images": {
    "original": "/uploads/recipe_78_original.jpg",
    "variations": [
      "/uploads/recipe_78_bw.jpg",
      "/uploads/recipe_78_rotated.jpg",
      "/uploads/recipe_78_cropped.jpg"
    ]
  }
}
```

---

## 🎨 Planned Improvements

- [ ] Migrate from SQLite to PostgreSQL for production deployment
- [ ] Social sharing integration
- [ ] Recipe collections/favorites
- [ ] Nutritional information
- [ ] Cooking timer integration
- [ ] Mobile app version
- [ ] Multi-language support

---

## 👩‍💻 Development

This project was built as part of a full-stack development course, and I built it on my own. It was my first project with both a server and a client. It focuses on:
- **ORM-based approach** using SQLAlchemy
- **Role-based access control** with decorators and route guards
- **Image processing** with Pillow
- **Efficient algorithms** using Python sets
- **RESTful API design**
- **Frontend development** with Angular

---

## 📄 License

This project is licensed under the MIT License.

---

## 📧 Contact

Chana Winefeld - [@Chana-Winefeld](https://github.com/Chana-Winefeld)

Project Link: [https://github.com/Chana-Winefeld/RecipeSharingPlatform](https://github.com/Chana-Winefeld/RecipeSharingPlatform)
