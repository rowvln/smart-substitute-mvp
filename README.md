# Smart Substitute (MVP)

Smart Substitute is a proof-of-concept MVP designed to simulate a smarter grocery substitution workflow.

The goal of this project is to evaluate whether guided and preference-based substitution recommendations can reduce friction when items are out of stock, before committing to a full production implementation.

---

## Opportunity

Substitutions are a consistent source of friction in grocery delivery.

From my experience working in retail alongside Instacart and DoorDash shoppers, I regularly see:
- Orders with no substitutions selected  
- Substitutions that are also out of stock  
- Items that end up being canceled entirely  

This creates a poor experience across the board:
- Customers receive incomplete orders  
- Shoppers lose time and potential earnings  
- The platform loses reliability and trust  

---

## Goal

Simulate a smarter substitution workflow to test whether guided and preference-based recommendations can improve order completion and reduce friction.

This is not a full product. It is a lightweight MVP designed to validate the concept.

---

## Approach

This project simulates a substitution system using:
- Mock product data  
- Rule-based recommendation logic  
- User-selected substitution preferences  

Instead of building a full production system, the focus is on testing the core experience quickly and clearly.

---

## Core Flow

1. Select grocery items  
2. Choose substitution preference  
3. Simulate out-of-stock items  
4. Receive recommended substitutes  
5. Review final order and explanation  

---

## Key Features

- Guided substitution preferences  
  - Closest match  
  - Lower cost  
  - Premium option  
  - Dietary preference  

- Out-of-stock simulation  

- Rule-based recommendation engine  

- Transparent reasoning for each substitute  

---

## How It Works

When an item is unavailable, the system:

1. Finds available substitutes within the same category  
2. Applies the selected user preference  
3. Ranks possible alternatives  
4. Returns the best option along with a simple explanation  

Example:

Whole Milk → Oat Milk  
Reason: Selected based on dietary preference (dairy-free)

---

## MVP Scope

### Included
- Product selection using mock data  
- Substitution preference selection  
- Simulated out-of-stock scenarios  
- Substitute recommendations  
- Explanation of recommendation logic  

### Not Included
- Real-time inventory  
- Payments or checkout  
- Authentication  
- Shopper communication  
- Machine learning models  

---

## Tech Stack

- React (Frontend)  
- Node.js + Express (Backend)  
- MongoDB (Data Layer)  

---

## Purpose

This project is designed to:

- Validate a product idea before full investment  
- Demonstrate product thinking and technical execution  
- Simulate a real marketplace problem in a controlled environment  

---

## Success Criteria

This MVP focuses on concept validation rather than production metrics.

Key questions:
- Is the flow easy to understand?  
- Do the recommendations feel useful?  
- Does this reduce the frustration of missing items?  

---

## Future Improvements

- Smarter ranking logic based on user behavior  
- More realistic preference modeling  
- UI improvements based on user feedback  
- Lightweight personalization  

---

## Author

Rowvin Dizon  
Product-focused builder with a background in retail operations, experienced in translating customer insights into scalable, data-informed solutions.

---

## Status / Progress

This project is being developed iteratively, with each version focused on validating a specific part of the substitution workflow.

### v1.0 – Foundation (In Progress)
- Project setup (React + Vite)
- Mock product data
- Product listing UI

### v1.1 – Core Interaction
- Add-to-order functionality
- Cart state management
- Basic substitution preference selection

### v1.2 – Substitution Simulation
- Out-of-stock simulation
- Rule-based recommendation engine
- Substitute selection logic

### v1.3 – User Experience
- Order summary view
- Explanation of substitution decisions
- UI/UX improvements

### v1.4 – MVP Complete
- End-to-end substitution simulation
- Clean, interactive demo experience
- Ready for feedback and iteration
