

| Functional Requirement                                                                     | Testing Methods                  | Status                 | Source Files                 |
|---------------------------------------------------------------------------------------------|----------------------------------|------------------------|------------------------------|
| 1. Offering a user registration and admin registration feature.                             | UI testing, Unit testing        | Completed(Completely tested and working)    | [[Link to tests](link_to_tests)](https://github.com/S562695/Blood-Bank-System) |
| 2. Offering profile management for donor and patient.                                        | UI testing, Unit testing        | Completed(Completely tested and working)    | [[Link to tests](link_to_tests)](https://github.com/S562695/Blood-Bank-System) |
| 3. Use legitimate credentials to authenticate registered users.                              | UI testing, Unit testing        | Completed(Completely tested and working)    | [[Link to tests](link_to_tests)](https://github.com/S562695/Blood-Bank-System) |
| 4. Permit users to look for blood donors by blood type and make blood donation requests.     | UI testing, Unit testing        | Completed(Completely tested and working)   | [[Link to tests](link_to_tests)](https://github.com/S562695/Blood-Bank-System) |
| 5. When a blood request matches a donor's blood type, notify the donor.         | N/A        | Uncompleted | N/A |
| 6. Keep a safe database of authorized blood donors and monitor and control the blood supply levels. | UI testing, Unit testing | Completed(Has tests but needs more tests or fixes) | [[Link to tests](link_to_tests)](https://github.com/S562695/Blood-Bank-System) |
| 7. Give authorized staff the ability to maintain and update donor data.                      | UI testing, Unit testing        | Completed(Completely tested and working) | [[Link to tests](link_to_tests)](https://github.com/S562695/Blood-Bank-System)                          |
| 8. The system MUST offer a Frequently Asked Questions (FAQ) section with an email and textbox for inquiries. | UI testing                  | Completed(Completely tested and working)   | [[Link to tests](link_to_tests)](https://github.com/S562695/Blood-Bank-System)                         |
| 9. The system MUST provide live chat functionality for patients.                              | UI testing, Unit testing        | Completed(Completely tested and working)            | [[Link to tests](link_to_tests)](https://github.com/S562695/Blood-Bank-System) |
| 10. Give a way for others to reach you in case of an emergency.                              | N/A       | Completed(Untested)            | [[Link to tests](link_to_tests)](https://github.com/S562695/Blood-Bank-System) |
| 11. Provide a simple user interface for entering and amending donor information.             | UI testing, Unit testing        | Completed(Untestable)           | N/A |
| 12. Make blood donation appointments available to donors.                                     | UI testing, Unit testing        | Completed(Completely tested and working)            | [[Link to tests](link_to_tests)](https://github.com/S562695/Blood-Bank-System) |
| 13. Allow contributors and recipients to interact through a chat or message tool.             | UI testing, Unit testing        | Completed(Completely tested and working)           | [[Link to tests](link_to_tests)](https://github.com/S562695/Blood-Bank-System) |
| 14. Permit people to critique and grade their donations.                                      | N/A        | Completed(Untested)        | [[Link to tests](link_to_tests)](https://github.com/S562695/Blood-Bank-System) |
| 15. Provide informational materials on the value of blood donation.                           | UI testing, Unit testing        | Completed(Untested)            | [[Link to tests](link_to_tests)](https://github.com/S562695/Blood-Bank-System) |
| 16. Allowing users to get Notifications, while using the application.                        | UI testing, Unit testing        | Completed(Has tests but needs more tests or fixes)           | [[Link to tests](link_to_tests)](https://github.com/S562695/Blood-Bank-System) |


Note: In XCode, Unit testing and UI testing are automated by importing XCTest, remaining tests like compatibility testing, performance testing and accessibility testing can be directly tested by following the below steps in XCode with all the above functionalities:  

**Compatibility testing:**  

    Compatibility testing ensures that your app works correctly on different devices and iOS versions.  
Steps:  
1. Test your app on different devices:
    * Connect various iOS devices to your Mac.
    * Run your app on each device to ensure compatibility.
2. Test your app on different iOS versions:
    * Use simulators in Xcode to test your app on different iOS versions.
    * Check for any compatibility issues and address them accordingly.  

**Performance testing:**  

    Performance testing assesses your app's responsiveness, stability, and resource usage under various conditions.
Steps:
1. Profile your app's performance:
    * Go to Product > Profile or use Instruments from Xcode > Open Developer Tool.
    * Choose appropriate profiling templates (e.g., Time Profiler, CPU Usage, Memory).
    * Run your app and analyze its performance metrics.
2. Identify performance bottlenecks:
    * Use Instruments to identify areas of high CPU usage, memory leaks, or slow code execution.
3. Optimize your app's performance:
    * Make necessary code optimizations based on profiling results.
4. Repeat profiling and optimization iteratively to improve your app's performance.

**Accessibility testing:**  

    Accessibility testing ensures that your app is usable by people with disabilities.
Steps:
1. Open your Xcode project.
1. Enable Accessibility Inspector:
1. Go to Xcode > Open Developer Tool > Accessibility Inspector.
1. Use Accessibility Inspector to analyze your app's accessibility features:
1. Inspect elements to check for accessibility labels, traits, and values.
1. Verify that your app's UI is navigable and understandable with VoiceOver.
1. Make necessary improvements based on the Accessibility Inspector's feedback.