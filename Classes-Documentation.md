# Classes documentation

![From in version 1.1.5+](https://img.shields.io/badge/From_in_version-1.1.5+-green)

## Available classes

*All classes are located in the jed_utils::cpp namespace*

- [OpportunisticSecureSMTPClient](#opportunisticsecuresmtpclient-class)
- [ForcedSecureSMTPClient](#forcedsecuresmtpclient-class)
- [SmtpClient](#smtpclient-class)
- [MessageAddress](#messageaddress-class)
- [Attachment](#attachment-class)
- [PlaintextMessage](#plaintextmessage-class)
- [HTMLMessage](#htmlmessage-class)
- [Credential](#credential-class)

## OpportunisticSecureSMTPClient class

*OpenSSL is required*

### Available methods
```c++
OpportunisticSecureSMTPClient(const std::string &pServerName, unsigned int pPort);
std::string getServerName() const;
unsigned int getServerPort() const;
std::string getEhloDomain() const;  // From version 1.1.14+
bool getBatchMode() const;
unsigned int getCommandTimeout() const;
std::string getCommunicationLog() const;
const Credential *getCredentials() const;
LogLevel getLogLevel() const;
bool getAcceptSelfSignedCert() const;
void setServerName(const std::string &pServerName);
void setServerPort(unsigned int pPort);
void setEhloDomain(const std::string &pEhloDomain);  // From version 1.1.14+
void setBatchMode(bool pEnabled);
void setCommandTimeout(unsigned int pTimeOutInSeconds);
void setCredentials(const Credential &pCredential);
void setAcceptSelfSignedCert(bool pValue);
void setKeepUsingBaseSendCommands(bool pValue);
static std::string getErrorMessage(int errorCode);
static int getErrorMessage_r(int errorCode, std::string &errorMessage);
void setLogLevel(LogLevel level);
int sendMail(const jed_utils::Message &pMsg);
```

### OpportunisticSecureSMTPClient sendMail method Return Codes

See the files [socketerrors.h](https://github.com/jeremydumais/CPP-SMTPClient-library/blob/master/src/socketerrors.h), [sslerrors.h](https://github.com/jeremydumais/CPP-SMTPClient-library/blob/master/src/sslerrors.h) and [smtpclienterrors.h](https://github.com/jeremydumais/CPP-SMTPClient-library/blob/master/src/smtpclienterrors.h)

## ForcedSecureSMTPClient class

*OpenSSL is required*

### Available methods

```c++
ForcedSecureSMTPClient(const std::string &pServerName, unsigned int pPort);
std::string getServerName() const;
unsigned int getServerPort() const;
std::string getEhloDomain() const;  // From version 1.1.14+
bool getBatchMode() const;
unsigned int getCommandTimeout() const;
std::string getCommunicationLog() const;
const Credential *getCredentials() const;
LogLevel getLogLevel() const;
void setServerName(const std::string &pServerName);
void setServerPort(unsigned int pPort);
void setEhloDomain(const std::string &pEhloDomain);  // From version 1.1.14+
void setBatchMode(bool pEnabled);
void setCommandTimeout(unsigned int pTimeOutInSeconds);
void setCredentials(const Credential &pCredential);
void setKeepUsingBaseSendCommands(bool pValue);
static std::string getErrorMessage(int errorCode);
static int getErrorMessage_r(int errorCode, std::string &errorMessage);
void setLogLevel(LogLevel level);
int sendMail(const Message &pMsg);
```

### ForcedSecureSMTPClient sendMail method Return Codes

See the files [socketerrors.h](https://github.com/jeremydumais/CPP-SMTPClient-library/blob/master/src/socketerrors.h), [sslerrors.h](https://github.com/jeremydumais/CPP-SMTPClient-library/blob/master/src/sslerrors.h) and [smtpclienterrors.h](https://github.com/jeremydumais/CPP-SMTPClient-library/blob/master/src/smtpclienterrors.h)

## SmtpClient class

### Available methods

```c++
SmtpClient(const std::string &pServerName, unsigned int pPort);
std::string getServerName() const;
unsigned int getServerPort() const;
std::string getEhloDomain() const;  // From version 1.1.14+
bool getBatchMode() const;
unsigned int getCommandTimeout() const;
std::string getCommunicationLog() const;
const Credential *getCredentials() const;
LogLevel getLogLevel() const;
void setServerName(const std::string &pServerName);
void setServerPort(unsigned int pPort);
void setEhloDomain(const std::string &pEhloDomain);  // From version 1.1.14+
void setBatchMode(bool pEnabled);
void setCommandTimeout(unsigned int pTimeOutInSeconds);
void setCredentials(const Credential &pCredential);
void setKeepUsingBaseSendCommands(bool pValue);
static std::string getErrorMessage(int errorCode);
static int getErrorMessage_r(int errorCode, std::string &errorMessage);
void setLogLevel(LogLevel level);
int sendMail(const Message &pMsg);
```

### SmtpClient sendMail method Return Codes

See the files [socketerrors.h](https://github.com/jeremydumais/CPP-SMTPClient-library/blob/master/src/socketerrors.h) and [smtpclienterrors.h](https://github.com/jeremydumais/CPP-SMTPClient-library/blob/master/src/smtpclienterrors.h)

## MessageAddress class

### Available methods

```c++
explicit MessageAddress(const std::string &pEmailAddress, const std::string &pDisplayName = "");
explicit operator std::string() const;
std::string getEmailAddress() const;
std::string getDisplayName() const;
jed_utils::MessageAddress toStdMessageAddress() const;
```

## Attachment class

### Available methods

```c++
explicit Attachment(const std::string pFilename, const std::string &pName = "");
void setContentId(const std::string &pContentId);
std::string getName() const;
std::string getFilename() const;
std::string getContentId() const;
std::string getBase64EncodedFile() const;
std::string getMimeType() const;
jed_utils::Attachment toStdAttachment() const;
```

## PlaintextMessage class

### Available methods

```c++
PlaintextMessage(const MessageAddress &pFrom,
    const std::vector<MessageAddress> &pTo,
    const std::string &pSubject,
    const std::string &pBody,
    const std::vector<MessageAddress> &pCc = {},
    const std::vector<MessageAddress> &pBcc = {},
    const std::vector<Attachment> &pAttachments = {});
std::string getMimeType() const override;
const MessageAddress &getFrom() const;
const std::vector<MessageAddress> &getTo() const;
size_t getToCount() const;
std::string getSubject() const;
std::string getBody() const;
const std::vector<MessageAddress> &getCc() const;
size_t getCcCount() const;
const std::vector<MessageAddress> &getBcc() const;
size_t getBccCount() const;
const std::vector<Attachment> &getAttachments() const;
size_t getAttachmentsCount() const;
```

## HTMLMessage class

### Available methods
```c++
HTMLMessage(const MessageAddress &pFrom,
    const std::vector<MessageAddress> &pTo,
    const std::string &pSubject,
    const std::string &pBody,
    const std::vector<MessageAddress> &pCc = {},
    const std::vector<MessageAddress> &pBcc = {},
    const std::vector<Attachment> &pAttachments = {});
std::string getMimeType() const override;
const MessageAddress &getFrom() const;
const std::vector<MessageAddress> &getTo() const;
size_t getToCount() const;
std::string getSubject() const;
std::string getBody() const;
const std::vector<MessageAddress> &getCc() const;
size_t getCcCount() const;
const std::vector<MessageAddress> &getBcc() const;
size_t getBccCount() const;
const std::vector<Attachment> &getAttachments() const;
size_t getAttachmentsCount() const;
```

## Credential class

### Available methods
```c++
Credential(const std::string &pUsername, const std::string &pPassword);
std::string getUsername() const;
std::string getPassword() const;
RecommendedAuthenticationMethod getRecommendedAuthOption() const;
void setUsername(const std::string &pUsername);
void setPassword(const std::string &pPassword);
void setRecommendedAuthOption(RecommendedAuthenticationMethod authOption);
```
