# ✨ Regex Cleaning & Text Normalization in Python

### Practical NLP Preprocessing Exercise (Regex + `re.sub()` + Character Classes)

This project demonstrates how to clean, normalize, and extract structured information from raw text using **Python's `re` module`**.

You’ll see:

* Removing punctuation
* Lowercasing and normalization
* Collapsing multiple spaces
* Correcting informal text ("pls", "asap", "fix")
* Extracting tracking/order IDs (e.g., `12345`, `100`, `TRK-00991`)

All exercises were completed as part of my NLP learning path.

---

## 📘 Dataset

```python
messages = [
    "Hello!!! My order #12345 arrived late...",
    "can you FIX this??? pls!",
    "refund -- needed asap!!",
    "Product was 100% AMAZING!!!",
    "tracking number: TRK-00991*"
]
```

---

# 🔎 Exercise 1 — Remove ALL punctuation

### **Pattern used:**

```
r"[^\w\s]"
```

Meaning:

* `[^ ... ]` → match anything *NOT* inside the brackets
* `\w` → letters, digits, underscore
* `\s` → whitespace

So the pattern matches **punctuation**.

### **Code:**

```python
all_punct_reviews = []
pattern_to_find = r"[^\w\s]"
for i in messages:
    cleaned = re.sub(pattern_to_find, "", i)
    all_punct_reviews.append(cleaned)
print(all_punct_reviews)
```

---

# 🔎 Exercise 2 — Normalize Text

### **2.1 Convert each message to lowercase**

```python
lower_sentence_list = [x.lower() for x in messages]
print(lower_sentence_list)
```

### **2.2 Remove punctuation again (on lowercase text)**

```python
all_punct_reviews_lower_setence = []
pattern_to_find = r"[^\w\s]"
for i in lower_sentence_list:
    cleaned = re.sub(pattern_to_find, "", i)
    all_punct_reviews_lower_setence.append(cleaned)
print(all_punct_reviews_lower_setence)
```

### **2.3 Collapse multiple spaces into a single space**

Pattern used:

```
\s+
```

Meaning: match **one or more** whitespace characters.

```python
final_cleaned = []
pattern_to_find = r"\s+"
for i in all_punct_reviews_lower_setence:
    normalized = re.sub(pattern_to_find, " ", i)
    final_cleaned.append(normalized)
print(final_cleaned)
```

---

# 🔎 Exercise 3 — Correct Common Informal Words

Requirements:

* `pls` → `please`
* `asap` → `as soon as possible`
* `fix` → `fix` (match case-insensitive but **keep same word**)

### **Code:**

```python
correct_informal_words = []

for i in messages:
    x = re.sub(r"pls", "please", i, flags=re.I)
    x = re.sub(r"asap", "as soon as possible", x, flags=re.I)
    x = re.sub(r"fix", "fix", x, flags=re.I)
    correct_informal_words.append(x)

print(correct_informal_words)
```

---

# 🔎 Exercise 4 — Extract Tracking / Order IDs

Examples to extract:

* `12345`
* `100`
* `TRK-00991`

### **Pattern used:**

```
\b\d+\b | [A-Za-z]+-\d+
```

Meaning:

* `\b\d+\b` → standalone numbers (order IDs)
* `[A-Za-z]+-\d+` → strings like `TRK-00991`

### **Code:**

```python
extract_tracking_order = []
pattern = r"\b\d+\b|[A-Za-z]+-\d+"

for i in messages:
    found = re.findall(pattern, i)
    extract_tracking_order.append(found)

print(extract_tracking_order)
```

---

# ✅ Summary

This project demonstrates how to combine **regular expressions** with **Python text normalization steps** to clean messy text and extract structured information. These techniques are fundamental in NLP preprocessing pipelines used in real-world machine learning and data processing workflows.

If you want to see an advanced version (pipeline + modular functions), I can help you refactor this into a production-like code structure!
