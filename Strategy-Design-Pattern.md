### Scenary to apply the strategy pattern
Let's go to consider that we work in a company which has an application that creates digitial wallets. A digital wallet in this example is a mobile application which let the users pay goods and services through several payment methods:

* Debit card
* Credit card
* QR
* Bitcoins

Also, each digital wallet let the users do investments and these e-wallets can be installed on Android and iOS devices.

The digital wallets that supports our application are listed below:

* Orange Card
* Sintindir
* Marquet Pay

And we have the following restrictions:

Payment methods allowed by each e-wallet:

|   | Debit card | Credit card | QR | Bitcoins |
|:---:|:---:|:---:|:---:|:---:|
|Orange Card | Yes | No | No | Yes |
|Sintindir   | Yes | Yes | No | No |
|Marquet Pay | Yes | Yes | Yes | No |


Investement allowed by application:

|   | Mutual investment fund | Cryptocurrency buy | Foreign currency buy|
|:---:|:---:|:---:|:---:|
|Orange Card | No | Yes | No |
|Sintindir   | Yes | No | Yes |
|Marquet Pay | Yes | No | No |