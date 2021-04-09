One of the challenges that we ran into while developing our project was the creation of unit, ui, and firestore tests.

## INTENT TESTING:
The asynchronous nature of firestore made intent testing a bit of a challenge. However, the Espresso testing framework allows for the creation and use of idle detection listeners and delays. It also makes it easy to test more complex tasks such as swiping or scrolling. 

## UNIT TESTING:
Our project utilizes a firestore database quite heavily in order to keep all our data updated, reduce the space that our app requires, and fetch/write data asynchronously. This means that most of our manager classes use firestore methods in some way or another.

### Problem 1:
Unit tests are local, meaning that they are incompatible with any classes that invoke firestore methods. From the [android documentation](https://developer.android.com/training/testing/unit-testing):

_Unit tests that run on your local machine only. These tests are compiled to run locally on the Java Virtual Machine (JVM) to minimize execution time. If your tests depend on objects in the Android framework, we recommend using Robolectric. For tests that depend on your own dependencies, use mock objects to emulate your dependencies' behavior._

This means that we had to get creative with our unit testing strategy. At first, we tried _Mockito_, an object-mocking framework. Mockito allowed us to create mock firestore instances, as well as hard-code return values for specific firestore methods. 

### Problem 2:
A single firestore function requires multiple objects, and invokes many methods. See this small firestore function in our UserManager class:


    `public void FB_FetchOwnedExperimentKeys(String id, FirestoreStringCallback fsCallback){ 
        db.collection("UserProfile").document(id).addSnapshotListener(new EventListener<DocumentSnapshot>() {
            @Override
            public void onEvent(@Nullable DocumentSnapshot doc, @Nullable FirebaseFirestoreException error) {
                if(doc != null && doc.exists()){
                    ArrayList<String> key = (ArrayList<String>) doc.get("ownedExperiments");
                    fsCallback.onCallback(key);
                }
            }
        });
    }`

This one function requires mock objects FirebaseFirestore, DocumentSnapshot, DocumentReference and more. We would also have to hard-code return values that would 'simulate' a fully functional firestore database. For example, we would have to use Mockito to explicitly set what the .collection method would return (it returns a firestore collectionReference, something that would also have to be mocked). Not only that, but every other method that isn't standard java (.document, .addSnapshotListener etc.) would have to be simulated as well. This made Mockito an impractical solution for our problem.

Note: certain core functionalities and classes of our app do not require firestore, these functionalities can be unit tested easily with Mockito.

***

### Solution:
## Firestore Emulation
The firestore emulator is a fully-functional firestore database that operates locally on your own machine. This allows us to write and test our firestore functions in a separate environment, away from our main database. Our development environment can be easily configured to work with the firstore emulator instead of our main database. The emulated database does not retain any information, so it's a clean slate on each run. The firestore emulator allowed us to write and test functionality so that we could be sure that it was behaving expectedly, before putting it straight into our main database, and potentially creating data inconsistencies which may eventually require a complete database wipe. Such database inconsistencies can interfere with others who are also working on the project.

I followed the processes [here](https://firebase.google.com/docs/emulator-suite/install_and_configure) and [here](https://firebase.google.com/docs/emulator-suite/connect_and_prototype?database=Firestore) on installing and connecting the emulator to our app. 

Note: Due to the restricted nature of android unit tests, the firestore emulator is not a solution for unit testing in java, but rather, a way to develop firebase functions in an isolated environment. For this reason, it isn't much use to download and install the emulator on your own since our project is completed. Although most of the emulator files are local, I've included some sample code in an "emulator" package that shows how to switch between using the emulator and the main database, as well as a basic firestore function that updates a value located in field "field1", document "newDocument" of collection "newCollection".