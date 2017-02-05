Here's a quick tutorial on how to integrate Jed SMTP Client to your C++ Application.

1. The first step is to download and build the Jed SMTP Client library.
2. In your project create a folder Dependencies that will hold the dll file, the lib file and the headers files of the Jed SMTP Client library.

>MyProject

>     --Dependencies
>     ----bin
>     ------SMTPClient.dll
>     ----include
>     ------jed_smtp_client
>     --------Attachment.h
>     --------AttachmentError.h
>     --------etc.
>     ----lib
>     ------jed_smtp_client
>     --------SMTPClient.lib

3. 