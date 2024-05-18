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

In the realm of literature, having an engaging online platform that will provide Books, Explore and read Books, and manage website content, the platform is crucial for authors to exhibit their work and captivate potential readers. The primary aim of this online store book is to present a collection of books authored by Faisal, enabling readers to explore his literary creations, garnering interest from readers, publishers, and enthusiasts alike. This project endeavors to develop and deploy a user-friendly online bookstore for Faisal, employing WordPress for its simplicity and versatility.

# Actors-Roles

1. Faisal: The Publisher aspiring to provide Books, Add Books, Update Books, remove Books.
2. Visitor: a user View Books, Search Book, and Pay a Book.
- Faisal (the Publisher) providing books.
- visitor making payments for books.
- visitor exploring and reading books on the platform.
# Context-Diagram
![cco.png](https://github.com/ASU-Faisal/SRS_Project/blob/main/cco.png)




# Use-Case
![jj.png](https://github.com/ASU-Faisal/SRS_Project/blob/main/jj.png)

Use Case Specification:-                                                          
| use case: ADD Book                                                                     | 
|---------------------------------------------------------------------------|
| ID: 1                                                                     | 
| Brief Description:|   
| The platform will display the settings for the admin (Faisal) panel to add new books|
|                   |
| Primary Actor:    |  
|                   |                         
|  Faisal           |                      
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
|  3. Admin will add books.                             |                                                                             
| Postconditions:                                       |                                                             
|  1. The Admin has displayed the platform details.     |            
|  2. The Admin has displayed section for adding books. | 
|  3. The Admin has add Books.                          |                                                                                    
| Alternative Flows:                                    |                                                      
| None.                                                 |

| use case: update books                                                    | 
|---------------------------------------------------------------------------|
| ID: 2                                                                     |   
| Brief Description:|   
| The platform provides functional management for admin (Faisal) to update books|
|                                                                               |
| Primary Actor:                                                                |  
|                                                                               |                         
|  Faisal                                                                       |                      
|                |                         
| Secondary Actors: |
| None.             |  
| Preconditions:    |
| 1. Admin will have an account| 
|  2. Admin will have to login to system|
| 3. Admin can update Books  |
|                            |
| main flow:        |
|  1.               |
|  2.               |
|  2.1.             |
|  2.2.             |                                     
|  1. Admin navigates to the "Platform Details" section.| 
|  2. System retrieves and displays platform details.  |
|  3. Admin will update books.                             |                                                                             
| Postconditions:   |                                                             
|  1. The platform has displayed the platform details. |            
|  2. The Platform has displayed history updated book.| 
|  3. The platform has update old Book.              |                                                                                    
| Alternative Flows:                                             |                                                      
| None.                                                          |

| use case: remove book                                                                     | 
|---------------------------------------------------------------------------|
| ID: 3                                                                      |  
| Brief Description:|   
|  The platform provides functional settings panel for admin(Faisal) to remove any books unwanted|
|                |
| Primary Actor: |  
|                |                         
|  Faisal        |                      
|                |                         
| Secondary Actors: |
| None.             |  
| Preconditions:    |
| 1. Admin will have an account| 
|  2. Admin will have to login to system|
| 3. Admin can remove Books  |
|                            |
| main flow:        |
|  1.               |
|  2.               |
|  2.1.             |
|  2.2.             |                                     
|  1. Admin navigates to the "Platform Details" section.| 
|  2. System retrieves and displays platform details.  |
|  3. Admin will remove unwanted books.                             |                                                                             
| Postconditions:   |                                                             
| None                                                           |                                                                                   
| Alternative Flows:                                             |                                                      
| None.                                                          |


| use case: view books                                                                     | 
|---------------------------------------------------------------------------|
| ID: 4                                                                      |  
| Brief Description:|   
|  The platform section where customer can be able to view his interested books|
|                |
| Primary Actor: |  
|                |                         
|  Customer      |                      
|                |                         
| Secondary Actors: |
| None.             |  
| Preconditions:    |
| 1. customer can view books       |
| 2. customer can  choose Book          |
| 3. customer can read books        |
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

| use case: search books                                                                    | 
|---------------------------------------------------------------------------|
| ID: 5                                                                      |  
| Brief Description:|   
|  The platform section where customer can search by multiple ways using filters for books|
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
| 3. customer can find book and choose more than one filtered output                        |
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

| use case: pay books                                                                      | 
|---------------------------------------------------------------------------|
| ID: 6                                                                      |  
| Brief Description:|   
|  the section when customer can choose his interested books and pay for the book|
|                |
| Primary Actor: |  
|                |                         
|  Customer      |                      
|                |                         
| Secondary Actors: |
| None.             |  
| Preconditions:    |
| 1. customer can add his payment info |
| 2. customer will choose the book and start pay          |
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

1. The website shall provide Books authored by Publisher.
2. the website shall provide updating books by publisher.
3. Books shall be categorized including Explore and Read Books services into different genres or themes for easy navigation.
4. the website shall provide payment services to the visitors.
5. the website shall provide easy GUI for view books.
6. the website shall provide notification for customer for their important books.
                        
# Quality Attributes

1. The website shall feature an appealing and intuitive design, highlighting book covers and descriptions effectively.
2. All book covers and images shall be of high quality, optimizing loading times for a seamless browsing experience.
3. The website shall offer user-friendly navigation, enabling visitors to explore books effortlessly.
4. The website should adapt seamlessly to various devices and screen sizes, including desktops, laptops, tablets, and smartphones.
5. The system should be capable of handling a large volume of concurrent users without significant degradation in performance.
6. The system should implement robust security measures to protect user data, including personal information, payment details, and browsing history.
# Constraints

1. Development must adhere to the capabilities and limitations of the WordPress and its rendering platforms.
2. Compatibility with WordPress and viewers to ensure consistent presentation across devices.
3. Development costs should be kept within predefined budgetary constraints.

# Assumptions

1. The target audience comprises individuals interested in exploring and purchasing books across various genres.
2. Users possess basic familiarity with online shopping procedures, including browsing, adding items to cart, and checkout processes.
