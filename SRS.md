# Table of Content
1. [Introduction](#Introduction)
2. [Actors/Roles](#Actors-Roles)
3. [Context-Diagram](#Context-Diagram)
4. [Use-Case](#Use-Case)
5. [Functional Requirements](#Functional-Requirements)
6. [Quality Attributes](#Quality-Attributes)
7. [Constraints](#Constraints)
8. [Assumptions](#Assumptions)

# Introduction 

In the realm of fashion, having an engaging online platform that will provide clothing items, allow customers to explore and purchase apparel, and manage website content is crucial for brands to exhibit their products and captivate potential buyers. The primary aim of this online clothing store is to present a collection of apparel items, enabling shoppers to explore and purchase fashionable outfits, garnering interest from fashion enthusiasts and buyers alike. This project endeavors to develop and deploy a user-friendly online clothing store, employing WordPress for its simplicity and versatility.

# Actors-Roles

1. Brand Representative (e.g., Faisal): Aspiring to provide Apparel, Add Items, Update Items, Remove Items.
2. Visitor: a user who can View Items, Search for Items, and Purchase Items.
   - Brand Representative providing apparel.
   - Visitor making payments for clothing.
   - Visitor exploring and purchasing clothing on the platform.

# Context-Diagram
![Context Diagram Updated URL](https://github.com/Ahmadbadran/wiki/blob/main/34d5d4eca1f1a9780c112ac97038a801.png)

# Use-Case
![Use Case Diagram Updated URL](https://github.com/ASU-Faisal/SRS_Project/blob/main/jj.png)

Use Case Specification:-                                                          
| use case: ADD item                                                                     | 
|---------------------------------------------------------------------------|
| ID: 1                                                                     | 
| Brief Description:|   
| The platform will display the settings for the admin panel to add new items|
|                   |
| Primary Actor:    |  
|                   |                         
|  admin           |                      
|                   |                         
| Secondary Actors: |
| None.             |  
| Preconditions:    |
| main flow:        |
|  1.               |
|  2.               |
|  2.1.             |
|  2.2.             |                                     
|  1. Admin navigates to the "Platform Details" section.| 
|  2. System retrieves and displays platform details.   |
|  3. Admin will add items.                             |                                                                             
| Postconditions:                                       |                                                             
|  1. The Admin has displayed the platform details.     |            
|  2. The Admin has displayed section for adding items. | 
|  3. The Admin has add items.                          |                                                                                    
| Alternative Flows:                                    |                                                      
| None.                                                 |

| use case: update items                                                    | 
|---------------------------------------------------------------------------|
| ID: 2                                                                     |   
| Brief Description:|   
| The platform provides functional management for admin to update items|
|                                                                               |
| Primary Actor:                                                                |  
|                                                                               |                         
|  admin                                                                       |                      
|                |                         
| Secondary Actors: |
| None.             |  
| Preconditions:    |
| 1. Admin will have an account| 
|  2. Admin will have to login to system|
| 3. Admin can update items  |
|                            |
| main flow:        |
|  1.               |
|  2.               |
|  2.1.             |
|  2.2.             |                                     
|  1. Admin navigates to the "Platform Details" section.| 
|  2. System retrieves and displays platform details.  |
|  3. Admin will update items.                             |                                                                             
| Postconditions:   |                                                             
|  1. The platform has displayed the platform details. |            
|  2. The Platform has displayed history updated items.| 
|  3. The platform has update old items.              |                                                                                    
| Alternative Flows:                                             |                                                      
| None.                                                          |

| use case: remove item                                                                     | 
|---------------------------------------------------------------------------|
| ID: 3                                                                      |  
| Brief Description:|   
|  The platform provides functional settings panel for admin to remove any unwanted items|
|                |
| Primary Actor: |  
|                |                         
|  admin        |                      
|                |                         
| Secondary Actors: |
| None.             |  
| Preconditions:    |
| 1. Admin will have an account| 
|  2. Admin will have to login to system|
| 3. Admin can remove items  |
|                            |
| main flow:        |
|  1.               |
|  2.               |
|  2.1.             |
|  2.2.             |                                     
|  1. Admin navigates to the "Platform Details" section.| 
|  2. System retrieves and displays platform details.  |
|  3. Admin will remove unwanted items.                             |                                                                             
| Postconditions:   |                                                             
| None                                                           |                                                                                   
| Alternative Flows:                                             |                                                      
| None.                                                          |


| use case: view items                                                                     | 
|---------------------------------------------------------------------------|
| ID: 4                                                                      |  
| Brief Description:|   
|  The platform section where customer can be able to view his interested items|
|                |
| Primary Actor: |  
|                |                         
|  Customer      |                      
|                |                         
| Secondary Actors: |
| None.             |  
| Preconditions:    |
| 1. customer can view items       |
| 2. customer can  choose item          |
| 3. customer can read items        |
|                                    |
| main flow:        |
|  1.               |
|  2.               |
|  2.1.             |
|  2.2.             |                                                                                                               
| Postconditions:   |                                                             
| None                                                           |                                                                                   
| Alternative Flows:                                             |                                                      
| None.                                                          |

| use case: search items                                                                    | 
|---------------------------------------------------------------------------|
| ID: 5                                                                      |  
| Brief Description:|   
|  The platform section where customer can search by multiple ways using filters for items|
|                |
| Primary Actor: |  
|                |                         
|  Customer      |                      
|                |                         
| Secondary Actors: |
| None.             |  
| Preconditions:    |
| 1. customer can see the platform filter search    |
| 2. customer can  search using easy fetures          |
| 3. customer can find item and choose more than one filtered output                        |
|                                    |
| main flow:        |
|  1.               |
|  2.               |
|  2.1.             |
|  2.2.             |                                                                                                               
| Postconditions:   |                                                             
| None                                                           |                                                                                   
| Alternative Flows:                                             |                                                      
| None.                                                          |

| use case: buy items                                                                      | 
|---------------------------------------------------------------------------|
| ID: 6                                                                      |  
| Brief Description:|   
|  the section when customer can choose his interested items and pay for the item|
|                |
| Primary Actor: |  
|                |                         
|  Customer      |                      
|                |                         
| Secondary Actors: |
| None.             |  
| Preconditions:    |
| 1. customer can add his payment info |
| 2. customer will choose the item and start pay          |
| 3. customer can save his payment transaction for next time |
|                                    |
| main flow:        |
|  1.               |
|  2.               |
|  2.1.             |
|  2.2.             |                                                                                                               
| Postconditions:   |                                                             
| None                                                           |                                                                                   
| Alternative Flows:                                             |                                                      
| None.                                                          |



                  
# Functional-Requirements

1. The website shall provide apparel items curated by the Brand Representative.
2. The website shall allow updating clothing items by the brand representative.
3. Apparel items shall be categorized into different styles or themes for easy navigation.
4. The website shall provide payment services to the visitors.
5. The website shall offer an easy GUI for viewing clothing items.
6. The website shall provide notifications to customers for new arrivals or sales.

# Quality Attributes

1. The website shall feature an appealing and intuitive design, highlighting clothing images and descriptions effectively.
2. All images shall be of high quality, optimizing loading times for a seamless browsing experience.
3. The website shall offer user-friendly navigation, enabling visitors to explore clothing effortlessly.
4. The website should adapt seamlessly to various devices and screen sizes, including desktops, laptops, tablets, and smartphones.
5. The system should be capable of handling a large volume of concurrent users without significant degradation in performance.
6. The system should implement robust security measures to protect user data, including personal information, payment details, and browsing history.

# Constraints

1. Development must adhere to the capabilities and limitations of WordPress and its rendering platforms.
2. Compatibility with WordPress and viewers to ensure consistent presentation across devices.
3. Development costs should be kept within predefined budgetary constraints.

# Assumptions

1. The target audience comprises individuals interested in exploring and purchasing fashionable clothing across various styles.
2. Users possess basic familiarity with online shopping procedures, including browsing, adding items to cart, and checkout processes.
