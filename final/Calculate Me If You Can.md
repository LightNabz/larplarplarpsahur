# Calculate Me If You Can
**Flag:** `RECURSION{m4th_v1s10n_a1_sp33drunn3r_392019}`
**Author:** `MeongGanas
**Category:** Misc
**Received Files:** -
## Challenge

Jadi di sini kita dikasih challenge yang harus menyelesaikan 3 soal matematika dalam 9 detik per round. Tiap soal dikasih gambar (base64) dan instruction text. Tujuannya ya jelas, jawab semua soal secepat mungkin biar dapet flag.

Sebenernya saya udah familiar sama challenge kayak gini (soalnya dulu pernah buat cheat ujian pakai API Gemini, hehe ;3). Tapi di awal, saya agak overengineering karena takut API LLM-nya kelamaan buat tiga soal dalam 9 detik.

## Recon

Pertama, saya buka Developer Tools di browser buat liat API calls yang dipakai, terus dapet `/api/question` dan `/api/submit`. Isi JSON call `/api/question`:

```json
{
  "created_at": 1793495882.8870945,
  "image": "data:image/png;base64,xxxx",
  "instruction": "Evaluate the limit as x -> 4, then submit the result modulo 1000:",
  "remaining_seconds": 9.0,
  "round": 1,
  "session_id": "70f6c1ac-b3ce-4a94-8e90391b3af9bf81",
  "status": "success",
  "timeout_seconds": 9.0,
  "total_rounds": 3
}
```

Saya coba dengan skrip POSIX simple dan curl:

```bash
#!/usr/bin/env bash
BASE="http://103.127.138.203:30008/api"

# Ronde 1: ambil soal
resp=$(curl -s "$BASE/question")
sid=$(echo "$resp" | jq -r '.session_id')
echo "Session: $sid"

# Submit jawaban
ans="213"
next=$(curl -s -X POST "$BASE/submit" \
  -H "Content-Type: application/json" \
  -d "{\"answer\": \"$ans\", \"session_id\": \"$sid\"}")

echo "$next" | jq 'del(.image)'

# Ronde 2: pakai response tadi sebagai soal baru
sid=$(echo "$next" | jq -r '.session_id')
```

Artinya di sini saya bisa fetch `instruction` dan `image`, lalu kirim ke `/api/submit`. Isi `/api/submit`:

```json
{"answer": "213", "session_id": "abc123"}
```

## Percobaan Pertama (Gagal)

Awalnya, saya melakukan overengineering dengan menggunakan pure OCR dan memproses soal matematika secara lokal dengan banyak fungsi. Akhirnya malah banyak trial dan error.

Tapi saya tiba-tiba teringat dengan script nyontek saya dulu waktu masih SMA, dan juga hint untuk menggunakan agen :v

Jadi saya silaturahmi ke SSD lama saya dan menemukan ini:
https://drive.google.com/file/d/11UiLm15b0uhhgMaHB88Ms2Y3InkF--hO/view?usp=sharing

Akhirnya, dengan bantuin LLM untuk rewrite, dan tweak prompt juga yang agak lama, kita memiliki solver-nya:

```python
import os
import re
import json
import time
import requests

API_KEY = os.environ.get("GEMINI_API_KEY")

BASE = "http://103.127.138.203:30008/api"
API_URL, SUBMIT_URL = f"{BASE}/question", f"{BASE}/submit"

GEMINI_URL = (
    "https://generativelanguage.googleapis.com/v1beta/models/"
    "gemini-2.5-flash:generateContent"  # biar cepat
)

session = requests.Session()

PROMPT = """You are given a math challenge image and its instruction text.

First, carefully transcribe the exact mathematical expression shown (read
every character, especially small superscripts and bounds). Then solve it,
showing only the key numeric steps concisely (no prose, just the arithmetic
chain). Then apply the instruction's post-processing in order.

Instruction: {instruction}

Formatting rules:
- No leading zeros unless padding is explicitly requested.
- Hex: lowercase, no "0x" prefix. Binary: no "0b" prefix.
- "Reversed" applies to the final decimal digit string, last step.

Respond with JSON only, no markdown fences:
{{"transcription": "<expression as read>",
  "work": "<terse numeric steps only, e.g. '16(2)^3=128; ...; sum=213'>",
  "final_answer": "<answer as plain string, exactly formatted as asked>"}}
"""

def check_setup():
    if not API_KEY:
        raise RuntimeError("GEMINI_API_KEY env var is not set.")
    r = requests.get(
        "https://generativelanguage.googleapis.com/v1beta/models",
        params={"key": API_KEY},
        timeout=5,
    )
    if r.status_code != 200:
        raise RuntimeError(f"Key/model check failed: HTTP {r.status_code}: {r.text[:500]}")
    names = [m.get("name", "") for m in r.json().get("models", [])]
    wanted = GEMINI_URL.split("/models/")[1].split(":")[0]
    if not any(wanted in n for n in names):
        raise RuntimeError(
            f"Model '{wanted}' not found for this key. Available: {names[:10]}"
        )
    print(f"[*] Key OK, model '{wanted}' confirmed available.")

def gemini_solve(img_b64, instruction, timeout=4.0):
    body = {
        "contents": [{
            "parts": [
                {"text": PROMPT.format(instruction=instruction)},
                {"inline_data": {"mime_type": "image/png", "data": img_b64}},
            ]
        }],
        "generationConfig": {
            "temperature": 0,
            "maxOutputTokens": 1024,
            "thinkingConfig": {"thinkingBudget": 0},
        },
    }
    r = requests.post(
        GEMINI_URL,
        params={"key": API_KEY},
        json=body,
        timeout=timeout,
    )
    if r.status_code != 200 or not r.text.strip():
        raise RuntimeError(f"Gemini HTTP {r.status_code}: {r.text[:500]!r}")

    data = r.json()
    if "candidates" not in data or not data["candidates"]:
        raise RuntimeError(f"No candidates in response: {json.dumps(data)[:500]}")

    cand = data["candidates"][0]
    finish = cand.get("finishReason")
    parts = cand.get("content", {}).get("parts", [])
    if not parts:
        raise RuntimeError(f"Empty parts, finishReason={finish}: {json.dumps(data)[:500]}")

    text = parts[0]["text"]
    text = re.sub(r"^```(?:json)?|```$", "", text.strip(), flags=re.M).strip()
    print(f"[*] Raw Gemini text: {text!r}")

    try:
        parsed = json.loads(text)
        print(f"[*] Transcription: {parsed.get('transcription')!r}")
        return parsed["final_answer"]
    except (json.JSONDecodeError, KeyError) as e:
        m = re.search(r'"final_answer"\s*:\s*"([^"]*)"', text)
        if m:
            return m.group(1)
        raise RuntimeError(
            f"Could not parse answer (finishReason={finish}) from: {text[:300]!r}"
        ) from e

def solve_round(data, deadline):
    b64 = data["image"].split(",", 1)[-1]  # kita hilangkan prefix dan menyimpan raw base64 dari gambar
    instruction = data.get("instruction", "")
    print(f"[*] Instruction: {instruction!r}")
    budget = max(deadline - time.time() - 0.2, 0.3)
    return gemini_solve(b64, instruction, timeout=budget)

def main():
    check_setup()

    start = time.time()
    data = session.get(API_URL, timeout=2).json()
    sid = data.get("session_id")

    for rnd in range(1, data.get("total_rounds", 3) + 1):
        t0 = time.time()
        print(f"\n--- Question {rnd} ---")

        remaining = data.get("remaining_seconds", data.get("timeout_seconds", 9.0))
        deadline = time.time() + remaining

        try:
            ans = solve_round(data, deadline)
            print(f"[*] Answer: {ans}")
        except Exception as e:
            print(f"[!] Gemini failed: {e}")
            break

        r = session.post(
            SUBMIT_URL,
            json={"answer": ans, "session_id": sid},
            timeout=2,
        )
        try:
            j = r.json()
        except Exception:
            print(f"[!] bad response: {r.text[:200]}")
            break

        print(f"[*] {r.status_code} | {({k: v for k, v in j.items() if k != 'image'})}")
        print(f"[*] Round: {time.time() - t0:.2f}s")

        if "image" not in j:
            break
        data = j
        sid = data.get("session_id", sid)

    print(f"\n[*] Total: {time.time() - start:.2f}s")

if __name__ == "__main__":
    main()
```

## Percobaan Kedua (Masih Lambat)

Tapi ternyata masih lambat, hanya 2/3 yang berhasil dijawab. Mungkin karena jaringan, akhirnya saya kepikiran untuk execute skrip di Google Colab, dan benar saja...

```
[*] Key OK, model 'gemini-2.5-flash' confirmed available.

--- Question 1 ---
[*] Instruction: 'Evaluate the definite integral, then submit the digits of the result reversed:'
[*] Raw Gemini text: '{"transcription": "\\int_{0}^{\\pi} (22\\sin(x) + 36\\sin(x)\\cos(x)) dx", "work": "\\int (22\\sin(x) + 36\\sin(x)\\cos(x)) dx = -22\\cos(x) + 18\\sin^2(x) + C; [-22\\cos(x) + 18\\sin^2(x)]_0^\\pi = (-22\\cos(\\pi) + 18\\sin^2(\\pi)) - (-22\\cos(0) + 18\\sin^2(0)); (-22(-1) + 18(0)^2) - (-22(1) + 18(0)^2) = (22 + 0) - (-22 + 0) = 22 - (-22) = 22 + 22 = 44; Reversed: 44", "final_answer": "44"}'
[*] Transcription: '\\int_{0}^{\\pi} (22\\sin(x) + 36\\sin(x)\\cos(x)) dx'
[*] Answer: 44
[*] 200 | {'elapsed_seconds': 2.8, 'instruction': 'Evaluate the function, then submit the sum of the digits of the result:', 'message': 'Round 1/3 cleared in 2.80s.', 'remaining_seconds': 6.199, 'round': 2, 'session_id': 'c8ebb180-2ca5-409c-9756-823e9052207c', 'status': 'next', 'timeout_seconds': 9.0, 'total_rounds': 3}
[*] Round: 3.14s

--- Question 2 ---
[*] Instruction: 'Evaluate the function, then submit the sum of the digits of the result:'
[*] Raw Gemini text: '{"transcription": "g(x) = 6sin(x) + 3cos(x), f(x) = 2x^2 + 6x + 10, find f(g(0))", "work": "g(0) = 6sin(0) + 3cos(0) = 6(0) + 3(1) = 0 + 3 = 3; f(g(0)) = f(3) = 2(3)^2 + 6(3) + 10 = 2(9) + 18 + 10 = 18 + 18 + 10 = 46; sum_digits(46) = 4 + 6 = 10", "final_answer": "10"}'
[*] Transcription: 'g(x) = 6sin(x) + 3cos(x), f(x) = 2x^2 + 6x + 10, find f(g(0))'
[*] Answer: 10
[*] 200 | {'elapsed_seconds': 5.24, 'instruction': 'Evaluate the limit as x -> 13, then submit the result squared, plus 5:', 'message': 'Round 2/3 cleared in 2.44s.', 'remaining_seconds': 3.757, 'round': 3, 'session_id': 'c8ebb180-2ca5-409c-9756-823e9052207c', 'status': 'next', 'timeout_seconds': 9.0, 'total_rounds': 3}
[*] Round: 2.66s

--- Question 3 ---
[*] Instruction: 'Evaluate the limit as x -> 13, then submit the result squared, plus 5:'
[*] Raw Gemini text: '{\n  "transcription": "\\frac{x^2 - 16x + 39}{x - 13}",\n  "work": "x^2 - 16x + 39 = (x - 3)(x - 13); \\frac{(x - 3)(x - 13)}{x - 13} = x - 3; \\lim_{x \\to 13} (x - 3) = 13 - 3 = 10; 10^2 = 100; 100 + 5 = 105",\n  "final_answer": "105"\n}'
[*] Transcription: '\\frac{x^2 - 16x + 39}{x - 13}'
[*] Answer: 105
[*] 200 | {'elapsed_seconds': 8.54, 'flag': 'RECURSION{m4th_v1s10n_a1_sp33drunn3r_392019}', 'message': 'Outstanding! All 3 rounds cleared in 8.54s!', 'status': 'success'}
[*] Round: 3.29s

[*] Total: 9.46s

FLAG: RECURSION{m4th_v1s10n_a1_sp33drunn3r_392019}
```

memang masalah jaringan...
yayy~ OwO

## Catatan

Oh ya, di sini juga ada sedikit lifehack dimana daripada saya memfilter message dari AI, saya prompt untuk langsung mengirim jawaban dengan format JSON:

```
Respond with JSON only, no markdown fences:
{{"transcription": "<expression as read>",
  "work": "<terse numeric steps only, e.g. '16(2)^3=128; ...; sum=213'>",
  "final_answer": "<answer as plain string, exactly formatted as asked>"}}
```

# LINK AI
https://chat.deepseek.com/share/f3dxte59lhunxylu50