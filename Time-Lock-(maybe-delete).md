# Hashing Series
Creating:
```
Step 1
------
:: in parallel, comput $n$ hash chains
:: key := h_n
:: ciphertext := Encrypt(plaintext, key)

i_0 -> H -> H -> H -> H -> H -> H => h_1
i_1 -> H -> H -> H -> H -> H -> H => h_2
i_2 -> H -> H -> H -> H -> H -> H => h_3
...
i_n -> H -> H -> H -> H -> H -> H => h_n

Step 2
------
:: e_0 := i_0
:: e_n = Encrypt(i_n, h_n)

e_1 = E(i_1, h_1)
e_2 = E(i_2, h_2)
e_3 = E(i_3, h_3)
...
e_n = E(i_n, h_n)

Step 3
------
:: release $i_0$ and $ciphertext$
```

Cracking:
```
e_0 =======> i_0 -> H -> H -> H -> H -> H -> H => h_1
       //=========================================//
e_1 ===>>==> i_2 -> H -> H -> H -> H -> H -> H => h_2
       //=========================================//
e_1 ===>>==> i_3 -> H -> H -> H -> H -> H -> H => h_3
       //=========================================//
...
e_n ===>>==> i_n -> H -> H -> H -> H -> H -> H => h_n
   //=============================================//
   \\=> key ====>>==> $plaintext$
ciphertext =====//
```