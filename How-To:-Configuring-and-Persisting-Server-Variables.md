# Implementing a Password Policy

Aside from assigning some system variables, you may also need to setup the Validate Password Component in order to make the necessary changes.

## Install the Validate Password Component

I had to do this in my local environment though I suspect you won't in the hosted server. However, if the environment variables below don't exist, that's a clear indication that the component must be installed. I'd run this one-liner anyway. If it fails because it already exists - meh - now you know. No harm no foul.
```
INSTALL COMPONENT 'file://component_validate_password';
```
## Configure the Password Policy

NOTE: The settings below enforce a rather strong password policy. While the CNL database doesn't contain sensitive PHI data, it can easily get corrupted/deleted/etc. by bad actors. Given that university systems have a long standing tradition for hackers attempting to hone their craft, I'd definitely err on the side of caution here.

The sample passwords generated for DefineUserPermissions.sql were generated using this rather good password generation tool:
https://xkpasswd.net/s/

The default settings for this tool should meet the password policy demands set below

```
/*
Out of the Box Defaults (if you want to change these variables to original less-stringent values):

set persist validate_password.length = 8;
set persist validate_password.mixed_case_count = 1;
set persist validate_password.number_count = 1;
set persist validate_password.policy = 'MEDIUM';
set persist validate_password.special_char_count = 1;
*/

set persist validate_password.length = 20;
set persist validate_password.mixed_case_count = 3;
set persist validate_password.number_count = 3;
set persist validate_password.policy = 'MEDIUM';
set persist validate_password.special_char_count = 3;

SHOW VARIABLES LIKE 'validate_password.%';
```

# Setting a Default Value for Password Expiration

This value sets all passwords to expire every 150 days. This is long enough to cover an entire semester with some grace period while still ensuring that passwords don't get TOO stale. This keeps your system and its data more secure.

```
set persist default_password_lifetime = 150;

SHOW VARIABLES LIKE 'default_password_lifetime';
```

If you restrict access to the SET PASSWORD command to the AdministerStudyStructure role, this will also provide a safety net for those who no longer have rights to the system. Since passwords expire on their own and users in non-administrative roles won't have the rights to reset their own passwords, the risk of unauthorized access when users are no longer associated with the lab is - at a minimum - time-limited.

To be clear, this setting won't prevent end users from resetting their own passwords and maintaining their access indefinitely. You *could* deny users the rights to run the SET PASSWORD command but that will give your admin users headaches changing these passwords themselves which presents its own security risk. 

I recommend that administrators set an initial password and force end users to change the passwords immediately. Then admins would need to enforce a strict and prompt policy to immediately revoke access to any users who are no longer associated with the lab.
