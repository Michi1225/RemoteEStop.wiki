To avoid accidental triggering or pattern-based detection, the transmitted 32-bit sequence is designed to appear as random as possible. This is achieved by applying a **Feistel Encoding** to each value before transmission.

The encoding transforms a monotonically increasing counter (or other structured data) into a pseudo-random sequence while remaining fully reversible for authorized receivers.

## Feistel Encoding

A Feistel encoding is a symmetric, reversible transformation that splits a value into two halves and repeatedly mixes them using a round function and per-round keys.

In this implementation, a 32-bit value $x$ is divided into two 16-bit halves:

$$L = (x >> 16)$$

$$R = x \text{&} 0xFF$$


Each encoding round applies a deterministic function to one half, combines it with a round key, and then swaps the halves. Because of this structure, decoding uses the same algorithm with the round keys applied in reverse order.

The key property of a Feistel construction is that **the transformation is always invertible**, even if the round function itself is not.

### High-Level Feistel Structure

For each round:

1. Apply a round function `F` to one 16-bit half  
2. Mix in a round-specific key  
3. XOR the result into the opposite half  
4. Swap halves  

After a fixed number of rounds, the halves are recombined to produce the encoded 32-bit output.

Decoding performs the same steps in reverse round order, perfectly recovering the original value.

### Round Function

The round function is responsible for introducing diffusion and key mixing. It operates on 16-bit values and includes:

- Key mixing via addition  
- Bit rotation to spread changes across bits  
- Additional XOR-based diffusion  

Conceptually, the round function performs:


```
F(r, k):
    r = r + k
    r = r ⊕ (r << 5)
    r = r ⊕ (r >> 3)
    return r
```

Where:

- `+` denotes addition modulo 2¹⁶  
- `⊕` denotes bitwise XOR 


This ensures that small changes in the input or key propagate across multiple bits, making the output appear unpredictable without knowledge of the round keys.

<img width="1037" height="894" alt="image" src="https://github.com/user-attachments/assets/ee5607de-c732-48c1-bdac-4d789a141605" />


## Security Properties

To any receiver **without the correct round keys**, the transmitted values will appear statistically random and non-sequential. However, a receiver with the correct keys can decode the sequence to recover the original continuous count or structured data.

