### How to set up and keep a valid HTTPS certificate with Lets encrypt.

Anyone who has gone through the trouble of setting up a secure website knows what a hassle getting and maintaining a certificate can be. Certbot, the recommended Let’s Encrypt client, automates away the pain and lets site operators turn on and manage HTTPS with simple commands.

No validation emails, no complicated configuration editing, no expired certificates breaking your website. And of course, because Let’s Encrypt provides certificates for free, no need to arrange payment.

This page describes how to carry out the most common certificate management functions using [Certbot](https://certbot.eff.org/). (you’re welcome to use any compatible client; see their project pages for instructions)

If you’d like to know more about how this works behind the scenes, check out our [how it works](https://letsencrypt.org/how-it-works/) page.


### Domain Validation

Let’s Encrypt identifies the server administrator by public key. The first time the agent software interacts with Let’s Encrypt, it generates a new key pair and proves to the Let’s Encrypt CA that the server controls one or more domains. This is similar to the traditional CA process of creating an account and adding domains to that account.

To kick off the process, the agent asks the Let’s Encrypt CA what it needs to do in order to prove that it controls example.com. The Let’s Encrypt CA will look at the domain name being requested and issue one or more sets of challenges. These are different ways that the agent can prove control of the domain. For example, the CA might give the agent a choice of either:

 * Provisioning a DNS record under example.com, or
 * Provisioning an HTTP resource under a well-known URI on https://example.com/

Along with the challenges, the Let’s Encrypt CA also provides a nonce that the agent must sign with its private key pair to prove that it controls the key pair.

![How it Works](https://letsencrypt.org/images/howitworks_challenge.png)








##### If you have any further questions the whole readme is 

https://certbot.eff.org/docs/intro.html


Remember, this service is just a suggestion from the Student-Capture team. 