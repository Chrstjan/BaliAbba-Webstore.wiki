# Landing Page

## createLoadingAnimation
Dependencies:  domelement id to build in, loading graphics url.
Create dom element for graphics
create dom element for text.

## removeLoadingAnimation
Dependencies: data
is data as expected
remove dom elements
else
errorSystem

## getCategoryData
Dependencies: API url.
send request to api url
when recieved data, convert data to readable format
send data to reciveCategoryData

## reciveCategoryData
Dependencies: Category data
* is data as expected
* send data to BuildSidebar
* else
* end data to errorSystem

## getProductData
Dependcies: API url.
send request to api url
when recieved data, convert data to readable format
send data to reciveProductData

## reciveProductData
Dependencies: Product data
* is data as expected
* send data to BuildSidebar
* else
* end data to errorSystem

## recivedAllData
Dependencies: All Data
* checks all required data is recived
* checks if all data is converted to the correct format
* else
* send data to errorSystem

## dataError
Dependencies: data requests
* if data fetching throws an error
* diagnose error
* display error in console to developer
* display error message in the dom to user
* retry fetching the data

## displayErrorMessage
Dependencies: data fetching error

* If the dataError function recives a error in data function
* Console log the error in details to the developer
* Dipslay a error message to the user in the dom
* run the data fetching functions again

## buildSidebar
Dependencies: data, dom element id to build in.
* Create DOM element to serve as the container for the sidebar.
* Create DOM element to represent the text within the sidebar.
* Populate the sidebar with category data by dynamically generating a list (`<ul>`) with list items (`<li>`) representing each category.


## removeSidebar
Dependencies: user click.
* Detect the user click event on the designated "x" button within the sidebar.
* Remove dom element serving as the sidebar container from the dom

## buildProductCard
Dependencies: product data, category data, dom element id to build in.
* Ensure the provided data is as expected and convert it if necessary.
* Create DOM elements for the product container, header text, image, reviews container, price/button container, button, footer container, description
* text, and stock amount text.
* Populate each element with the relevant content or attributes derived from the provided data.
 

## buildCategoryCard
Dependencies: category data, dom element id to build in.
* Ensure the provided data is as expected and convert it if necessary.
* Create a DOM element to serve as the container for the category card.
* Create DOM elements for the category image and header text.
* Populate each element with the relevant content or attributes derived from the provided data.