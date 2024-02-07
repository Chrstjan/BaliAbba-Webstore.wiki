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

## buildSidebar
Dependencies: data, dom element id to build in.
Create dom element for container
Create dom element for text

## removeSidebar
Dependencies: user click.
remove dom elements

## buildProductCard
Dependencies: product data, category data, dom element id to build in.
* data is as expected
* data is converted
*  Create DOM elements for the product container, header text, image, reviews container, price/button container, button, footer container, description
 * text, and stock amount text.
 * Populate each element with relevant content or attributes as needed.

## buildCategoryCard
Dependencies: category data, dom element id to build in.
* Data is as expected
* Data is converted
* Create dom element as category card container
* Create dom element for category image
* Create dom element for category header text
* Populate each element with relevant content or attributes as needed.