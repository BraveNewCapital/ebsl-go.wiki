# Outline


A PGP-style Web of Trust is a decentralized trust model used in public key infrastructure (PKI) systems, where each user acts as a certificate authority by signing the public keys of other users they trust. In this model, trust is established through a network of interconnected users, where each user can verify the identity of other users based on the trustworthiness of the signers.

In the context of Ethereum and decentralized identifiers (DIDs), we can envision a system where each user has a unique DID that is associated with their public key. The DID serves as a decentralized identifier for the user, and the public key is used to sign transactions on the Ethereum network.

To establish trust in this system, each user can sign the DID of other users that they trust. This creates a network of interconnected users, where trust is established based on the transitive trust relationships between users.

EBSL can be used in this system to assign subjective probabilities to the trust relationships between users. For example, a user might assign a probability of 0.9 to the statement "I trust user X to sign transactions on the Ethereum network", based on their past interactions with user X.

To calculate the overall trustworthiness of a user in the network, we can use a formula similar to the one used in EBSL:

`T(A) = W(A) * (1 - P(A, B)) + (1 - W(A)) * P(B, A)`

where T(A) is the trustworthiness of user A, W(A) is the weight assigned to user A's own opinion of their trustworthiness, P(A, B) is the subjective probability that A trusts B, and P(B, A) is the subjective probability that B trusts A.

Using this formula, we can calculate the trustworthiness of each user in the network based on their trust relationships with other users. This can be used to create a decentralized reputation system for the network, where users can be rewarded or penalized based on their overall trustworthiness.

EBSL can be used in conjunction with a PGP-style Web of Trust and decentralized identifiers to create a decentralized reputation system on the Ethereum network. By assigning subjective probabilities to trust relationships between users, we can create a more nuanced and flexible trust model that is resistant to attacks and can adapt to changing circumstances.


---


## A more detailed example


For example, let's say we have a social network where users can endorse other users, similar to LinkedIn. Each user has a DID that links to their public key, and each endorsement is signed with the endorser's private key.

To calculate the trust score of a particular user, we can use EBSL to weigh the endorsements of other users based on their own trust scores. We can represent each endorsement as an opinion object, where the opinion value is set to 1 (endorsed) or 0 (not endorsed), and the source is the endorser's DID.

Next, we can use EBSL's equation solver to calculate the trust score for each user based on their endorsements and the trust scores of the endorsing users. One possible equation for calculating trust scores is:

`trust_score(A) = (1 - alpha) * sum(opinion_value(B, A) * trust_score(B)) + alpha * prior_trust(A)`

In this equation, A represents the user we're calculating the trust score for, B represents the endorsing user, and alpha is a weighting factor between 0 and 1 that determines how much weight to give to the prior trust score (i.e. the initial trust score assigned to each user).

Using this equation, we can iteratively calculate trust scores for each user until the values converge. Once we have trust scores for each user, we can use them to weight the opinions of users in the network, providing a more accurate view of who is trustworthy and who is not.

Furthermore, we can use EBSL to calculate confidence intervals for each trust score, allowing us to express our uncertainty about the accuracy of the scores. This is particularly useful in a social network context, where trust is subjective and can vary depending on the context and the individual user.

Overall, using EBSL within a dPKI system like this allows for a more decentralized and transparent way of establishing trust within social networks. By leveraging DIDs and Ethereum's decentralized infrastructure, we can build a trust model that is both secure and resistant to centralization.


---


## Accomodating centralised entities without comprimising system integrity 

One possible solution to accommodate KYC providers in a decentralized and ownerless p2p architecture is to use decentralized identity (DID) technology. DIDs can be used to create verifiable credentials that prove the identity of individuals or organizations without relying on centralized authorities. These verifiable credentials can then be stored on the blockchain as part of the user's identity profile.

In the context of the PGP-style web of trust built on Ethereum using Decentralized Identifiers, KYC providers could issue verifiable credentials to users that prove their identity. These credentials could then be added to the user's identity profile on the blockchain. Other users in the network could then use these verifiable credentials to establish trust in the identity of the user.

To ensure that only legitimate KYC providers are issuing verifiable credentials, the system could use a reputation-based mechanism to assess the trustworthiness of KYC providers. For example, users could rate KYC providers based on their accuracy and reliability, and only KYC providers with a high reputation score would be allowed to issue verifiable credentials.

Additionally, the system could use zero-knowledge proofs to allow users to prove that they have passed a KYC check without revealing their actual identity. This could be useful in situations where users want to prove their identity without revealing sensitive information such as their name or address.

Overall, the use of decentralized identity and verifiable credentials can enable the integration of KYC providers into a decentralized and ownerless p2p architecture while preserving the privacy and security of user data.


