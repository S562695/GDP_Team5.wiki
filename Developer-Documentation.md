**Tools and Services Used**  
•	Firebase/Firestore: Used for user signup and signin, and to store donor/patient/admin data.  
•	Xcode: IDE used for iOS development.  
•	Simulator in Xcode: Used for testing the application.  
•	XCTest: Framework used for unit testing.  
•	XCTest UI (Storyboard): Framework used for UI testing.  
•	Xcode Instruments: Used for performance testing.  
•	Xcode Simulator: Used for compatibility testing.  
•	Xcode Accessibility Inspector: Used for accessibility testing.  

**Directions to set up a development environment:**  
1.	Xcode Installation:  
•	Download and install Xcode from the Mac App Store or from the Apple Developer website.  
2.	Creating a project in Xcode name it as “Blood Bank System”.  
3.	Firebase Integration:  
•	Register your app with Firebase:  
-	Create a Firebase project on the Firebase Console.  
-	In the center of the project overview page, click the iOS+ icon to launch the setup workflow.  
-	Enter the Blood Bank System app's bundle ID in the bundle ID field.  
-	Click on Register app.  
•	Download the GoogleService-Info.plist file and add it to your Xcode project.  
•	In Xcode, with your app project open, navigate to File > Add Packages.  
•	When prompted, add the Firebase Apple platforms SDK repository:  
https://github.com/firebase/firebase-ios-sdk.  
•	Select the SDK version that you want to use. i.e., FirebaseAnalytics…  
•	Initialize Firebase in your app:  
-	Import the FirebaseCore module in your UIApplicationDelegate, as well as any other [Firebase modules]   
 (https://firebase.google.com/docs/ios/setup#available-pods) your app delegate uses. For example, to use Cloud Firestore and Authentication:   
import FirebaseCore  
import FirebaseFirestore  
import FirebaseAuth  
-	Configure a FirebaseApp shared instance in your app delegate's application(_:didFinishLaunchingWithOptions:) method:  
	// Use Firebase library to configure APIs  
FirebaseApp.configure()  

4.	Firestore Setup:  
•	Firestore Configuration:  
-	Open the file where Firestore is initialized in your project (e.g., FirestoreManager.swift).  
-	Locate the code where Firestore is initialized.  
-	Update the initialization code to the project:  
// Replace this initialization code with your own Firestore project setup  
let settings = FirestoreSettings()  
settings.isPersistenceEnabled = true  
Firestore.firestore().settings = settings  

5.	Firebase Authentication:  
•	Authentication Configuration  
-	Open the file responsible for authentication (e.g., signUp.swift or LogIn.swift).  
-	Find the code where Firebase Authentication is configured.  
-	Replace any placeholders with your own Firebase Authentication setup.  
Auth.auth().createUser(withEmail: email, password: password) { authResult, error in  
  // ...  
}  
6.	Code Setup:  
•	Use Xcode built-in features in project and use storyboard effectively and effectively for better app design.  
•	Provide Swift code to implement the app's functionality .  

**Directions to run the code for testing:**   
_Note: Xcode uses the simulator to run the swift code for each and every test._  
1.	Unit Testing:  
•	Navigate to the test file in Xcode: Locate the test file (typically named `BloodBankSystemTests.swift`) within the project navigator.  
•	Click on the play button next to the test method to run individual tests: This will execute the selected unit test method.  
2.	UI Testing:   
•	Navigate to the UI test file in Xcode: Locate the UI test file (usually named `BloodBankSystemUITests.swift`) in the project navigator.  
•	Click on the play button next to the test method to run individual tests: This will execute the selected UI test method.  
3.	Performance Testing:  
•	Open Xcode Instruments: Launch Xcode and navigate to "Xcode" > "Open Developer Tool" > "Instruments".  
•	choose the appropriate performance template and target: Select a performance template that suits your testing scenario, such as Time Profiler or Allocations.  
•	Run the performance test and analyze the results: Start the performance test by clicking the record button, perform actions in the app.  
4.	Compatibility Testing:  
•	Open Xcode Simulator: Launch Xcode and navigate to "Xcode" > "Open Developer Tool" > "Simulator".  
•	Choose the desired iOS device and version: Select the iOS device and version from the device menu in the simulator.  
•	Run the application and perform compatibility testing: Run the Blood Bank System application within the simulator and perform various interactions to ensure compatibility.  
5.	Accessibility Testing:  
•	Open the Xcode Accessibility Inspector: Launch Xcode and navigate to "Xcode" > "Open Developer Tool" > "Accessibility Inspector".  
•	Run the application in the Simulator: Start the Blood Bank System application within the simulator.  
•	Use the Accessibility Inspector to test the accessibility features of the application: Use the Accessibility Inspector to examine the accessibility elements and ensure compliance with accessibility standards  