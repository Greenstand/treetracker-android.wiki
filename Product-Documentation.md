## <a name="Overview"/> Overview

Treetracker App is a tool envisioned primarily to enable people under poverty living in rural parts of the world to have an economic opportunity where they get paid to plant, grow and maintain trees in the parts of the world they live. This addresses two issues at the same time, one is to tackle global climate change while addressing the economic needs of people in the improvished regions of the world.

## <a name="Intended Users"/> Intended Users

The intended users for the app fall under two categories - 1. Primary Users - organizations and planters living in the developing world and 2. Secondary Users - a smart phone user in the developed countries who want to participate in the tackling global climate change.

### Primary Users

* Organizations/Tree Planting Project Coordinators: Semi-savvy smartphone user that organizes tree planting and coordinates large numbers of planters. Needs verification for funds spent and needs to track who planted what tree where. This user will also have database access and want to create basic reports, (# of trees planted, species, etc.). This instance will often have multiple users attached to an organizational account. Their access goes beyond the Android Treetracker Application and have further access to services provided by Greenstand.

* Individual Planter: Our target user base is often unable to read, and often not the owner of the phone. Computer access for this use is not an option. They want to plant trees and have a payment for their work delivered to their mobile phone account (based on name and phone number). In this case, a village coordinator holds the phone and loans it out to planters. This coordinator will often be the one to help people sign-in and sign-out of the app.

    Users return to trees, tend to trees and take 'update' images of trees to receive the monthly payment.
  
    Users often upload data by buying an "internet bundle"; when the data bundle is used up the upload will be paused.

### Secondary User

The typical connected smart-phone user in developed country planting trees and locating them with a geo-tagged photo. They walk home, upload images over wifi and share their work on social media. This user probably won't think to go back and tend to or update their trees on a regular base.

## <a name="Consideration and Constraints"/> Considerations and constraints

Given the primary intended users are in developing countries most likely without a smart phone and using a shared device of an Organization or a Co-ordinator's device, several considerations and constraints are to be kept in mind in developing and maintaining the application. The application features, use cases are designed with assumptions of inexpensive devices, shared devices, lack of high bandwidth network, lack of email addresses, other considerations and constraints listed below.

### App must:

* Work offline
Internet connectivity shouldn't be assumed as the planter might be in a remote part of the world with no network.

* Optimize battery life
Charging phone in a remote region is more than likely a challenge. Application features, design, implementation and maintainence should be keep this mind always and
avoid draining the battery life.

* Be simple to use
Keeping the user interface/flows simple is paramount given the target users are probably not tech-savvy and neither would spend too much time on the device while doing planting activities.

* Primarily rely on devices GPS
To track a tree that is planted, accuracy of the tree location is important.

* Deliver Quality Data
Capturing the planter information such as his name, photo, phone number, planted tree images, tree locations are critical in analyzing, and crediting the planter for his work.

### Unique Challenges:

The following lists some additional considerations regarding the circumstances in using the application from the target users standpoint.

* Bright sunlight and hard to see screens.
* Extremely poor internet connections, uploads often stopped and restarted.
* Primarily used in remote places where charging and reception are not available
* Primary users (planters) often illiterate (unable to read)
* Multiple users (planters) on the same device, each paid via separate "account"

## <a name="Planter Registration, Login and Identification"/> Planter Registration, Login and Identification

The inteded primary user most likely are illiterate, with no internet and email address. Given this, the usual concept of
authentication and login to an account with server authentication is not feasible for the Treetracker App. But it is still vital to
identify and verify the planter responsible for the growth of individual trees and pay for his work.

In scenarios where a co-ordinator of an organization is the only one with a device, multiple planters share
the device to log their work of planting the tree and tracking the growth of the tree. Also, a planter might use
different devices during the growth of trees he is responsible for.

Key points relevant for Planter Login and Identification:

* multiple planters are using the same device

* planters unable to login via email (user don't have email)

* planters unable to verify their account due to working off the network

* planters switch devices

* planters enter wrong details

* Innocent planters have been / will be scammed on the ground (by device owners or others logging in for them, and not logging out etc.)

* App must be so easy to let planters log their work, regardless of literacy.

Keeping in mind the key points above, the login process is designed with desire to identify the planters and pay them directly based on
verification of tree growth.

### Planter Registration

Planter login and identification begins with user registering himself on a device for the first time.

The registration process requires planter to

1. enter a phone number or email address (Device owner most likely will use the device's phone number or the secondary user in a
developed country would likely use the email rather than the phone number).

2. Enter their first and last name

3. Optional Organization name

4. Signup with Greenstand by accepting the privacy policy

5. Capture a picture (selfie) of themselves

The email address or the phone number acts as the planter identifier associated with the growth of a individual tree. The image of the planter
is another way to verify and identify to pay for the growth of a tree.  

None of the steps above requires network connection to perform any verification. The photo and the identifier is stored locally on the device
which is synced later to the server when network connection is made available.

### Planter Login and Identification

Planter login and identification is similar to the registration flow except, if the planter has already used a specific device, the identifier is
found on the device from the earlier registration and hence privacy policy and signup with Greenstand is skipped. The planter is prompted to 
take a picture again.

This login and identification process creates a check-in log with his identifier and photo. Any tree planting or tracking activity is associated
with this check-in which are uploaded to the Greenstand servers when the device owner syncs the data on network availability.

The key things to note about Planter login and identification are

* planter identifier (a phone number or email address) is a important way to identify a user

* every login creates a check-in log with the identifier and a picture of the planter

* all tree tracking activities are tagged with the check-in log for later verification and analysis

* prompt the user to login on the device every two hours to ensure correct tagging of tree tracking activities on the device.

## <a name="Planter Activity Verification and Payments"/> Planter Activity Verification and Payments

### Planter Activity Verification

The capability to verify the accuracy of the data obtained from one or more devices regarding who is to be paid for the growth of
a tree relies on the fact that data regarding the individual's trees location, associated tracking activities with picture of the planter
and planter's identifier is available to Greenstand for offline analysis.