## Contents
* [**Welcome page**](#welcome)
* [**Catalog**](#catalog)
* [**Authentication**](#auth)
* [**Profile**](#profile)
* [**Cart**](#cart)

<a id="welcome"></a>
## Welcome page

When you initially enter the website, the welcome page is rendered, which provides the information about technologies used. In the header navbar there are several links - to cart and profile, that are not available until logging in. Also there is a button `Go to catalog`

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/4d287af8-b942-49bb-8338-02f6a84d6050" width="600">
</p>

<a id="catalog"></a>
## Catalog

Next step - the `Catalog` page that provides links to different categories of components

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/a63f4579-24e5-4852-8e37-cb27d8a24ac3" width="600">
</p>

In the individual category catalog you can see components, sort them by **price**, **title** and also choose the order of sorting strategy

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/7ddfa601-fecc-4fff-8384-966e8db87fbf" width="600">
</p>

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/13f0d19e-92e7-4b43-81c4-fe97770215a6" width="600">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/4cc8bcd0-ab1d-43a3-b17b-fc25d4e252b2" width="170">
</p>

For now, you can not add any components. The corresponding pop-up will notify you about that

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/b175f207-3ee1-44a3-b5d1-af7cdac5e764" width="600">
</p>

<a id="auth"></a>
## Authentication

After reviewing the catalog, you can authenticate in to your account. It is done on the 'Authentication' page. Initially, the login form is present. To proceed to registration, click on the `Don't have an account yet?` caption

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/818795f1-17c6-40ae-a07f-ee1914972c6d" width="600">
</p>

Now, you can finally see registration form. Required data for registering an account:
* **Firstname**
* **Lastname**
* **Username**
* **Email**
* **Password** (and password confirmation)

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/939a7db6-4363-4c24-b226-5ebb7a0efa64" width="600">
</p>

After registration and signing in, further requests to server will be authenticated with token sewn into the cookie, demonstrated on the diagram below

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/a752652f-ce2c-4945-9e40-db8c2385b40a" width="600">
</p>

Now it is possible to add components to the cart. A successful addition is indicated by the corresponding toast

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/64c26d6a-388c-44b7-b763-a691592a3143" width="600">
</p>

<a id="profile"></a>
## Profile

Also, important part is the personal data, which can be acessed in `Profile` page. There are shown such information as firstname, lastname, username, role, etc. Also the `Log out` button is present.

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/3fa50880-eef6-4d61-8b16-98aa2b072c16" width="600">
</p>

<a id="cart"></a>
## Cart

After adding several components, you can go to the `Cart` page, where you can see There is a functionality for changing the quantity, deleting the product and completely clearing the cart. The action is always additionally confirmed in order to avoid accidental deletions.

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/b1de3eb7-3c80-4efc-b835-cb6508f47830" width="600">
</p>

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/33f48be0-9bd1-4104-8f87-b3d97317e96b" width="600">
</p>

After searching for right components, you finally can submit order. It is also confirmed by corresponding pop-up

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/e5f390fc-80ed-46f3-bf27-c9a4bef3ce85" width="600">
</p>

When you submit your order, a pop-up message will appear with information about the successful submission.

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/d7b3a7f2-c738-4cbe-a4e9-fba55f50784a" width="600">
</p>

Also, do not forget to check your email, to which an mail with order information is sent.

<p align="center">
<img src="https://github.com/Whynot830/whynotpc-svelte/assets/89905476/e73d1273-9cc5-4f74-9adc-5276639a2472" width="600">
</p>

Congratulations, you have made your order in WhynotPC!