## Installation

First, [install Meteor](https://www.meteor.com/install).

Second, download [HANA-MARKET](https://github.com/ICS427-Team-HOKY/HANA-MARKET), and request permission to gain access to HANA-MARKET. 

Third, cd into the app/ directory and install required libraries: meteor:

```
$ meteor npm install
```

## Running the Application

After installation, you can run the application by typing:

```
$ meteor npm run start
```
The first time running the application will add default users: 

```
$ meteor npm run start

> meteor-application-template-react@ start /Users/hanyeji/Desktop/github/hany7/HANA-MARKET/app
> meteor --no-release-check --exclude-archs web.browser.legacy,web.cordova --settings ../config/settings.development.json
```

## Application functionality

### Landing Page:
<img src="https://github.com/ICS427-Team-HOKY/HANA-MARKET/blob/master/doc/hana-landing.png" width="70%" height="70%"><br />
The landing page contains information about the most basic features that users can utilize on our website. For a better user experience, we implemented a carousel (image slider) on our landing page, allowing the user to view the image with a short description. If the user has not registered as a member, users can simply sign up for membership by clicking the sign-up button above the slide image. The sign-up button is not visible when the user has signed in.<br /><br />

### Register Page:
<img src="https://github.com/ICS427-Team-HOKY/HANA-MARKET/blob/master/doc/hana-signup.png" width="70%" height="70%"><br />
A sign-up page allows users to create a new account using their email address and password. <br /><br />

### Create Profile Page:
<img src="https://github.com/ICS427-Team-HOKY/HANA-MARKET/blob/master/doc/hana-set-profile.png" width="70%" height="70%"><br />
<img src="https://github.com/ICS427-Team-HOKY/HANA-MARKET/blob/master/doc/hana-set-profile-2.png" width="70%" height="70%"><br />
After receiving the user's email address and password, set the user's name, gender, date of birth, address, and phone number. If the user leaves the page without entering basic information, the initial settings can be reset on the My Profile page.<br /><br />

### My Profile Page:
<img src="https://github.com/ICS427-Team-HOKY/HANA-MARKET/blob/master/doc/hana-my-profile.png" width="70%" height="70%"><br />
On the My Profile page, users can view the information they have entered and can edit it if it is changed.<br /><br />

### Add Item Page:
<img src="https://github.com/ICS427-Team-HOKY/HANA-MARKET/blob/master/doc/hana-add-item.png" width="70%" height="70%"><br />
On this page, users can add the items they want to sell and then post them on the "List Item" page. This page allows the user to enter the category, price, condition, description, status, and address of the item the user wish to sell to other users. <br /><br />

### My Item Page:
<img src="https://github.com/ICS427-Team-HOKY/HANA-MARKET/blob/master/doc/hana-my-item.png" width="70%" height="70%"><br />
<img src="https://github.com/ICS427-Team-HOKY/HANA-MARKET/blob/master/doc/hana-edit-item.png" width="70%" height="70%"><br />
Once the user has added the items they want to sell, they can now manage the items they have registered on this "My Item" page. Users have the option to edit or delete the item. When the user sells the registered item, press the edit button to change the status to 'sold out'. <br /><br />

### List Item Page:
<img src="https://github.com/ICS427-Team-HOKY/HANA-MARKET/blob/master/doc/hana-list-item-comment.png" width="70%" height="70%"><br />
This "List Item" page is a key feature of our website. Users can find an item they are interested in and negotiate a price by leaving a comment below the item. <br /><br />

### Community Page:
<img src="https://github.com/ICS427-Team-HOKY/HANA-MARKET/blob/master/doc/hana-community.png" width="70%" height="70%"><br />
Users can conveniently use it because they can share various stories of neighbors and neighbors rather than just second-hand transactions, and share information that happens in the neighborhood through empathy and comments. Users can make friends with neighbors who have similar interests online and offline to share their hobbies. <br /><br />

### Admin Page:
<img src="https://github.com/ICS427-Team-HOKY/HANA-MARKET/blob/master/doc/hana-admin.png" width="70%" height="70%"><br />
This page allows administrators to view all items registered by users and to check all users so that administrators can manage this website easily and efficiently.<br /><br />

## License