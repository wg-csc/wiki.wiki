Cryptographic hashing is a one-way function that is unpredictable for a given input. It exhibits the avalanche effect, meaning that a tiny change in the input makes a huge change in the output.

## Analogy
Hashing could be though of like a rubiks cube. The input is a series of moves to make from a solved cube and the output is the state of the (now scrambled) cube. Of course this is not a perfect analogy, especially since it's trivial to predict the output of moves and it's easy to solve a cube, but you get the point.

## Usage
Websites should store hashes of their users' passwords instead of the actual password itself. Whenever a user tries to log in, their password is hashed and matched with the stored hash.

With this setup, if a website is hacked the passwords are not (immediately) compromised. This is good because many users re-use passwords; in an attack, hackers often try the same usernames and passwords that they find on a whole bunch of other sites, like github/twitter/banks/etc. (btw, password reuse habits is yet another reason why everyone should use a password manager)

Another use of hashing is to create a secure "summary" of data. Instead of verifying that every bit of a file is not tampered with, it is almost always sufficient to check the hash. In addition, signature are often done on hashes rather than entire messages for the sake of efficiency.