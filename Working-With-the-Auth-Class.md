The Auth class contains some userful methods for dealing with username or email address validation and password generation.

Usernames can only contain letters, numbers, ., -, and _ but not begin or end with the last three mentioned. You can scope allowed usernames by using the allowed arg allowed='dot' , this will only allow usernames with dots

```python
from flask_bigapp import Auth

Auth.is_username_valid('username') = True

Auth.is_username_valid('able.to-mix_separators') = True

Auth.is_username_valid('underscore_user') = True

Auth.is_username_valid('underscore_user', allowed='dot') = False

Auth.is_username_valid('underscoreuser', allowed='dot') = True

Auth.is_username_valid('dot.user') = True

Auth.is_username_valid('dash-user') = True

Auth.is_username_valid('amp&user') = False

Auth.is_email_address_valid('email@email.com') = True

Auth.is_email_address_valid('email@email@email.com') = False

Auth.generate_email_validator() = 96395803

Auth.generate_form_token() = da9d5bdc4c835d4c0dc1e2213439edc161d025f1

Auth.generate_salt() = \$[>

Auth.generate_pepper('password') = zpassword

Auth.generate_password(style='animals', length=2) = Ocelot-Pigeon

Auth.sha_password(password, salt, encrypt=128) = f4d4459dc6821b2ca8884cac1b6d8ded42371de6d19c2886f713f9001cd6a2d1
```