# Table of Contents
- [Introduction](#Introduction)
- [System Architecture](#system-architecture)
- [Design Patterns and Principles](#design-patterns-and-principles)
- [Data Design](#data-design)
- [User Interface Design](#user-interface-design)
- [Dependencies](#dependencies)

# Introduction

## Purpose
The software design document outlines the architecture and design for the Online Outlet Store platform. It describes the functionalities of the platform, detailing how various components interact and work together to provide a seamless shopping experience for users.

## Scope  
"Online Outlet Store" is an innovative e-commerce platform designed to revolutionize the way people discover, purchase, and engage with clothing. Its scope includes providing a seamless experience for clothing retailers and shoppers. Retailers can upload, manage, and promote their apparel, while shoppers can explore, purchase, and enjoy a wide range of clothing items from various brands and designers.

# System Architecture

## Overview
The system architecture of our Online Outlet Store, "Online Outlet Store," is designed to provide a robust and scalable platform for managing clothing items, facilitating user interactions, and ensuring seamless navigation throughout the application.

## Components
![COMPOMENTS.png](https://github.com/Ahmadbadran/wiki/blob/main/829F2AD8-EC46-427C-9152-715CA3D9F1F9.jpeg)

### Presentation Layer (UI)
- Responsible for presenting the user interface to users, including features like clothing browsing, searching, and purchasing.
- Manages user authentication and authorization processes.

### Business Logic Layer (Application Layer)
- Houses the core business logic and rules of the application.
- Processes user inputs from the presentation layer, performs necessary computations, and orchestrates interactions with the data access layer.

### Data Access Layer
- Responsible for interacting with data sources such as databases, web services, or local storage.
- Handles data retrieval, storage, and manipulation operations to ensure efficient clothing item management and user transactions.

## Interactions
![Interactions.png](https://github.com/Ahmadbadran/wiki/blob/main/Sequence-diagram-for-online-shopping-cloud-service.png)

# Design Patterns and Principles

## Design Patterns

### Layered Architecture Pattern
- Organizes the codebase into distinct layers, each responsible for specific functionalities:
  - Presentation Layer (UI): Handles user interactions and interface presentation.
  - Business Logic Layer (Application Layer): Implements core business logic and rules.
  - Data Access Layer: Manages data interactions and storage operations.

# Data Design
## ER Diagram
- The ER diagram reflects entities related to clothing such as items, categories, sizes, colors, brands, and customer reviews.
![Interactions.png](https://github.com/Ahmadbadran/wiki/blob/main/Untitled%20Workspace.png)

# User Interface Design

## Wireframes:
- splash screen
![splash.png](https://github.com/Ahmadbadran/wiki/blob/main/Splash%20Screen.png)

- Home screen
![home.png](https://github.com/Ahmadbadran/wiki/blob/main/Home%20Page.png)

- product screen
![product.png](https://github.com/Ahmadbadran/wiki/blob/main/Product%20Page.png)

- cart screen
![cart.png](https://github.com/Ahmadbadran/wiki/blob/main/Cart.png)

- delivery/checkout screen
![checkout.png](https://github.com/Ahmadbadran/wiki/blob/main/delivery.png)

- payment screen
![payment.png](https://github.com/Ahmadbadran/wiki/blob/main/Payment.png)

- confirm screen
![confirm.png](https://github.com/Ahmadbadran/wiki/blob/main/confirm.png)

- successful screen
![successful.png](https://github.com/Ahmadbadran/wiki/blob/main/successful.png)

## Navigation:
- Update navigation wireframes to include filters for categories like types, brands, sizes, and colors.

# Dependencies

## External Libraries

- WordPress remains a versatile platform for the clothing store.
- Replace the Amazon Product Advertising API with a suitable fashion/clothing API that provides access to a catalog of apparel.
- Stripe SDK remains suitable for payment processing.
- Lottie Animations for enhancing the UI with engaging animations.

