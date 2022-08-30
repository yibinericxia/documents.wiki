### Data Striping/Nulling Out

Data appears null 

### Data Obfuscation

Main techniques:
1. Encryption

2. Tokenization

3. Masking
> Use fake data to mask original real sensitive data with data integrity, so it can be used for development, testing, training, even for public sharing. Data could of PII, such as credit card number of 16 digits need to pass chechsum and the first 6 digits of BIN needs to be kept without masking.

> Customize masking demands a lot of efforts
 
> Irreversible masking protects the data

### Packages/PlugIn

1. Postgressl anonymaizer
2. DbDefence