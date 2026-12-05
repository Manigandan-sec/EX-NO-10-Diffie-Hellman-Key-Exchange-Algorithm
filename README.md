# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:
```
#include <stdio.h>
int main()
{
    int p = 23, g = 5;
    int a = 6, b = 15;
    int x = 1, y = 1;
    int ka = 1, kb = 1;
    int i;
    for(i = 0; i < a; i++)
        x = (x * g) % p;
    for(i = 0; i < b; i++)
        y = (y * g) % p;
    for(i = 0; i < a; i++)
        ka = (ka * y) % p;
    for(i = 0; i < b; i++)
        kb = (kb * x) % p;
    printf("Public Key of A: %d\n", x);
    printf("Public Key of B: %d\n", y);
    printf("Shared Secret Key of A: %d\n", ka);
    printf("Shared Secret Key of B: %d\n", kb);
    return 0;
}

```


## Output:
<img width="1540" height="592" alt="image" src="https://github.com/user-attachments/assets/bbedaca7-97af-4348-9149-c02235dbf95d" />



## Result:
  The program is executed successfully

