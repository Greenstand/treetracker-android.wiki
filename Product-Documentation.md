## <a name="Overview"></a>Overview

Treetracker App is a tool envisioned primarily to enable people under poverty living in rural parts of the world to have an economic opportunity where they get paid to plant, grow and maintain trees in the parts of the world they live. This addresses two issues at the same time, one is to tackle global climate change while addressing the economic needs of people in the improvished regions of the world.

## <a name="Intended Users"/>Intended Users

The intended users for the app fall under two categories - 1. Primary Users - organizations and planters living in the developing world and 2. Secondary Users - a smart phone user in the developed countries who want to participate in the tackling global climate change.

### Primary Users

* Organizations/Tree Planting Project Coordinators: Semi-savvy smartphone user that organizes tree planting and coordinates large numbers of planters. Needs verification for funds spent and needs to track who planted what tree where. This user will also have database access and want to create basic reports, (# of trees planted, species, etc.). This instance will often have multiple users attached to an organizational account. Their access goes beyond the Android Treetracker Application and have further access to services provided by Greenstand.

* Individual Planter: Our target user base is often unable to read, and often not the owner of the phone. Computer access for this use is not an option. They want to plant trees and have a payment for their work delivered to their mobile phone account (based on name and phone number). In this case, a village coordinator holds the phone and loans it out to users. This coordinator will often be the one to help people sign-in and sign-out of the app.

    Users return to trees, tend to trees and take 'update' images of trees to receive the monthly payment.
  
    Users often upload data by buying an "internet bundle"; when the data bundle is used up the upload will be paused.

### Secondary User

The typical connected smart-phone user in developed country planting trees and locating them with a geo-tagged photo. They walk home, upload images over wifi and share their work on social media. This user probably won't think to go back and tend to or update their trees on a regular base.

## Considerations and constraints

Given the primary intended users are in developing countries most likely without a smart phone and using a shared device of an Organization or a Co-ordinator's device, several considerations and constraints are to be kept in mind in developing and maintaining the application. The application features, use cases are designed with assumptions of inexpensive devices, shared devices, lack of high bandwidth network, lack of email addresses, other considerations and constraints listed below.

App must:

* Work offline
Internet connectivity shouldn't be assumed as the planter might be in a remote part of the world with no network.

* Optimize battery life
Charging phone in a remote region with no power is impossible and application features, design, implementation and maintainence should be keep this mind always.

* Be simple to use

* Primarily rely on devices GPS
To track a tree that is planted, accuracy of the tree location is important.

* Deliver Quality Data
Capturing the planter information such as his name, photo, phone number, planted tree images, tree locations are critical in analyzing, and crediting the planter for his work.

Unique Challenges:

* Bright sunlight and hard to see screens
* Extremely poor internet connections, uploads often stopped and restarted. 
* Primarily used in remote places where charging and reception are not available
* Primary users often illiterate (unable to read)
* Multiple users on the same device, each paid via separate "account"


## User login and switching

## User stories