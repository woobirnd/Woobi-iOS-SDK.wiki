**Download  the SDK**  

**The SDK contains these items:**
* framework library
* 'BridgeHeader.h' for Swift users who want to embed this obj-c library  

**Adding Woobi to your project:**  
* Add the bridging BridgeHeader.h file into your project or add the line "#import "Woobi.h" unto your bridge file (Swift only).
* Go to Target -> Build Settings -> Objective-C Bridging Header, insert the filename BridgeHeader.h (Swift only).
* A framework library named ‘Woobi.framework’. Drag and drop the folder to your project and mark copy to target.
* Go to Project, under TARGETS->General->Linked Frameworks and Libraries: press '+' and choose libxml2.2.tbd
* Go to Project, under TARGETS->Build Settings->Enable Bitcode = No

**Add required frameworks to your project:**  
* SystemConfiguration
* AdSupport
* CoreTelephony
* CoreLocation  

In order to do so, go to Project, Under TARGETS (left tab), click your app's target and then click on the Build Phases tab in the top bar. Under 'Link Binary with Libraries' click the '+' button and add the libraries.