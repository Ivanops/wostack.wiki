## Web Objects Installation
[Installation Tutorial](https://wiki.wocommunity.org/display/WEB/Project+Wonder+Installation+on+Windows)

wolips.properties may be variable according to your system a different example that worked:

wo.api.root=/Developer/ADC%20Reference%20Library/documentation/WebObjects/Reference/API/
wo.apps.root=C\:\\Apple\\Library\\WebObjects\\JavaApplications
wo.extensions=C\:\\Apple\\Local\\Library\\WebObjects\\Extensions
wo.local.frameworks=C\:\\Apple\\Local\\Library\\Frameworks
wo.local.root=C\:\\Apple\\Local
wo.network.frameworks=
wo.network.root=c\:\\Apple\\Network
wo.system.frameworks=C\:\\Apple\\Library\\Frameworks
wo.system.root=c\:\\Apple
wo.user.frameworks=C\:\\Users\\{User}\\Library\\Frameworks
wo.user.root=C\:\\Users\\{User}
wolips.properties=wolips.properties

## Install Cucumber and Selenium 
[Installation Tutorial](http://www.toolsqa.com/selenium-webdriver/cucumber-bdd-tool-tutorial-with-selenium-in-java/)

Works perfectly only requirement is that it uses JDK 7

## Change to a static port on Eclipse
Normally WebObjects will randomly choose a port to use in this upper range Change to a static port
go to Run -> Run COnfiguration -> WOApplication- (look for you app) -> go to tab "WO" and click Add ->
parameter = -WOPort, argument = 50000 or any port you want 