## Documentation
### Classes

- [SSLSmtpClient](#sslsmtpclient-class)
- [SmtpClient](#smtpclient-class)
- [MessageAddress](#messageaddress-class)
- [Attachment](#attachment-class)
- [PlaintextMessage](#plaintextmessage-class)
- [HTMLMessage](#htmlmessage-class)
- [Credential](#credential-class)

------

#### SSLSmtpClient class
##### *OpenSSL is required

##### Available methods
```c++
SSLSmtpClient(const char *pServerName, unsigned int pPort);
unsigned int getCommandTimeout() const;
const char *getCommunicationLog() const;
const Credential *getCredentials() const;
const char *getServerName() const;
unsigned int getServerPort() const;
int sendMail(const Message &pMsg);
void setCommandTimeout(unsigned int pTimeOutInSeconds);
void setCredentials(const Credential &pCredential);
void setServerName(const char *pServerName);
void setServerPort(unsigned int pPort);
```

##### sendMail method Return Codes

See the files [socketerrors.h](https://github.com/jeremydumais/CPP-SMTPClient-library/blob/master/socketerrors.h), [sslerrors.h](https://github.com/jeremydumais/CPP-SMTPClient-library/blob/master/sslerrors.h) and [smtpclienterrors.h](https://github.com/jeremydumais/CPP-SMTPClient-library/blob/master/smtpclienterrors.h)

#### SmtpClient class

##### Available methods
```c++
SmtpClient(const char *pServerName, unsigned int pPort);
unsigned int getCommandTimeout() const;
const char *getCommunicationLog() const;
const Credential *getCredentials() const;
const char *getServerName() const;
unsigned int getServerPort() const;
int sendMail(const Message &pMsg);
void setCommandTimeout(unsigned int pTimeOutInSeconds);
void setCredentials(const Credential &pCredential);
void setServerName(const char *pServerName);
void setServerPort(unsigned int pPort);
```

##### sendMail method Return Codes

| Code  | Status Text
|-------|-----------------------------------------------------
|   0   | Success
|   1   | Socket startup error. See the return code via cerr
|   2   | Socket getaddrinfo error. See the getaddrinfo return code via cerr
|   3   | Socket connect error. See the connect return code via cerr
|   4   | Socket close error. See the closesocket return code via cerr
|   5   | Socket send error. See the send error via cerr
|   6   | Unable to load the attachment

#### MessageAddress class

##### Available methods
```c++
explicit MessageAddress(const char *pEmailAddress, const char *pDisplayName = "");
explicit operator std::string() const;
const char *getEmailAddress() const;
const char *getDisplayName() const;
```	

#### Attachment class

##### Available methods
```c++
explicit Attachment(const char *pFilename, const char *pName = "");
const char *getName() const;
const char *getFilename() const;
const char *getBase64EncodedFile() const;
const char *getMimeType() const;
```	

#### PlaintextMessage class

##### Available methods
```c++
PlaintextMessage(const MessageAddress &pFrom,
	const MessageAddress &pTo,
	const char *pSubject,
	const char *pBody,
	const MessageAddress *pCc = nullptr,
	const MessageAddress *pBcc = nullptr,
	const Attachment pAttachments[] = nullptr,
	size_t pAttachmentsSize = 0);
PlaintextMessage(const MessageAddress &pFrom,
	const MessageAddress pTo[],
	size_t pToCount,
	const char *pSubject,
	const char *pBody,
	const MessageAddress pCc[] = nullptr,
	size_t pCcCount = 0,
	const MessageAddress pBcc[] = nullptr,
	size_t pBccCount = 0,
	const Attachment pAttachments[] = nullptr,
	size_t pAttachmentsSize = 0);
const char *getMimeType() const override;
const MessageAddress &getFrom() const;
MessageAddress **getTo() const;
size_t getToCount() const;
const char *getSubject() const;
const char *getBody() const;
MessageAddress **getCc() const;
size_t getCcCount() const;
MessageAddress **getBcc() const;
size_t getBccCount() const;
Attachment **getAttachments() const;
size_t getAttachmentsCount() const;
```	

#### HTMLMessage class

##### Available methods
```c++
HTMLMessage(const MessageAddress &pFrom,
	const MessageAddress &pTo,
	const char *pSubject,
	const char *pBody,
	const MessageAddress *pCc = nullptr,
	const MessageAddress *pBcc = nullptr,
	const Attachment *pAttachments = nullptr,
	size_t pAttachmentsSize = 0);
HTMLMessage(const MessageAddress &pFrom,
	const MessageAddress pTo[],
	size_t pToCount,
	const char *pSubject,
	const char *pBody,
	const MessageAddress pCc[] = nullptr,
	size_t pCcCount = 0,
	const MessageAddress pBcc[] = nullptr,
	size_t pBccCount = 0,
	const Attachment pAttachments[] = nullptr,
	size_t pAttachmentsSize = 0);
const char *getMimeType() const override;
const MessageAddress &getFrom() const;
MessageAddress **getTo() const;
size_t getToCount() const;
const char *getSubject() const;
const char *getBody() const;
MessageAddress **getCc() const;
size_t getCcCount() const;
MessageAddress **getBcc() const;
size_t getBccCount() const;
Attachment **getAttachments() const;
size_t getAttachmentsCount() const;
```	

#### Credential class

##### Available methods
```c++
Credential(const char *pUsername, const char *pPassword);
const char *getUsername() const;
const char *getPassword() const;
void setUsername(const char *pUsername);
void setPassword(const char *pPassword);
```