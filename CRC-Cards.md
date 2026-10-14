# Admin
**ImageDB**
| Responsibilities | Collaborators |
| --- | --- |
| Adds an image to the Firebase database | ImageDBConnector |
| Edit/Delete images in the Firebase Firestore database.  | |
| Get image from Firestore database | |

**ImageDBConnecter**
| Responsibilities | Collaborators |
| --- | --- |
| Connects to Firestore Database | ImageDB |
| | |

# Entrant
**Campsite Search**
| Responsibilities | Collaborators |
| --- | --- |
| Search for campsite | Campsite |
| Filter campsites based on their attributes | * Campsite List * |
| Display filtered list of campsites | |
| Display campsite summary info for each result | |  

**Campsite**
| Responsibilities | Collaborators |
| --- | --- |
| Store campsite info | Campsite Search |
| Provide campsite details | Reservation |
| Provide max occupancy and location | Waiting List |
| Maintain list of ratings | Rating |

**Profile**
| Responsibilities | Collaborators |
| --- | --- |
| Update personal information | Lottery Entry |
| Delete profile | Waiting List |
| Identify by device | Reservation |
| Store entrant information | Notification |
| Store notification preferences | |


**Waiting List**
| Responsibilities | Collaborators |
| --- | --- |
| Add/Remove entrant | Lottery Entry |
| Determine whether a lottery is active | Profile |
| Manage waiting list | Campsite |


**Notification**
| Responsibilities | Collaborators |
| --- | --- |
| Notify entrant of result | Profile |
| Notify entrant of reservation confirmation | Lottery Entry |
| Notify entrant of cancellation confirmation | Reservation |
| Know who has opted-out of receiving notifications | |


**Reservations**
| Responsibilities | Collaborators |
| --- | --- |
| Create and maintain reservations | Entrant Profile |
| Store reservations | Campsite |
| Retrieve active reservations | Lottery Entry |
| Retrieve past reservations | Notification |
| Cancel reservations | CSV Export |
| Give reservation cancellation confirmation | |


**Rating**
| Responsibilities | Collaborators |
| --- | --- |
| Be viewed | Entrant |
| Given to campsites | Campsite |
| Hold entrant opinions idea of campsite quality | |


**Policy/Guidelines**
| Responsibilities | Collaborators |
| --- | --- |
| Retrieve policy and guidelines | |
| Display policy and guidelines | |


**CSV Export**
| Responsibilities | Collaborators |
| --- | --- |
| Generate reservation CSV files | Reservation |
| Generate cancellation CSV files | Profile |
| Format data for CSV files | |
| Provide formatted files for download | |


**QR Code Scanner**
| Responsibilities | Collaborators |
| --- | --- |
| Scan QR codes | Campsite |
| Extract campsite id/link from QR codes | Campsite search |
| Open corresponding campsite details | |


**Lottery Entry**
| Responsibilities | Collaborators |
| --- | --- |
| Record participation | Profile |
| Assign reservation | Waiting List |
| Provide reservation options to winner | Campsite |
| Allow winner to select campsite and dates | Reservation |
| Allow winner to decline reservation | Notification |


# Owner