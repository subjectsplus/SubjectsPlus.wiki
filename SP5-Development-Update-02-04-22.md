# SP5 Development Update 02-04-22

## Changes
  
  - The "Load More" Record results are not infinite scroll, instead more results are loaded via an onclick.
  - Refactored the React directory structure so that best practices are followed.
  - - The model followed is similar to:
    + https://engineering.udacity.com/react-folder-structure-for-enterprise-level-applications-f8384eff162b
  - Added new endpoints to the API for guides, tabs, sections, and pluslets
  - Began work on Dark and Light mode admin styles.
    + The user preference is stored in LocalStorage
  - The Styles directory structure has been refactored into a backend/frontend model
  - Updated Twig templates and Styles for FAQs, Login, and Dashboard
  

## Going Forward
  - Begin work on Guides interface incorporating both the API and React components.
  - Guide Tabs will be a React component that are editable and able to be reordered via drag and drop.
    + This requires refactoring Symfony form approach to work with React components to display the form fields.
  - Implement a multi-select, autocomplete, filtered resutls React component for the FAQ subject associations and FAQ collections using React-Select library.
<img width="1192" alt="Screen Shot 2022-02-04 at 1 45 11 PM" src="https://user-images.githubusercontent.com/10423452/161086090-3c02da10-5c56-405c-97e3-ea62f3349a38.png">

<img width="1180" alt="Screen Shot 2022-02-04 at 1 45 19 PM" src="https://user-images.githubusercontent.com/10423452/161086148-950e1917-6bf6-4482-b74a-5dd2eecf33c2.png">
<img width="660" alt="Screen Shot 2022-02-04 at 1 46 04 PM" src="https://user-images.githubusercontent.com/10423452/161086153-c86d27e8-4a43-4c7f-8e84-de16dd7337cf.png">
<img width="492" alt="Screen Shot 2022-02-04 at 1 46 18 PM" src="https://user-images.githubusercontent.com/10423452/161086154-e1ff68b1-fab4-487f-87f2-cb8167a4df61.png">
<img width="489" alt="Screen Shot 2022-02-04 at 1 46 27 PM" src="https://user-images.githubusercontent.com/10423452/161086159-9a35f792-62c1-4a3b-8c6e-02c88ec0fb98.png">
<img width="494" alt="Screen Shot 2022-02-04 at 1 46 39 PM" src="https://user-images.githubusercontent.com/10423452/161086164-2a0778f7-8eb5-442d-a03b-8a5978b19dcc.png">

