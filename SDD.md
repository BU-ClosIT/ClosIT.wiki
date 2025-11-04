BU METCS 673 \- Software Engineering  
Fall 2025  
Group 5 \- Software Design Document

**Github Repository:** [https://github.com/BU-ClosIT/ClosIT](https://github.com/BU-ClosIT/ClosIT)  
**Organization Page**: [https://github.com/BU-ClosIT](https://github.com/BU-ClosIT)  
**Dev Project Kanban Board**: [https://github.com/orgs/BU-ClosIT/projects/1](https://github.com/orgs/BU-ClosIT/projects/1)   
**Non-Development Tasks Kanban:** [https://github.com/orgs/BU-ClosIT/projects/3](https://github.com/orgs/BU-ClosIT/projects/3)   
**Wiki:** [https://github.com/BU-ClosIT/ClosIT/wiki](https://github.com/BU-ClosIT/ClosIT/wiki)   
**Release Branch direct link:** [https://github.com/BU-ClosIT/ClosIT/tree/0.0.1-init-release](https://github.com/BU-ClosIT/ClosIT/tree/0.0.1-init-release) 

## **Contributions**

Dhruv  
Designed comprehensive UML class diagrams to define system behavior and data flow, ensuring clear alignment between frontend requirements and backend logic. Implemented RESTful API endpoints in the backend for core features, enabling smooth client–server communication. Conducted unit and integration testing using tools like Postman and pytest to validate endpoint reliability, performance, and adherence to business rules.

Evyn  
Designed initial frontend UI low fidelity mockup. Laid out folder structure of both frontend and backend components. Continued development of firebase functions and initial wiring of frontend to backend calls. Implemented calls to external APIs in reusable patterns. Completed initial working prototype of recommendation engine for demos. Began implementing closet interaction functionality on both frontend and backend.

Jason  
Development on a frontend UI to display outfits, creating a reusable component for displaying clothing items on outfit and closet pages. Created a popup to expand out item details that will be further expanded to allow a user to easily make and save changes. Added documentation to include external API endpoints and provide an overview of major components.

## **Introduction**

This Software Design Document is intended to serve as an organized layout of our ClosIT architecture, detailing the frontend and backend aspects of our model as well as both the internal and external API calls required to fulfill its intended functionality.

## **System Overview**

Our system relies on four major aspects: A frontend for users to generate and view outfits, a database that holds clothing items to be coordinated into outfits, external APIs to retrieve external data, and a backend that performs internal API calls and handles other functions that make the system work.

<img width="858" height="654" alt="overview" src="https://github.com/user-attachments/assets/450bab5b-93a6-4da4-a767-76a39a5b1dbd" />

## **Database Architecture**

The database section centers on a ClosetItem class that stores information relevant to specific clothing items. The Outfit class stores a list of ClosetItems along with the outfit name and timestamp it was created, using an update(ClosetItem) function to update all relevant fields at once. The User class stores a user’s ID, name, age, and location. It also holds a list of ClosetItems to store the items owned by them as well as a list of outfits they’ve saved for future use, as well as functions to get and modify values.

<img width="609" height="557" alt="architecture" src="https://github.com/user-attachments/assets/3cd6efb2-7cba-4bad-a239-6427fe1e4e3b" />

## **UI Architecture**

The frontend uses Next.js and Typescript to create an intuitive interface with multiple pages for providing an overview, viewing and modifying a closet, or generating and displaying outfits.

The overview page retrieves the current weather from a combination of APIs in the backend, using one to retrieve geolocation from the user’s IP request, and another to find the current weather at that specified location. Alongside that is an interface allowing the user to discuss weather or clothing related topics with a chatbot powered by Gemini.

<img width="1084" height="706" alt="desktopui3" src="https://github.com/user-attachments/assets/5c492dcb-0e57-4b17-8b88-07ff6ef6be78" />

<img width="742" height="1027" alt="srs2" src="https://github.com/user-attachments/assets/027c692c-b8f9-48e2-be24-451a7033d94d" />

The closet page interacts with the Firebase database, letting a user add new clothing items or modify existing items to it. Clothing is sorted into one of 8 categories depending on where they’re worn and containing fields such as *id, name, category, subcategory, color, material, size, brand, purchaseDate*, and *misc*.

<img width="981" height="625" alt="desktopui1" src="https://github.com/user-attachments/assets/a2a92fa5-3406-45dd-9c4a-accfe26fe1de" />

In the outfit page, it uses both the current weather and the user’s closet to recommend appropriate clothing outfits. It also features an option for users to input additional requirements or considerations while generating outfits. Multiple outfits are generated at a time, and users can “refresh” specific ones as they see fit if some combinations are not to their liking.

<img width="972" height="480" alt="outfitpage" src="https://github.com/user-attachments/assets/73794b49-1865-46f6-a0df-6eb9ad11aeb4" />

<img width="870" height="1186" alt="srs3" src="https://github.com/user-attachments/assets/73d7d3dd-35b6-47ea-90aa-2e4e8b8f99e2" />

## **Mobile Overview**

<img width="1101" height="520" alt="mobileui1" src="https://github.com/user-attachments/assets/c7eade63-d4b6-4215-8ebb-283137f0728a" />

## **Frontend Architecture Design**

Following the recommended NextJS pattern using typescript. Bootstrapped using  
`npx create-next-app`

├── **public**  
└── **src**  
    ├── **app** *uses nextjs \`app\` folder structure for automatic routing*  
    │   ├── **ai-chat** *screen for interacting directly with the chat-bot*  
    │   ├── **api** *reverse proxy to firebase functions*  
    │   │   ├── **getClosetByUserId**  
    │   │   ├── **getCurrentWeather**  
    │   │   └── **getRecommendation**  
    │   ├── **closet** *closet management screen*  
*|\_***\[slug\].tsx** *individual item management screen*   
    │   └── **dashboard** *main screen for the whole app,*  
    ├── **components** *individual components are stored here for reusability*  
    │   ├── **cards**   
    │   └── **shared**  
    │       └── **nav**  
    ├── **hooks** *reusable react hooks*  
    ├── **model** *types and classes, some are shared with the backend*  
    │   ├── **closet**  
    ├── **services** *services for interacting with external apis (primarily firebase functions backend)*  
    └── **util** *utils and helper functions*

## **Backend Architecture Design**

Backend Folder structure is as follows \-   
**.**  
├── **functions**  
│   └── **src**  
│       ├── **model *i****ncludes all classes and types for the backend (some are shared by copy/paste to the frontend)*  
│       ├── **on-request** *includes all https functions that are deployed to firebase cloud services through index.ts*  
│       ├── **services** utils for interacting with external APIs  
│       └── **util** *internal utils and helper functions*  
|        └── **index.ts** *main entry point for firebase deploying specific functions*  
└── **public**

## **Firebase Function API Endpoints**

Firebase Function: ***getClosetByUserId***

| Purpose | Get all items in a user’s closet by by their user ID |
| :---- | :---- |
| Method | GET |
| Endpoint | GET https://getclosetbyuserid-6p7lfy6g4a-uc.a.run.app/?userId={userId} |
| Request Format: String (itemId) |  |
| JSON (empty outfit) | {\[  {     "id": { "stringValue": "hoodie001" },     "name": { "stringValue": "Black Hoodie" },     "category": { "stringValue": "outerwear" },     "subCategory": { "stringValue": "hoodie" },     "color": { "stringValue": "\#000000" },     "material": { "stringValue": "cotton blend" },     "size": { "stringValue": "L" },     "brand": { "stringValue": "Uniqlo" },     "purchaseDate": { "stringValue": "2024-12-02" },     "notes": { "stringValue": "Good for slightly colder weather or layering" } },  {    "id": { "stringValue": "hoodie002" },     "name": { "stringValue": "White Hoodie" },     "category": { "stringValue": "outerwear" },     "subCategory": { "stringValue": "hoodie" },     "color": { "stringValue": "\#ffffff" },     "material": { "stringValue": "cotton blend" },     "size": { "stringValue": "L" },     "brand": { "stringValue": "Uniqlo" },     "purchaseDate": { "stringValue": "2024-12-02" },     "notes": { "stringValue": "Good for slightly colder weather or layering" } }, … \]} |

Firebase Function: ***setItemInCloset***

| Purpose | Create new Clothing item in Firebase database |
| :---- | :---- |
| Method | POST |
| Endpoint | POST https://setItemInCloset-6p7lfy6g4a-uc.a.run.app/ |
| Request Format: JSON | {   “userId”: “{userId}”,   "fields": {     "id": { "stringValue": "hoodie001" },     "name": { "stringValue": "Black Hoodie" },     "category": { "stringValue": "outerwear" },     "subCategory": { "stringValue": "hoodie" },     "color": { "stringValue": "\#000000" },     "material": { "stringValue": "cotton blend" },     "size": { "stringValue": "L" },     "brand": { "stringValue": "Uniqlo" },     "purchaseDate": { "stringValue": "2024-12-02" },     "notes": { "stringValue": "Good for slightly colder weather or layering" }   } } |
| JSON (new item details) | {   "name": "projects/myapp/databases/(default)/documents/closet/hoodie001",   "fields": {     "id": { "stringValue": "hoodie001" },     "name": { "stringValue": "Black Hoodie" },     "category": { "stringValue": "outerwear" },     "subCategory": { "stringValue": "hoodie" },     "color": { "stringValue": "\#000000" },     "material": { "stringValue": "cotton blend" },     "size": { "stringValue": "L" },     "brand": { "stringValue": "Uniqlo" },     "purchaseDate": { "stringValue": "2024-12-02" },     "notes": { "stringValue": "Good for slightly colder weather or layering" }   },   "createTime": "2025-10-30T20:12:45.123Z",   "updateTime": "2025-10-30T20:12:45.123Z" } |

Firebase Function: ***updateItem***

| Purpose | Update existing Clothing item in Firebase database |
| :---- | :---- |
| Method | POST |
| Endpoint | POST https://updateItem-6p7lfy6g4a-uc.a.run.app/ |
| Request Format: JSON (id, fields to update) | {   “userId”: “{userId}”,   "fields": {     "id": { "stringValue": "hoodie001" },     "name": { "stringValue": "White Hoodie" },     "color": { "stringValue": "\#ffffff" },   } } |
| JSON (updated item details) | {  “itemId”: “hoodie001” } |

Firebase Function: ***getItemById***

| Purpose | Get existing Clothing item in Firebase database |
| :---- | :---- |
| Method | GET |
| Endpoint | GET https://getItemById-6p7lfy6g4a-uc.a.run.app/?itemId={itemId} |
| Request Format: String (itemId) |  |
| JSON (empty outfit) | {   “userId”: “{userId}”,   "fields": {     "id": { "stringValue": "hoodie001" },     "name": { "stringValue": "White Hoodie" },     "color": { "stringValue": "\#ffffff" },   } } |

Firebase Function: ***removeItem***

| Purpose | Delete existing Clothing item in Firebase database |
| :---- | :---- |
| Method | DELETE |
| Endpoint | DELETE https://removeItem-6p7lfy6g4a-uc.a.run.app/ |
| Request Format: String (itemId) | “hoodie001” |
| JSON (empty outfit) | {} |

Firebase Function: ***aiQuery***

| Purpose | Generic query to Gemini |
| :---- | :---- |
| Method | POST |
| Endpoint | POST  https://aiQuery-6p7lfy6g4a-uc.a.run.app/ |
| Request Format: JSON  | { “query”: string } |
| JSON (empty outfit) | {} |

Firebase Function: ***getOutfitRecommendation***

| Purpose | Get outfit recommendation based on current location from IP by request headers and user’s closet |
| :---- | :---- |
| Method | GET |
| Endpoint | GET  https://getOutfitRecomendation-6p7lfy6g4a-uc.a.run.app/ |
| Request Format: JSON  |  |
| JSON (empty outfit) | {} |

Firebase Function: ***getWeatherByLocation***

| Purpose | Get weather for current location based on IP from request headers |
| :---- | :---- |
| Method | GET |
| Endpoint | GET  https://getOutfitRecomendation-6p7lfy6g4a-uc.a.run.app/ |
| Request Format: JSON  |  |
| JSON (empty outfit) | {} |

**External API Endpoints**

Geolocation from IP

| Purpose | Takes IP and retrieves latitude/longitude Used to determine the weather at the location |
| :---- | :---- |
| Method | GET |
| Endpoint | http://ip-api.com/json/${ip} |
| Request Format: String (IP address) | https://ip-api.com/json/8.8.8.8 |
| Response Format: JSON (including latitude, longitude) | { "status": "success", "country": "United States", "regionName": "New York", "city": "New York", "lat": 40.7128, "lon": \-74.0060, "timezone": "America/New\_York" } |

AccuWeather: cityKey from coordinates

| Purpose | Takes coordinates and retrieves city key Used to identify city to retrieve weather from |
| :---- | :---- |
| Method | GET |
| Endpoint | https://dataservice.accuweather.com/locations/v1/cities/geoposition/search?q=${geoPosition} |
| Request Format: JSON (latitude, longitude) | {   "latitude": 40.7128,   "longitude": \-74.0060 } |
| Response Format: integer | 349727 (Corresponding to NYC) |

AccuWeather: Weather from cityKey

| Purpose | Uses city key to identify weather at location |
| :---- | :---- |
| Method | GET |
| Endpoint | https://dataservice.accuweather.com/currentconditions/v1/${cityKey}\` |
| Request Format: integer (cityKey) | 349727 (Corresponding to NYC) |
| Response Format: JSON (weather data) | {     "LocalObservationDateTime": "2025-11-02T10:45:00-04:00",     "EpochTime": 1700xxxxxxx,     "WeatherText": "Partly cloudy",     "WeatherIcon": 3,     "HasPrecipitation": false,     "PrecipitationType": null,     "IsDayTime": true,     "Temperature": {       "Metric": { "Value": 12.3, "Unit": "C", "UnitType": 17 },       "Imperial": { "Value": 54.1, "Unit": "F", "UnitType": 18 }     },     "MobileLink": "http://m.accuweather.com/en/us/new-york-ny/10007/current-weather/349727",     "Link": "http://www.accuweather.com/en/us/new-york-ny/10007/current-weather/349727"   } |

Gemini API Request

| Purpose | Recommend outfits matching the current weather, user preferences, and existing closet |
| :---- | :---- |
| Method | POST |
| Endpoint | https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent |
| Request Format: JSON (LLM prompt) | { "You are a helpful assistant for picking clothes. Please generate an outfit considering fashionable color and style combinations that match the current season and forecast, and return a response as a list of items in a parseable JSON format. If you pick multiple items from the same category (i.e. 2 outerwears), make sure they don't conflict unless stylistically fitting. The current weather is {currentWeather} and the user is inclined towards clothing that matches {userPreferences} styles. Please select clothing items from {currentUserCloset} only.",currentWeather: “”,userPreferences: "",currentUserCloset: “”, } |
| JSON (outfit details) | {     name: "Outfit 1",     items: \[       { id: "2", name: "White Tee", category: "tops", color: "\#ffffff", size: "L" },       { id: "4", name: "Jeans", category: "bottoms", color: "\#111111", size: "32" },       { id: "3", name: "Sneakers", category: "footwear", color: "\#cccccc", size: "10", brand: "Nike" },     \], } |
