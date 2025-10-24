# Food Construct Website

## Description
This repository contains the source code for the Web Technologies discipline laboratory work. The project is a responsive website for a food delivery service called "Food Construct".

## Project Overview
The website showcases a modern, responsive design for a business lunch delivery service. It consists of two main pages:

### 1. Main Page (About Us)
- Header with navigation menu and **burger menu for mobile devices**
- About Us section with company description
- Advantages section highlighting service benefits
- Top 5 Popular Dishes section with an interactive table
- Footer with contact information

### 2. Order Page (Lunch Constructor)
- **Dynamic dish loading from REST API** - All menu items are fetched from a remote server on page load
- Interactive lunch builder with **six categories**:
  - Soups (Gazpacho, Mushroom Cream Soup, Norwegian Soup, Ramen, Tom Yum, Chicken Soup)
  - Main Courses (Fried Potatoes with Mushrooms, Lasagna, Chicken Cutlets, Fish Cutlet with Rice, Pizza Margherita, Shrimp Pasta)
  - Salads & Starters (Korean Salad with Egg, Caesar, Caprese, Tuna Salad, French Fries with Caesar Sauce, French Fries with Ketchup)
  - Drinks (Orange Juice, Apple Juice, Carrot Juice, Cappuccino, Green Tea, Black Tea)
  - Desserts (Baklava, Cheesecake, Chocolate Cheesecake, Chocolate Cake, Donuts 3pcs, Donuts 6pcs)
- **Combo section** with pre-configured meal sets at discounted prices
- **Dish filtering by category and type** with interactive filter buttons (fish, meat, vegetarian, hot, cold, small, medium, large)
- **Order validation rules** with restrictions on dish selection combinations
- **Smart hints system** that displays helpful messages when users create invalid order combinations
- Responsive card-based layout that adapts to different screen sizes
- Hover effects and smooth animations
- Modern white-gray color scheme with orange accents
- **Toast notifications** for user actions (dish added, form submitted, errors)

### 3. Multi-step Order Form
- **3-step ordering process**:
  1. **Meal Selection** - Choose soup, main course, salad/starter, drink, dessert and add comments
  2. **Personal Data** - Enter name, email, phone number, and marketing preferences
  3. **Delivery Details** - Specify address, delivery time options, and special instructions
- **Order composition rules** with validation:
  - Cannot order only a drink without food items
  - Soup or main course required when ordering salad or starter
  - Minimum order requirements for checkout
  - Real-time validation with helpful error messages
- **Intelligent hints** that guide users to create valid orders
- **Real-time form validation** with visual feedback
- **Phone number formatting** (8-XXX-XXX-XX-XX) with automatic input masking
- **Dynamic form elements** - Time selection appears only when scheduled delivery is chosen
- **Google Sheets integration** - All orders are automatically saved to Google Spreadsheet
- **Form reset functionality** with one-click clearing of all data
- **Toast notifications** for successful submissions and error handling
- **Dynamic Meal Selection Interactions**, including:
  - **API-driven menu** - Dishes loaded dynamically from REST API endpoint
  - **Sorting dishes alphabetically** by name before display
  - **Dynamic creation and insertion of dish cards** on the page from API response data
  - **Click "Add" button on cards** to select the dish in the corresponding `<select>` in the order form
  - **Real-time update of total order cost**, displayed below the comments field, fixed with a sticky position so it remains visible during form scrolling
  - Seamless synchronization between card clicks and form `<select>` values for a smooth user experience

## API Integration
The website integrates with a REST API to fetch dish data dynamically:
- **API Endpoint**: `https://edu.std-900.ist.mospolytech.ru/labs/api/dishes`
- **Data Format**: JSON array with dish objects containing:
  - `keyword` - Unique dish identifier
  - `name` - Display name (e.g., "Гаспачо")
  - `price` - Price in rubles
  - `category` - Type: soup, main-course, salad, drink, dessert
  - `count` - Portion size (e.g., "350 г")
  - `image` - URL to dish image
  - `kind` - Sub-category: fish, meat, veg, cold, hot, small, medium, large
- **Error Handling**: Graceful fallback with user-friendly error messages
- **Loading State**: Toast notification system for API request feedback
- **Asynchronous Loading**: Uses `async/await` for non-blocking API calls
- **Data Processing**: Automatic filtering, sorting, and rendering based on API response

## Features
- **REST API Integration**: Dynamic dish loading from external server
- **Responsive Design**: Adapts to desktop, tablet, and mobile screens (320px, 480px, 768px breakpoints)
- **Burger Menu**: Collapsible navigation for mobile devices with smooth animations
- **Combo Deals**: Pre-configured meal sets with special pricing
- **Order Validation**: Smart rules preventing invalid dish combinations
- **Contextual Hints**: Helpful messages guiding users to create valid orders
- **Modern UI**: Clean, card-based design with subtle shadows and animations
- **Interactive Elements**: Hover effects on buttons and cards
- **Category Filtering**: Filter dishes by category and type with active state indication
- **Toast Notifications**: Non-intrusive popup messages for user feedback
- **Cross-browser Compatibility**: Works on all modern browsers
- **Accessible Navigation**: Active page highlighting in the menu
- **Google Sheets Integration**: Automatic data saving to cloud spreadsheet
- **Form Validation**: Client-side validation with error highlighting
- **Smooth Transitions**: Animated transitions between form steps
- **Error Recovery**: Automatic retry mechanisms and fallback options

## Order Composition Rules
The system enforces the following validation rules:
- **Drink-only orders are prohibited** - At least one food item (soup, main course, salad, or starter) must be selected
- **Salads and starters require a main dish** - Cannot order only salad/starter with a drink
- **Minimum order requirements** - Each order must meet minimum composition standards
- **Real-time feedback** - Hints appear immediately when users attempt invalid combinations
- **Smart suggestions** - System recommends what to add to complete the order

## Google Sheets Integration
The order form is connected to Google Sheets using Google Apps Script:
- Orders are automatically saved in real-time
- Data includes: timestamp, meal choices, customer details, delivery information
- Secure server-side processing
- Error handling for failed submissions with toast notifications
- Data structure: Date, Soup, Main Course, Salad/Starter, Drink, Dessert, Comments, Name, Email, Phone, Marketing, Address, Delivery Time, Total Price

## Technologies Used
- **HTML5** - Semantic markup and structure
- **CSS3** - Styling, flexbox, grid, and responsive design
- **JavaScript (ES6+)** - Async/await, fetch API, dynamic rendering, form handling, validation, filtering, combo functionality
- **REST API** - External dish data fetching with JSON parsing
- **Google Apps Script** - Backend for data processing and spreadsheet management
- **Media Queries** - Responsive breakpoints for mobile devices
- **Git** - Version control
- **Google Fonts** - Montserrat font family

## Architecture
- **Client-side rendering** - Dishes rendered dynamically from API data
- **Asynchronous data fetching** - Non-blocking API calls on page load
- **Modular JavaScript** - Separate functions for filtering, validation, rendering
- **Event-driven design** - Interactive elements respond to user actions
- **Progressive enhancement** - Core functionality works even if API fails
