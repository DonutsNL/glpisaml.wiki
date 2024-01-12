This page is intended as my personal idea scratchboard for plugin logic, structure and implementation ideas and all other stuff.  To the haters: I know there are all kinds of standards like UML, but there are also many poeple without these foundations that have great ideas. So i try to keep my scratches as simple as possible by avoiding these things.

💪 Have a great idea yourself, please leave a issue and lets get into contact.

# Plugin requirements
1. Use SAML2 because we dont want to support unsollicited authRequests.
2. [We should understand SAML2](https://en.wikipedia.org/wiki/SAML_2.0) and the plugin interface should help the user understand as well.
3. [Plugin should use PHP-SAML toolkit](https://github.com/SAML-Toolkits/php-saml): 
4. The PHP-SAML toolkit should be easy to update (can we use composer?)
5. Plugin should use PSR-4 autloading (composer)
6. Plugin should use GLPI default objects where possible
7. Plugin should apply type safety where possible
8. Plugin should support multiple IDPs
9. Plugin should allow users to config most aspects of the plugin behaviour
10. Plugin should support the user with accessible meaningfull checks, logging, and feedback.
11. Plugin should comply with IAAA concepts and compliance requirements (audit trailing)
12.   - Should we create a SIEM API to allow SIEM to retrieve login activity metrics and ability to disable SAML login?
13. Source code should follow SONAR LINT best practices where possible;
14. Plugin should implement CORS;
15. Plugin should remain free for use and easy to understand an maintain;
16. Plugin should be well documented in the GitHub Wiki
17.   - Allow users to offer support via dedicated Discord channels?
18. Plugin should allow user to configure 'excludes' on specific URLs for inventory, restapi and other servicecalls;
      - Introduce logging when bypasses are used for siem purposes;
19. Plugin should use the GLPI migration logic;
20. Plugin should perform extensive prerequisits checking
21. Plugin should warn user when configured certificates are about to expire (default notifications?);
22. Plugin should allow for Just in Time user creation and apply rules engine to populate user metadata;
23. We should automate whats possible to improve overall usability and user comfort.
 
# Structure scetch
![pluginstructure](https://github.com/DonutsNL/phpsaml2/assets/97617761/65508fd9-9925-4efb-b1df-88baa5cd22f3)

 


 
