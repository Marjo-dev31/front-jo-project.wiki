# User Manual for "Billeterie Officielle des Jeux Olympiques"

"Billeterie Officielle des Jeux Olympiques" is a web application for the organisation of the Olympic Games in Paris (France). 
It allows you to see the offers and the sporting events or buy tickets to attend events.

## Parts

There are 2 parts: 
* front-office (for all visitors)
* back-office (for administrator) **To find out the admin email and password, see the copy of the corrected filing on "évaluation Studi" or contact to marjory.bravo.dev@gmail.com**

### Front-office:
This part allow you to see information and buy tickets.

There is a menu (navbar) to navigate pages. 
There are several pages:
 * 'Accueil': Groups in order a welcome text with link to reservation form, an accordion to show different images on mouse-over, a list of sporting events with button 'voir +' to display the description.

* 'Offres': Displays all offers with photo, title, description and price.
Below there is the form to select offer, sporting event and quantity. Add to cart with button 'Valider'.
In the menu, you can find the number of item in your cart.

* 'Panier': Your items summary in table with title of offer, title of sporting event, the quantity and the total.
With icons '-' or '+', you can decrement or increment the quantity of each items. The total by items and cart total are automatically reset.
With button 'Valider':
    - if you are login, a modal to the paiement is open. Fill in the form and the validation records your cart and generate your tickets.
    - if you are not login yet, you are redirected to the login page.

* 'Connexion': Displays a form with email and password. Allows administrator to access back-office and user to access their personal account.

* 'Espace personnel': This part is only access after connection by visitor. The connection is authorized for 3 hours. There are 2 parts. A table with your credentials you can change with the edit icon and a table with all your tickets you can download with download icon in PDF format. This PDF contain your QR code.

### Back-office: 
This part is only access after connection with admin role. The connection is authorized for 3 hours.
**To find out the admin email and password, see the copy of the corrected filing "évaluation Studi"**

The menu is different with a new button 'Dashboard' and the button 'Déconnexion' replace 'Connexion'

There are several section:
* 'Offres': Displays a table with all offers.
Click on edit icon displays a form to modify the offer.
Click on 'x' icon deletes the line.
Below the table, click on the '+' icon displays a form to add new offer. 
Click on - icon removes the form.

* 'Epreuves': Display a table with all sporting events.
Click on edit icon displays a form to modify the sporting event.
Click on 'x' icon deletes the line.
Below the table, click on the '+' icon displays a form to add new sporting event. 
Click on - icon removes the form.

* 'Vente': Display a chart showing the total number of sales per offer.

## Elements

* The logo in navbar redirect to the home page.
* Button: All buttons are disabled if the form is not valid. All button change on mouse-over.
* Link: All links change on mouse-over.
* Form: All input in form have an attribute 'required' and some rules to be valid (email pattern, password pattern, ...).
If there is an error in an input, an alert message is display.
* Menu: On screen <768 pixels, the menu is replace by a burger-menu. Click on burger-menu displays a list of links to navigate pages.
* Footer: On all pages, the footer displays address, a link to 'Politique de confidentialité' page and the rules with the personal data and a link to 'CGV', the GTC (General Terms and Conditions).