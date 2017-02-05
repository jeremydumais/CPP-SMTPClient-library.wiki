Here's a quick tutorial on how to integrate Jed SMTP Client to your C++ Application.

* The first step is to download and build the Jed SMTP Client library.
* In your project create a folder Dependencies that will hold the dll file, the lib file and the headers files of the Jed SMTP Client library.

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

* In your IDE, add the include and lib folder in your project properties.

>For example in Visual Studio add __$(ProjectDir)\Dependencies\include__ in the __Include Directories__ and __$(ProjectDir)\Dependencies\lib__ in the __Library Directories__.

* Add __jed_smtp_client\SMTPClient.lib__ as an additional dependency in the linker option of your project.
* That's it! You are now ready to use the library!