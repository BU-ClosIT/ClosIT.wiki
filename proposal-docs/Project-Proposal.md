BU METCS 673 - Software Engineering
Fall 2025
Group 5 - Project Proposal

Project Name: ClosIT

Proposal: For our project, we will build a web application where a user can input their clothing items into a ‘closet’ database, using a Weather API along with a LLM to analyze the weather and recommend an outfit using a combination of clothing from the user’s closet.

Due to the complexity of creating and integrating a system to reliably and efficiently automate the adding of wardrobe items from images, which may require scraping websites to cross-reference specific clothes or manually validating each item, the current system will be designed for clothing items to be added to the database entirely manually.

The closet database will contain certain fields to organize clothing. Clothing will be separated by layer and type. For example it could be divided into categories like: tees, sweaters, hoodies, jackets, pants, shorts, skirts, hats, gloves, watches, necklaces, bracelets, rings, earrings, etc. Factors such as color and size may be relevant for determining which clothing items it might be paired with, while factors such as color, material, and thickness may be taken into consideration depending on seasons and temperatures.

Users will also be able to add notes to specific clothing items aside from these fields, like if one item their favorite t-shirt or what they might usually pair it with.

The LLM will have a built-in prompt that pulls the current weather forecast and generates from something along the lines of “The weather today will be <weather> and I will be dressing for <event>, can you generate a few clothing ideas from my closet that match these factors? Please consider fashionable color and style combinations that match the current season and forecast, and return a list of items in CSV format.” The output could then be taken and formatted into a list of items that would be more user-friendly and visually appealing.

Potential features include a feature to ‘re-randomize’ or manually select a specific piece of clothing they want to change, as well as an option to ‘save’ a specific outfit combination along with its suggested climate to choose from later. Another feature would allow a user to adjust the prompt when requesting outfits for certain events, such as lighter clothing for hikes or formal outfit combinations tailored to special occasions.

It may also be possible to input all of these individual clothing items into a prompt and generate an image using AI containing each piece in order to help visualize what the final outfit may look like. This would be useful for people that might struggle to visualize how the final combination would look like and saves the trouble of constantly trying on different clothing items which may become tedious if they generate many different outfits.

Future additions may also be able to recommend clothing items that may complement the user’s existing wardrobe from current fashion trends. However, this remains a stretch goal separate from the core functionality of the project.

Benefits: This tool could prove useful for users who want to save the time and hassle of coming up with personalized outfits through trial and error, especially as climates and styles can rapidly change with the shifting of seasons and as different dress codes come into consideration. From working adults who constantly find a need to dress for the occasion when going to work or formal events, to the many people who just put on anything to keep warm yet find themselves wanting to up their fashion game, this tool can provide an invaluable resource for creating fresh new outfits on demand or putting a twist on existing favorites.

Technologies
React - Typescript
FastAPI (use Firebase SDK)
Firebase (using SDKs) for sample database
Firebase Functions calling firebase database and APIs
Public APIs
Google Gemini API
AccuWeather
Canva AI image generator from text/image prompt

Team Members and Roles:

Dhruv Prajapati  - Frontend developer, Frontend/backend integration engineer, Tester
Evyn Newton -  Database architect, Frontend developer, UX designer
Jason Fong - Backend developer, QA and testing, meeting/task coordinator, documentation writer
