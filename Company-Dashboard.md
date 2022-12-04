## Home

On the dashboard screen we find two main components, the first would be the map and the second would be the orders to the company.

![image](https://user-images.githubusercontent.com/47044890/205520427-4b68ec1c-b42e-4f33-b621-1817244df487.png)

### Map

In order to display the map it is necessary to have a google maps API-KEY, this map shows us pins of the places where the stores affiliated with the company are located

![image](https://user-images.githubusercontent.com/47044890/205520832-3ff23e46-d1f8-4ebe-9968-90dd7dff60fd.png)

For the map component we consume one backend service (https://catvision-secure.proyectos-vash-tec-cem.net/store/getAllStores) which returns the coordinates where each store is located

### Orders

For the orders component we consume one backend service to which we have to pass a token and the id of the company with which we are working (https://catvision-secure.proyectos-vash-tec-cem.net/order/getOrders?company_id=1) this returns the orders that the stores have made to the company and have not yet been delivered

![image](https://user-images.githubusercontent.com/47044890/205521104-0f12c8e3-f2b9-4a8d-8f8c-ab45a217753c.png)

## Stores

On the stores screen we display different KPIs that can be useful to the company, these have two filters, by store and dates

![image](https://user-images.githubusercontent.com/47044890/205521811-64334176-f789-45c5-b60d-b4cf47f6ff45.png)

For the Stores page we consume four backend services (https://catvision-secure.proyectos-vash-tec-cem.net/store/getAllStores) this returns all the stores that are affiliated with the company.

(https://catvision-secure.proyectos-vash-tec-cem.net/store/getProducts?store_id=1) this returns all the products affiliated with the store and company.

(https://catvision-secure.proyectos-vash-tec-cem.net/order/getSalesProduct?start_month=01&start_year=2022&store_id=1&end_month=12&end_year=2022) this returns the products that have been sold in each period and their totality in sales.

(https://catvision-secure.proyectos-vash-tec-cem.net/order/getOrders?store_id=1&company_id=1) this returns orders between a store and the company

## Add new store

This page helps us so that the company can ask us to add a company in a new place

![image](https://user-images.githubusercontent.com/47044890/205522291-d275b897-80c3-47a1-aad5-e87f26fda9b5.png)

For the New store page we consume one backend service (https://catvision-secure.proyectos-vash-tec-cem.net/store/create) this sends us an email requesting to create a new store.

We also use the google maps API to be able to transform an address to coordinates and that these can be sent for the new store.

## Add new product

On this page companies can add new SKUs to be identified on the refrigerators.

![image](https://user-images.githubusercontent.com/47044890/205522560-8b7ae047-e724-4f04-bfca-c6b81e7455ed.png)

For the New product page we consume one backend service (https://catvision-secure.proyectos-vash-tec-cem.net/product/create) this sends the information needed to add the new product to the database.

