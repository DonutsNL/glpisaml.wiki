# Just in time user creation
GLPISAML supports just in time user creation. GLPI needs localized user accounts for its internal workings. If a new user authenticates using an external IDP, the corresponding local user account needs to be created manually up front, or by enabling the `JIT User creation` in the Idp configuration.

![image](https://github.com/DonutsNL/glpisaml/assets/97617761/6ad45d23-7425-4561-b294-c128962c400f)

If the `JIT User creation` option is enabled GLPISAML will automatically create a useraccount if none exists. GLPI SAML will use the idp provided `emailaddress` to create new users. For existing users it will try to match user accounts using the `useremail` in the GLPI `login` field.

![image](https://github.com/DonutsNL/glpisaml/assets/97617761/267c6a60-c9db-4917-a86f-cfbb31bfde85)

# SAML Rules
GLPISAML allows you to define JIT user import rules. Navigate to `Administration -> Rules -> GLPI SAML - SAML import rules` to configure them.

![image](https://github.com/DonutsNL/glpisaml/assets/97617761/feb1903f-c1d4-4202-8cca-186bf4e1c68c)

These rules allow you to match the IDP provided `useremail` field. Currently the rules only support the following properties to be assigned:
* entity
* Group
* Profile
* Recursive
* Default group
* Default Entity
* Default profile

**Please be aware that if a rule matches, GLPISAML will ALWAYS remove the default assigned profile from the user.**



 