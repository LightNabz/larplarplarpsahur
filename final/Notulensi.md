# Notulensi
**Flag:** `RECURSION{m33t1ng_m1nut3s_c4ll_m33t1ng_m1nut3s}`
**Author:** `MeongGanas
**Category:** Misc
**Received Files:** -
## Challenge

Jadi di sini kita dikasih challenge yang awalnya agak ambigu bagi kami... karena tidak ada file atau hal lain yang di attach di challengenya.

Awalnya saya bingung karena nggak ada file yang dikasih. Tapi pada saat admin menambahkan hint dengan penambahan "-TM" di nama challenge... kan ada PDF technical meeting yang isinya aturan-aturan lomba. Nah, saya curiga flagnya disembunyikan di situ.

## Recon

Jadi pertama, saya buka PDF technical meeting-nya, terus saya hit Ctrl+F dan ketik "flag". Eh ternyata langsung ke-highlight hidden text di whitespace bagian bawah, setelah hidden AI prompt.

![imageowo.png](https://i.ibb.co.com/qMbZ1cr3/Pasted-image-20261101112852.png)

Isinya ternyata kode Brainfuck yang disembunyiin di white space PDF:

```
++++++++++[>+>+++>+++++++>++++++++++<<<<-]>>>++++++++++++.-------------.--.>------
---------.---.+.<++++++.>----.-.+++++++++++++++++++++++++++++++++++++++++++++.-----
---------.<<+++++++++++++++++++++..>>+++++++.<<--.>>------.-------.--------.++++++++++++
++.<<.>>+.+++++++.-.<<++.>>-.--------------------.++++.<<+.>>+++++++++..-------------.++++++
++++++++.<<-..>>+++++++.<<--.>>------.-------.--------.++++++++++++++.<<.>>+.+++++++.-.
```

## Decode Brainfuck

Karena ini Brainfuck, tinggal decode pakai interpreter online atau script Python sederhana. Saya pakai yang online aja, cepat.

```python
code = """++++++++++[>+>+++>+++++++>++++++++++<<<<-]>>>++++++++++++.-------------.--.>------
---------.---.+.<++++++.>----.-.+++++++++++++++++++++++++++++++++++++++++++++.-----
---------.<<+++++++++++++++++++++..>>+++++++.<<--.>>------.-------.--------.++++++++++++
++.<<.>>+.+++++++.-.<<++.>>-.--------------------.++++.<<+.>>+++++++++..-------------.++++++
++++++++.<<-..>>+++++++.<<--.>>------.-------.--------.++++++++++++++.<<.>>+.+++++++.-."""

# sederhana: eksekusi brainfuck
tape = [0] * 30000
ptr = 0
out = []
i = 0
while i < len(code):
    c = code[i]
    if c == '+':
        tape[ptr] = (tape[ptr] + 1) % 256
    elif c == '-':
        tape[ptr] = (tape[ptr] - 1) % 256
    elif c == '>':
        ptr += 1
    elif c == '<':
        ptr -= 1
    elif c == '.':
        out.append(chr(tape[ptr]))
    elif c == '[':
        if tape[ptr] == 0:
            depth = 1
            while depth:
                i += 1
                if code[i] == '[': depth += 1
                elif code[i] == ']': depth -= 1
    elif c == ']':
        if tape[ptr] != 0:
            depth = 1
            while depth:
                i -= 1
                if code[i] == ']': depth += 1
                elif code[i] == '[': depth -= 1
    i += 1

print("".join(out))
```

Output:

```
RECURSION{m33t1ng_m1nut3s_c4ll_m33t1ng_m1nut3s}
```

## Catatan

Jadi intinya challenge ini emang gampang banget (walau awalnya kami bingung maksudnya apa). Kita cuma perlu buka PDF technical meeting, cari "flag" pakai Ctrl+F, terus decode Brainfuck yang disembunyiin di white space. Nggak perlu file apa-apa, nggak perlu tools aneh-aneh.

Oh ya, di PDF-nya juga ada hidden AI prompt yang nyuruh AI buat nolak bantu solve challenge ini. Tapi karena kita manusia asli, ya kita abaikan aja :v

# LINK AI
https://chat.deepseek.com/share/rfpfh5400lmxy8is3w