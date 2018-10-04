# How to untangle an Org into Packages

## Pre-Setup:
To run this demo, you will need to start with a brand new Developer Edition org and deploy Dreamhouse. The Dreamhouse package is on my “Dreamhouse Org” org in this example. Check Appendix A below for instructions on how to do this.

***

### Step 1: View the Org

    sfdx andyinthecloud:dependencies:report -u DreamhouseOrg

You will find the entire Dreamhouse package and all it's relationships shown (the command itself will only output to the command line a .dot file that has the relationships shown. To view this image as shown, you need .dot file visualizer; we recommend GraphViz. Also, you will need to send the command line output to a dot file; on Mac and Linux, attach a '| tee graph.dot' to your command)

Image of Complete Org DreamHouse Org ([Dreamhouse Org](https://github.com/afawcett/dependencies-cli/blob/master/img/FullDreamhouseOrg.png))


### Step 2: Pick components in your org to separate out

Zooming in on the graph, we can pick out the Mortgage Calculator and all it's dependencies. In this example, we'll use two packages, MortgageCalculator and SmartHome.

 To get the Mortgage Calculator, the things that immediately depend on it and its dependencies use the -i flag as an include list.

    sfdx andyinthecloud:dependencies:report -u DreamhouseOrg -i "AuraDefinitionBundle:MortgageCalculator"

![MCBasic](https://github.com/afawcett/dependencies-cli/blob/master/img/MCBasic2.png)

To view SmartHome and it's immediate dependents and dependencies, use the same technique

    sfdx andyinthecloud:dependencies:report -u DreamhouseOrg -i "AuraDefinitionBundle:SmartHome"

![SHBasic](https://github.com/afawcett/dependencies-cli/blob/master/img/SHBasic.png)

### Step 3: View everything that componnent depends on
 The -a flag builds a dependency tree on the initial package that Step 2 outputted.

To view MortgageCalculator and all of it's dependencies:

    sfdx andyinthecloud:dependencies:report -u DreamhouseOrg -a -i "AuraDefinitionBundle:MortgageCalculator"

![MCAllDependencies](https://github.com/afawcett/dependencies-cli/blob/master/img/MCAllDependencies.png)

 To view SmartHome and all of it's dependencies:


    sfdx andyinthecloud:dependencies:report -u DreamhouseOrg -a -i "AuraDefinitionBundle:SmartHome"


### Step 4: Output these components to separate package.xmls 
First, go to your root directory and create a new folder to put all of your code inside. The -m flag will create a manifest and the -d flag determines where to output it.

     cd ~
     mkdir dreamhouseManifests
     cd dreamhouseManifests

     sfdx andyinthecloud:dependencies:report -u DreamhouseOrg -a -m -d "MortgageCalculator" -i "AuraDefinitionBundle:MortgageCalculator"

     sfdx andyinthecloud:dependencies:report -u DreamhouseOrg -a -m -d "SmartHome" -i "AuraDefinitionBundle:SmartHome"

![Folders](https://github.com/afawcett/dependencies-cli/blob/master/img/MCSHfolders.png)

Package.xml should follow this format:

![PackagXmls](https://github.com/afawcett/dependencies-cli/blob/master/img/Packagexml.png)

### Step 5: Merge the two package.xml's to create a base package.xml*
Use the intersection of these two package.xmls to create a base package.xml that contains the common objects in both. In actual use, you can merge as many package.xmls as you want. This outputs the resulting package.xml to the console, so to wrap it in it's own file, use tee (Mac and Linux).

     sfdx andyinthecloud:manifests:merge -d BasePackage MortgageCalculator/package.xml SmartHome/package.xml


### Step 6: Create a new sfdx project
Go to your root directory and create a new dx project and cd into it

     cd ~
     sfdx force:project:create -n "MortgageCalculatorSmartHomeBasePackage"
     cd MortgageCalculatorSmartHomeBasePackage

### Step 7: Retrieve the required components from the org
Use mdapi retrieve with the created package.xml to get just the components for the package

     sfdx force:mdapi:retrieve -k ../dreamhouseManifests/BasePackage/package.xml -r . -u DreamhouseOrg

### Step 8: Convert these components into your dx project

Unzip the contents you retrieved and then use mdapi convert to convert it to your dx project

     unzip unpackaged.zip
     sfdx force:mdapi:convert -d force-app -r unpackaged
     rm -rf unpackaged
     rm unpackaged.zip

### Step 9: Create a package with your dx project

Use package:create to create a new package

     sfdx force:package:create -n "DreamhouseBase" -t Unlocked -r force-app -v DreamhouseOrg

The outputted statement will confirm that you have created a package and give you a package id 

### Step 10: Create a version for your package 
Use package:version:create

     sfdx force:package:version:create -p "DreamhouseBase" -x -w 10 -v DreamhouseOrg

### Step 11: Install package and go to Installed packages on your org to confirm*
You must first promote your package to release and then install it into your org. Use your package version id outputted from the last command (04t ...) in these commands.

     sfdx force:package:version:promote --package 04...
     sfdx force:package:install --package 04... -w 5 -u DreamhouseOrg


### Step 12: Create package manifests for MortgageCalculator and SmartHome with everything that is not in the base package*

Go back to the dreamhouseManifests folder

    cd ~/dreamhouseManifests


Using the -x flag for andyinthecloud:dependencies:report, you can exclude all objects in a given package.xml from the resulting package.xml. In this case, we want to exclude everything from our base package.xml that we created earlier

     sfdx andyinthecloud:dependencies:report -u DreamhouseOrg -a -m -d "MortgageCalculatorWithoutBase" -x "BasePackage/package.xml" -i "AuraDefinitionBundle:MortgageCalculator"

     sfdx andyinthecloud:dependencies:report -u DreamhouseOrg -a -m -d "SmartHomeWithoutBase" -x "BasePackage/package.xml" -i "AuraDefinitionBundle:SmartHome"

### Step 13: Create two other projects 
Go to your root directory again and create two new projects, retrieving the contents from your created package.xmls, converting them into a dx project. Then create packages for each project (Steps 5-8 again)

For MortgageCalculator:

    cd ~
    sfdx force:project:create -n "MortgageCalculatorPackage"
    cd MortgageCalculatorPackage
    sfdx force:mdapi:retrieve -k ../dreamhouseManifests/MortgageCalculatorWithoutBase/package.xml -r . -u DreamhouseOrg
    unzip unpackaged.zip 
    sfdx force:mdapi:convert -d force-app -r unpackaged
    rm -rf unpackaged 
    rm unpackaged.zip
    sfdx force:package:create -n "MortgageCalculator" -t Unlocked -r force-app -v DreamhouseOrg

For SmartHome:

    cd ~
    sfdx force:project:create -n "SmartHomePackage"
    cd SmartHomePackage
    sfdx force:mdapi:retrieve -k ../dreamhouseManifests/SmartHomeWithoutBase/package.xml -r . -u DreamhouseOrg
    unzip unpackaged.zip
    sfdx force:mdapi:convert -d force-app -r unpackaged
    rm -rf unpackaged
    rm unpackaged.zip
    sfdx force:package:create -n "SmartHome" -t Unlocked -r force-app -v DreamhouseOrg


### Step 14: For each project, add the base package as a dependency

Open up your sfdx-project.json in each project. It should look something like this:

    {
        "packageDirectories": [
            {
                "path": "force-app",
                "default": true,
                "package": "MortgageCalculator",
                "versionName": "ver 0.1",
                "versionNumber": "0.1.0.NEXT"
            }
        ],
        "namespace": "",
        "sfdcLoginUrl": "https://login.salesforce.com",
        "sourceApiVersion": "43.0",
        "packageAliases": {
            "MortgageCalculator": "0Hof20000004CJcCAM"
        }
    }

Now, add the following underneath versionNumber:

    "dependencies" : [
        {
            "package": "(04tf .. the package version id of the base package)"
        }
    ]

The full json file will look like this:

    {
        "packageDirectories": [
            {
                "path": "force-app",
                "default": true,
                "package": "MortgageCalculator",
                "versionName": "ver 0.1",
                "versionNumber": "0.1.0.NEXT",
                "dependencies" : [
                    {
                        "package": "(04tf .. the package version id of the base package)"
                    }
                ]
            }
        ],
        "namespace": "",
        "sfdcLoginUrl": "https://login.salesforce.com",
        "sourceApiVersion": "43.0",
        "packageAliases": {
            "MortgageCalculator": "0Hof20000004CJcCAM"
        }
    }


Save and close the json file.


### Step 15: Create a package version for these two projects, promote, and release them*


     sfdx force:package:version:create -p "MortgageCalculator" -x -w 10
     sfdx force:package:version:promote --package (04... returned from previous command)
     sfdx force:package:install --package 04... -w 5 -u DreamhouseOrg

     sfdx force:package:version:create -p "SmartHome" -x -w 10
     sfdx force:package:version:promote --package (04... returned from previous command)
     sfdx force:package:install --package 04... -w 5 -u DreamhouseOrg

Now, open your org, go to Setup and type Installed Packages in the Search and open it. Check to see if Mortgage CalculatorSmartHomeBase, MortgageCalculator, and SmartHome are in there.

![InstalledPacks](https://github.com/afawcett/dependencies-cli/blob/master/img/InstalledPackages.png)

 If it is, Congrats! You made dependent packages in your org!


## Appendix A: Creating a Developer Edition Org with DreamHouse Installed

### USAGE NOTE: 
We are performing the following setup steps to emulate a situation where Dreamhouse was developed directly in a production org without DX using pre-DX approaches.  Thus for the purposes of this walkthrough ignoring the fact it is already an SFDX based application. Our use of Dreamhouse is at least for now, complexity wise representative enough to allow us to illustrate the sample Dependency API CLI commands and process to extract portions of it as described above. 

### Step 1: Get a 30 day Developer Edition Trial

Go to https://developer.salesforce.com/promotions/orgs/dx-signup to sign up for a trial version of a developer edition org. Then, go to terminal and type the following and enter your credentials for the account you just set up

     sfdx force:auth:web:login -a (any alias, I used DreamhouseOrg throughout this example) 

### Step 2:  Clone the dreamhouse repo

Go to your terminal again

     git clone https://github.com/dreamhouseapp/dreamhouse-sfdx.git
     cd dreamhouse-sfdx

### Step 3: Convert the folder to mdapi format and deploy

     mkdir mdapioutput
     sfdx force:source:convert -d mdapioutput -n DreamHouse
     sfdx force:mdapi:deploy -d mdapioutput -u DreamhouseOrg -w 100

### Step 4: Assign a permission set

     sfdx force:user:permset:assign -n DreamHouse -u DreamhouseOrg
