JonDonym otherwise called [Java Anon Proxy](https://www.javatpoint.com/java-anon-proxy) (JAP), is the intermediary framework that is made to permit Web perusing with the revocable pseudonymity (the condition of utilizing or being distributed under a pen name, bogus or invented name). Without this namelessness, each gadget that is utilizing the web utilize a detectable location, i.e.: 

The web access supplier. 

The sites that are visited by the gadget. 

Any busybody that is available in the web organization. 

Can discover which destinations are being surfed by the client for sure sort of solicitation is being done on a specific framework if the encryption isn't utilized. Notwithstanding, in JAP neither any busybody nor any visited site can discover what kinds of solicitation is being made by the client, as JAP utilizes a static location that is being shared by other JAP clients. 

### Working of Java Anon Proxy 

At the point when Java Anon Proxy is utilized, the client doesn't get associated with a mentioned site straightforwardly. Truth be told, the client takes a long course for interfacing with the site. The long course comprises of the association with encryption through various go-betweens, knows as Mixes. A foreordained arrangement is being utilized by the JAP for Mixes. The sort of grouping of the connected blends is known as the Mix Cascade. Clients are permitted to pick between various blend falls. To accomplish the long course, it is needed to arrange the internet browser so information goes through the JAP first as opposed to going to the mentioned website straightforwardly. 

### Java Anon Proxy 

At the point when a client begins the JAP programming, the JAP initially sets up an association with the InfoService to guarantee that the program form is as yet viable. On the off chance that the rendition of the JAP programming isn't viable with the product of the blend, the client is approached to refresh the program; else, it's anything but conceivable to utilize the JAP administration. The subsequent stage comprises of the JAP enlisting with the principal blend station of the picked blend course. The organization association between the JAP program and the main blend station is perpetual until logoff. 

### Encryption in Java Anon Proxy 

The encryption of information is first done by the JAP programming. The scrambled information is then shipped off the primary blend station. The primary blend station blends the scrambled information in with the information of different clients, and afterward the information is gotten continuously blend station. The subsequent blend station then, at that point moves the information to the third blend where decoding happens, and afterward the information is shipped off the web by means of the reserve intermediary, as displayed in the above chart. 

JAP uses solid encryption between the customer's framework and the other JAP workers. As expressed over that various encryptions of information occur. One can consider it an onion-like design in view of various layers of encryption. 

A layer of encryption encompasses the information for the last blend in the blend course. Just the last blend can take out this layer to bring the information. Another layer of encryption is put around the generally encoded information for the second to the last blend. Along these lines, the third layer of encryption occurs for the third to the last blend. 

### Sorts of Encryptions in Java Anon Proxy 

Java Anon Proxy utilizes the lopsided cryptographic cycle to do the encryption so that each layer of encryption is just getting eliminated by the suitable blend. The Asymmetrical cryptographic cycles are separated by their use of the two keys - one mystery key that is used to decode the encoded information, and the other is the openly realized key that is utilized to play out the encryption of information. The mysterious key is the key that is known exclusively by the particular blend station by which the encoded information should be unscrambled. Following are the two encryption strategies utilized by the Java Anon Proxy. 

AES with the 128-digit key length 

RSA with the 1024-digit key length 

To have a higher effectiveness, the information is evenly scrambled with the AES. The more slow unbalanced RSA strategy does the encryption of the symmetric key. 

### Advantages of Encryption 

There are two significant reasons why encryption is vital to accomplish anonymization. 

1) To guarantee that encoded information are getting decoded in the legitimate manner by the genuine blends and not from any snoop or assailant. 

2) The encryption at various layers makes information safer, as the information appears to be unique each time when it is scrambled. Along these lines, it turns out to be amazingly hard for an aggressor to set up an association between the active and approaching message dependent on how the information look. 

### Cons of Java Anon Proxy 

Following limitations ought to be mulled over to permit the obscurity of the client. 

1) An aggressor ought to never control the blend present in the course. 

2) The assailant ought to never control different clients. It is on the grounds that the aggressor realizes the information coming from the others. 

In this manner, the additional information that is coming should be coming from the genuine client and not from the blend. Thus, an assailant can focus on the client without any problem.