* If cocoapods is not installed, [head here for cocoapods installation instruction](https://guides.cocoapods.org/using/getting-started.html)


* Go inside your project directory from the terminal

        cd path/to/your/project

* Now we are going to make an actual pod file, type in terminal:

        nano Podfile

* It will open an Editor, in Editor type, add following line:
        
        target 'YourProjectName' do
            pod 'PayUBiz-coreSDK-Swift'
        end
        
* Now, press ctlr-x to leave the editor.

* Last thing we have to do is to type in terminal

        pod install

* Now, go to your project folder and open `YourProjectName.xcworkspace`. 
* Inside, Pods directory, you’ll find PayU_coreSDK_Swift framework.

* To integrate further, please follow from [Integration docs here](https://github.com/payu-intrepos/Documentations/wiki/New-Swift-SDK---Seamless).
