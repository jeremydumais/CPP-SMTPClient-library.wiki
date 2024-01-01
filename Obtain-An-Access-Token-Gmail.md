# Obtaining an access token for your gmail account

First connect to [OAuth 2.0 Playground](https://developers.google.com/oauthplayground/).

In Step 1 - Select & authorize APIs, select GMail API v1 > https://mail.google.com
and GMail API v1 > https://www.googleapis.com/auth/gmail.send and then click on
Authorize APIs.

![CTest Progress](https://github.com/jeremydumais/CPP-SMTPClient-library/raw/medias/images/OAuthPlaygroundStep1.png)

You will then be prompted to choose your GMail account.

![CTest Progress](https://github.com/jeremydumais/CPP-SMTPClient-library/raw/medias/images/OAuthPlaygroundStep1_1.png)

After that review the permissions requested by the playground and click Allow.

![CTest Progress](https://github.com/jeremydumais/CPP-SMTPClient-library/raw/medias/images/OAuthPlaygroundStep1_2.png)

In Step 2 - Exchange authorization code for tokens, click on the "Exchange
authorization code for tokens" and your access token that will be you password
for accessing GMail SMTP server will be provided.

![CTest Progress](https://github.com/jeremydumais/CPP-SMTPClient-library/raw/medias/images/OAuthPlaygroundStep2.png)


