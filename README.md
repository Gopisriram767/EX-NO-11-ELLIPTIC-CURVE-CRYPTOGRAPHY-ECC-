# EX-NO-11-ELLIPTIC-CURVE-CRYPTOGRAPHY-ECC

## Aim:
To Implement ELLIPTIC CURVE CRYPTOGRAPHY(ECC)


## ALGORITHM:

1. Elliptic Curve Cryptography (ECC) is a public-key cryptography technique based on the algebraic structure of elliptic curves over finite fields.

2. Initialization:
   - Select an elliptic curve equation \( y^2 = x^3 + ax + b \) with parameters \( a \) and \( b \), along with a large prime \( p \) (defining the finite field).
   - Choose a base point \( G \) on the curve, which will be used for generating public keys.

3. Key Generation:
   - Each party selects a private key \( d \) (a random integer).
   - Calculate the public key as \( Q = d \times G \) (using elliptic curve point multiplication).

4. Encryption and Decryption:
   - Encryption: The sender uses the recipient’s public key and the base point \( G \) to encode the message.
   - Decryption: The recipient uses their private key to decode the message and retrieve the original plaintext.

5. Security: ECC’s security relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP), making it highly secure with shorter key lengths compared to traditional methods like RSA.

## Program:

```

#include <stdio.h>

typedef struct { int x, y, inf; } Point;
int p = 29, a = 4, b = 20;

int mod(int n) { return (n % p + p) % p; }

int inv(int n) {
    n = mod(n);
    for (int i = 1; i < p; i++) if (mod(n * i) == 1) return i;
    return 0;
}

Point add(Point P, Point Q) {
    if (P.inf) return Q;
    if (Q.inf) return P;
    if (P.x == Q.x && mod(P.y + Q.y) == 0) return (Point){0, 0, 1};
    int m = (P.x == Q.x && P.y == Q.y)
        ? mod((3 * P.x * P.x + a) * inv(2 * P.y))
        : mod((Q.y - P.y) * inv(Q.x - P.x));
    int x3 = mod(m * m - P.x - Q.x);
    return (Point){x3, mod(m * (P.x - x3) - P.y), 0};
}

Point mul(int k, Point P) {
    Point R = {0, 0, 1};
    for (; k > 0; k >>= 1, P = add(P, P))
        if (k & 1) R = add(R, P);
    return R;
}

int main() {
    Point G = {1, 5, 0}, M = {5, 7, 0};
    int d, k;

    printf("Curve: y^2 = x^3 + %dx + %d (mod %d)\n", a, b, p);
    printf("Base Point G: (%d, %d) | Message Point M: (%d, %d)\n\n", G.x, G.y, M.x, M.y);

    printf("Enter Receiver Private Key (d): ");
    scanf("%d", &d);
    printf("Enter Random Ephemeral Key (k): ");
    scanf("%d", &k);

    Point Q = mul(d, G);
    Point C1 = mul(k, G);
    Point C2 = add(M, mul(k, Q));
    Point S = mul(d, C1); 
    Point D = add(C2, (Point){S.x, mod(-S.y), 0}); 

    printf("\nPublic Key Q: (%d, %d)\n", Q.x, Q.y);
    printf("Ciphertext C1: (%d, %d), C2: (%d, %d)\n", C1.x, C1.y, C2.x, C2.y);
    printf("Decrypted Point M': (%d, %d)\n", D.x, D.y);
    return 0;
}

```

## Output:

![alt text](image.png)

## Result:
The program is executed successfully

