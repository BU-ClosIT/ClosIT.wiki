Contributions  
Dhruv \- Implementation of back-end functionality  
Evyn \- Firebase implementation, polishing UI  
Jason \- Documentation, Use case diagrams

# **Overview**

ClosIT is a web-based application that combines fashion recommendations and live weather data to provide unique insights. This system allows users to input a location and receive fashion suggestions adjusted to their local weather conditions.

The main benefit this provides is that it allows users to quickly and easily generate outfit recommendations for wear on a day to day basis, creating a convenient experience tailored to their needs thereby reducing decision fatigue and saving precious time in the day.

The scope of this project encompasses all components required to fulfill this objective, including data retrieval from a data API, querying a fashion database, integrating a large language model (LLM) to provide suggestions, and a frontend user interface (UI) allowing for user interaction. Beyond this scope are features such as mobile applications and features that require authentication.

This will run in the web browser, with compatible interfaces for mobile and desktop devices. It requires internet access to be used, relying on the availability of application programming interfaces (APIs) for retrieving weather data and prompting the LLM.

# **Detailed Requirements**

To complete a query, the user should be able to select a date and time into a form field with a calendar dropdown, defaulting to the current date and time. From there, the weather API will retrieve the weather for the relevant dates and display it for the user. The user will also be able to select options such as specifying articles of clothing and other parameters for specifying the type of outfit they want to wear and what occasion it is intended for. Upon pressing a button the user should send this information as a prompt for the LLM, which will return a set of outfits to be displayed on the user’s end thus completing the process.

To add items into their virtual closet, the user will press a button to add a new clothing item. From there, they should manually insert details of a certain clothing into specific fields corresponding to attributes in the database, along with additional notable details at their discretion. Finally, they should be able to finalize and add it to the database by pressing a save button. They should also be able to edit or delete entries for existing items by pressing them in the UI display and clicking on one of two options. The edit option should let the user edit specific fields, while the delete button should provide a confirmation before removing the item from the database.

# **High-Level Requirements**

## Functional Requirements

| Requirement               | Description                                                                                                                                                           |
| :------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Weather data retrieval    | The system shall fetch weather data from a third-part API                                                                                                             |
| Fashion database lookup   | The system shall query the fashion database for suitable items                                                                                                        |
| LLM suggestion            | The system shall use a LLM to return results in a way that can be interpreted in the UI                                                                               |
| Update user interface     | The system shall update the UI with suggestions as required                                                                                                           |
| Text input fields         | The system shall include fields for time, occasion, or additional suggestions allowing a user to customize the LLM query                                              |
| Generate feature          | The user shall be able to generate multiple outfits at the press of a button                                                                                          |
| Visualization feature (?) | The user shall be able to select outfits that they want to visualize, rendering it in a computer generated image                                                      |
| Re-select option (?)      | The user shall be able to change specific parts of an outfit, either manually choosing something from their wardrobe or prompting the LLM for replacement suggestions |

##

## Non-Functional Requirements

| Requirement     | Description                                                                                        |
| :-------------- | :------------------------------------------------------------------------------------------------- |
| Performance     | Response times shall be less than 5 seconds, factoring in time required for generating a response. |
| Availability    | The system shall maintain \>95% uptime during the project demo                                     |
| Scalability     | The system shall support at least two separate users                                               |
| Security        | The system shall sanitize inputs to prevent SQL injection and LLM prompt injection                 |
| Usability       | The UI shall be made to be intuitive and user friendly                                             |
| Maintainability | Ease of updating databases, LLM prompt templates                                                   |

# **Users**

# **Primary/End User (ClosIT User)**

- # A person who interacts directly with the system to manage their digital wardrobe and get outfit recommendations.

**Actors**

**Weather API (AccuWeather)**

- Provides real-time weather data for outfit generation.

**Gemini LLM (Google Gemini API)**

- Generates outfit recommendations based on weather and closet data.

**Roles**

### **Role: User**

Permissions:

- Add, update, delete, and view clothing items.

- Request outfit suggestions.

- Re-randomize suggestions.

- Save outfit recommendations.

- Request visualization (optional).

# **Use Case and Activity Diagram**

<img width="1122" height="656" alt="srs1" src="https://github.com/user-attachments/assets/9727e620-3afe-481b-9fad-d048cf9027cb" />

### **1\. Add Clothing Item**

**Actor:** User  
 User enters clothing details manually (type, color, size, etc.) to store in the closet database.

### **2\. Update/Delete Clothing Item**

**Actor:** User  
 User modifies or removes existing wardrobe items.

### **3\. View Closet**

**Actor:** User  
 User browses or searches existing clothing items.

### **4\. Request Outfit Recommendation**

**Actor:** User  
 **Includes:**

- System fetches weather from **Weather API**
- Sends closet \+ weather context to **Gemini LLM**
- LLM generates suggestions

### **5\. Re-randomize Outfit**

**Actor:** User  
 User asks for a new recommendation without entering new inputs.

### **6\. Save Outfit**

**Actor:** User  
 User saves a generated combination for later reuse.

### **7\. Visualize Outfit (Stretch feature)**

**Actor:** User  
 **Includes:**

- System calls **Canva AI**
- Generates outfit visualization image

#

# **User Stories**

As a user, I want to r**eceive outfit recommendations based on current weather** so I can **dress appropriately without checking multiple apps**.

<img width="742" height="1027" alt="srs2" src="https://github.com/user-attachments/assets/fb4b9d38-fac1-4850-b450-1d94ea577776" />

As a user, I want to **get multiple recommendations and be able to choose between them** so I have **variety to choose from**.

<img width="870" height="1186" alt="srs3" src="https://github.com/user-attachments/assets/af6394aa-fbfa-4775-b5b7-2841e18cf62b" />

As a user, I want to be able to **adjust the prompt to consider specific events or dress codes** so I **receive more tailored recommendations**.

As a user, I want to **filter recommendations in certain styles** so I can **match results to my preferences**.

As a user, I want to see a **summary of the current weather** to **understand the reason behind recommending certain pieces of clothing**.

As a user, I want to **filter recommendations by clothing type** (i.e. shoes, accessories, tops) so I can **focus on the items I need**.

As a user, I want to **save outfits along with the weather they’re intended for** so I can **reuse them later**.

As a user, I want to be able to **manually choose date and location** so I can **prepare multiple outfits in advance when necessary** (i.e. for traveling)

# **User Interfaces**

#

## Desktop UI
<img width="981" height="625" alt="desktopui1" src="https://github.com/user-attachments/assets/af4117c3-e2a1-45b4-a1ff-5b8005fd2c2f" />

<img width="975" height="628" alt="desktopui2" src="https://github.com/user-attachments/assets/b9119958-21aa-40a7-8cc8-15b7eaca77bc" />

<img width="1084" height="706" alt="desktopui3" src="https://github.com/user-attachments/assets/a5eb4b67-8546-4f58-8ef2-671db6f3ca2d" />

## Mobile UI

<img width="1101" height="520" alt="mobileui1" src="https://github.com/user-attachments/assets/cb5e2f40-3023-427f-98fd-d2d8751decaf" />
