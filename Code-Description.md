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
* send data to BuildNavBar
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
* send data to BuildNavBar
* else
* end data to errorSystem

## buildSidebar
Dependencies: data, dom element id to build in.
Create dom element for container
Create dom element for text

## removeSidebar
Dependencies: click.
remove dom elements

## buildProductCard
Dependencies: data, dom element id to build in.
* Create dom element for product container
* Create dom element for product header text
* Create dom element for product image
* Create dom element for product reviews container
* Create dom element for product reviews text
* Create dom element for product price / button container
* Create dom element for product price text
* Create dom element for product button
* Create dom element for product button text
* Create dom element for product footer container
* Create dom element for product description text
* Create dom element for product stock amount text