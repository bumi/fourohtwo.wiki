# Welcome to fourohtwo!

fourohtwo (402) is the working title for the browser based micro payment solution described in this wiki.

## Idea

The basic idea is to develop a Bitcoin lightning based solution that allows the browser to pay for content/data it receives from a server.
The communication is done as much as possible automatically in the background and the user only needs to confirm the payment.

## How does it work

Whenever a server responds with a `402 Payment Required` status code and a lightning bolt invoice in a response header (or http body) the browser plugin prompts the user for payment confirmation. If the user confirms (or has set some automatic payment rule) the plugin uses the connected lightning node to pay the invoice refreshes the request including the preimage of the payment. 

### Sequence diagram

![](https://raw.githubusercontent.com/bumi/fourohtwo/master/docs/payment-flow-sequence-diagram.png)
