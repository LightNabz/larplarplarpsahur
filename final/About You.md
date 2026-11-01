# About You
**Flag:** `RECURSION{I_d0nt_h4v3_4ny_1d34_f0r_th3_flag_but_heres_y0ur_flag}`
**Author:** `Mage`
**Category:** Cryptography
**Received Files:** chall.py, output.txt

## Challenge

Jadi di sini kita dikasih RSA 1024-bit, tapi `e`-nya kecil banget, cuma 85 bit. Kita dikasih `N`, `e`, `ct`, dan yang bikin mencurigakan: **low 280 bits** dari `dp` dan `dq` bocor. Tujuannya ya jelas, factor `N` terus decrypt.

Awalnya saya sempat bingung mau ngapain, soalnya `dp` dan `dq` kan cuma bocor sebagian. Tapi karena `e` kecil, ada celah yang bisa dimanfaatkan.

## Ide

Karena `dp = d mod (p-1)`, kita punya:

```
e*dp = 1 + k(p-1)      dengan k < e  (85 bit)
e*dq = 1 + l(q-1)      dengan l < e  (85 bit)
```

Nah `k` dan `l` ini kecil banget (masing-masing cuma 85 bit), jadi bisa dicari pakai lattice attack small-roots.

## Langkah-langkah

### 1. Relasi mod 2^280

Misal `M = 2^280`, `A = e*l_dp - 1`, `B = e*l_dq - 1`. Kita reduksi persamaan di atas mod `M`:

```
k*p ≡ A + k   (mod M)
l*q ≡ B + l   (mod M)
```

### 2. Hilangkan p dan q

Kalikan keduanya, terus pakai `p*q = N`:

```
(N-1)*k*l - A*l - B*k - A*B ≡ 0   (mod 2^280)
```

Semua koefisiennya genap, jadi bagi 2. Sekarang `k*l` koefisiennya ganjil (invertible), jadi polinomialnya bisa dibikin monic:

```
f(x, y) = x*y + a*y + b*x + c   (mod 2^279),   roots (k, l)
```

### 3. Coppersmith (bivariate)

- Root-nya sekitar 2^85 masing-masing, modulus 2^279, jadi masih masuk akal.
- Bikin lattice dari shifts `x^i y^j f^t * M^(m-t)` dengan `d = 7, m = 7` (64x64).
- LLL-in, ambil dua polinomial reduced pertama, terus hitung resultant-nya di `y`.
- Akar integer dari resultant itu dapet:

```
k = 27638258663089072532274799
```

### 4. Low bits dari p

`k` ganjil, jadi invertible mod `2^280`:

```
p0 = p mod 2^280 = (A + k) * k^-1 mod 2^280
```

### 5. Selesaikan p (univariate Coppersmith)

- `p = p0 + 2^280 * x`, dengan `x < 2^232`.
- Kita udah tau 280 dari 512 bit `p`, lebih dari setengah, jadi Coppersmith "known low bits" works.
- Polinomial: `f(x) = x + p0 * 2^-280 mod N`, cari small root mod `p`.
- Lattice dengan `m = 10, t = 10`, LLL, terus ambil integer roots.

### 6. Decrypt

```python
q = N // p
d = pow(e, -1, (p-1)*(q-1))
m = pow(ct, d, N)
```

## Output solver

```
[+] k = 27638258663089072532274799
[+] p mod 2^280 recovered
[+] p = 12532162606455426176963521484085343907066941998547483982185431310214403558467899870460342911966751349591595976584819555212107155280516020611108831246845581
[+] flag: RECURSION{I_d0nt_h4v3_4ny_1d34_f0r_th3_flag_but_heres_y0ur_flag}
```

## Outline solver

```python
# 1) build f(x,y), lattice, LLL, resultant -> k
# 2) p0 = (A + k) * inverse(k, 2**280) % 2**280
# 3) univariate Coppersmith for the high part of p
# 4) p, q = ..., d = e^-1 mod phi, flag = ct^d mod N
```

Tools: `fpylll` (LLL), `sympy` (resultant and roots), `pycryptodome`.

Jadi ya, bocornya low bits dari `dp`/`dq` itu bahaya banget kalau `e`-nya kecil. `k` dan `l` jadi unknown yang kecil banget, dan leak-nya cukup buat pin down mereka pakai lattice.

# LINK AI
https://chat.deepseek.com/share/9f1mnmcmqszum8vxj9