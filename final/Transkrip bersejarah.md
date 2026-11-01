# Transkrip bersejarah loh ya 😹
**Flag:** `RECURSION{4M5S1213LH412KAM}`
**Author:** `pujow`
**Category:*** Forensic
**Received Files:** Transkrip_Bersejarah.docm, evidence.txt
## Challenge

Jadi di sini kita dikasih file dokumen dengan format `.docm`. Tentunya flagnya tidak semudah membuka file dokumennya. Format `.docm` ini sebenarnya hanya file zip, tetapi informasi yang kita butuhkan dari dokumen ini ialah di dalam `word/vbaProject.bin`, yang di dalamnya ada VBA macros.

Isi dokumen:

![image.png](https://i.ibb.co.com/jsnhb0Z/Pasted-image-20261101084931.png)

![tanotori.png](https://i.ibb.co.com/N2NK79Kx/Pasted-image-20261101102259.png)

"Bikin chall ya bikin chall aja mas, gausah dramok 😹"
-nabnab
## Recon

Untuk menginspeksi, saya gunakan module Python yaitu `oletools`:

```bash
pip install oletools
```

Lalu:

```bash
olevba Transkrip_Bersejarah.docm
```

Saya mendapatkan ini:

```
venv/bin/olevba Transkrip_Bersejarah.docm
olevba 0.60.2 on Python 3.14.7 - http://decalage.info/python/oletools
===============================================================================
FILE: Transkrip_Bersejarah.docm
Type: OpenXML
WARNING For now, VBA stomping cannot be detected for files in memory
-------------------------------------------------------------------------------
VBA MACRO ThisDocument.cls
in file: word/vbaProject.bin - OLE stream: 'VBA/ThisDocument'
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Option Explicit
Private Sub Document_Open()
OO00OO0O00O000O00O0
End Sub
-------------------------------------------------------------------------------
VBA MACRO Module1.bas
in file: word/vbaProject.bin - OLE stream: 'VBA/Module1'
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Option Explicit
Sub OO00OO0O00O000O00O0()
Dim OOOOO000000O0O0000OO0OO As String, OO0OOO0OOO000 As String, OOOOO0 As String
Dim OOO0O0O0OOO000OO0OOOO00O As String, OO0O0O0O As String
Dim OOOOOO0O0 As Paragraph, O0OOO0O00O0O0OO0O00000 As String
Dim O00O0O00000O0OOO000 As Integer, O00O0000 As Long, OO0O0O0 As Long, OOO000O00OO0O0OOO000O0 As Long
For Each OOOOOO0O0 In ActiveDocument.Paragraphs
O0OOO0O00O0O0OO0O00000 = Trim(OOOOOO0O0.Range.Text)
O0OOO0O00O0O0OO0O00000 = Replace(O0OOO0O00O0O0OO0O00000, vbCr, "")
O0OOO0O00O0O0OO0O00000 = Replace(O0OOO0O00O0O0OO0O00000, Chr(13), "")
O0OOO0O00O0O0OO0O00000 = Replace(O0OOO0O00O0O0OO0O00000, Chr(10), "")
O0OOO0O00O0O0OO0O00000 = Replace(O0OOO0O00O0O0OO0O00000, Chr(7), "")
If Len(O0OOO0O00O0O0OO0O00000) > 0 Then OOOOO000000O0O0000OO0OO = OOOOO000000O0O0000OO0OO & LCase(Left$(O0OOO0O00O0O0OO0O00000, 1))
Next OOOOOO0O0
If Len(OOOOO000000O0O0000OO0OO) = 0 Then MsgBox "Key is empty " & ChrW(8212) & " add paragraphs to the document."
Exit Sub
End If
Debug.Print "Key: " & OOOOO000000O0O0000OO0OO
OOO0O0O0OOO000OO0OOOO00O = ActiveDocument.path & Application.PathSeparator & "flag.txt"
OO0O0O0O = ActiveDocument.path & Application.PathSeparator & "evidence.txt"
O00O0O00000O0OOO000 = FreeFile
On Error GoTo NoFlag
Open OOO0O0O0OOO000OO0OOOO00O For Input As #O00O0O00000O0OOO000
OO0OOO0OOO000 = Input$(LOF(O00O0O00000O0OOO000), O00O0O00000O0OOO000)
Close #O00O0O00000O0OOO000
On Error GoTo 0
OO0OOO0OOO000 = Replace(OO0OOO0OOO000, vbCr, "")
OO0OOO0OOO000 = Replace(OO0OOO0OOO000, vbLf, "")
OO0OOO0OOO000 = Replace(OO0OOO0OOO000, vbTab, "")
OO0OOO0OOO000 = Trim(OO0OOO0OOO000)
If Len(OO0OOO0OOO000) = 0 Then MsgBox "'flag' file is empty."
Exit Sub
End If
For O00O0000 = 1 To Len(OO0OOO0OOO000)
OO0O0O0 = Asc(Mid$(OO0OOO0OOO000, O00O0000, 1))
OOO000O00OO0O0OOO000O0 = Asc(Mid$(OOOOO000000O0O0000OO0OO, ((O00O0000 - 1) Mod Len(OOOOO000000O0O0000OO0OO)) + 1, 1))
OOOOO0 = OOOOO0 & Right$("0" & Hex(OO0O0O0 Xor OOO000O00OO0O0OOO000O0), 2)
Next O00O0000
O00O0O00000O0OOO000 = FreeFile
Open OO0O0O0O For Output As #O00O0O00000O0OOO000
Print #O00O0O00000O0OOO000, OOOOO0
Close #O00O0O00000O0OOO000
MsgBox "Wrote " & Len(OOOOO0) \ 2 & " bytes to:" & vbCrLf & OO0O0O0O
Exit Sub
NoFlag:
MsgBox "Could not find 'flag' next to this document. Looked in:" & vbCrLf & OOO0O0O0OOO000OO0OOOO00O
End Sub
```

Tapi kita cukup fokus di sini saja:

```vb
Sub OO00OO0O00O000O00O0()
    Dim key As String, flagData As String, hexOut As String
    Dim flagPath As String, evidencePath As String
    Dim p As Paragraph, txt As String
    Dim fnum As Integer, i As Long, flagByte As Long, keyByte As Long

    ' --- macro membaca semua awalan ---
    For Each p In ActiveDocument.Paragraphs
        txt = Trim(p.Range.Text)
        txt = Replace(txt, vbCr, "")
        txt = Replace(txt, Chr(13), "")
        txt = Replace(txt, Chr(10), "")
        txt = Replace(txt, Chr(7), "")
        If Len(txt) > 0 Then key = key & LCase(Left$(txt, 1))
    Next p

    ' --- baca flag.txt ---
    flagPath = ActiveDocument.path & Application.PathSeparator & "flag.txt"
    evidencePath = ActiveDocument.path & Application.PathSeparator & "evidence.txt"
    fnum = FreeFile
    Open flagPath For Input As #fnum
    flagData = Input$(LOF(fnum), fnum)
    Close #fnum
    flagData = Replace(flagData, vbCr, "")
    flagData = Replace(flagData, vbLf, "")
    flagData = Replace(flagData, vbTab, "")
    flagData = Trim(flagData)

    ' --- XOR flag dengan key, ini kuncinya ---
    For i = 1 To Len(flagData)
        flagByte = Asc(Mid$(flagData, i, 1))
        keyByte  = Asc(Mid$(key, ((i - 1) Mod Len(key)) + 1, 1))
        hexOut = hexOut & Right$("0" & Hex(flagByte Xor keyByte), 2)
    Next i

    ' --- tulis hex ke evidence.txt ---
    fnum = FreeFile
    Open evidencePath For Output As #fnum
    Print #fnum, hexOut
    Close #fnum
End Sub
```

## Analisis

Jadi pertama kali, macro akan membaca huruf awal dari paragraf yang tidak kosong:

```
"G"ila kamu!
"K"amu yang gila!
"i"h
"k"amu gila!
"A"pa?? Aku salah apa??
"B"ertahun taun loh kamu!
"K"enapa??
"K"ali ini!! Baru kali ini kamu kdrt sama aku
"A"ku udah muak sama kamu, aku sudah muak
"A"ku muak!!!!
"K"amu selingkuh terus, kamu selingkuh terus dari aku!!
```

Jadilah key: `gkikabkkaak`

## Ekstrak Key

Kita akan mengekstrak `.docm` dan mengambil `document.xml` (decode pakai utf-8). Selanjutnya kita tulis scriptnya dalam Python:

```python
import zipfile
from xml.etree import ElementTree as ET

z = zipfile.ZipFile("Transkrip_Bersejarah.docm")
xml = z.read("word/document.xml").decode("utf-8")
W = "{http://schemas.openxmlformats.org/wordprocessingml/2006/main}"
root = ET.fromstring(xml)

key = ""
for p in root.iter(W + "p"):
    text = "".join(t.text or "" for t in p.iter(W + "t"))
    # Mirror VBA: strip CR/LF/Chr(7), then Trim
    text = text.replace("\r", "").replace("\n", "").replace("\x07", "").strip()
    if text:
        key += text[0].lower()  # jangan lupa ini kita lowercase semua

print("Key:", key)
print("Key length:", len(key))
```

Output:

```
Key: gkikabkkaak
Key length: 11
```

## Decrypt

Selanjutnya, terlihat dokumen meng-XOR semua byte dari `flag.txt` dengan key di atas, lalu meng-encode tiap hasil menjadi dua digit hex uppercase dan menulis hasilnya ke `evidence.txt`:

```
352E2A3E333122242F1A5F2A5E3A5A5353582729555A552028261C
```

Jadi `evidence.txt` hanyalah `hex(flag ⊕ key_repeating)`. Wujud aseli `evidence.txt` sudah diketahui dan key juga sudah diketahui, selanjutnya kita menulis script untuk men-decrypt flagnya:

```python
key = "gkikabkkaak"
hexdata = open("evidence.txt").read()
hexdata = "".join(hexdata.split())
data = bytes.fromhex(hexdata)
flag = bytes(b ^ ord(key[i % len(key)]) for i, b in enumerate(data))
print(flag.decode(errors="replace"))
```

Kita dapatkan:

```
RECURSION{4M5S1213LH412KAM}
```

# LINK AI
https://chat.deepseek.com/share/xc8rn0nmx9370rxnep
https://chat.deepseek.com/share/kau0ypecnzgj3cqv8j