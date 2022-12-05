If you are a grocer, you should be allowed to enter with your username and password to this page, first you'll see the providers that are registered with catvision and therefore, from which you can place orders through the app.


![image](https://user-images.githubusercontent.com/80431757/205534518-fd4897b3-ec3d-4f62-bf74-c4963153fce3.png)


***
## Products list

When you click on "place an order" on the providers screen, the list of products of that company will be displayed, you can choose the quantity of products you want to order and add them to the cart.

**It is important to mention that the "add to cart" functionality is still under development!**


![image](https://user-images.githubusercontent.com/80431757/205535136-014d0f73-04f8-4ee2-b962-76511a22d939.png) 

For the Products-List page we consume a backend service (https://catvision-secure.proyectos-vash-tec-cem.net/product/get-all?[company_id=1](https://catvision-secure.proyectos-vash-tec-cem.net/order/getOrders?company_id=1)) this returns all the products that a company have, it receives the company id.


***
## Cart

When you add a product to cart, it'll be displayed by clicking on the cart icon in the upper right corner. here you'll visualice your selected products, the quantity of each product, the total product count, and the total cart count. You can also delete cart items.
Finally when you click on "place order" button your order is sent to the corresponding company.

**It is important to mention that the "place order" functionality is still under development!**


![image](https://user-images.githubusercontent.com/80431757/205536098-c3f24362-242c-45b8-84b1-f37adc22d05b.png)
